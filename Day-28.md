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

## 2. Gitleaks Command Reference

The following commands are useful when performing secret detection and remediation.

| Command | Description |
|---|---|
| `gitleaks version` | Displays the installed Gitleaks version. |
| `gitleaks dir .` | Scans the current directory and its files. |
| `gitleaks dir -v --redact .` | Performs a detailed file scan while redacting detected secret values. |
| `gitleaks git .` | Scans the Git history of the repository. |
| `gitleaks git -v --redact .` | Scans Git history and displays detailed, redacted findings. |
| `gitleaks git --pre-commit --staged --redact -v` | Scans staged changes before a commit. |
| `gitleaks git --redact --report-format json --report-path gitleaks-report.json .` | Saves Git-history findings in JSON format. |
| `gitleaks git --redact --report-format sarif --report-path gitleaks.sarif .` | Saves findings in SARIF format. |
| `cat .gitleaksignore` | Displays fingerprints excluded from subsequent scans. |
| `git status` | Displays the current repository and staging status. |
| `git log --oneline -5` | Displays the latest five commits. |

> **Note:** Use `--redact` when displaying or saving scan output that may be shared. Gitleaks options can vary by release; check `gitleaks --help` and `gitleaks git --help` for the installed version.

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



**Screenshot 1 — SSH connection to the Ubuntu EC2 instance**

> [Insert Screenshot 1 here]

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

**B5.** Install `jq`.

```bash
sudo apt update
sudo apt install -y jq
```

**B6.** Verify the installation.

```bash
gitleaks version
jq --version
```

**Screenshot 2 — Gitleaks and jq installation and version verification**

> [Insert Screenshot 2 here]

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

**C4.** Verify the repository location and contents.

```bash
pwd
ls -la
```

**C5.** Check the configured remote repository.

```bash
git remote -v
```

**C6.** Check the current branch and working-tree status.

```bash
git branch
git status
```

**Screenshot 3 — Cloning the hackathon-app repository and verifying its contents**

> [Insert Screenshot 3 here]

---

### Part D — Scan the Current Files

The first scan was performed on the current files present in the repository. This helps identify sensitive values that are currently available in the working directory.

**D1.** If the repository is a Maven project and contains generated build output, clean it before scanning.

```bash
mvn -q clean
```

> If Maven is not installed or the project does not use Maven, skip this command. The purpose is to remove generated build output before scanning.

**D2.** Run Gitleaks against the current directory.

```bash
gitleaks dir -v --redact .
```

**D3.** Review the reported findings. Important fields include:

| Field | Description |
|---|---|
| `Finding` | A redacted representation of the detected line or value |
| `RuleID` | The detection rule that matched the content |
| `Entropy` | A measure of the randomness of the detected string, when reported |
| `File` | The file in which the finding was identified |
| `Line` | The line number associated with the finding |
| `Fingerprint` | A unique identifier for the finding |

**D4.** Check the command's exit status immediately after the scan.

```bash
echo $?
```

An exit code of `1` normally indicates that findings were detected. An exit code of `0` indicates that no findings were detected, subject to the command's configured exit-code behaviour.

**Screenshot 4 — Gitleaks scan of the current hackathon-app files**

> [Insert Screenshot 4 here]

---

### Part E — Scan the Git Commit History

Scanning the current files alone is insufficient because a secret may have been committed previously and removed later. Therefore, the repository history was also checked.

**E1.** Run a detailed scan of the Git history.

```bash
gitleaks git -v --redact .
```

**E2.** Review the findings. Historical findings may include information about the commit, author, date, affected file, rule ID, and fingerprint.

**E3.** If findings are reported, record the affected file paths and fingerprints. Do not copy actual secret values into the report.

**Screenshot 5 — Gitleaks scan of the hackathon-app Git history**

> [Insert Screenshot 5 here]

---

### Part F — Remediate the Detected Secrets

The findings from the scan must be examined and handled according to the type of sensitive information detected.

**F1. Identify the affected files.**

