| | |
|---|---|
| **Activity** | Secrets Detection and Remediation |
| **Tool** | Gitleaks |
| **Repository** | `hackathon-app` |
| **Environment** | Ubuntu EC2 instance / Linux terminal |
---

## 1. Introduction to Gitleaks

Gitleaks is an open-source command-line security tool used to detect hard-coded secrets in source code, configuration files, and Git repositories. It scans files and Git commit history for sensitive information such as passwords, API keys, access tokens, private keys, and database credentials.

Secrets may accidentally be included in source code during development and then committed or pushed to a remote repository. Even if the sensitive value is deleted in a later commit, it may remain accessible in the repository's earlier Git history. This can expose applications and infrastructure to unauthorized access.

Gitleaks helps identify such exposures by applying detection rules and reporting details such as the affected file, line number, rule identifier, commit information, and finding fingerprint. It can also be integrated with Git hooks and CI/CD pipelines to prevent secrets from being committed or deployed.

### 1.1 Importance of Secret Detection

- Prevents accidental exposure of credentials and access tokens.
- Identifies secrets in both current files and previous Git commits.
- Supports secure handling of application configuration.
- Helps enforce security checks during software development.
- Reduces the risk of unauthorized access to cloud services, databases, and external APIs.

### 1.2 Examples of Sensitive Information

| Secret type | Examples |
|---|---|
| Passwords | Application, database, and administrator passwords |
| API keys | Keys used to access third-party services |
| Access tokens | GitHub, DockerHub, and other service tokens |
| Cloud credentials | AWS access key IDs and secret access keys |
| Private keys | SSH keys, certificates, and cryptographic private keys |
| Database credentials | Connection strings containing usernames or passwords |

### 1.3 How Gitleaks Works

1. **Repository scanning:** Gitleaks scans the current files or the Git commit history.
2. **Rule matching:** It applies detection rules to identify patterns associated with known secret formats.
3. **Finding analysis:** It reports details such as the rule ID, file path, line number, and fingerprint.
4. **Exit status:** It returns a non-zero exit code when findings are detected, allowing a CI/CD pipeline to fail the security check.
5. **Prevention:** It can be configured as a pre-commit hook to scan staged changes before a commit is created.

---

---

## 3. Practical Implementation

### Part A — Connect to the EC2 Instance

The practical activity was performed on an Ubuntu EC2 instance using an SSH connection.

**A1.** Open Git Bash or a terminal on the local system and navigate to the directory containing the downloaded EC2 key pair.

```bash
cd /path/to/key-file
```

**A2.** Set the required permissions for the private key.

```bash
chmod 400 <your-key-file.pem>
```

**A3.** Connect to the EC2 instance using its public IPv4 address.

```bash
ssh -i <your-key-file.pem> ubuntu@<EC2-PUBLIC-IP>
```
<img width="922" height="981" alt="image" src="https://github.com/user-attachments/assets/41f5f31d-7e4b-4cf7-beed-36bd1fca9372" />

---

### Part B — Install Gitleaks and jq

Gitleaks was installed on the Ubuntu instance so that the repository could be scanned from the terminal. The `jq` utility was also installed to inspect JSON scan reports.

**B1.** Move to the temporary directory.

```bash
cd /tmp
```

**B2.** Download the Linux x64 release of Gitleaks.

```bash
wget -q https://github.com/gitleaks/gitleaks/releases/download/v8.30.1/gitleaks_8.30.1_linux_x64.tar.gz
```

**B3.** Extract the Gitleaks executable.

```bash
tar -xzf gitleaks_8.30.1_linux_x64.tar.gz gitleaks
```

**B4.** Install the executable in a system-wide location.

```bash
sudo install -m 755 gitleaks /usr/local/bin/gitleaks
```
<img width="1235" height="144" alt="image" src="https://github.com/user-attachments/assets/5b207430-0b06-4675-a08f-d21e6cb737db" />

**B5.** Install `jq`.

```bash
sudo apt update
sudo apt install -y jq
```
<img width="1160" height="635" alt="image" src="https://github.com/user-attachments/assets/eca167c8-eb31-4914-9f66-1c57e4588062" />

**B6.** Verify the installation.

```bash
gitleaks version
jq --version
```
<img width="767" height="133" alt="image" src="https://github.com/user-attachments/assets/02a991b9-9050-416b-bf81-a28a480b7a84" />

---

### Part C — Clone the hackathon-app Repository

The `hackathon-app` repository was cloned to the EC2 instance to perform the secret detection activity.

**C1.** Move to the home directory.

```bash
cd ~
```

**C2.** Clone the repository using its GitHub URL.

```bash
git clone <HACKATHON_APP_REPOSITORY_URL>
```

**C3.** Move into the cloned repository.

```bash
cd hackathon-app
```
<img width="1060" height="328" alt="image" src="https://github.com/user-attachments/assets/88f2f536-5f47-4a2f-b8c6-9bd91dc3caf1" />

---

### Part D — Perform the Initial Gitleaks Scan

The initial scan was performed to identify sensitive information present in the repository. Gitleaks was executed from inside the `hackathon-app` directory.

**D1.** Confirm that the terminal is in the repository's root directory.

```bash
pwd
```

**D2.** Run the initial Gitleaks detection command.

```bash
gitleaks detect --source . --verbose
```

