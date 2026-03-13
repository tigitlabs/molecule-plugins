# Bug Fix: Molecule Vagrant Driver `ANSIBLE_LIBRARY` Not Wired

## Summary

The Molecule Vagrant driver ships a custom Ansible module (`vagrant.py`) used by its `create.yml` and `destroy.yml` playbooks. The driver exposes the module path via `driver.modules_dir()`, but Molecule core never calls this method and never sets `ANSIBLE_LIBRARY` in the provisioner environment. This causes `couldn't resolve module/action 'vagrant'` when running any Vagrant-based scenario.

**Affected versions:** molecule >= 25.x, molecule-plugins[vagrant] >= 25.x  
**Scope:** Vagrant driver only — all other drivers (docker, podman, ec2, gce, etc.) use collection-namespaced modules resolved via normal collection paths.

## Root Cause

### The broken execution path

```
molecule create
  │
  ├─ provisioner.default_env              ← builds env from os.environ
  │    └─ NEVER calls config.driver.modules_dir()
  │    └─ ANSIBLE_LIBRARY is NOT set
  │
  └─ AnsiblePlaybook.execute()
       └─ runs `ansible-playbook create.yml` with env
            └─ create.yml uses bare `vagrant:` action
                 └─ Ansible can't find vagrant module  ← FAILURE
```

### Two independent breaks

| # | Problem | File |
|---|---------|------|
| 1 | `driver.modules_dir()` is dead code — defined but never called | `molecule/driver/base.py:364` |
| 2 | Provisioner builds env from `os.environ`, ignoring `runtime.environ` where `_prepare_ansible_paths()` sets library paths | `molecule/provisioner/ansible.py:91` |

### Evidence

**`molecule/provisioner/ansible.py` — `default_env` property (the bug):**

```python
@property
def default_env(self) -> dict[str, str]:
    env = util.merge_dicts(
        dict(os.environ),                          # raw os.environ
        {"ANSIBLE_CONFIG": self.config_file},
    )
    env = util.merge_dicts(env, self._config.env)  # MOLECULE_* vars only
    return env                                     # NO ANSIBLE_LIBRARY
```

**`molecule/driver/base.py` — `modules_dir()` (dead code):**

```python
def modules_dir(self) -> str | None:
    p = Path(self._path, "modules")
    if p.is_dir():
        return str(p)
    return None
```

**`molecule_plugins/vagrant/playbooks/create.yml` — uses bare `vagrant:` action:**

```yaml
- name: Create molecule instance(s)  # noqa fqcn[action]
  vagrant:
    instances: "{{ molecule_yml.platforms }}"
    ...
```

The `# noqa fqcn[action]` comment confirms the authors know this isn't a FQCN — they expect Molecule to handle resolution via `ANSIBLE_LIBRARY`.

**`molecule_plugins/vagrant/driver.py` — overrides `modules_dir()`:**

```python
def modules_dir(self):
    return os.path.join(os.path.dirname(__file__), "modules")
```

Points to `molecule_plugins/vagrant/modules/` containing `vagrant.py` (758-line Ansible module).

## Fix

### Code change (molecule core)

**File:** `src/molecule/provisioner/ansible.py`, `default_env` property

```python
@property
def default_env(self) -> dict[str, str]:
    env = util.merge_dicts(
        dict(os.environ),
        {"ANSIBLE_CONFIG": self.config_file},
    )
    env = util.merge_dicts(env, self._config.env)

    # Wire driver's custom modules directory into ANSIBLE_LIBRARY
    modules_dir = self._config.driver.modules_dir()
    if modules_dir:
        existing = env.get("ANSIBLE_LIBRARY", "")
        env["ANSIBLE_LIBRARY"] = (
            f"{modules_dir}:{existing}" if existing else modules_dir
        )

    return env
```

**Change size:** 6 lines added, 0 removed.

## Test Plan

### 1. Unit tests for `default_env` wiring (molecule repo)

**File:** `tests/unit/provisioner/test_ansible.py`

Add 3 test functions to this existing test file:

```python
def test_default_env_includes_driver_modules_dir(mocker, _instance):
    """ANSIBLE_LIBRARY includes driver.modules_dir() when present."""
    _instance._config.driver.modules_dir = mocker.Mock(
        return_value="/fake/driver/modules"
    )
    env = _instance.default_env
    assert "ANSIBLE_LIBRARY" in env
    assert "/fake/driver/modules" in env["ANSIBLE_LIBRARY"]


def test_default_env_no_modules_dir(mocker, _instance):
    """ANSIBLE_LIBRARY absent when driver has no modules_dir."""
    _instance._config.driver.modules_dir = mocker.Mock(return_value=None)
    env = _instance.default_env
    # Should not inject an empty ANSIBLE_LIBRARY
    assert env.get("ANSIBLE_LIBRARY", "") == "" or "ANSIBLE_LIBRARY" not in env


def test_default_env_preserves_existing_ansible_library(mocker, _instance, monkeypatch):
    """Existing ANSIBLE_LIBRARY is preserved and driver path prepended."""
    monkeypatch.setenv("ANSIBLE_LIBRARY", "/existing/modules")
    _instance._config.driver.modules_dir = mocker.Mock(
        return_value="/fake/driver/modules"
    )
    env = _instance.default_env
    assert env["ANSIBLE_LIBRARY"].startswith("/fake/driver/modules:")
    assert "/existing/modules" in env["ANSIBLE_LIBRARY"]
```