Use the file path and line number from the Gitleaks output. The following commands can help inspect relevant files without displaying the entire repository.

```bash
git status
```

```bash
grep -RniE 'password|secret|token|api[_-]?key|private[_-]?key' . \
  --exclude-dir=.git \
  --exclude-dir=target
```

> This search is an additional inspection aid. It may return ordinary configuration names or false positives and does not replace Gitleaks.

**F2. Open the affected file for editing.**

```bash
nano <path-to-affected-file>
```

Remove the hard-coded credential and configure the application to read the value from an environment variable or an appropriate secret-management service.

For example, a configuration entry can use an environment-variable placeholder:

```properties
application.api-key=${APPLICATION_API_KEY:}
```

The property name above is an example. Use the actual configuration key required by the application.

**F3.** If a real credential was exposed, revoke or rotate it through the relevant provider before considering the remediation complete.

**F4.** Save the changes and verify the affected file.

```bash
git diff
```

**F5.** Run the current-files scan again.

```bash
gitleaks dir -v --redact .
```

The objective is to confirm that the current working files no longer contain the remediated secrets.

**F6.** If applicable, run the project's tests or build to ensure that the configuration changes have not broken the application.

For a Maven project:

```bash
mvn -B test
```

**Screenshot 6 — Updating the affected configuration and reviewing the changes**

> [Insert Screenshot 6 here]

**Screenshot 7 — Re-scanning the current files after remediation**

> [Insert Screenshot 7 here]

---

### Part G — Review and Handle Historical Findings

Even after the current files are clean, Gitleaks may continue to report secrets from earlier commits. This occurs because Git preserves committed content in repository history.

Historical findings must not be ignored without investigation. Confirm that each exposed credential has been revoked or rotated before deciding how to handle the finding.

**G1.** Generate a JSON report of the historical findings.

```bash
gitleaks git --redact --report-format json --report-path gitleaks-report.json .
```

**G2.** Display a summary of the rule, file, and abbreviated commit ID.

```bash
jq -r '.[] | "\(.RuleID)  \(.File)  \(.Commit[0:7])"' gitleaks-report.json
```

**G3.** Extract the fingerprints into `.gitleaksignore` only for findings that have been reviewed and accepted after remediation.

```bash
jq -r '.[].Fingerprint' gitleaks-report.json > .gitleaksignore
```

> **Important:** Do not automatically ignore every finding. Review each one first. `.gitleaksignore` should contain only fingerprints for findings that have been investigated and accepted, such as credentials that have been revoked or rotated. If the report is empty, inspect it before attempting to extract fingerprints.

**G4.** Display the ignore file.

```bash
cat .gitleaksignore
```

**G5.** Scan the Git history again.

```bash
gitleaks git -v --redact .
```

The scan should no longer report the specifically accepted fingerprints. Any new or different findings must be investigated separately.

**G6.** Add the ignore file to Git.

```bash
git add .gitleaksignore
```

**G7.** Commit the reviewed ignore entries.

```bash
git commit -m "Document reviewed historical secret findings"
```

> **Alternative:** If a secret must be removed from the repository's history, history rewriting tools such as `git filter-repo` may be considered. This operation can affect every developer working with the repository and does not replace credential rotation.

**Screenshot 8 — Generating the JSON report and reviewing fingerprints**

> [Insert Screenshot 8 here]

**Screenshot 9 — Re-scanning Git history after handling accepted findings**

> [Insert Screenshot 9 here]

---

### Part H — Configure a Pre-Commit Hook

A Git pre-commit hook is a script that executes automatically before Git creates a commit. Gitleaks can be used in this hook to scan staged changes and prevent a commit when a secret is detected.

**H1.** Create the pre-commit hook in the repository.

```bash
printf '#!/bin/sh\ngitleaks git --pre-commit --staged --redact -v\n' > .git/hooks/pre-commit
```

**H2.** Make the hook executable.

```bash
chmod +x .git/hooks/pre-commit
```

**H3.** Verify the hook contents.

