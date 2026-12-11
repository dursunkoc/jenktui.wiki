# Getting Started

## Install

None of these options need Go, except the last.

**Homebrew (macOS and Linux)**

```sh
brew install dursunkoc/tap/jenktui
```

Upgrade later with `brew update && brew upgrade jenktui` (Homebrew only refreshes its list of releases about once a day, so `brew upgrade` alone can miss a new release for a while).

**Install script (macOS and Linux)**

```sh
curl -fsSL https://raw.githubusercontent.com/dursunkoc/jenktui/main/install.sh | sh
```

The script detects your system, downloads the matching build from the latest release, checks it against the release's checksums, and installs `jenktui` into `/usr/local/bin`. If you cannot write there, it uses `~/.local/bin` and tells you if that folder is not on your `PATH`. To pick the folder or the version, set `INSTALL_DIR` or `JENKTUI_VERSION`:

```sh
curl -fsSL https://raw.githubusercontent.com/dursunkoc/jenktui/main/install.sh | INSTALL_DIR=$HOME/bin JENKTUI_VERSION=0.1.0 sh
```

You can read the script first at https://github.com/dursunkoc/jenktui/blob/main/install.sh.

**Windows (PowerShell)**

Releases include `jenktui_<version>_windows_amd64.zip` and `..._windows_arm64.zip`, each holding `jenktui.exe`. This downloads the build for your processor, checks it against the release checksums, and installs it for your user (no administrator rights needed). Set `$v` to the version on the [Releases page](https://github.com/dursunkoc/jenktui/releases):

```powershell
$v = "0.1.4"
$arch = if ($env:PROCESSOR_ARCHITECTURE -eq "ARM64") { "arm64" } else { "amd64" }
$zip = "jenktui_${v}_windows_$arch.zip"
$base = "https://github.com/dursunkoc/jenktui/releases/download/v$v"
Invoke-WebRequest "$base/$zip" -OutFile $zip
Invoke-WebRequest "$base/checksums.txt" -OutFile checksums.txt

# The two lines below must show the same hash.
(Get-FileHash $zip -Algorithm SHA256).Hash.ToLower()
Select-String -Path checksums.txt -Pattern $zip

$dir = "$env:LOCALAPPDATA\Programs\jenktui"
Expand-Archive $zip -DestinationPath $dir -Force
[Environment]::SetEnvironmentVariable("Path", [Environment]::GetEnvironmentVariable("Path", "User") + ";$dir", "User")
```

Open a new terminal (the `PATH` change only applies to new ones) and run `jenktui --version`. To upgrade, repeat with the new version; the zip is unpacked over the old `jenktui.exe`, and `PATH` is already set, so skip the last line (it would add the folder twice).

Notes for Windows:

- Use [Windows Terminal](https://aka.ms/terminal) or another modern terminal; the old `cmd.exe` console window renders the box drawing and colours poorly.
- The build is not code-signed, so SmartScreen may warn the first time. Choose **More info**, then **Run anyway**, or unblock the file first with `Unblock-File "$dir\jenktui.exe"`.
- The config lives in `%USERPROFILE%\.config\jenktui\` (`config.toml` and `collections.toml`), or in the folder named by the `JENKTUI_CONFIG_DIR` environment variable. See [Configuration](Configuration).
- `go install github.com/dursunkoc/jenktui@latest` also works if you have Go.

**Download by hand (macOS, Linux)**

Open the [Releases page](https://github.com/dursunkoc/jenktui/releases), download the archive for your system (Intel or ARM), unpack it, and put the `jenktui` file somewhere on your `PATH` (on Windows, follow the PowerShell steps above). On macOS a file downloaded in a browser is quarantined, so run `xattr -d com.apple.quarantine jenktui` once.

Check any of these with `jenktui --version`.

**With Go**

```sh
go install github.com/dursunkoc/jenktui@latest
```

Or build from a checkout:

```sh
git clone https://github.com/dursunkoc/jenktui.git
cd jenktui
go build -o jenktui .
```

## Create a Jenkins API token

jenktui logs in with your username and either your password or an API token. A token is recommended: it can be revoked on its own and does not expose your password.

1. In Jenkins, open your user menu (top right) and choose **Configure**.
2. Under **API Token**, choose **Add new Token**, give it a name such as `jenktui`, and generate it.
3. Copy the token. Jenkins shows it only once.

## Log in without typing the token

By default jenktui asks for the token on every start. To skip that, keep the token in a store you already use and tell jenktui how to read it with `token_command` in `config.toml`. jenktui runs the command at start-up, keeps its output in memory only and never writes the token anywhere.

- With `username` and `token_command` both set, the splash says `reading the token...` and logs you in; the login screen does not appear.
- With only `token_command`, the login screen asks for the username. Leave the token field empty (it says `leave empty to use token_command`) and press `Enter` to run the command. A token you type is used as typed.
- If the command fails or Jenkins rejects its token, the login screen opens with the reason. Press `Enter` on the empty token field to try again.

The command gets the terminal while it runs, so a tool that asks for a passphrase or an unlock (`op`, `bw`, `pass`, a locked keyring or vault) can prompt you as in a shell. It may run for 2 minutes. Its output must be one line.

### Save the token once

jenktui never writes to any store: save the token once with the store's own tool. Each command below prompts for the token, so it never lands in your shell history. Never put the token on the command line.

**macOS, Keychain** (built in). `-w` last, with no value, makes `security` prompt; add `-U` to replace a saved one:

```sh
security add-generic-password -s jenkins -a <username> -w
```

```toml
token_command = ["security", "find-generic-password", "-s", "jenkins", "-a", "<username>", "-w"]
```

The first read may show a Keychain dialog; **Always Allow** stops it. Remove the token with `security delete-generic-password -s jenkins -a <username>`.

**Linux desktop, Secret Service** (GNOME Keyring, KWallet). `secret-tool` is in `libsecret-tools` on Debian and Ubuntu, `libsecret` on Fedora and Arch:

```sh
secret-tool store --label="Jenkins token" service jenkins
```

```toml
token_command = ["secret-tool", "lookup", "service", "jenkins"]
```

Remove it with `secret-tool clear service jenkins`.

**Linux without a desktop** (a server, WSL, a container) has no Secret Service. Use `pass`:

```sh
pass insert jenkins/token
```

```toml
token_command = ["pass", "show", "jenkins/token"]
```

**Windows, SecretManagement** (Microsoft's PowerShell modules). Windows has no built-in command that prints a saved secret (`cmdkey` saves one but cannot read it back). Once, in PowerShell:

```powershell
Install-Module Microsoft.PowerShell.SecretManagement, Microsoft.PowerShell.SecretStore -Scope CurrentUser
Register-SecretVault -Name local -ModuleName Microsoft.PowerShell.SecretStore -DefaultVault
Set-Secret -Name jenkins
```

```toml
token_command = ["pwsh", "-NoProfile", "-Command", "Get-Secret jenkins -AsPlainText"]
```

Use `powershell` instead of `pwsh` for Windows PowerShell 5.1. The vault asks for its own password while it is locked, and `Get-Secret` prompts for it in the terminal. To drop that password, run `Set-SecretStoreConfiguration -Authentication None`; the vault is then protected only by your Windows account. Remove the token with `Remove-Secret jenkins`.

**Any platform, a password manager.** Save the token with the manager's own tool, then read it back:

| Manager | `token_command` |
|---|---|
| 1Password CLI | `["op", "read", "op://Work/Jenkins/token"]` |
| Bitwarden CLI | `["bw", "get", "password", "jenkins"]` |

There is no `JENKTUI_TOKEN` environment variable, on purpose: a variable leaks into shell history, dotfiles and every child process. If you want one anyway, say so in `token_command`: `"printenv JENKINS_TOKEN"` on macOS and Linux, `["pwsh", "-NoProfile", "-Command", "$env:JENKINS_TOKEN"]` on Windows.

## First run

Run `jenktui`.

1. **Splash:** an animated logo while jenktui reads its config and checks that Jenkins is reachable. Any key skips the animation but not the check.
2. **Setup (only if there is no config file):** enter your Jenkins URL, for example `https://jenkins.example.com`, and optionally a parent job, a folder path such as `team/app`. Leave the parent job empty to use the Jenkins root. jenktui writes `~/.config/jenktui/config.toml` for you.
3. **Login:** enter your username and your password or API token. It is masked and kept in memory only; a note at the bottom of the login screen says so. With `token_command` set, the token is read for you (see [above](#log-in-without-typing-the-token)). Tick **Remember me** (space) to save your username in `config.toml`; the box is then locked, and deleting the `username` line forgets it.
4. **Menu:** choose **Collections**, **Job Catalog**, **Overview** (one line per Collection with its failed, running and queued counts) or **Presets** (your saved sets of parameter values, which you can open, edit and trigger).

You can also write the config file by hand. See [Configuration](Configuration).

To skip the menu, name a Collection: `jenktui nightly` opens that Collection's Run Monitor right after you log in, skipping the menu. Press `Ctrl+P` on any screen after login to jump to a Collection or a job.

## Your first Collection

1. Choose **Collections**, then press `N` to create a folder.
2. Type a name and press `Enter`. The folder starts empty.
3. Press `e` to add jobs. In the picker, press `/` to filter, `↓` to move into the list, and `Space` to tick the jobs you want. Press `Enter` to save.
4. Press `→` to open the folder in place, or `Enter` to go into it (`Esc` steps back out). Press `t` to trigger the ticked jobs (or the highlighted one) and `m` to open its Run Monitor. Press `n` on a folder to add a sub-folder inside it.

More in [Collections and the Run Monitor](Collections-and-the-Run-Monitor).

## Internal certificate authority

jenktui verifies TLS strictly. If your Jenkins uses an internal CA, point jenktui at the CA certificate:

```toml
ca_cert = "/path/to/ca.pem"
```

`insecure_skip_verify = true` turns verification off. Use it only as a last resort, because it removes protection against someone impersonating your Jenkins server.

## Where files live

| File | Purpose |
|---|---|
| `~/.config/jenktui/config.toml` | Settings you edit (the app also saves Branch Filter patterns here) |
| `~/.config/jenktui/collections.toml` | Your Collections, managed by the app |

Set the `JENKTUI_CONFIG_DIR` environment variable to use a different directory.
