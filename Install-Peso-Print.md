# Token-Only Installation (No Git Clone)

This guide bootstraps a Raspberry Pi deployment using only a GitHub Access
Token — no `git clone` required. The deploy pipeline itself never clones:
`peso-print-deploy` talks to the GitHub Releases API with `curl`, downloads the
`peso-print-hosting-vX.Y.Z.tar.gz` asset plus its `.sha256` checksum, verifies
it, and installs it. Only the one-time bootstrap files (deploy script, config,
env template, systemd units) normally come from a checkout; this guide fetches
them through the GitHub Contents API instead.

Complete the OS, Node.js, libgpiod, CUPS, and LibreOffice prerequisites from
[README.md](./README.md) first. This guide covers only the clone-free
bootstrap and first deployment.

## 1. Create the token

For a private repository, create a fine-grained GitHub token with read-only
**Contents** access to this repository. That single permission covers both the
Contents API (bootstrap files) and release-asset downloads. Public
repositories do not need a token; skip to step 3 and omit the
`Authorization` header.

## 2. Install the token as a root-only file

```sh
sudo install -d -o root -g root -m 0750 /etc/peso-print-hosting
sudo install -o root -g root -m 0600 /dev/null /etc/peso-print-hosting/github-token
sudoedit /etc/peso-print-hosting/github-token   # paste the PAT, single line
```

The deploy script reads this file itself (default `GITHUB_TOKEN_FILE=/etc/peso-print-hosting/github-token`)
and requires it to be root-owned with mode 0600. Never export the token into
the app environment or `app.env`, and never commit it.

## 3. Fetch the bootstrap files with curl

```sh
REPO=itsmarawi/peso-print-hosting
TOKEN=$(sudo cat /etc/peso-print-hosting/github-token)

fetch() {
  curl -fsSL \
    -H "Authorization: Bearer $TOKEN" \
    -H "Accept: application/vnd.github.raw+json" \
    -H "X-GitHub-Api-Version: 2022-11-28" \
    "https://api.github.com/repos/$REPO/contents/$1?ref=main" -o "$2"
}

fetch deploy/peso-print-deploy.sh               peso-print-deploy.sh
fetch deploy/deploy.conf.example                deploy.conf.example
fetch .env.example                              app.env.example
fetch deploy/systemd/peso-print-hosting.service peso-print-hosting.service
fetch deploy/systemd/peso-print-updater.service peso-print-updater.service
fetch deploy/systemd/peso-print-updater.timer   peso-print-updater.timer
fetch deploy/peso-print-network-setup.sh        peso-print-network-setup.sh   # optional, hotspot setup
```

Pin `?ref=` to a release tag (for example `?ref=v1.2.3`) instead of `main` so
the bootstrap files match the release you deploy.

## 4. Create the service account and install the files

Create the dedicated account and directories as in
[README.md](./README.md), then install the fetched files to the same
destinations the README prescribes:

```sh
sudo groupadd --system peso-print
sudo useradd --system --gid peso-print --create-home --home-dir /opt/peso-print-hosting --shell /usr/sbin/nologin peso-print
sudo install -d -o root -g peso-print -m 0750 /etc/peso-print-hosting
sudo chown root:peso-print /opt/peso-print-hosting
sudo chmod 0750 /opt/peso-print-hosting
sudo install -d -o root -g peso-print -m 0750 /opt/peso-print-hosting/shared

sudo install -m 0600 deploy.conf.example /etc/peso-print-hosting/deploy.conf
sudo install -m 0755 peso-print-deploy.sh /usr/local/sbin/peso-print-deploy
sudo install -m 0640 -o root -g peso-print app.env.example /opt/peso-print-hosting/shared/app.env
sudo install -m 0644 peso-print-hosting.service peso-print-updater.service peso-print-updater.timer /etc/systemd/system/
sudo systemctl daemon-reload
```

Edit `/etc/peso-print-hosting/deploy.conf` if paths, service identity,
repository, or health URL differ, and set production values in
`/opt/peso-print-hosting/shared/app.env` per [README.md](./README.md).

## 5. Deploy the first release

```sh
sudo /usr/local/sbin/peso-print-deploy pull latest
sudo systemctl enable --now peso-print-hosting.service
```

Enable automatic hourly pulls after confirming the first release works:

```sh
sudo systemctl enable --now peso-print-updater.timer
```

Scheduled pulls and manual `pull <tag>` use only the Releases API with the
same token file — still no clone.

## Offline alternative

Download the two release assets (`peso-print-hosting-vX.Y.Z.tar.gz` and its
`.sha256`) on another machine and install them through the same
checksum-verifying path:

```sh
sudo /usr/local/sbin/peso-print-deploy install \
  vX.Y.Z /path/to/peso-print-hosting-vX.Y.Z.tar.gz /path/to/peso-print-hosting-vX.Y.Z.tar.gz.sha256
```
