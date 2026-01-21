# Security Whitepaper

This document outlines the security model of TaskNote. We operate on a **"Trust No One"** architecture.

## 1. Zero-Knowledge Encryption
All data leaving your device is encrypted using **AES-256-GCM**.
* **The Key:** Your encryption key is derived from your password using PBKDF2.
* **The Server:** The server receives only encrypted blobs. We cannot decrypt your notes even if compelled by law enforcement.

## 2. Local-First Architecture
TaskNote stores a full copy of your database locally in your browser (IndexedDB).
* **Offline Access:** You can read and write notes without an internet connection.
* **Sync:** When online, encrypted diffs are synced to our relay server.

## 3. No Tracking
We do not use Google Analytics, Facebook Pixel, or any third-party trackers inside the app.