# <p align="center"><img src="./assets/loopday-icon.jpg" alt="LoopDay Icon" width="72" height="72" style="border-radius: 18px;" /><br/><b>Loop<span style="color:#FF5733;">day</span></b> — AI Academic Assistant</p>

<p align="center">
  <b>Your schedule, on autopilot.</b><br/>
  An intelligent <b>Google Workspace™ Add-on</b> designed for university students to automatically parse academic emails (Canvas, Moodle, university notifications) and sync assignment deadlines, exam dates, and class updates directly into Google Calendar™ using Google Gemini™ AI.
</p>

<p align="center">
  <a href="https://matthewchongg.github.io/loopday/"><img src="https://img.shields.io/badge/Website-Live%20Landing%20Page-FF5733?style=for-the-badge&logo=google-calendar&logoColor=white" alt="Live Landing Page" /></a>
  <a href="#setup--installation-guide"><img src="https://img.shields.io/badge/Setup-3%20Min%20Guide-1E2538?style=for-the-badge&logo=google&logoColor=white" alt="Setup Guide" /></a>
  <a href="#-google-workspace-marketplace-status"><img src="https://img.shields.io/badge/Store%20Status-Awaiting%20Verification-F59E0B?style=for-the-badge&logo=google" alt="Store Status" /></a>
  <a href="./PRIVACY_POLICY.md"><img src="https://img.shields.io/badge/Privacy-100%25%20Client%20Side-10B981?style=for-the-badge&logo=shield&logoColor=white" alt="Privacy" /></a>
  <a href="./LICENSE.md"><img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License" /></a>
</p>

> ⏳ **Google Workspace Marketplace Status:** LoopDay is currently undergoing official Google OAuth and Workspace Marketplace verification for public launching. In the near future, it will be installable in 1 click directly from the Marketplace store! For now, you can install and use it completely free via Google Apps Script using our [3-minute setup guide](#setup--installation-guide).

---

## 🌐 Official Landing Page

This repository includes the modern, responsive web landing page for LoopDay located at [`index.html`](./index.html).
- **Live URL**: [https://matthewchongg.github.io/loopday/](https://matthewchongg.github.io/loopday/)
- **Features**: Interactive email extraction simulator, Google Workspace Add-on sidebar preview, interactive 3-step setup walkthrough, and complete FAQ.

---

## ✨ Features

- 🧠 **Multi-Model Gemini Parsing:** Uses `gemini-2.5-flash` / `gemini-3.5-flash-lite` (with fallback protection) to extract exact dates, times, course codes, and assignment briefs.
- ⏸️ **Snooze & Stop Service Toggle:** Easily pause background sync from settings; emails received during paused periods are safely ignored when service resumes.
- 🔄 **Intelligent Rescheduling:** Detects class updates or time changes within a 24-hour window and updates existing calendar events in-place instead of creating duplicates.
- 📊 **Separated Dashboard:** View recent `[COURSEWORK]` deadlines and `[CLASSUPDATES]` event entries in clean, split sections.
- ⚙️ **Customizable Onboarding Wizard:** 3-step setup to configure your Gemini™ API key, sender email filters (supporting multiple comma-separated addresses), and target export calendar.
- ⏱️ **Automated Background Sync:** Automatically runs on a 1-hour time-driven trigger.
- 🔒 **100% Client-Side Privacy:** Executes entirely within your personal Google Apps Script environment. No third-party servers or external databases.

### 🚀 Upcoming Features (Future Roadmap)
- ⏳ **Automated Focus Time-Blocking:** Intelligent algorithm to allocate protected 90-minute study sessions ahead of assignment deadlines, buffering work around your schedule.
- 🏪 **1-Click Google Workspace Marketplace Install:** Install directly from Google Calendar or Gmail once official store verification is complete.

---

# 🚀 Setup & Installation Guide

## Prerequisites
1. A **Google Account™** (Gmail™ or University Workspace).
2. A free **Gemini™ API Key** from [Google AI Studio™](https://aistudio.google.com/api-keys).

<p align="center">
  <img src="https://github.com/user-attachments/assets/201e66bf-95d0-4957-9d63-a6fc1560ced9" alt="Google AI Studio API Key" width="700" />
</p>

---

## Installation Steps

1. Open the **Google Apps Script Editor™** at [script.google.com](https://script.google.com/).
2. Create a new project named **LoopDay**.
3. Copy the contents of [`code.gs`](./code.gs) into your script editor into the file named `Code.gs`.
4. Hover over the gear icon (⚙️) on the left sidebar and click on **Project Settings**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/be236208-865a-4ee9-94b0-84fb3901d2a3" alt="Project Settings Gear Icon" width="700" />
</p>

5. Under General Settings, tick the box beside **"Show 'appsscript.json' manifest file in editor"**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/46a4347a-f63d-40b0-a4ad-71c01b043c9d" alt="Show manifest file option" width="700" />
</p>

6. Hover over the sidebar again and return to the editor.
7. Copy the contents of [`appsscript.json`](./appsscript.json) into the `appsscript.json` manifest file.
8. Click **Run** → `onHomepage` to authorize the required permissions.

<p align="center">
  <img src="https://github.com/user-attachments/assets/cc640d63-0a2d-46d2-9884-8dafc155b684" alt="Run onHomepage function" width="700" />
</p>

9. Click on **Show Advanced** then **Go to LoopDay (Unsafe)**, then authorize all permissions.

<p align="center">
  <img src="https://github.com/user-attachments/assets/93600e32-1b45-49a3-bf6a-b15bef613622" alt="Authorize permissions" width="700" />
</p>

10. Return to the Apps Script tab and click on **Deploy**, then **Test Deployment**, then **Install**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/bc00a79a-b7c2-41e7-8cbc-22a42c9057e2" alt="Test Deployment and Install" width="700" />
</p>

---

## 📱 Finalizing Setup in Google Calendar

Now that you are done with the Apps Script™ side of things, open up Google Calendar™ and access the Add-on:

11. Open the sidebar add-on inside Google Calendar™ or Gmail™, enter your Gemini API™ Key, then complete the 3-step wizard!

<p align="center">
  <img src="https://github.com/user-attachments/assets/de0bea7c-8c6b-48c3-94ea-78c0360ce203" alt="Calendar Sidebar Setup Wizard" width="700" />
</p>

---

## 🔒 Permissions & Security

This add-on requests the following scopes in `appsscript.json`:
- `gmail.readonly` & `gmail.modify`: To read unread coursework notifications and mark processed emails as read.
- `calendar`: To query existing events for duplicate prevention and create/update schedule entries.
- `script.external_request`: To securely send email content to Google's Gemini REST API™.
- `script.scriptapp`: To automatically set up the 1-hour background auto-sync trigger.

---

## ⚖️ Legal & Compliance

- [Privacy Policy (HTML)](./PRIVACY_POLICY.html) | [Markdown Version](./PRIVACY_POLICY.md)
- [Terms of Service (HTML)](./TERMS_OF_SERVICE.html) | [Markdown Version](./TERMS_OF_SERVICE.md)

*Google Workspace™, Google Calendar™ and Gmail™ are trademarks of Google LLC.*

---

## 🛠️ Built With

- **Google Apps Script™** (V8 Runtime)
- **Google CardService™** (UI Components)
- **Google Gemini REST API™** (`generativelanguage.googleapis.com`)
- **Tailwind CSS & Lucide Icons** (Landing Page)
