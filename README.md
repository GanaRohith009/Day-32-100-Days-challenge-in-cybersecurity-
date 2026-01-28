# Day-32-100-Days-challenge-in-cybersecurity-
## 🛡️ Day 32: File Inclusion & Remote Code Execution (RCE)

### Overview
Day 32 focuses on the exploitation phase of the web security lifecycle. The objective was to demonstrate how unsterilized input in file-handling functions can lead to full server compromise.

### Key Concepts
* **LFI (Local File Inclusion):** Exploiting insecure `include()` or `require()` statements to read local system files.
* **RFI (Remote File Inclusion):** Injecting external URLs to force the server to execute third-party code.
* **The Pivot:** Using these inclusion points to upload/execute a web shell, leading to **Remote Code Execution (RCE)**.

### Technical Workflow
1.  **Discovery:** Identified vulnerable URL parameters (e.g., `?page=`).
2.  **Testing:** Confirmed LFI using directory traversal sequences (`../../etc/passwd`).
3.  **Exploitation:** Leveraged RFI (where `allow_url_include` was enabled) to call a remote shell.
4.  **Impact:** Successfully executed system commands (e.g., `id`, `whoami`, `ls -la`) via the browser.

### Prevention & Mitigation
* Implement **Strict Whitelisting** for file inclusions.
* Disable `allow_url_fopen` and `allow_url_include` in `php.ini` if not required.
* Use filesystem abstractions or databases instead of direct user-controlled path input.

---
*Part of the [Your Challenge Name] series.*
