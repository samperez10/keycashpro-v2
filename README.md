# Keycash Pro

**Keycash Pro v1.2.6 by xnote12**

Terminal-based multi-account Keycash task solver for:

- Typing tasks
- Math tasks
- Emoji tasks
- Multiple accounts with separate proxy assignments

## Sneak peek

<img src="assets/keycash-sneak-peek.jpg" alt="Keycash Pro running in Termux" width="480">

## Multi-account proxy support

Open **Settings → Proxies** or press `p` on the Settings tab. Add one HTTP proxy per line:

```text
host:port:username:password
```

Each enabled account receives its own persistent proxy. Use at least as many proxies as simultaneously active accounts. A failing proxy is replaced after three connection failures, while a Cloudflare-blocked proxy is replaced immediately. Use **Check** to test the saved proxy list against the Keycash login page.

Proxy credentials are stored in the private application data directory and are excluded from interface snapshots and logs.

## Connection recovery

Network failures are retried with bounded exponential backoff and jitter. HTTP 429 rate limits use a separate cooldown and respect `Retry-After`. Session expiry refreshes login once, proxy failures rotate the proxy, and a submission whose response is lost is never replayed. Settings exposes retry count, initial and maximum retry delay, rate-limit cooldown, max consecutive errors, and unknown-response handling.

If an account-level attempt still fails, the worker now **automatically restarts it** instead of stopping. Restarts use the same exponential backoff, are capped by **Max retry delay**, and continue until the account is stopped or the daily target is reached. The Live card shows `Retrying · Ns`. Missing credentials, rejected logins, dependency errors, and unsupported tasks are the only terminal stops; everything else keeps retrying.

Running and waiting schedules are preserved across app restarts. Reopening the app automatically resumes them; paused accounts stay paused and stopped accounts stay stopped.

## Supported release platforms

| Platform | Architecture |
| --- | --- |
| Termux | aarch64 |
| Alpine 3.23 | x86_64, aarch64 |
| Debian 13 | x86_64 |
| Ubuntu 22.04 LTS | x86_64, aarch64, armhf |
| Ubuntu 24.04 LTS | x86_64 |
| Ubuntu 26.04 LTS | x86_64 |
| Windows | x86_64 portable |

The Linux/Termux installers create the `keycash` command and the `keycash-solver` alias, add the install directory to the shell profile when needed, verify the package, and preserve private account data. Unix packages bundle `httpx` and `beautifulsoup4`, so the installer does not depend on a distribution's old `python3-httpx`. The installer also adds `sudo` support and the matching `libpython` runtime when it is missing.

If login still fails on a machine, run:

```sh
keycash --diagnose
```

It reports the Python and `httpx` versions, OpenSSL and CA paths, DNS, TCP 443 reachability, HTTPS login-page status, and clock skew against the server. Use it before changing proxy or account settings.

## Installation

One source-free installer handles Termux, Alpine, Debian and Ubuntu. It detects the OS, CPU and Python ABI, downloads the matching package, verifies its hashes, runs the offline self-test, installs the `keycash` command and the `keycash-solver` alias, adds the install directory to the shell profile when needed, and preserves private account data.

```sh
curl -fsSL https://github.com/samperez10/keycashpro-v2/releases/latest/download/install.sh -o install-keycash.sh
bash install-keycash.sh
keycash
```

Run the installer as the user who will use Keycash. It calls `sudo` only for system packages, so prefixing the whole command with `sudo` is not required. If it is run with `sudo`, it installs into the invoking user's home and updates that user's shell profile. For a system-wide install use `--prefix /usr/local`; private account data stays per user. If `keycash` is not found immediately, open a new shell or use the path printed by the installer.

The same archive-local `install.sh` is used on every Unix platform. It supports:

- Termux aarch64
- Alpine 3.23 x86_64 / aarch64
- Debian 13 x86_64
- Ubuntu 22.04 x86_64 / aarch64 / armhf
- Ubuntu 24.04 / 26.04 x86_64

## Windows portable executable

[Download KeycashSolver-Portable-x86_64.exe](https://github.com/samperez10/keycashpro-v2/releases/latest/download/KeycashSolver-Portable-x86_64.exe)

Windows remains the existing portable single-file executable. No installer, ZIP extraction, Python installation or adjacent dependency folder is required. The launcher keeps the outer Windows Terminal window in a fixed compact portrait layout while allowing the terminal to report its real visible rows.
