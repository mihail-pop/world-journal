# Setup for Windows

## Windows Installer

For Windows 11, use the [Windows Installer](https://github.com/mihail-pop/world-journal/releases/latest/download/WorldJournalSetup.exe). Setup installs Python and the app's dependencies. You can choose a port, allow access from other devices on your network and start the app manually, at sign-in or before sign-in. Starting before sign-in or allowing network access may ask for administrator approval.

Open **World Journal** from the Start menu or the optional desktop shortcut. This starts the app and opens it in your browser.

Use **Update World Journal** in the Start menu to update and **Stop World Journal** to stop the app. Updates keep your library, and uninstalling lets you choose whether to keep it.

## Manual Setup

1. Install [Python 3.13](https://www.python.org/downloads/windows/) and enable **Add Python to PATH** during setup. Install [Git for Windows](https://git-scm.com/install/windows).
2. Open PowerShell in the folder where you want to keep the app, then run these commands.

    ```powershell
    git clone https://github.com/mihail-pop/world-journal.git
    cd world-journal
    python -m venv .venv
    ```

3. Install the dependencies, set up the database and collect static files.

    ```powershell
    .\.venv\Scripts\python.exe -m pip install -r requirements.txt
    .\.venv\Scripts\python.exe manage.py migrate
    .\.venv\Scripts\python.exe manage.py createcachetable world_journal_cache
    .\.venv\Scripts\python.exe manage.py collectstatic --noinput
    ```

4. Start World Journal.

    ```powershell
    .\.venv\Scripts\python.exe -m waitress --listen=0.0.0.0:8091 --threads=8 config.wsgi:application
    ```

5. Open [http://localhost:8091](http://localhost:8091). To stop the app, press `Ctrl+C` in PowerShell.

### Access from Other Devices

Run `ipconfig` and find your computer's IPv4 address. On a device on the same network, open an address like `http://192.168.1.15:8091`. If Windows Firewall prompts you, allow access on your private network.

### Start Automatically

For a manual install, save this as `run_world_journal.bat` in the project folder and choose one of the startup options below.

```bat
@echo off
cd /d "%~dp0" || exit /b 1
".\.venv\Scripts\python.exe" -m waitress --listen=0.0.0.0:8091 --threads=8 config.wsgi:application
```

For **startup at sign-in**, press `Win+R`, enter `shell:startup` and put a shortcut to `run_world_journal.bat` in that folder. In the shortcut's properties, set **Run** to **Minimized**.

For **startup before sign-in**, run these commands in a terminal as administrator. Reopen the terminal after installing NSSM if `nssm` is unavailable.

```powershell
winget install --id NSSM.NSSM --exact
nssm install WorldJournal
```

In the **Application** tab, set **Path** to `cmd.exe` in your Windows `System32` folder, **Startup directory** to your project folder and **Arguments** to `/d /c run_world_journal.bat`. In the **Log on** tab, choose the Windows account that owns the installation. Click **Install service**, then run `nssm start WorldJournal`.

### Updating a Manual Install

Make a backup in **Settings → Backup**, then stop the app. From the project folder, run the update commands and start the app again.

If your manual install has no `.venv` folder, run `python -m venv .venv` first.

```powershell
git pull
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe manage.py migrate
.\.venv\Scripts\python.exe manage.py createcachetable world_journal_cache
.\.venv\Scripts\python.exe manage.py collectstatic --noinput
```

<div markdown="1" style="display: flex; justify-content: center; gap: 15px; flex-wrap: wrap;">

[Read the Remote Access Guide](../configuration/remote-access.md){ .md-button }
[Read the Authentication Guide](../configuration/authentication.md){ .md-button }

</div>
