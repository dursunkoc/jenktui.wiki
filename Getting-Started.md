# Getting Started

## Install

**Download a release (no Go needed).** Open the [Releases page](https://github.com/dursunkoc/jenktui/releases), download the archive for your system (macOS, Linux or Windows, Intel or ARM), unpack it, and put the `jenktui` file somewhere on your `PATH`. Check it works with `jenktui --version`.

**Or install with Go:**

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

jenktui logs in with your username and an API token, not your password.

1. In Jenkins, open your user menu (top right) and choose **Configure**.
2. Under **API Token**, choose **Add new Token**, give it a name such as `jenktui`, and generate it.
3. Copy the token. Jenkins shows it only once.

## First run

Run `jenktui`.

1. **Splash:** an animated logo while jenktui reads its config and checks that Jenkins is reachable. Any key skips the animation but not the check.
2. **Setup (only if there is no config file):** enter your Jenkins URL, for example `https://jenkins.example.com`, and optionally a parent job, a folder path such as `team/app`. Leave the parent job empty to use the Jenkins root. jenktui writes `~/.config/jenktui/config.toml` for you.
3. **Login:** enter your username and paste the API token. The token is masked and kept in memory only.
4. **Menu:** choose **Collections** or **Job Catalog**.

You can also write the config file by hand. See [Configuration](Configuration).

## Your first Collection

1. Choose **Collections**, then press `n` to create one.
2. Type a name and press `Enter`.
3. In the picker, press `/` to filter, `↓` to move into the list, and `Space` to tick the jobs you want. Press `Enter` to save.
4. Open the Collection with `Enter`. Press `t` to trigger the ticked jobs (or the highlighted one) and `m` to open its Run Monitor.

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
