<img src="assets/header.svg" width="100%" alt="fpvs60, software developer. Windows apps, and the Linux services behind them.">

## Main project

<a href="https://fpvs60.github.io/disdock/"><img src="assets/disdock.svg" width="100%" alt="Disdock: your Discord bots on your own server, run from one Windows app"></a>

**[Disdock](https://github.com/fpvs60/disdock)** installs a small agent on a Linux server and runs each Discord bot in its own sandbox. The Windows app starts, deploys and monitors them through an SSH tunnel, so no web panel is exposed to the internet.

[Website](https://fpvs60.github.io/disdock/) &nbsp;·&nbsp; [Source code](https://github.com/fpvs60/disdock) &nbsp;·&nbsp; [Architecture](https://github.com/fpvs60/disdock/blob/main/docs/architecture.md) &nbsp;·&nbsp; [Download](https://github.com/fpvs60/disdock/releases/latest)

## Inside the code

| Area | How it works |
|:--|:--|
| **Isolation** | Each bot gets its own Linux user and a locked-down systemd service, with memory and CPU limits. [`systemd.go`](https://github.com/fpvs60/disdock/blob/main/daemon/systemd.go) |
| **Deployment** | New commits are installed automatically. If the install fails or the bot crashes, the previous version comes back. [`deploy.go`](https://github.com/fpvs60/disdock/blob/main/daemon/deploy.go) |
| **File access** | Every file operation is confined to the bot's folder, including against symbolic links. [`files.go`](https://github.com/fpvs60/disdock/blob/main/daemon/files.go) |
| **Testing** | CI installs the agent on a real systemd machine and runs a bot from creation to deletion. [`e2e.sh`](https://github.com/fpvs60/disdock/blob/main/daemon/e2e.sh) |
| **Dependencies** | The agent uses only the Go standard library. [`go.mod`](https://github.com/fpvs60/disdock/blob/main/daemon/go.mod) |

## Tools

- **Main:** C#, WPF, Go, Linux, systemd, SSH, GitHub Actions
- **Also:** Python, TypeScript, Rust, PowerShell

## Contact

For work or questions about the code, [open an issue on Disdock](https://github.com/fpvs60/disdock/issues/new/choose).
