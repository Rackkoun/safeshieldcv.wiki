# How to Set Up SSCV

## 1. Hardware Requirements

SSCV was developed and tested on a system with the following specifications:

- **OS**: Windows 11 Pro 25H2
- **CPU**: Intel i9-10900K, 3.7 GHz
- **RAM**: 128 GB
- **GPU**: NVIDIA GeForce RTX 4090

You do **not** need identical hardware to run SSCV locally. However, ensure your system has sufficient memory to run the Ollama server, the Uvicorn server (backend), and the YOLO model inference simultaneously.

## 2. Software Requirements

Install the following software before running SSCV:

- **Ollama** – Download the latest client from [Ollama website](https://ollama.com/download).  
  *Development version used: 0.15.2*

- **Python 3.11.3** – Use [pyenv](https://github.com/pyenv/pyenv) or download directly from [python.org](https://www.python.org/downloads/).

- **virtualenv** – Install via [pip](https://virtualenv.pypa.io/). See [Section 2.1](#21-set-up-your-virtual-environment) for detailed setup.

- **SSCV Repository** – Fork and clone the [SafeShieldCV GitHub repository](https://github.com/Rackkoun/safeshieldcv), then navigate into the local folder.


### 2.1. Set Up Your Virtual Environment

#### 2.1.1. **macOS**

- For installing the virtual environment you use the following commands:
```BASH
    pyenv local 3.11.3
    python -m venv .sscvenv
    source .sscvenv/bin/activate
    pip install --upgrade pip
    pip install -r requirements.txt
```
    
### 2.1.2. **`WindowsOS`** type the following commands :

For `PowerShell` CLI :

``` PowerShell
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

**`Note:`** If you encounter an error when trying to run `pip install --upgrade pip`, try using the following command:

```Bash
    python.exe -m pip install --upgrade pip
```

## 3. Database and configuration

Before launching the application, you must set up the PostgreSQL database and configuration files.
Please refer to the [Backend Configuration](./Backend_Config.md) page for detailed instructions.

Once everything is configured, you can run:

- [SSCV frontend script](./Frontend.md) 
- [SSCV Backend script](./Backend.md).

> **_Tip_**: The UI can be launched without the backend server running, but we recommend starting the backend first for full functionality.
