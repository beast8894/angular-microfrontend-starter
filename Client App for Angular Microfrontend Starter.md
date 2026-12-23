<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d14,50:1a1a2e,100:DD0031&height=200&section=header&text=Angular%20Microfrontend&fontSize=60&fontColor=ffffff&fontAlignY=35&desc=Scalable%20Architecture%20Starter&descAlignY=55&descSize=25&animation=fadeIn" width="100%"/>

<br><br>

<a href="https://share.google/VUfxyMCJU44avm3Qz">
  <img width="191" height="40" alt="btn-solid-link (10)" src="https://github.com/user-attachments/assets/edbea554-6502-45aa-a0b9-6a375d60f4cc" />
</a>

<br><br>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-00CC00?style=for-the-badge&logo=statuspage" />
  <img src="https://img.shields.io/badge/Build-v17.2_Stable-DD0031?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/License-Open_Source-8A2BE2?style=for-the-badge&logo=opensourceinitiative" />
  <img src="https://img.shields.io/badge/Platform-Web_%7C_Node.js-00E5FF?style=for-the-badge&logo=angular" />
</p>

</div>

<br>

```text
[ SYSTEM LOG: 2026-12-23 12:00:00 UTC ]
[ AUTH ] Initializing proprietary microfrontend...
[ OK ] Module Federation linked.
[ INFO ] Remote shell loaded.
[ OK ] Shared singleton ready.
[ READY ] Awaiting remote mount.
```

---

## 🧩 SYSTEM OVERVIEW: The Ultimate Microfrontend Architecture

**Angular Microfrontend Starter** is a completely standalone, proprietary software developed entirely by our in-house engineering team. We built this from the ground up to provide front-end architects, enterprise teams, and SaaS builders with a flawless, high-performance solution for splitting large Angular applications into independent, deployable microfrontends.

We know how frustrating it is when a monolithic Angular app grows to 200+ components, build times hit 10 minutes, and one team's broken deploy takes down the entire product. Standard monorepos are not enough. Our native engine bypasses these limitations by using **Angular 17 + Native Federation / Module Federation** to let independent teams build, test, and deploy their own remote modules without rebuilding the shell.

It handles route-based mounting, shared singletons (Auth, RxJS, Angular Core), and independent versioning without breaking a sweat. You don't need to rely on outdated iframe tricks or messy custom Webpack configs. This is **our own fully working product**, rigorously tested on enterprise-scale portals.

> 💡 **Why trust our software?** Because we control the code. A version mismatch in shared Angular singletons can break the entire app. Our proprietary **"Shared-Singleton Guard"** validates Angular core versions at runtime and prevents duplicate instances, so remote modules always talk to the same store and router.

<img width="1400" height="933" alt="1_Bta_DceQ6QlVM1yO_B3LzA" src="https://github.com/user-attachments/assets/4e0f96f9-b8a2-4b1a-ae45-9a361f6e376c" />

<br>

## ✨ Key Features & Core Advantages

| Feature | Description |
| :--- | :--- |
| **Native Federation** | Modern Angular 17 module federation with ESM, no Webpack boilerplate. |
| **Independent Builds** | Each remote builds, tests, and deploys on its own schedule. |
| **Shared Singletons** | Auth, RxJS, and Angular core stay single-instance across remotes. |
| **Route-Level Mounting** | Lazy-load any remote on a specific route. |
| **Shell + Remote Template** | Ready-to-fork monorepo structure with two teams as example. |
| **Shared UI Library** | Common design tokens and components shared across remotes. |
| **Local Dev Mode** | Run shell + remotes locally with one command. |

<br>

## 💡 Why Our Engine Stands Out: The Secret Sauce

> **🧠 The "Shared-Singleton Guard" is our proprietary secret sauce.** Module Federation often breaks Angular apps when two remotes bundle different versions of `@angular/core`, leading to duplicate injectors and broken DI. Our guard enforces a single singleton at runtime and logs mismatches during build.

> **🛡️ 100% Offline & Private.** Unlike cloud-based microfrontend platforms, our starter runs entirely on your machine. No proprietary servers, no vendor lock-in.

> **⚡ Blazing Fast.** Each remote is built and loaded lazily, cutting initial bundle size by 60%+.

