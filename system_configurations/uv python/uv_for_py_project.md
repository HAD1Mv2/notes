- [UV for Python Project](#uv-for-python-project)
  - [1. Initializing a Project (`uv init`)](#1-initializing-a-project-uv-init)
  - [2. Adding Dependencies (`uv add`)](#2-adding-dependencies-uv-add)
    - [Adding package with specific index url](#adding-package-with-specific-index-url)
      - [1. Configure `pyproject.toml`](#1-configure-pyprojecttoml)
      - [2. Run `uv add`](#2-run-uv-add)
      - [Quick Notes \& Alternatives](#quick-notes--alternatives)
  - [3. Removing Dependencies (`uv remove`)](#3-removing-dependencies-uv-remove)
  - [4. Running Scripts (`uv run`)](#4-running-scripts-uv-run)
  - [5. Syncing Dependencies (`uv sync`)](#5-syncing-dependencies-uv-sync)
  - [6. Manual Lock File Generation (`uv lock`)](#6-manual-lock-file-generation-uv-lock)
  - [7. Legacy Compatibility (`uv pip`)](#7-legacy-compatibility-uv-pip)


# UV for Python Project

## 1. Initializing a Project (`uv init`)

* **Purpose:** Sets up a new Python project structure in the current working directory without manual virtual environment configuration or requirement files.
* **Key Files Generated:**
* `.gitignore`: Standard exclusion files.
* `.python-version`: Specifies the exact Python version for the project.
* `main.py`: Default entry-point script.
* `pyproject.toml`: Detailed configuration file tracking project name, read-me, minimum Python version, and a dependency array.
* `README.md`: Project documentation placeholder.


* **Usage Example:**
```bash
uv init

```


*(Note: You can pass a directory name argument, e.g., `uv init my_directory`, to create these files inside a new folder instead of the current one.)*

---

## 2. Adding Dependencies (`uv add`)

* **Purpose:** Blazingly fast package installation that automatically resolves dependencies and updates `pyproject.toml`.
* **Behavior:** Automatically creates a hidden `.venv` virtual environment and generates a `uv.lock` file to lock down exact package versions for team consistency.
* **Usage Example:**
```bash
uv add requests

```


* **Handling Compatibility Errors:** If a package version isn't compatible with your current Python version (e.g., trying to install TensorFlow on Python 3.13), downgrade the version specification in your `pyproject.toml` and `.python-version` files, then re-run the add command.

### Adding package with specific index url

For example adding following package in pip

``` bash
pip install torch==2.9.0 torchvision==0.24.0 torchaudio==2.9.0 --index-url https://download.pytorch.org/whl/cu130
```

`uv add` doesn't take `--index-url` directly on the CLI the way `pip install` does. In `uv` project workflows, you declare the custom index and package sources in `pyproject.toml`, then run `uv add`.

#### 1. Configure `pyproject.toml`

Add the `cu130` index and point `torch`, `torchvision`, and `torchaudio` to it:

```toml
[[tool.uv.index]]
name = "pytorch-cu130"
url = "https://download.pytorch.org/whl/cu130"
explicit = true

[tool.uv.sources]
torch = { index = "pytorch-cu130" }
torchvision = { index = "pytorch-cu130" }
torchaudio = { index = "pytorch-cu130" }

```

Setting `explicit = true` ensures only packages explicitly mapped in `[tool.uv.sources]` pull from PyTorch's index, while everything else (like `numpy` or `typing-extensions`) resolves normally from PyPI.

#### 2. Run `uv add`

Now pin the exact versions with `uv add`:

```bash
uv add torch==2.9.0 torchvision==0.24.0 torchaudio==2.9.0

```

`uv` will resolve the versions against the `cu130` index, write them to `pyproject.toml`, update `uv.lock`, and sync your virtual environment.

---

#### Quick Notes & Alternatives

* **One-off command without `pyproject.toml`:** If you just want a quick imperative install into an environment rather than managing a `uv` project, use `uv pip install` with `--torch-backend` or `--index-url`:
```bash
uv pip install torch==2.9.0 torchvision==0.24.0 torchaudio==2.9.0 --index-url https://download.pytorch.org/whl/cu130

```


* **Cross-platform / macOS teammates:** PyTorch doesn't publish CUDA wheels for macOS. If others share this `pyproject.toml` on macOS, attach an environment marker to `[tool.uv.sources]` (for example, `marker = "sys_platform != 'darwin'"`) so macOS doesn't fail trying to resolve `cu130` wheels. For example:

  ```toml
  # Change this 

  [tool.uv.sources]
  torch = { index = "pytorch-cu128" }
  torchvision = { index = "pytorch-cu128" }

  # Into this

  [tool.uv.sources]
  torch = [
      { index = "pytorch-cu128", marker = "sys_platform == 'linux'" },
  ]
  torchvision = [
      { index = "pytorch-cu128", marker = "sys_platform == 'linux'" },
  ]
  ```
  and the run `uv lock` in terminal followed by `uv sync` command. After you or your teammates clone the repo in mac machine, run `uv sync` also.

* **Verify CUDA:** Run a quick check inside the environment:
```bash
uv run python -c "import torch; print(torch.__version__, torch.cuda.is_available())"
```
---


## 3. Removing Dependencies (`uv remove`)

* **Purpose:** Uninstalls a package and automatically cleans it up from the `pyproject.toml` dependency list and virtual environment.
* **Usage Example:**
```bash
uv remove requests

```



---

## 4. Running Scripts (`uv run`)

* **Purpose:** Executes a Python script utilizing the project's automatically managed virtual environment and installed dependencies.
* **Usage Example:**
```bash
uv run main.py

```



---

## 5. Syncing Dependencies (`uv sync`)

* **Purpose:** Synchronizes the local virtual environment so it precisely matches the packages listed in `pyproject.toml` or `uv.lock`.
* **Automatic Behavior:** The `uv run` command implicitly triggers a sync behind the scenes. If you manually edit dependencies or write an import statement in your code, UV handles aligning the environment.
* **Usage Example:**
```bash
uv sync

```



---

## 6. Manual Lock File Generation (`uv lock`)

* **Purpose:** Manually resolves project dependencies and regenerates the `uv.lock` file from scratch.
* **Behavior:** Running `uv sync` will also automatically generate or update this lock file.
* **Usage Example:**
```bash
uv lock

```



---

## 7. Legacy Compatibility (`uv pip`)

* **Purpose:** Fallback mechanism if you still need traditional legacy `pip` workflows inside your UV environment.
* **Usage Example:**
```bash
uv pip install <package_name>

```

