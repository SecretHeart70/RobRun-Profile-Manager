# RobRun-Profile-Manager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-e11d48?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-4f46e5?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-b45309?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0369a1?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-1d4ed8?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
</div>

*Effortlessly create, edit, and switch between multiple RobRun profiles for a seamless automation experience.*

---

## Overview

RobRun‑Profile‑Manager is a lightweight, cross‑platform utility designed to simplify the management of configuration profiles used by the **RobRun** automation engine. Whether you are a solo developer testing a series of scripts, a QA team maintaining distinct environments, or an organization that needs to enforce consistent runtime settings across multiple machines, this tool provides a clean, programmatic interface for handling profile lifecycle operations.

The repository ships with a command‑line interface (CLI), a small Python library for integration into larger projects, and a set of helper scripts that demonstrate best practices for profile versioning, secure storage of secrets, and automated deployment pipelines. All operations are performed on plain‑text JSON/YAML files, making it easy to integrate with existing version‑control workflows while still offering optional encryption for sensitive fields.

Key design goals include:

* **Simplicity** – Minimal external dependencies, intuitive commands, and clear error messages.
* **Extensibility** – A well‑documented Python API that can be imported into custom tooling.
* **Portability** – Works on Windows, macOS, and Linux without requiring admin rights.
* **Safety** – Built‑in validation of profile schemas and optional secret masking to prevent accidental leakage.

The project follows semantic versioning and adheres to the **PEP 8** style guide for Python code. Contributions are welcome, and a comprehensive test suite guarantees that new features do not break existing functionality.

---

## Key Features

- **Create, Read, Update, Delete (CRUD) operations** for RobRun profiles via a single CLI command set.
- **Schema validation** using JSON‑Schema; malformed profiles are rejected with detailed diagnostics.
- **Environment‑specific inheritance** – define a base profile and extend it for staging, production, or custom environments without duplication.
- **Secure secret handling** – optional AES‑256 encryption for fields marked as `secret`, with key management via environment variables or a key‑file.
- **Version tracking** – automatic insertion of `version` and `lastModified` metadata; supports Git‑compatible diffing.
- **Batch import/export** – bulk load profiles from a directory or export the current set to a zip archive for backup or migration.
- **Python library (`rrpm`)** – expose the same functionality programmatically with type‑hints and exhaustive docstrings.
- **Cross‑platform path resolution** – works with Windows backslashes, macOS/Linux forward slashes, and supports user‑home shortcuts (`~`).
- **Extensible plugin system** – hook custom validation rules or post‑processing steps without modifying core code.
- **Comprehensive logging** – configurable verbosity (quiet, normal, debug) with log rotation to avoid uncontrolled file growth.
- **Unit and integration test suite** – 200+ tests covering edge cases, CI‑ready out of the box.

---

## Configuration

### Directory Layout

```
RobRun-Profile-Manager/
├─ rrpm/ # Python package source
│ ├─ __init__.py
│ ├─ core.py # Core CRUD logic
│ ├─ schema.py # JSON‑Schema definitions
│ ├─ crypto.py # Encryption utilities
│ └─ plugins/ # Optional user plugins
├─ profiles/ # Default location for profile files
│ ├─ base.json
│ ├─ dev.yaml
│ └─ prod.json
├─ tests/ # Automated test suite
│ ├─ test_core.py
│ └─ …
├─ scripts/ # Example helper scripts
│ └─ migrate_profiles.py
├─ .gitignore
├─ pyproject.toml # Build system configuration
└─ README.md
```

- **`profiles/`** is the default repository for all profile definitions. The location can be overridden with the `--profile-dir` flag or the `RRPM_PROFILE_DIR` environment variable.
- **`rrpm/plugins/`** is automatically scanned at runtime; any Python module placed here that implements the required hook interface will be loaded.

### Profile Schema

All profiles must conform to the following high‑level schema (simplified for illustration):

