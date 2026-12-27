# Unraid templates by TS-LU

## EventLetter

[EventLetter](https://eventletter.org) sends newsletters and event invitations and collects the replies.

1. Install a **PostgreSQL 17** app from Community Apps and create an empty database with its own user for EventLetter.
2. Create a secret key in the Unraid terminal: `openssl rand -hex 64`
3. Install **EventLetter** and fill in the fields. Sign in with the administrator email and password.

Back up both the database and the uploads folder, and keep the secret key with the backup.

Use a reverse proxy with HTTPS before you open EventLetter to the internet. Then set the address scheme to `https` and the address port to `443`.

Questions: [GitHub issues](https://github.com/TS-LU/eventletter/issues). Full documentation: [installation guide](https://github.com/TS-LU/eventletter/blob/main/docs/installation.md).

The template installs a fixed EventLetter version (currently 0.10.0). To update, change the version at the end of the repository field.
