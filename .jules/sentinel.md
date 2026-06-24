## 2025-02-18 - [Fix Command Injection]
**Vulnerability:** Command injection risk via subprocess.Popen(..., shell=True) in unified_jobs.py
**Learning:** Formatting strings into shell commands without escaping them creates command injection risks.
**Prevention:** Avoid using shell=True with subprocess.Popen unless absolutely necessary, and always pass arguments as a list instead of a formatted string.