| Field | Type | Required | Description |
|------------------|-----------------|----------|-------------|
| `name` | string | ✅ | Human‑readable identifier, must be unique within the profile directory. |
| `description` | string | ❌ | Optional free‑form text. |
| `settings` | object | ✅ | Key‑value map of RobRun configuration options. |
| `secret` | object | ❌ | Sub‑object containing values that will be encrypted if encryption is enabled. |
| `inheritFrom` | string | ❌ | Name of another profile to inherit from (single‑level inheritance). |
| `version` | string (semver) | ✅ | Automatically updated on each modification. |
| `lastModified` | string (ISO‑8601) | ✅ | Timestamp of the most recent change. |

The full JSON‑Schema definition resides in `rrpm/schema.py` and can be extended via plugins.

### Encryption Settings

If you wish to protect secret fields:

1. Set the environment variable `RRPM_ENCRYPTION_KEY` to a 32‑byte base64 string, **or**
2. Provide a key file path via `RRPM_KEY_FILE`. The file must contain the raw 32‑byte key.

Encryption is transparent to the CLI – the tool will automatically encrypt on write and decrypt on read, provided the key is available. When the key is missing, the tool will refuse to load any profile containing encrypted fields, emitting a clear error message.

---

## Usage

Below is a step‑by‑step guide for the most common workflows. All commands assume you have installed the package (`pip install .` from the repository root) and that the `rrpm` executable is on your `PATH`.

### 1. Initialise a New Profile Directory

```bash
rrpm init --dir ./my-profiles
```

- Creates the target directory (if it does not exist).
- Generates a minimal `base.json` file with required metadata.
- Prints a summary of the created layout.

### 2. Create a Profile

```bash
rrpm create \
    --name dev \
    --description "Development environment for feature X" \
    --setting robot_timeout=30 \
    --setting log_level=DEBUG \
    --secret api_token=YOUR_TOKEN_HERE \
    --inherit-from base \
    --output ./my-profiles/dev.yaml
```

- `--setting` can be repeated for each key/value pair.
- `--secret` marks a field for encryption (if encryption is configured).
- The command validates the resulting file against the schema and writes it to the chosen location.

### 3. List Available Profiles

```bash
rrpm list --dir ./my-profiles
```

Output example:

```
NAME DESCRIPTION VERSION LAST MODIFIED
base Base configuration 1.0.0 2024-08-12T14:23Z
dev Development environment for X 1.2.1 2024-10-01T09:07Z
prod Production settings 2.0.0 2024-09-30T16:45Z
```

### 4. Show a Profile

```bash
rrpm show dev --dir ./my-profiles --reveal-secrets
```

- `--reveal-secrets` decrypts and displays encrypted fields (requires the encryption key).
- Without the flag, secret values are masked with `*****`.

### 5. Update a Profile

```bash
rrpm update prod \
    --set robot_timeout=120 \
    --unset log_level \
    --add-secret db_password=NEW_PASSWORD
```

- `--set` modifies or adds a non‑secret setting.
- `--unset` removes a setting entirely.
- `--add-secret` behaves like `--secret` in the `create` command but updates an existing profile.

### 6. Delete a Profile

```bash
rrpm delete dev --force
```

- `--force` utility the interactive confirmation prompt (use with care).
- The command also checks for dependent profiles that inherit from the target and refuses to delete if such dependencies exist, unless `--cascade` is supplied.

### 7. Export / Import

Export all profiles to a compressed archive:

```bash
rrpm export ./my-profiles --output profiles_backup.zip
```

Import from an archive (overwrites existing profiles with the same name):

```bash
rrpm import profiles_backup.zip --dir ./my-profiles
```

### 8. Using the Python Library

```python
from rrpm import ProfileManager

# Initialise manager with a custom directory
pm = ProfileManager(profile_dir="./my-profiles")

# Load a profile (decryption handled automatically)
profile = pm.load("prod")

# Modify a setting
profile.settings["robot_timeout"] = 150

# Save changes
pm.save(profile)
```

All library methods raise `RRPMError` (or subclasses) with informative messages, making it straightforward to embed profile handling into CI pipelines, Flask/Django back‑ends, or custom CLI tools.

---
