# How to set up SSCV?

## 1. Hardware requirements

Ensure the following tools are installed before proceeding:

- Python 3.11.3  
- pyenv  
- git
- Ollama local LLM server

Then forks [safeshieldcv GitHub repos](https://github.com/Rackkoun/safeshieldcv)

## 2. Set up your virtual environment


### 2.1. **`macOS`** type the following commands : 

- For installing the virtual environment you can either use the [Makefile](Makefile) and run `make setup` or install it manually with the following commands:

     ```BASH
    make setup
    ```
    After that active your environment by following commands:
    ```BASH
    source .sscvenv/bin/activate
    ```
Or ....
- Install the virtual environment and the required packages by following commands:

    ```BASH
    pyenv local 3.11.3
    python -m venv .sscvenv
    source .sscvenv/bin/activate
    pip install --upgrade pip
    pip install -r requirements.txt
    ```
    
### 2.2. **`WindowsOS`** type the following commands :

- Install the virtual environment and the required packages by following commands.

   For `PowerShell` CLI :

    ```PowerShell
    pyenv local 3.11.3
    python -m venv .sscvenv
    .sscvenv\Scripts\Activate.ps1
    python -m pip install --upgrade pip
    pip install -r requirements.txt
    ```

    For `Git-bash` CLI :
  
    ```BASH
    pyenv local 3.11.3
    python -m venv .sscvenv
    source .sscvenv/Scripts/activate
    python -m pip install --upgrade pip
    pip install -r requirements.txt
    ```

    **`Note:`**
    If you encounter an error when trying to run `pip install --upgrade pip`, try using the following command:
    ```Bash
    python.exe -m pip install --upgrade pip
    ```
