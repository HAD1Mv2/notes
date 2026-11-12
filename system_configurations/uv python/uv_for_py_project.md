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