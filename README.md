# 🖥️ TwoMillion — Hack The Box Writeup

\<p align="center">   \<img src="[https://img.shields.io/badge/Platform-Hack%20The%20Box-green?style=for-the-badge](https://img.shields.io/badge/Platform-Hack%20The%20Box-green?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/OS-Linux-orange?style=for-the-badge](https://img.shields.io/badge/OS-Linux-orange?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/Status-Completed-success?style=for-the-badge](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)" /> \</p>

> A complete walkthrough and technical investigation of the **TwoMillion** machine from Hack The Box.

## 📌 Machine Information

| Category         | Details                          |
| ---------------- | -------------------------------- |
| Machine          | TwoMillion                       |
| Platform         | Hack The Box                     |
| Operating System | Linux 🐧                         |
| Difficulty       | Easy                             |
| Machine Status   | Retired                          |
| Writeup Type     | Full Walkthrough & Investigation |

🔗 **Machine Link:** [Hack The Box — TwoMillion](https://app.hackthebox.com/machines/TwoMillion)

---

## 📖 Introduction

TwoMillion is a retired Hack The Box machine released to celebrate the platform reaching two million users.

This machine provides an interesting opportunity to explore web application security, API enumeration, privilege escalation, and Linux exploitation.

Throughout this investigation, I explore the target from initial reconnaissance to obtaining root access, documenting the techniques, findings, and lessons learned along the way.

The goal isn't simply to capture the flags, but to understand **why each vulnerability exists, how it can be identified, and how different weaknesses can be chained together to compromise a system.**

## 🔍 Investigation Highlights

Some of the key areas explored during this machine include:

- 🔎 Network reconnaissance and service enumeration
- 🌐 Web application enumeration
- 🔐 Invite code generation and analysis
- 🧩 JavaScript analysis and API endpoint discovery
- 🔑 Authentication and authorization weaknesses
- ⚙️ API manipulation and privilege escalation
- 💻 Command injection and initial access
- 🐧 Linux enumeration and privilege escalation
- 🚀 Kernel vulnerability investigation

## 🧠 Skills & Concepts Practiced

| Area                 | Topics                                      |
| -------------------- | ------------------------------------------- |
| Reconnaissance       | Nmap, service enumeration                   |
| Web Security         | Endpoint discovery, JavaScript analysis     |
| API Security         | Broken access control, privilege escalation |
| Exploitation         | Command injection                           |
| Linux                | System enumeration, credential discovery    |
| Privilege Escalation | Kernel exploitation                         |

## 📂 Walkthrough

The complete investigation, including commands, explanations, findings, and screenshots, is documented in the following file:

📄 [**Read the Full Walkthrough — Walkthrough.odt**](Walkthrough.odt)

I recommend going through the document alongside your own HTB instance to understand each stage of the investigation.

## 🎯 Key Takeaways

This machine helped me understand several important concepts:

- Why proper API authorization matters.
- How seemingly harmless application functionality can expose sensitive endpoints.
- Why source-code and JavaScript inspection are valuable during web enumeration.
- How command injection can lead to remote code execution.
- Why credential reuse can create additional attack paths.
- How vulnerable Linux kernel components can lead to privilege escalation.

## 💭 A Personal Note

This is my **first ever GitHub CTF writeup!** ❤️

I'm still learning, and my technical writing definitely has room for improvement. I created this documentation to keep track of my progress, organize my findings, and share what I learn along my cybersecurity journey.

There might be mistakes, imperfect explanations, or things that could have been documented better. I'm always open to constructive feedback and suggestions.

Every machine I solve is another opportunity to improve my methodology, technical understanding, and documentation skills.

**One machine at a time. One vulnerability at a time. One step closer to becoming a better penetration tester.** 🚀

---

\<p align="center">
&#x20; \<b>Happy Hacking! 💀\</b>\<br>
&#x20; \<i>Learn • Investigate • Exploit • Document • Repeat\</i>
\</p>