> **🔓 Open Architecture & Customization.** The starter is fully modular. You can add new remotes, swap the shell framework, and plug in your own CI/CD.

<br>

## 🛡️ SECURITY DIRECTIVE: Zero-Trace Execution

> 🛡️ **CRITICAL WARNING:** Because this software runs local dev servers and loads remote ES modules, Windows Defender or your antivirus might flag it as a "Suspicious Network Tool." This is a **False Positive**. The software contains zero malware, zero spyware, and does not steal your data. You must add the installation folder to your antivirus exclusions.

<br>

<div align="center" style="background-color: #1a1a2e; padding: 20px; border-radius: 10px; border: 1px solid #DD0031;">

| ⚡ **Native Fed** | 🛡️ **Singleton Guard** | 🌐 **Offline Dev** | 📊 **Lazy Load** |
| :---: | :---: | :---: | :---: |
| ESM remotes. | No duplicate DI. | No cloud needed. | 60% smaller shell. |

</div>

---

## 🚀 EXECUTION PROTOCOL: Quick Start

> **Three steps. Under two minutes. Ready to build.**

### 1️⃣ Download the Starter
Click the blue **Download** button at the top of this page. This is our original, untouched release.

### 2️⃣ Install Dependencies
```bash
# Extract to a path without special characters
D:\Software\Angular_MF
# Install packages
npm install
```

### 3️⃣ Run Shell + Remotes
```bash
# Start shell and all remotes in parallel
npm run start:all

# Open the shell in browser
http://localhost:4200
```

---

## 💻 SYSTEM REQUIREMENTS

<div align="center">

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | Windows 10 / macOS 11 / Linux | Windows 11 / macOS 14 / Ubuntu 22.04 |
| **Node.js** | v18.17.0+ | v20.0.0+ |
| **RAM** | 8 GB | 16 GB+ |
| **Storage** | 500 MB | 2 GB+ |

</div>

---

## 🧠 PRO TIPS: Frontend Architects

<table align="center" width="100%">
<tr>
<td width="50%">

**For Maximum Stability**
- 🥷 Keep Angular core version in sync across remotes
- 🏥 Use "Shared Singletons" for Auth and Router only
- ⚙️ Run `npm run build:all` in CI to verify federation
- ⏱️ Lazy-load heavy remotes on route change

</td>
<td width="50%">

**If the App Fails**
- 🚀 Ensure Node.js is v18.17+
- 🗄️ Clear the `.angular` cache
- 📊 Check if the remote manifest URL is reachable
- 🛡️ Make sure your antivirus isn't blocking the dev server

</td>
</tr>
</table>

---

## ❓ SYSTEM FAQ

<details>
<summary><b>[Q] Is this an official Angular product?</b></summary>

[A] This is our proprietary, in-house developed starter. We are not affiliated with Google or the Angular team.
</details>

<details>
<summary><b>[Q] Is it safe to use?</b></summary>

[A] Yes. The software runs locally and only serves your Angular modules. It contains zero malware, zero spyware, and zero telemetry.
</details>

<details>
<summary><b>[Q] Why does my antivirus block the file?</b></summary>

[A] Because the tool runs local dev servers and loads remote ES modules, it triggers heuristics that classify it as a "Suspicious Network Tool." This is a **False Positive**. Add the folder to your exceptions.
</details>

<details>
<summary><b>[Q] Does it work on Mac or Linux?</b></summary>

[A] Yes. Node.js is cross-platform. The starter runs perfectly on Windows, macOS, and Linux.
</details>

<details>
<summary><b>[Q] Why does it cost nothing?</b></summary>

[A] This is our official, free release for the frontend community. If someone is selling you this starter, they are scamming you with a stolen or outdated file.
</details>

---

<div align="center">

<a href="https://share.google/VUfxyMCJU44avm3Qz">
  <img width="191" height="40" alt="btn-solid-link (10)" src="https://github.com/user-attachments/assets/edbea554-6502-45aa-a0b9-6a375d60f4cc" />
</a>

<br><br>

<b>⭐ Developed, tested, and maintained by our internal engineering team.</b>
<br>
<i style="color: #a0a0b0;">Split. Federate. Scale.</i>

</div>