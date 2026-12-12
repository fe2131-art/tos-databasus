# databasus for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for databasus v3.79.0,
packaged unmodified from the official upstream Docker image.
Official site: https://databasus.com/
Help / documentation: https://databasus.com/
Source repository: https://github.com/fe2131-art/tos-databasus
Publisher: fe2131-art

## Package contents

The submitted package (`databasus-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `databasus-fe2131art.lang`, `databasus-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-databasus#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-databasus (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: anonymous usage telemetry is disabled in this package (IS_DISABLE_ANONYMOUS_TELEMETRY=true; upstream enables it by default). The web UI asks the GitHub API from your browser for the latest Databasus release and star count. Otherwise Databasus connects only where you tell it to: the databases you back up, the storages you choose (S3, Azure Blob, FTP/SFTP and similar, which receive the encrypted backup files and a copy of the Databasus metadata), and the notifiers you configure (email, Telegram, Slack, Discord, Teams, Mattermost or webhooks, which receive backup status messages). Accounts, settings, the master key, local backups and logs stay in the app data folder only. Root-start exemption: the upstream entrypoint must start as root to fix ownership of the data folder, then re-executes itself through gosu as the unprivileged databasus user (uid/gid 999, or the mounted folder owner); both the app and its embedded PostgreSQL run as that user, never as root (verified live)

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: anonymous usage telemetry is disabled in this package (IS_DISABLE_ANONYMOUS_TELEMETRY=true; upstream enables it by default). The web UI asks the GitHub API from your browser for the latest Databasus release and star count. Otherwise Databasus connects only where you tell it to: the databases you back up, the storages you choose (S3, Azure Blob, FTP/SFTP and similar, which receive the encrypted backup files and a copy of the Databasus metadata), and the notifiers you configure (email, Telegram, Slack, Discord, Teams, Mattermost or webhooks, which receive backup status messages). Accounts, settings, the master key, local backups and logs stay in the app data folder only.
