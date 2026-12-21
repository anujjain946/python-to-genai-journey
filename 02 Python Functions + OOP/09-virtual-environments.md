# Virtual Environments (`venv`)

A virtual environment keeps a project's installed packages separate from other Python projects. Create one from the project folder with:

```bash
python -m venv .venv
```

Activate it on macOS or Linux:

```bash
source .venv/bin/activate
```

Activate it on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

When active, install packages with `python -m pip install package-name`. Record project dependencies with `python -m pip freeze > requirements.txt`; install them later with `python -m pip install -r requirements.txt`.

Leave the environment with `deactivate`. Usually add `.venv/` to `.gitignore` instead of committing the environment folder.
