---
layout: default
title: Clyct privacy policy
---

# Clyct privacy policy

**Effective date:** 10 December 2026
**Publisher:** Clyct
**Contact:** clyct.team@gmail.com

Clyct is a Windows desktop app that helps web agencies track security work for their clients. This policy covers the **Clyct (Beta)** app from the Microsoft Store.

## The short version

- Your workspace stays **on your PC**. The publisher has no servers for it and cannot see it.
- Clyct has **no accounts on our servers, no analytics, no advertising and no crash reporting**.
- We don't sell or share your data, because we never receive it.

## What Clyct stores, and where

When you use Clyct you may enter, import or generate:

- your agency name, your name and a sign-in name;
- clients, websites, scope and authorization records;
- security findings, tasks, notes and reports;
- results you import from other tools, such as SARIF, Burp or OWASP ZAP files;
- results from scanning Python source code you choose to analyze on your PC.

All of it is kept in a local database on your PC, in the app's private storage under your Windows user profile. The database is encrypted (SQLCipher). Its key is protected by Windows for your user account (DPAPI). Your password is stored only as a salted Argon2id hash.

## What leaves your PC

By default, **nothing is sent to us or to any third party** by Clyct.

- **Sign-in name.** The email-shaped sign-in name is a local label. Clyct does not verify it and does not send email.
- **Website assessments.** When you run one for a website with a current authorization record, Clyct sends GET/HEAD requests **from your PC to that authorized site only** (same-origin scope, rate-bounded). Nothing is sent to us. On PCs where Windows blocks the scan helper, assessments are unavailable.
- **Optional AI helper.** It is off by default. If an advanced user turns it on, it can only talk to an Ollama service running on the same PC (loopback address).
- **Files you create.** Reports, diagnostics files and recovery backups are saved where you choose. Sharing them is up to you.

### Diagnostics file

"Create diagnostics file" (Account Security) writes a file to your PC with app and Windows versions, database state, feature switches and record counts. It does not contain names, emails, URLs, findings or file paths. It is sent only if **you** attach it to a message to us.

## Information Microsoft collects

The Microsoft Store and Windows may collect information about installs, updates and crashes under [Microsoft's privacy statement](https://privacy.microsoft.com/privacystatement). We receive only aggregate information that Microsoft shows in the Partner Center, if any.

## Contacting us

If you email us, we receive your address and your message. We use them only to answer you and to improve Clyct. We keep them while we are working on the issue and delete them on request. Please don't send client data or findings by email.

## Your choices and deleting data

- **Backups:** Clyct can export an encrypted recovery file. We cannot recover a lost passphrase.
- **Uninstalling a Store install deletes Clyct's data folder, including your workspace.** Export a recovery file first if you want to keep it.
- You can delete a client or website in the app. Deletion is permanent and needs typed confirmation.

## Children

Clyct is a professional tool and isn't directed at children.

## Changes

If this policy changes, we'll update this page and the effective date. A change that affects what data leaves your PC will also be shown in the app.

## Beta notice

Clyct is a beta and has not been independently security-audited. Use test or non-sensitive data until the final release.
