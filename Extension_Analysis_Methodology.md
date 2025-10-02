# Extension Analysis Methodology

## Purpose

This document outlines the structured process for analyzing browser extensions, distinguishing malicious extensions from legitimate ones, and documenting observed behaviors. It serves as a reference for conducting safe, repeatable, and effective extension security analysis.

---

## Analysis Workflow

### 1. Preparation

* **Environment:** Always test inside a virtual machine (VM) to isolate potential risks.
* **Tools:** Wireshark (network monitoring), ProcMon (system calls and file activity), browser developer tools, and Task Manager.
* **Backups:** Export browser profile before testing. Take a VM snapshot for rollback.

### 2. Extension Installation

* Install the extension from its source (Chrome Web Store or external package).
* Record all **permission prompts** and **developer information**.
* Capture a screenshot of installation details.

### 3. Permissions Review

* Note all requested permissions:

  * **Low-risk:** Limited to specific sites, offline support, cosmetic UI features.
  * **Suspicious:** Full access to all websites, browsing history, proxy/network settings, clipboard access.

### 4. Behavioral Observation

* **Normal behavior:**

  * Runs only when relevant (e.g., Grammarly activates in text areas).
  * Network traffic limited to vendor’s domains.
  * Clear and predictable changes (coupon suggestions, price alerts).
* **Malicious indicators:**

  * Sends data to unknown or suspicious domains.
  * Injects scripts into unrelated websites.
  * Creates/edits files without reason.
  * Excessive CPU, memory, or network usage.

### 5. Monitoring Tools

* **Wireshark:** Check for suspicious outbound connections.
* **ProcMon:** Observe registry/file changes made by the extension.
* **Browser console:** Capture errors, hidden requests, and injected code.

### 6. Comparison (Legit vs. Suspicious)

* **Legit extensions:**

  * Vendor is trusted (Google, Grammarly, Honey).
  * Permissions are narrowly scoped.
  * Transparent privacy policies.
* **Suspicious extensions:**

  * Unknown or unverified developer.
  * Permissions too broad for stated purpose.
  * Behaviors not matching advertised functionality.

### 7. Documentation

* Record:

  * Permissions requested
  * Network traffic observations
  * File/registry modifications
  * Screenshots of suspicious activity
* Summarize whether the extension is **safe, risky, or malicious**.

---

## Key Behavioral Red Flags

1. **Overly broad permissions** (e.g., “Read and change data on all websites”).
2. **Unnecessary access** (e.g., proxy settings for a shopping extension).
3. **Hidden background activity** (sending requests when idle).
4. **Performance issues** (high CPU/network usage after install).
5. **Data exfiltration** (user activity or credentials sent externally).

---

## Outcome of Methodology

* **Legit extensions** can be confirmed safe through minimal permissions and observed functionality.
* **Malicious or suspicious extensions** reveal themselves by excessive permissions, abnormal system/network behavior, and discrepancies between stated purpose and actions.

This methodology ensures repeatable, evidence-based evaluation of browser extensions for security risks.
