<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Linux Mastery Wiki</h1>
<p>A complete, practical reference for learning Linux from first principles to professional administration.
Every concept is taught with real commands, real output, and real explanations of what is happening underneath.</p>
<hr>
<h2>How to Use This Wiki</h2>
<p>Start at Phase 1 if you are new to Linux. Each phase builds on the previous one.
If you already know the basics, jump to the phase that matches your current level.
Every page follows the same structure: concept, why it matters, how it works, hands-on examples, and common mistakes.</p>
<hr>
<h2>Table of Contents</h2>

Phase | Topic | What You Will Learn
-- | -- | --
Phase 1 | Foundations | What Linux is, how it is structured, how to get started
Phase 2 | Command Line | Navigate, create, move, copy, delete, read files
Phase 3 | Text Processing | Filter, search, transform text from the terminal
Phase 4 | Users and Permissions | Control who can access what and how
Phase 5 | Processes and Services | Run, monitor, and control programs and background services
Phase 6 | Networking | Configure interfaces, test connectivity, secure remote access
Phase 7 | Storage and Filesystems | Manage disks, partitions, and how data is stored
Phase 8 | Shell Scripting | Automate tasks with Bash scripts
Phase 9 | System Administration | Manage packages, logs, performance, and scheduled tasks
Phase 10 | Security | Harden a system, control access, audit events
Phase 11 | Advanced and DevOps | Containers, virtualization, kernel modules, CI/CD


<hr>
<h2>Quick Reference Pages</h2>
<ul>
<li><a href="https://claude.ai/chat/Cheatsheet-Essential-Commands">Essential Commands Cheatsheet</a></li>
<li><a href="https://claude.ai/chat/Reference-File-Permissions">File Permissions Reference</a></li>
<li><a href="https://claude.ai/chat/Reference-Systemd">Systemd Service Reference</a></li>
<li><a href="https://claude.ai/chat/Reference-Networking-Commands">Networking Commands Reference</a></li>
<li><a href="https://claude.ai/chat/Reference-Bash-Patterns">Bash Scripting Patterns</a></li>
<li><a href="https://claude.ai/chat/Troubleshooting">Troubleshooting Guide</a></li>
</ul>
<hr>
<h2>Design Principles of This Wiki</h2>
<p><strong>Practical first.</strong> Every topic starts with a real command you can run right now, not with theory.</p>
<p><strong>Explain the output.</strong> When a command produces output, this wiki explains each field and what it tells you.</p>
<p><strong>Show the errors too.</strong> Real learning happens when things go wrong. Common errors and their causes are documented alongside the correct path.</p>
<p><strong>No unnecessary jargon.</strong> Technical terms are introduced with a plain-English definition before being used.</p>
<p><strong>Build a mental model.</strong> Diagrams and analogies are used to explain how the system works internally, not just how to use it.</p>
<hr>
<h2>Prerequisites</h2>
<p>You need a Linux system to follow along. Any of these will work:</p>
<ul>
<li>A virtual machine running Ubuntu, Debian, Fedora, or CentOS</li>
<li>Windows Subsystem for Linux (WSL2) on Windows 10 or 11</li>
<li>A Raspberry Pi</li>
<li>Any cloud VPS (DigitalOcean, AWS EC2, or similar free tier)</li>
</ul>
<p>This wiki uses Ubuntu 22.04 LTS for examples. Commands are noted where they differ on other distributions.</p>
<hr>
<p><em>This wiki is structured as a progressive curriculum. Each phase ends with a set of exercises to confirm understanding before moving on.</em></p></body></html><!--EndFragment-->
</body>
</html># Linux Mastery Wiki

A complete, practical reference for learning Linux from first principles to professional administration.
Every concept is taught with real commands, real output, and real explanations of what is happening underneath.

---

## How to Use This Wiki

Start at Phase 1 if you are new to Linux. Each phase builds on the previous one.
If you already know the basics, jump to the phase that matches your current level.
Every page follows the same structure: concept, why it matters, how it works, hands-on examples, and common mistakes.

