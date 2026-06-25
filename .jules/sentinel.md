## 2024-06-25 - Shell Injection in Unified Jobs
**Vulnerability:** Command injection in `awx/main/models/unified_jobs.py` via `subprocess.Popen` using `shell=True` and string formatting.
**Learning:** The `fd.name` in the Popen command string format allows arbitrary command execution if the filename is manipulated.
**Prevention:** Always avoid `shell=True` and pass arguments as a list. Do not use string formatting for shell commands.
