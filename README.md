# uvdemo

A demonstration project using uv, the fast Python package manager.

## Installation & Setup

### Install uv via pip
```bash
pip install uv
```

### Install uv via official installer
```bash
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Add uv to PATH
```bash
[Environment]::SetEnvironmentVariable("Path", $env:PATH + ";C:\Users\madfa\.local\bin", "User")
$env:PATH += ";C:\Users\madfa\.local\bin"
```

### Verify installation
```bash
uv --version
uv self version
```

### View uv help
```bash
uv
```

## Project Setup

### Initialize a new project
```bash
uv init uvdemo
```

### Create virtual environment
```bash
uv venv
```

### Set PowerShell execution policy (for venv activation)
```bash
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Activate virtual environment
```bash
.venv\Scripts\activate
```

## Dependency Management

### Add individual packages
```bash
uv add bs4
uv add requests
uv add numpy
uv add pandas
uv add scikit-learn
```

### Add packages from requirements file
```bash
uv add -r requirements.txt
```

## Running the Project

### Run a Python script
```bash
uv run .\main.py
```

### Sync environment
```bash
uv sync
```

### Update lockfile
```bash
uv lock
```

## Git Commands Used

### Initialize repository
```bash
git init
git add .
git commit -m "Initial commit"
```

### Create GitHub repository
```bash
gh repo create uvdemo --public --source=. --remote=origin --push
```

### Push to GitHub
```bash
git remote set-url origin https://github.com/mayankchugh-learning/uvdemo.git
git push -u origin master
```

## uv Commands Summary

- `uv --version`: Check uv version
- `uv self version`: Check uv self version
- `uv`: Show help and available commands
- `uv init <project>`: Initialize new project
- `uv venv`: Create virtual environment
- `uv add <package>`: Add dependency
- `uv add -r requirements.txt`: Add dependencies from file
- `uv run <script>`: Run script in uv environment
- `uv sync`: Sync environment with lockfile
- `uv lock`: Update lockfile

## Project Structure

- `main.py`: Main Python script
- `pyproject.toml`: Project configuration
- `uv.lock`: Dependency lockfile
- `requirements.txt`: Traditional requirements file
- `.venv/`: Virtual environment
- `.python-version`: Python version specification
- `.gitignore`: Git ignore rules

## Dependencies

- numpy
- pandas
- requests
- beautifulsoup4
- And their dependencies... 