---

## Table of Contents

| Phase | Topic | What You Will Learn |
|-------|-------|---------------------|
| [[Phase 1](https://claude.ai/chat/Phase-1-Foundations)](Phase-1-Foundations) | Foundations | What Linux is, how it is structured, how to get started |
| [[Phase 2](https://claude.ai/chat/Phase-2-Command-Line)](Phase-2-Command-Line) | Command Line | Navigate, create, move, copy, delete, read files |
| [[Phase 3](https://claude.ai/chat/Phase-3-Text-Processing)](Phase-3-Text-Processing) | Text Processing | Filter, search, transform text from the terminal |
| [[Phase 4](https://claude.ai/chat/Phase-4-Users-and-Permissions)](Phase-4-Users-and-Permissions) | Users and Permissions | Control who can access what and how |
| [[Phase 5](https://claude.ai/chat/Phase-5-Processes-and-Services)](Phase-5-Processes-and-Services) | Processes and Services | Run, monitor, and control programs and background services |
| [[Phase 6](https://claude.ai/chat/Phase-6-Networking)](Phase-6-Networking) | Networking | Configure interfaces, test connectivity, secure remote access |
| [[Phase 7](https://claude.ai/chat/Phase-7-Storage-and-Filesystems)](Phase-7-Storage-and-Filesystems) | Storage and Filesystems | Manage disks, partitions, and how data is stored |
| [[Phase 8](https://claude.ai/chat/Phase-8-Shell-Scripting)](Phase-8-Shell-Scripting) | Shell Scripting | Automate tasks with Bash scripts |
| [[Phase 9](https://claude.ai/chat/Phase-9-System-Administration)](Phase-9-System-Administration) | System Administration | Manage packages, logs, performance, and scheduled tasks |
| [[Phase 10](https://claude.ai/chat/Phase-10-Security)](Phase-10-Security) | Security | Harden a system, control access, audit events |
| [[Phase 11](https://claude.ai/chat/Phase-11-Advanced-and-DevOps)](Phase-11-Advanced-and-DevOps) | Advanced and DevOps | Containers, virtualization, kernel modules, CI/CD |

---

## Quick Reference Pages

- [[Essential Commands Cheatsheet](https://claude.ai/chat/Cheatsheet-Essential-Commands)](Cheatsheet-Essential-Commands)
- [[File Permissions Reference](https://claude.ai/chat/Reference-File-Permissions)](Reference-File-Permissions)
- [[Systemd Service Reference](https://claude.ai/chat/Reference-Systemd)](Reference-Systemd)
- [[Networking Commands Reference](https://claude.ai/chat/Reference-Networking-Commands)](Reference-Networking-Commands)
- [[Bash Scripting Patterns](https://claude.ai/chat/Reference-Bash-Patterns)](Reference-Bash-Patterns)
- [[Troubleshooting Guide](https://claude.ai/chat/Troubleshooting)](Troubleshooting)

---

## Design Principles of This Wiki

**Practical first.** Every topic starts with a real command you can run right now, not with theory.

**Explain the output.** When a command produces output, this wiki explains each field and what it tells you.

**Show the errors too.** Real learning happens when things go wrong. Common errors and their causes are documented alongside the correct path.

**No unnecessary jargon.** Technical terms are introduced with a plain-English definition before being used.

**Build a mental model.** Diagrams and analogies are used to explain how the system works internally, not just how to use it.

---

## Prerequisites

You need a Linux system to follow along. Any of these will work:

- A virtual machine running Ubuntu, Debian, Fedora, or CentOS
- Windows Subsystem for Linux (WSL2) on Windows 10 or 11
- A Raspberry Pi
- Any cloud VPS (DigitalOcean, AWS EC2, or similar free tier)

This wiki uses Ubuntu 22.04 LTS for examples. Commands are noted where they differ on other distributions.

---

*This wiki is structured as a progressive curriculum. Each phase ends with a set of exercises to confirm understanding before moving on.*