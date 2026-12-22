# SSH access for server-side WordPress maintenance

Use this procedure only when the user has requested a server-side WordPress task. Keep the server connection separate from Git-host authentication.

## Interactive PuTTY connection

1. Confirm the server address, SSH port, and account from a user-provided connection profile.
2. Open PuTTY, enter the server address, select SSH, and set the configured port.
3. On first connection, compare the presented host-key fingerprint with a trusted provider console or administrator record. Stop if the fingerprint differs from a previously trusted value.
4. Enter the password only at PuTTY's password prompt. PuTTY does not echo password characters.
5. After login, run `whoami` and `hostname`. Confirm the expected account and machine before inspecting WordPress.

## Interactive Plink connection

With PuTTY installed, start Plink in an interactive terminal:

```powershell
& "C:\Program Files\PuTTY\plink.exe" -ssh USER@HOST -P PORT
```

Verify the host key when PuTTY prompts, using a trusted fingerprint. Enter the password only at the SSH password prompt. A password typed after the PowerShell prompt has returned is a shell command, not SSH authentication.

## Reusable key-based connection

For routine automation, use a dedicated SSH key loaded into Pageant or ssh-agent. Keep the private key local and restrict its permissions. Configure the host, port, account, and identity in a user-local SSH config file or PuTTY saved session. Do not commit private keys, passwords, or user-specific connection profiles.

## WordPress-CLI checks

After login, confirm the WordPress installation directory and WP-CLI executable from the actual server. A common command shape is:

```sh
cd /path/to/wordpress
wp --allow-root --skip-plugins --skip-themes core is-installed
```

Use the server's installed PHP and WP-CLI paths. Avoid assuming that a proxied website IP is also its SSH address. Prefer read-only inventory and reference checks before content or media changes. Back up the exact records in scope. Use WordPress Trash for recoverable deletion, then verify the saved state and public result.

## Password-based automation

PuTTY's `-pw` option exposes the password in a process command line and may expose it through diagnostics or process monitoring. Do not put it in a script, shell history, environment dump, command arguments, or output. Use an interactive password prompt for manual sessions. For unattended work, configure key-based authentication with a least-privileged account and a trusted host key.

## Recovery

If login is rejected, do not paste the password at the PowerShell prompt. Check that the PuTTY session reached the password prompt, verify the account and keyboard layout, and retry only through the SSH prompt. Stop after repeated failures to avoid account lockouts.