```bash
cat .git/hooks/pre-commit
```

Expected contents:

```bash
#!/bin/sh
gitleaks git --pre-commit --staged --redact -v
```

**H4.** Test the hook using a randomly generated dummy token. This is a test value, not a real credential.

```bash
echo "token=ghp_$(head -c 400 /dev/urandom | tr -dc 'A-Za-z0-9' | head -c 36)" > leak-test.txt
```

**H5.** Stage the test file.

```bash
git add leak-test.txt
```

**H6.** Attempt to commit the file.

```bash
git commit -m "test secret detection hook"
```

If the hook detects the dummy token, the commit should be blocked.

**H7.** Confirm that the test commit was not created.

```bash
git log --oneline -1
```

**H8.** Remove the staged test file and its working copy.

```bash
git restore --staged leak-test.txt
rm leak-test.txt
```

**H9.** Verify that the working tree is clean.

```bash
git status
```

> **Note:** A hook stored inside `.git/hooks` is local to the current clone and is not pushed to GitHub. Each developer must configure it locally, or the team can use a shared hook-management approach. A CI/CD Gitleaks check should also be used because local hooks can be bypassed.

**Screenshot 10 — Creating and enabling the Gitleaks pre-commit hook**

> [Insert Screenshot 10 here]

**Screenshot 11 — Testing the hook and confirming that the test commit is blocked**

> [Insert Screenshot 11 here]

---

### Part I — Commit and Push the Remediation

After reviewing the changes and completing the required scans, the remediation updates can be committed and pushed to the remote repository.

**I1.** Review the working-tree changes.

```bash
git status
git diff
```

**I2.** Stage the relevant remediation files. Add only the files that were intentionally changed.

```bash
git add <updated-file-path>
git add .gitleaksignore
```

> If `.gitleaksignore` was not required, omit that command. Do not add `gitleaks-report.json` unless there is a specific approved reason to store the report in the repository.

**I3.** Commit the changes.

```bash
git commit -m "Remediate exposed secrets and add Gitleaks ignore rules"
```

**I4.** Push the commit to the configured remote branch.

```bash
git push origin <branch-name>
```

**I5.** Verify the final repository status.

```bash
git status
git log --oneline -5
```

**Screenshot 12 — Committing and pushing the Gitleaks remediation changes**

> [Insert Screenshot 12 here]

---

## 4. Additional Useful Commands

The following commands can be used during troubleshooting and further analysis.

| Command | Purpose |
|---|---|
| `gitleaks --help` | Displays general command help. |
| `gitleaks dir --help` | Displays options for directory scanning. |
| `gitleaks git --help` | Displays options for Git-history scanning. |
| `git remote -v` | Displays the repository's remote URLs. |
| `git branch --show-current` | Displays the current branch name. |
| `git diff --staged` | Displays changes staged for the next commit. |
| `git restore --staged <file>` | Removes a file from the staging area without deleting it. |
| `git log --oneline --all` | Displays the repository commit history. |
| `jq 'length' gitleaks-report.json` | Displays the number of findings in a JSON array report. |
| `cat .gitleaksignore` | Displays accepted finding fingerprints. |

---

## 5. Common Errors and Troubleshooting

| Error / Observation | Possible reason | Recommended action |
|---|---|---|
| `gitleaks: command not found` | Gitleaks is not installed or is not in the system path. | Repeat the installation steps and check `which gitleaks`. |
| `Permission denied` while connecting to EC2 | Incorrect private-key permissions or SSH configuration. | Apply `chmod 400` to the key and verify the username and instance address. |
| `fatal: repository not found` | Incorrect repository URL or insufficient repository access. | Verify the clone URL and GitHub permissions. |
| `gitleaks dir` reports findings | Sensitive-looking values exist in the current files. | Inspect each finding and remediate it; do not blindly ignore it. |
| `gitleaks git` reports findings after file remediation | Earlier commits still contain the sensitive values. | Rotate exposed credentials and review the historical findings. |
| `jq` reports a parsing error | The report may be empty, invalid, or not in the expected format. | Inspect the report with `cat gitleaks-report.json` and rerun the report command if needed. |
| Pre-commit hook does not execute | The hook may not be executable or may be in the wrong repository. | Verify `.git/hooks/pre-commit` and run `chmod +x .git/hooks/pre-commit`. |
| `mvn: command not found` | Maven is not installed or the project does not use Maven. | Skip the Maven clean/test commands if they are not applicable, or install Maven if required by the project. |
| Push is rejected | Remote branch has changes or the user lacks permission. | Fetch and reconcile remote changes, then push again. |

