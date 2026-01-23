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

### Add uv to PATH using Windows Powershell
```bash
[Environment]::SetEnvironmentVariable("Path", $env:PATH + ";C:\Users\madfa\.local\bin", "User")
$env:PATH += ";C:\Users\madfa\.local\bin"
```

### Add uv to PATH using Windows Command Prompt alternatively it can be set permanently 

#### Set the User environment variable:
```bash 
cmd
setx Path "%PATH%;C:\Users\madfa\.local\bin"
```

#### Update the current session's PATH variable:
```bash 
cmd
set PATH=%PATH%;C:\Users\madfa\.local\bin
```

#### Explanation:
#### setx is used to set environment variables permanently, making them available in future sessions.
#### set updates the PATH variable only for the current session.


### For a single session (temporary): Linux / mac
```bash
export PATH="$PATH:/Users/madfa/.local/bin"
```

### To make it permanent (for future sessions):

#### If you're using a shell like bash, add the following line to your ~/.bashrc or ~/.bash_profile:
```bash
export PATH="$PATH:/Users/madfa/.local/bin"
```

### If you're using zsh (the default for recent versions of macOS), add it to your ~/.zshrc:
```bash
export PATH="$PATH:/Users/madfa/.local/bin"
```

### Steps to take after editing:

#### After adding the line to your configuration file, run this command to apply the changes immediately:
```bash
source ~/.bashrc
```

#### or
```bash
source ~/.zshrc
```

#### This setup will ensure that the specified directory is included in your PATH for both current and future terminal sessions.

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
git status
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