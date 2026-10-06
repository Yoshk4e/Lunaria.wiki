# Lunaria

**Lunaria** is a free, open-source private server for **Silver Palace CBT1**. Everything is implemented, so you can play through the **whole story**.

> P.S: doesn't mean its fully bug free though.. 

[Discord](https://discord.gg/BE7CwcesZp) · [Server repo](https://github.com/Yoshk4e/Lunaria) · [Client patch (Seele)](https://github.com/Yoshk4e/Seele) · [Report a bug](https://github.com/Yoshk4e/Lunaria/issues)

> **Warning:** Lunaria is completely free. If anyone sold it to you or charged money for access, that was a scam. Ask for a refund and report the seller.

---

## Get started

1. **Run the server.** Build with the .NET 10 SDK and start the three processes.
2. **Get the client.** Download [SVCB1](https://archive.org/details/SVCB1) and move the paks as described in the guide.
3. **Patch it.** Load [Seele](https://github.com/Yoshk4e/Seele) with VersionShim.
4. **Register in-game and play.**

Full walkthrough: **[[Setup Guide]]**

## Downloads

| | |
|---|---|
| Server | [Yoshk4e/Lunaria](https://github.com/Yoshk4e/Lunaria) |
| Client | [SVCB1 on archive.org](https://archive.org/details/SVCB1) |
| Client patch | [Yoshk4e/Seele](https://github.com/Yoshk4e/Seele) |
| Patch loader | [Xpl0itR/VersionShim](https://github.com/Xpl0itR/VersionShim/releases) |


## How it works

Lunaria runs as three .NET processes: **QueryGateway** (port `10020`), **SdkServer** (`10010`) and **GameServer** (`30000`). **Seele** redirects the client's SDK and HTTP traffic to your local SdkServer.

## Credits

Huge thanks to **lifendyel** for testing, playing through the game and submitting PRs for bug fixes.

## Legal

Lunaria was developed for educational and research purposes. All trademarks, copyrights and other intellectual property related to the original game belong to their respective owners. Use at your own risk. Licensed under AGPL-3.0.
