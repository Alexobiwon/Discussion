# ShiftLog – SOC Shift Handoff Portal

A Flask web app where SOC analysts post end-of-shift handoff notes for the next shift.
Built to demonstrate OWASP WSTG security controls, mainly **Auditing & Logging**, plus
authentication, access control, session management and input validation/output encoding.

## Requirements
- Python 3.9+
- pip

## Setup and run
```bash
# 1. Unzip and enter the folder
cd shiftlog

# 2. Create and activate a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Start the app
python app.py
```
Open **http://127.0.0.1:5000** in your browser.

## Demo accounts
| Username | Password     | Role    | Can view audit log |
|----------|--------------|---------|--------------------|
| analyst  | Analyst!2026 | analyst | No (403)           |
| lead     | Lead!2026    | lead    | Yes                |

## Where the audit log lives
`logs/audit.log` holds one JSON object per line. Watch it live with:
```bash
tail -f logs/audit.log                       # macOS/Linux
Get-Content logs\audit.log -Wait             # Windows PowerShell
```

## Run the automated security tests
```bash
python -m pytest -v
```
15 tests: 4 positive and 11 negative.

## Manual tests to try
1. Sign in with a username that doesn't exist. The screen shows a generic error; the log records `unknown_username`.
2. Sign in as `analyst` with a wrong password. The log records `invalid_password`.
3. Sign in as `analyst` with the correct password. The log records `success`.
4. As `analyst`, browse to `/audit`. You get a 403 and the log records `access_denied`.
5. Enter a wrong password for `lead` 5 times. The account locks for 15 minutes (`account_lockout` alert), and the correct password is then refused with `account_locked`.
6. Post a note titled `<script>alert(1)</script>`. It shows as plain text (output encoding).

Lockouts and notes are stored in memory, so restarting the app clears them. The audit log file is kept.