This command scans the specified source directory and displays detailed information about detected secrets.

**D3.** Examine the scan output.

The output may contain details such as:

| Field | Description |
|---|---|
| Finding | A description or redacted representation of the detected content |
| Secret | The detected sensitive value; avoid copying it into reports or shared logs |
| RuleID | The detection rule that matched the content |
| File | The path of the affected file |
| Line | The line number where the finding was identified |
| Fingerprint | A unique identifier associated with the finding |

**D4.** Record the affected file paths and line numbers.

During this scan, **five secret findings** were identified. Each finding was traced to its corresponding file for manual inspection and remediation.

> **Security precaution:** Do not copy actual secret values or private-key contents into screenshots, reports, chat messages, or other shared documents. Use redacted output when possible.

<img width="1410" height="717" alt="image" src="https://github.com/user-attachments/assets/fca9adfb-ad62-4bc6-8f7f-023bbe2171f6" />
<img width="795" height="180" alt="image" src="https://github.com/user-attachments/assets/d1050f5b-f565-4c4f-926d-31b6c887a06c" />


---

### Part E — Inspect and Remove the Five Detected Secrets

After identifying the five findings, each affected file was opened using the `nano` text editor. The file path and line number reported by Gitleaks were used to locate the sensitive content.

The same procedure was followed for all five affected files.

#### E1. Open the first affected file

Use the file path reported in the first Gitleaks finding.

```bash
nano <path-to-first-affected-file>
```
<img width="1551" height="52" alt="Screenshot 2026-12-29 212222" src="https://github.com/user-attachments/assets/b4acc37a-5510-4719-a919-755fa90ba9aa" />

Locate the reported line containing the exposed secret or private key.

- Inspect the sensitive entry carefully.
- Remove the hard-coded secret or private-key content.
- If the application requires the value at runtime, replace it with a suitable environment-variable reference or secure configuration mechanism.
- Save the changes and exit the editor.

For `nano`:

- `Ctrl + O` — Save the file.
- Press `Enter` — Confirm the filename.
- `Ctrl + X` — Exit the editor.
<img width="1597" height="852" alt="image" src="https://github.com/user-attachments/assets/14f2d69d-eef2-47e6-b75f-e7ee0bc2f437" />
<img width="1601" height="992" alt="image" src="https://github.com/user-attachments/assets/35583eea-0921-47b5-b762-15106a100243" />


#### E2. Open the second affected file

Open the second file identified in the Gitleaks output.

```bash
nano <path-to-second-affected-file>
```
<img width="1582" height="855" alt="image" src="https://github.com/user-attachments/assets/96767b7e-7c7c-4edf-b08d-b2c3ee4f517a" />
Locate the reported secret or private key, remove the exposed value, and save the changes.
<img width="1617" height="862" alt="image" src="https://github.com/user-attachments/assets/75e1f171-d7c6-448d-a88b-54325de5536f" />


#### E3. Open the third affected file

Open the third affected file using its reported path.

```bash
nano <path-to-third-affected-file>
```

Inspect the relevant line and remove or securely replace the sensitive value. Save the updated file.

<img width="1545" height="842" alt="image" src="https://github.com/user-attachments/assets/34c7ccfd-ba8a-4cb5-bf86-1fcba88263ec" />

#### E4. Open the fourth affected file

Open the fourth file identified by Gitleaks.

```bash
nano <path-to-fourth-affected-file>
```
<img width="1430" height="785" alt="Screenshot 2026-12-29 213029" src="https://github.com/user-attachments/assets/1d9297b1-b53d-44df-8049-8db189e1984b" />

Locate the detected secret or private-key content and remove it. Save the file after making the correction.
<img width="1050" height="478" alt="Screenshot 2026-12-29 213137" src="https://github.com/user-attachments/assets/759d9ec6-e13c-45db-baef-d7cc4660927b" />


#### E5. Open the fifth affected file

Open the fifth affected file.

```bash
nano <path-to-fifth-affected-file>
```
<img width="1190" height="605" alt="Screenshot 2026-12-29 213224" src="https://github.com/user-attachments/assets/996fcf6c-ced7-404c-8f67-99858e7d2503" />

Inspect the finding, remove the exposed sensitive value, and save the changes.

<img width="1270" height="620" alt="image" src="https://github.com/user-attachments/assets/3c501453-bfef-496f-bc72-7b93a83a1c55" />

<img width="1617" height="140" alt="Screenshot 2026-12-29 213308" src="https://github.com/user-attachments/assets/6f049f3b-0078-40d9-ae31-a0c1fe0ad3ba" />


### Part F — Perform the Final Gitleaks Directory Scan

After removing or securely replacing the five detected secrets, a final scan was performed to verify the current files in the repository.

**F1.** Confirm that the terminal is still inside the `hackathon-app` directory.

```bash
cd ~/hackathon-app
```
If the repository is located elsewhere, use its actual path.

**F2.** Run the final directory scan.

```bash
gitleaks dir . --redact --verbose
```
This command scans the current directory and displays detailed findings while redacting detected secret values.

**F3.** Examine the scan result.

The expected result after successful remediation is:

```text
no leaks found
```
<img width="942" height="272" alt="image" src="https://github.com/user-attachments/assets/d5f6f31b-1475-45d0-9d9e-91865a954d7f" />

The scan should report **zero detected secrets** in the current directory.


