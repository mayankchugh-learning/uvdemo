PS C:\githunb\UV> pip install uv
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 23.7/23.7 MB 41.4 MB/s  0:00:00
Installing collected packages: uv
Successfully installed uv-0.9.26

PS C:\githunb\UV> powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"  
Downloading uv 0.9.26 (x86_64-pc-windows-msvc)
Installing to C:\Users\madfa\.local\bin
  uv.exe
  uvx.exe
  uvw.exe
everything's installed!

PS C:\githunb\UV> [Environment]::SetEnvironmentVariable("Path", $env:PATH + ";C:\Users\madfa\.local\bin", "User")
PS C:\githunb\UV> $env:PATH += ";C:\Users\madfa\.local\bin"
PS C:\githunb\UV> uv --version
PS C:\githunb\UV> ^C
PS C:\githunb\UV> [Environment]::SetEnvironmentVariable("Path", $env:PATH + ";C:\Users\madfa\.local\bin", "User")
PS C:\githunb\UV> $env:PATH += ";C:\Users\madfa\.local\bin"
PS C:\githunb\UV> uv --version
uv 0.9.26 (ee4f00362 2026-01-15)

PS C:\githunb\UV> uv self version
uv 0.9.26 (ee4f00362 2026-01-15)
PS C:\githunb\UV> uv
An extremely fast Python package manager.

Usage: uv.exe [OPTIONS] <COMMAND>

Commands:
  auth     Manage authentication
  run      Run a command or script
  init     Create a new project
  add      Add dependencies to the project
  remove   Remove dependencies from the project
  version  Read or update the project's version
  sync     Update the project's environment
  lock     Update the project's lockfile
  export   Export the project's lockfile to an alternate format
  tree     Display the project's dependency tree
  format   Format Python code in the project
  tool     Run and install commands provided by Python packages
  python   Manage Python versions and installations
  pip      Manage Python packages with a pip-compatible interface
  venv     Create a virtual environment
  build    Build Python packages into source distributions and wheels
  publish  Upload distributions to an index
  cache    Manage uv's cache
  self     Manage the uv executable
  help     Display documentation for a command

Cache options:
  -n, --no-cache               Avoid reading from or writing to the cache, instead using a      
                               temporary directory for the duration of the operation [env:      
                               UV_NO_CACHE=]
      --cache-dir <CACHE_DIR>  Path to the cache directory [env: UV_CACHE_DIR=]

Python options:
      --managed-python       Require use of uv-managed Python versions [env: UV_MANAGED_PYTHON=]
      --no-managed-python    Disable use of uv-managed Python versions [env:
                             UV_NO_MANAGED_PYTHON=]
      --no-python-downloads  Disable automatic downloads of Python. [env:
                             "UV_PYTHON_DOWNLOADS=never"]

Global options:
  -q, --quiet...
          Use quiet output
  -v, --verbose...
          Use verbose output
      --color <COLOR_CHOICE>
          Control the use of color in output [possible values: auto, always, never]
      --native-tls
          Whether to load TLS certificates from the platform's native store [env:
          UV_NATIVE_TLS=]
      --offline
          Disable network access [env: UV_OFFLINE=]
      --allow-insecure-host <ALLOW_INSECURE_HOST>
          Allow insecure connections to a host [env: UV_INSECURE_HOST=]
      --no-progress
          Hide all progress outputs [env: UV_NO_PROGRESS=]
      --directory <DIRECTORY>
          Change to the given directory prior to running the command [env: UV_WORKING_DIR=]     
      --project <PROJECT>
          Discover a project in the given directory [env: UV_PROJECT=]
      --config-file <CONFIG_FILE>
          The path to a `uv.toml` file to use for configuration [env: UV_CONFIG_FILE=]
      --no-config
          Avoid discovering configuration files (`pyproject.toml`, `uv.toml`) [env:
          UV_NO_CONFIG=]
  -h, --help
          Display the concise help for this command
  -V, --version
          Display the uv version

Use `uv help` for more details.
PS C:\githunb\UV> uv init uvdemo
Initialized project `uvdemo` at `C:\githunb\UV\uvdemo`
PS C:\githunb\UV> 



PS C:\githunb\UV> uv venv 
Using CPython 3.13.9 interpreter at: C:\Users\madfa\AppData\Local\Microsoft\WindowsApps\PythonSoftwareFoundation.Python.3.13_qbz5n2kfra8p0\python.exe
Creating virtual environment at: .venv
Activate with: .venv\Scripts\activate

C:\githunb\UV>.venv\Scripts\activate

Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUserun
(UV) C:\githunb\UV>

(base) (uvdemo) PS C:\githunb\UV\uvdemo> uv add numpy
Resolved 2 packages in 116ms
Prepared 1 package in 3.72s
Installed 1 package in 444ms
 + numpy==2.4.1

 (base) (uvdemo) PS C:\githunb\UV\uvdemo> uv add pandas
Resolved 6 packages in 477ms
Prepared 4 packages in 7.44s
Installed 4 packages in 518ms
 + pandas==3.0.0                                                                                                
 + python-dateutil==2.9.0.post0                                                                                 
 + six==1.17.0                                                                                                  
 + tzdata==2025.3
(base) (uvdemo) PS C:\githunb\UV\uvdemo> 

pip install -r requirements.txt

(base) (uvdemo) PS C:\githunb\UV\uvdemo> uv add -r requirements.txt
Resolved 15 packages in 199ms
Prepared 9 packages in 775ms
Installed 9 packages in 192ms
 + beautifulsoup4==4.14.3                                                                                       
 + bs4==0.0.2                                                                                                   
 + certifi==2026.1.4                                                                                            
 + charset-normalizer==3.4.4                                                                                    
 + idna==3.11                                                                                                   
 + requests==2.32.5                                                                                             
 + soupsieve==2.8.3                                                                                             
 + typing-extensions==4.15.0                                                                                    
 + urllib3==2.6.3
(base) (uvdemo) PS C:\githunb\UV\uvdemo> 

(base) (uvdemo) PS C:\githunb\UV\uvdemo> uv run .\main.py
Hello from uvdemo!
(base) (uvdemo) PS C:\githunb\UV\uvdemo> uv sync
Resolved 15 packages in 3ms
Audited 14 packages in 1ms
(base) (uvdemo) PS C:\githunb\UV\uvdemo> uv lock
Resolved 15 packages in 3ms
(base) (uvdemo) PS C:\githunb\UV\uvdemo> 

(base) (uvdemo) PS C:\githunb\UV\uvdemo> uv add scikit-learn
Resolved 19 packages in 211ms
Prepared 4 packages in 11.89s
Installed 4 packages in 462ms
 + joblib==1.5.3                                                                                       
 + scikit-learn==1.8.0                                                                                 
 + scipy==1.17.0                                                                                       
 + threadpoolctl==3.6.0