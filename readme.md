# Personal Rclone Google Drive Utility

Private, self-hosted OAuth client for personal file synchronization via [Rclone](https://rclone.org).

* [Application Overview](#application-overview)
* [Privacy Policy](#privacy-policy)
* [Terms of Service](#terms-of-service)

---

## Application Overview

This Google Cloud OAuth application exists solely to allow the owner to connect their self-hosted instance of **Rclone** to their personal Google Drive account for automated backups and file management. It is not open to the public and does not onboard third-party users.

---

## Privacy Policy

**Last Updated:** December 2, 2026

### 1. Overview
This application ("App") is a private, self-hosted utility tool created strictly for personal use by its owner to connect the open-source command-line program **Rclone** to their personal Google Drive account. This App is not intended for public distribution, commercial use, or use by third parties.

### 2. Information We Access
To synchronize and manage files between local storage and Google Drive, this App requests access to the following Google user data via OAuth 2.0 scopes:
* **Google Drive Files and Metadata:** Read, write, modify, and delete access to files and folders within the user's Google Drive (`https://googleapis.com`).

### 3. How We Use Information
The data accessed through Google APIs is used **exclusively** to:
* Upload, download, synchronize, and manage files on the owner's personal devices and servers using Rclone.
* Verify file integrity, directory structures, and available storage quotas.

### 4. Data Storage, Sharing, and Retention
* **No External Data Collection:** The App operator does not operate any external servers, databases, or analytics platforms that collect, log, or store user data.
* **Local Execution Only:** All data transfers occur directly between the user's local machine/server running Rclone and Google's servers over encrypted HTTPS connections. OAuth authentication tokens are stored locally within the user's encrypted or restricted `rclone.conf` configuration file.
* **No Third-Party Sharing:** We do not sell, rent, trade, or transfer any Google user data or personal information to third parties.

### 5. Google API Services User Data Policy Compliance
This App's use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://google.com), including the Limited Use requirements.

### 6. Revoking Access
The user may revoke this App's access to their Google account at any time by visiting their [Google Account Security Permissions](https://google.com) page and removing the App, or by deleting the local Rclone configuration file.

### 7. Contact Information
For any questions regarding this Privacy Policy or the operation of this personal application, please contact the owner at: **[Insert Your Email Address]**

---

## Terms of Service

**Last Updated:** December 2, 2026

### 1. Acceptance of Terms
By accessing or using this application ("App"), you agree to be bound by these Terms of Service. If you do not agree to these terms, do not use the App.

### 2. Purpose and Scope of Use
This App is a private, self-hosted utility tool developed and maintained exclusively for personal use by its owner to interface the open-source command-line program **Rclone** with their personal Google Drive account. This App is not offered as a public service, commercial product, or multi-user platform.

### 3. User Responsibilities
* **Authorized Access:** Only the App owner is authorized to configure and use this App.
* **Compliance:** You agree to use the App in full compliance with all applicable laws and the [Google APIs Terms of Service](https://google.com).
* **Security:** You are solely responsible for securing the local machines, servers, and configuration files (such as `rclone.conf`) where OAuth credentials and tokens are stored.

### 4. Intellectual Property
Rclone is open-source software licensed under the MIT License by its respective authors. All Google trademarks, logos, and APIs remain the property of Google LLC.

### 5. Disclaimer of Warranties
This App is provided **"AS IS"** and **"AS AVAILABLE"**, without warranty of any kind, express or implied. The App owner makes no guarantees regarding uptime, uninterrupted access, or the prevention of accidental data loss or corruption during file synchronization. You assume all risks associated with backing up and managing your data.

### 6. Limitation of Liability
To the fullest extent permitted by law, the App owner shall not be liable for any direct, indirect, incidental, or consequential damages—including data loss, service interruption, or account suspension—arising from the use or inability to use this App.

### 7. Modifications and Termination
The App owner reserves the right to modify, suspend, or discontinue this App and these Terms of Service at any time without prior notice.

### 8. Contact Information
For questions regarding these Terms of Service, please contact the App owner