**Why these tests:** They cover the three cases — driver with modules, driver without modules, and coexistence with a user-set `ANSIBLE_LIBRARY`. All run in CI without Vagrant.

### 2. Unit tests for `modules_dir()` base class (molecule repo)

**File:** `tests/unit/driver/test_base.py`

```python
def test_modules_dir_returns_path_when_exists(tmp_path, _instance):
    """modules_dir() returns str path when modules/ directory exists."""
    modules = tmp_path / "modules"
    modules.mkdir()
    _instance._path = str(tmp_path)
    result = _instance.modules_dir()
    assert result == str(modules)


def test_modules_dir_returns_none_when_missing(tmp_path, _instance):
    """modules_dir() returns None when no modules/ directory."""
    _instance._path = str(tmp_path)
    assert _instance.modules_dir() is None
```

**Why these tests:** The base class method is the foundation — ensure it resolves correctly for all drivers.

### 3. Integration test for vagrant module path (molecule-plugins repo)

**File:** `test/vagrant-plugin/test_driver.py`

Add to the existing file (currently only has `test_vagrant_driver_is_detected`):

```python
import os

def test_vagrant_modules_dir_exists():
    """Vagrant driver's modules_dir points to actual vagrant.py module."""
    from molecule_plugins.vagrant.driver import Vagrant

    # Access modules_dir without full driver init
    modules_dir = os.path.join(os.path.dirname(Vagrant.__module__.__file__ 
        if hasattr(Vagrant.__module__, '__file__') 
        else __import__('molecule_plugins.vagrant.driver', fromlist=['']).__file__), 
        "modules")
    
    # Simpler: use the class method directly
    import molecule_plugins.vagrant.driver as vd
    modules_dir = os.path.join(os.path.dirname(vd.__file__), "modules")
    
    assert os.path.isdir(modules_dir), f"modules dir not found: {modules_dir}"
    assert os.path.isfile(os.path.join(modules_dir, "vagrant.py")), \
        "vagrant.py module not found in modules dir"
```

**Simplified version:**

```python
import os

def test_vagrant_modules_dir_exists():
    """Vagrant driver's modules_dir points to actual vagrant.py module."""
    import molecule_plugins.vagrant.driver as vd
    modules_dir = os.path.join(os.path.dirname(vd.__file__), "modules")
    assert os.path.isdir(modules_dir)
    assert os.path.isfile(os.path.join(modules_dir, "vagrant.py"))
```

**Why this test:** Runs in CI without Vagrant/VirtualBox. Ensures the module file ships correctly with the package. Catches packaging regressions.

### 4. Existing functional tests (molecule-plugins repo, no changes needed)

**File:** `test/vagrant-plugin/functional/test_func.py`

These tests already run `molecule test` end-to-end:

- `test_vagrant_command_init_scenario` — init + full test cycle
- `test_vagrant_root` — parameterized across 8 scenarios
- `test_multi_node` — multi-instance test

They're gated by `@pytest.mark.skipif(not is_vagrant_supported())` and require VirtualBox, so they only run on machines with Vagrant installed. Once the core fix is applied, these naturally validate the full wiring. No changes needed.

## Test Matrix

| Test | Repo | Runs in CI? | What it validates |
|------|------|-------------|-------------------|
| `test_default_env_includes_driver_modules_dir` | molecule | Yes | Fix correctly sets ANSIBLE_LIBRARY |
| `test_default_env_no_modules_dir` | molecule | Yes | No side effects for drivers without modules |
| `test_default_env_preserves_existing_ansible_library` | molecule | Yes | Doesn't clobber user's ANSIBLE_LIBRARY |
| `test_modules_dir_returns_path_when_exists` | molecule | Yes | Base class resolves path correctly |
| `test_modules_dir_returns_none_when_missing` | molecule | Yes | Base class returns None safely |
| `test_vagrant_modules_dir_exists` | molecule-plugins | Yes | Module file ships with package |
| `test_vagrant_root` (existing) | molecule-plugins | No (needs Vagrant) | Full lifecycle integration |

## Upstream References

- **molecule repo:** <https://github.com/ansible/molecule>
- **molecule-plugins repo:** <https://github.com/ansible-community/molecule-plugins> (commit `f153ae6`)
- **Bug location:** `molecule/provisioner/ansible.py:91` (`default_env` property)
- **Dead code:** `molecule/driver/base.py:364` (`modules_dir()` method)
- **Vagrant module:** `molecule_plugins/vagrant/modules/vagrant.py` (758 lines)

## User-Level Workaround

Until the fix is merged, set `ANSIBLE_LIBRARY` in `molecule.yml`:

```yaml
provisioner:
  name: ansible
  env:
    ANSIBLE_LIBRARY: "${MOLECULE_PROJECT_DIRECTORY}/.venv/lib/python3.12/site-packages/molecule_plugins/vagrant/modules"
```
