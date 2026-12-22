# Server-side WordPress access with Plink

The established server workflow for this project uses PuTTY Plink in batch mode. A local script reads the server address, account, port and password from a user-local credential file, then invokes Plink directly. The server password is never typed at a PowerShell prompt.

## Successful connection flow

1. Read the connection fields from the local credential file. Keep the file outside the repository and out of version control.
2. Invoke Plink with the verified host, account and SSH port. The successful batch form is:

```powershell
& "C:\Program Files\PuTTY\plink.exe" -ssh -batch -pw $password -P $port "$user@$host" "whoami; hostname"
```

3. Confirm the returned account and hostname match the intended server.
4. Run a harmless WordPress installation check before any task command:

```sh
cd /path/to/wordpress
php /path/to/wp --allow-root --skip-plugins --skip-themes core is-installed
```

5. Use the verified site directory and WP-CLI executable for the requested read or maintenance operation. Re-read affected records and verify the result.

The successful CozyAmy check returned the expected root account, the RackNerd hostname, and a confirmed WordPress installation. The server's local WP-CLI and PHP executable paths were verified before use.

## Credential handling

Plink's `-pw` option puts the password in the child process command line. Process-monitoring tools may expose it while the command runs. Keep the credential file local, restrict access to it, do not print the password, and do not commit the file or generated command output. For repeated or unattended access, prefer a dedicated SSH key in Pageant or ssh-agent and a least-privileged server account when the server supports that setup.

Never paste the password into a PowerShell prompt. A password typed after `PS ...>` is treated as a command. In a password-prompt SSH session, PuTTY/Plink does not echo entered characters.

## Host-key verification

Use the established trusted PuTTY/Plink host key. On a first connection, verify the presented fingerprint against a trusted provider console or administrator record before accepting it. Stop and investigate if a previously trusted key changes. Do not use options that disable host-key checking.

## Recovery

If authentication fails, verify the local credential fields, account, host, port and keyboard layout. Do not retry repeatedly after repeated failures. If the connection is successful but a remote command times out, first check the process and command output on the server before rerunning a write operation.

