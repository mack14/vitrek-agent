# Vitrek Agent

Install the Vitrek agent on your Ubuntu VPS to see CPU, memory, disk and process readings in the [Vitrek dashboard](https://vitrek.org).

This repository distributes agent packages through [GitHub Releases](https://github.com/mack14/vitrek-agent/releases). The agent is built in a separate repository. Packages contain no customer credentials; each installation connects using a server-specific enrollment token.

## Install

The initial package targets Ubuntu 22.04/24.04 on AMD64 (x86_64) with systemd. ARM64 packages are not available yet. Docker containers are not supported.

1. Sign in to [Vitrek](https://vitrek.org), open **Servers**, and add your VPS. Its setup page shows the backend URL and a one-time enrollment token.
2. Download the `.deb` and `SHA256SUMS` from the same published release. Copy both files to your VPS using SSH. If no release is listed yet, the first package has not been published.
3. In the directory containing those files, verify the download:

   ```sh
   sha256sum --check SHA256SUMS
   ```

4. Install the package, substituting the downloaded filename:

   ```sh
   sudo apt install ./vitrek-agent_VERSION_amd64.deb
   sudo vitrek-agent-setup
   ```

5. Enter `https://vitrek.org` as the backend URL and paste the enrollment token at the hidden prompt. Return to the dashboard to check that the server reports **Online**.

No Vitrek CLI is required on your computer. The agent runs in the background and starts automatically after a reboot.

The setup helper preserves existing configuration and credentials. If an agent already reports to another backend, review and migrate that installation before enrolling it here. A package upgrade alone does not switch its backend.

## Check the service

```sh
systemctl is-active vitrek-agent.service
sudo journalctl -u vitrek-agent.service -n 30 --no-pager
```

An active service is only a local check. Fresh readings in the dashboard confirm communication with the backend. Enrollment tokens expire; generate another from the server setup page if needed. Keep tokens out of shell arguments, screenshots and support reports.

## Updates

Download a newer package and its matching checksum file, verify it, and install it with `sudo apt install ./DOWNLOADED_PACKAGE.deb`. Existing configuration and enrollment are preserved. Check the service and fresh dashboard readings afterward.

## Release verification

Each release includes the package, `SHA256SUMS`, and `build-info.json` identifying the source revision and build. Checksums detect corrupted downloads; they are not publisher signatures. This initial Debian distribution does not yet provide signed packages or a signed one-command installer.

CrowdSec protection is optional and is not enabled by normal installation. Installing the monitoring agent does not automatically change firewall rules or secure application code.
