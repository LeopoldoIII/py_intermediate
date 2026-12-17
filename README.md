# Python Intermediate Course

Just examples taken from [here](https://www.youtube.com/watch?v=HGOBQPFzWKo).

## Repository Structure

The repository is organized by topics and logical concepts to facilitate studying algorithms and preparing for interviews:

* **[01_basic_concepts](file:///Users/usermone/local/projects/py/py_intermediate/01_basic_concepts/):** Control flow, recursion, loops (`for`, `range`, `enumerate`), string methods (`string_methods`), and integer methods (`int_methods`).
* **[02_data_structures](file:///Users/usermini/Local/projects/py_intermediate/02_data_structures/):** Built-in data structures (`lists`, `tuples`, `dictionaries`, `sets`, `strings`) and the `collections` module.
* **[03_functional_programming](file:///Users/usermini/Local/projects/py_intermediate/03_functional_programming/):** Lambda expressions, list comprehensions, and functional programming functions (`map`, `filter`, `reduce`).
* **[04_advanced_concepts](file:///Users/usermini/Local/projects/py_intermediate/04_advanced_concepts/):** Advanced concepts such as `generators`, `closures`, `properties`, `sys` module, and `logging`.
* **[05_testing](file:///Users/usermini/Local/projects/py_intermediate/05_testing/):** Unit testing with the standard `unittest` module.
* **[06_integrations_and_scraping](file:///Users/usermini/Local/projects/py_intermediate/06_integrations_and_scraping/):** Working with JSON, HTTP requests using `requests`, and web scraping using `beautifulsoup4`.
* **[07_best_practices](file:///Users/usermini/Local/projects/py_intermediate/07_best_practices/):** Coding best practices, SOLID principles, guard clauses, and common bad habits to avoid in Python.
* **[08_algorithms_and_interviews](file:///Users/usermini/Local/projects/py_intermediate/08_algorithms_and_interviews/):** Practical exercises commonly found in developer interviews (duplicate search, missing numbers, word counts, target sum pairs, etc.).
* **[09_oop](file:///Users/usermone/local/projects/py/py_intermediate/09_oop/):** Object-Oriented Programming (OOP) fundamentals, the 5 OOP pillars, and deep dive into classes, class vs. instance attributes, dunder methods (`__str__`/`__repr__`), inheritance with `super()`, and polymorphism using enterprise workforce architecture.
* **[Interview](file:///Users/usermini/Local/projects/py_intermediate/Interview/):** Additional coding interview challenges categorized by difficulty.
* **[scripts](file:///Users/usermini/Local/projects/py_intermediate/scripts/):** Repository external utility scripts.

## Repository Standards & AI Agent Guidelines

For conventions on how to add new topics, levels, and exercises following the 3-phase template (Objective $\rightarrow$ Sample $\rightarrow$ Unanswered Challenge with Asserts) and the strict English code rule, see [AGENTS.md](file:///Users/usermone/local/projects/py/py_intermediate/AGENTS.md).

## Environment Setup

### 1. Install pyenv and dependencies
Ensure you have `pyenv` and library dependencies (like `xz` to avoid missing compression libraries when compiling Python) installed:

```bash
brew install pyenv xz
```

### 2. Configure your shell (Zsh)
To ensure `pyenv` is loaded automatically by your shell, run the following commands to configure Zsh (the default macOS shell):

```bash
echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc
echo '[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc
echo 'eval "$(pyenv init -)"' >> ~/.zshrc
```

Restart your terminal or run `source ~/.zshrc` to apply the changes.

### 3. Install Python Version
Install the Python version specified in `.python-version` (3.8.10):

```bash
pyenv install 3.8.10
```

### 4. Create and Activate Virtual Environment

Create the virtual environment:
```bash
python3 -m venv .venv
```

Activate the virtual environment:
```bash
source .venv/bin/activate
```

### 5. Install Dependencies
Install the required packages using the simplified requirements file:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 6. Configure Git Notebook Filter (Multi-Machine Setup)
To prevent Jupyter execution counts, cell outputs, and Python-version metadata from polluting `git diff` across different machines, register the `nbstripout` Git clean filter once per clone:

```bash
nbstripout --install --attributes .gitattributes
git config filter.nbstripout.clean "\"$(which python)\" -m nbstripout --extra-keys=\"metadata.kernelspec.display_name metadata.language_info.version metadata.language_info.codemirror_mode\""
```

---

## Troubleshooting

### Issue: Missing `_lzma` module during `pyenv install`
If you see an error warning that the `lzma` extension was not compiled:

```text
Traceback (most recent call last):
  File "<string>", line 1, in <module>
    import lzma
  File "/Users/xxxxx/.pyenv/versions/3.14.0/lib/python3.14/lzma.py", line 28, in <module>
    from _lzma import *
ModuleNotFoundError: No module named '_lzma'
WARNING: The Python lzma extension was not compiled. Missing the lzma lib?
```

**Fix:**
Install `xz` via Homebrew, then force reinstall the python version:

```bash
brew install xz
pyenv install <python_version> --force
```

### Issue: The version of Python associated with the selected kernel is no longer supported

This usually happens when your virtual environment (`.venv`) points to an outdated Python version (e.g., Python 3.9) that is no longer supported by the Jupyter/VS Code extension.

**Fix:**
Recreate your virtual environment with a modern version of Python:

```bash
# 1. Remove the old virtual environment
rm -rf .venv

# 2. Create a new virtual environment using a modern Python version
python3 -m venv .venv

# 3. Activate the new environment
source .venv/bin/activate

# 4. Install the Jupyter kernel and your requirements
pip install ipykernel
pip install -r requirements.txt
```

After completing these steps, select the newly created `.venv` as your kernel in Jupyter/VS Code.
