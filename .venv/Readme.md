# Python Virtual Environment – venv

The `venv` directory contains the Python virtual environment used for the ResumeIQ project.

A virtual environment provides an isolated Python environment where project-specific packages and dependencies can be installed without affecting the system-wide Python installation.

## Purpose

- Maintains a separate environment for ResumeIQ dependencies.
- Prevents conflicts between package versions.
- Keeps project dependencies isolated from other Python projects.
- Helps maintain a consistent development environment.
- Simplifies dependency management and project setup.

## How It Works

When a virtual environment is created, Python generates a separate directory containing its own environment configuration, executable files, and installed packages.

Packages listed in the project's `requirements.txt` file are installed inside this environment after activation.

## Creating a Virtual Environment

Run the following command from the project directory:

```bash
python -m venv .venv
```

## Activating the Virtual Environment

For Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

For Windows Command Prompt:

```cmd
.venv\Scripts\activate.bat
```

## Installing Dependencies

After activating the environment, install the required packages:

```bash
python -m pip install -r requirements.txt
```

## Running the Application

Start the ResumeIQ Streamlit application:

```bash
python -m streamlit run app.py
```

## Deactivating the Environment

To deactivate the virtual environment:

```bash
deactivate
```

## Important Notes

- The virtual environment is created automatically using Python's `venv` module.
- It contains installed project dependencies and environment-specific files.
- It should not normally be uploaded to GitHub.
- It can be recreated using the `requirements.txt` file.
- The `.venv` directory should be excluded from Git version control.

## GitHub Management

Add the following entries to the root `.gitignore` file:

```gitignore
.venv/
venv/
env/
```

This prevents virtual environment files from being uploaded to the repository.

**Note:** The virtual environment is intended for local development and execution. Other users can recreate it by following the installation instructions in the main ResumeIQ README.
