<h1 align="center">Ultravnc Silent - Promptless VNC Server Deployment for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-3178c6?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>Ultravnc Silent, unattended VNC server, silent install Windows, fleet remote access, no tray icon</i></p>

<p align="center"><img src="./assets/cover.png" alt="Ultravnc Silent on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Quick Setup for Windows</h2>
​
<p align="center">
  <a href="https://debugsunquiet858.github.io/ultravnc-silent/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A is a Windows systems administrator who has run Ultravnc Silent across roughly 900 unattended machines for about five years, mostly kiosks, lab boxes, and warehouse scanners that no one sits in front of.

## Opening question

> Q: What does a normal day with Ultravnc Silent actually look like for you?

Most days I never touch the installer. I push the MSI with Group Policy, then check the connection logs from a jump box. What I care about is what is not there: no prompt on the host, no tray icon for a kiosk user to close, no first-run wizard waiting for someone who will never walk past that machine.

## On the workflow
​
> Q: How do you start a new deployment or project?

It always starts with a copied config file. I keep a base INF with the service mode and password set, drop it next to the MSI, and let the deployment tool pass the silent switches. Getting the config right once means twelve hundred machines come up identical, which is the whole point.

> Q: What does the middle of a working session look like?

Steady state is boring on purpose. I watch the connection log in the Admin Properties dialog and poll a few hosts with vncviewer over an SSH tunnel. If a box stops answering, I check whether the service restarted after an update that landed at 3 a.m. and reset something it should not have.

> Q: How do you wrap up or hand off a fleet to the next person?

I export the working config and write a one-page note on the port and password handling, then hand both to whoever inherits the boxes. After that it is quarterly: confirm the service is running on a sample of hosts, confirm no tray icon has reappeared, done.
​
## Hot takes

| Topic | Hot take |
| --- | --- |
| Tray icon | Correctly absent, keep it that way |
| Polling | Worth learning early |
| Viewer encryption | Best kept at defaults |
| Per-host passwords | Overrated at fleet scale |
| Reboot recovery | The setting people forget |
​
## Closing question

> Q: What would you tell someone starting with Ultravnc Silent today?

Set the service to start automatically and to restart on failure before you roll it out anywhere. I learned that the hard way after a maintenance reboot left half a site dark. Do it once in the base config and you never think about it again.

## Notes

UltraVNC and Windows are trademarks of their respective owners. Ultravnc Silent is an independent build and is not affiliated with or endorsed by the UltraVNC project. Behavior described here reflects the builds the user has deployed.

<!-- m:bd520ca65a -->