---

## 6. Security Summary

| Security layer | Control | Purpose |
|---|---|---|
| Developer workstation | Pre-commit hook | Detects secrets in staged changes before a commit is created. |
| Repository review | Gitleaks directory and history scans | Identifies secrets in current files and previous commits. |
| CI/CD pipeline | Automated Gitleaks scan | Detects secrets that may bypass local checks. |
| Credential management | Environment variables and secret managers | Keeps sensitive values outside source code. |
| Incident response | Revoke, rotate, remediate, and review | Reduces the impact of an exposed credential. |

---

## 7. Practice Tasks

1. Generate a SARIF report using the following command:

   ```bash
   gitleaks git --redact --report-format sarif --report-path gitleaks.sarif .
   ```

2. Inspect the repository's `.gitignore` file and ensure that generated scan reports are not accidentally committed.

3. Review the Gitleaks documentation and identify additional command-line options that can be used in automated security checks.

4. Consider how a Gitleaks scan can be added as a dedicated stage in a Jenkins pipeline.

---

## 8. Conclusion

In this activity, Gitleaks was used to examine the `hackathon-app` repository for hard-coded secrets in its current files and Git commit history. The findings were reviewed and the appropriate remediation process was followed. The activity also demonstrated how JSON reports and fingerprint-based ignore rules can be used to document reviewed historical findings.

Finally, a Git pre-commit hook was configured and tested to detect sensitive values in staged changes before a commit is created. These practices help strengthen the security of the source-code repository and support the integration of secret detection into a DevSecOps workflow.

---

## 9. Interview Questions

<details>
<summary><b>1. What is Gitleaks?</b></summary>

Gitleaks is an open-source secret-scanning tool that detects hard-coded credentials, API keys, tokens, passwords, and other sensitive information in files and Git repositories.
</details>

<details>
<summary><b>2. What is the difference between a directory scan and a Git-history scan?</b></summary>

A directory scan examines the files currently present in the working directory. A Git-history scan examines changes recorded in previous commits and can identify secrets that were later removed from the current files.
</details>

<details>
<summary><b>3. Why is deleting a secret from a file not sufficient?</b></summary>

The secret may still exist in earlier Git commits or copies of the repository. The exposed credential must be revoked or rotated, and the historical exposure must be reviewed.
</details>

<details>
<summary><b>4. What is a Gitleaks fingerprint?</b></summary>

A fingerprint is a unique identifier associated with a detected finding. It can be used in `.gitleaksignore` to exclude a specific reviewed finding from future scans.
</details>

<details>
<summary><b>5. What is the purpose of the `--redact` option?</b></summary>

The `--redact` option masks detected secret values in scan output, reducing the risk of exposing them again in terminal logs or shared reports.
</details>

<details>
<summary><b>6. What is a pre-commit hook?</b></summary>

A pre-commit hook is a script that runs before Git creates a commit. It can perform security checks and reject the commit if a staged change contains a detected secret.
</details>

<details>
<summary><b>7. Why are both pre-commit hooks and CI/CD scans useful?</b></summary>

Pre-commit hooks provide immediate feedback on a developer's machine. CI/CD scans provide an additional centrally managed security check for changes that bypass local hooks.
</details>

<details>
<summary><b>8. What should be done first when a real credential is exposed?</b></summary>

The credential should be revoked or rotated at the relevant service provider immediately. It should then be removed from the source code and replaced with secure runtime configuration.
</details>
