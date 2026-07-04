# Fix Git HTTPS Hanging on Armbian / Orange Pi by Using GitHub SSH

## Problem

On an Orange Pi Zero 3 running Armbian/Debian Bookworm, Git HTTPS connections to GitHub may freeze after connecting:

```text
Connected to github.com (...) port 443
found certificates in /etc/ssl/certs
GnuTLS ciphers: ...
ALPN: offers h2,http/1.1
```

Regular `curl` may still work because it uses OpenSSL:

```bash
curl --version
```

Example:

```text
libcurl/... OpenSSL/...
```

However, Git may use GnuTLS:

```bash
ldd "$(git --exec-path)/git-remote-https" | grep -E 'curl|gnutls|ssl'
```

Example:

```text
libcurl-gnutls.so.4
libgnutls.so.30
```

In this case, Git connects to GitHub over TCP but the GnuTLS handshake may hang.

---

## Confirm the problem

Test HTTPS using OpenSSL-based curl:

```bash
curl -4 -Iv --connect-timeout 15 https://github.com/
```

Test Git with detailed logging:

```bash
rm -rf ~/test-small

timeout 45s env \
GIT_CONFIG_GLOBAL=/dev/null \
GIT_TRACE=1 \
GIT_TRACE_CURL=1 \
GIT_CURL_VERBOSE=1 \
git clone --depth=1 \
https://github.com/octocat/Hello-World.git ~/test-small
```

Check Git’s HTTPS libraries:

```bash
ldd "$(git --exec-path)/git-remote-https" | grep -E 'curl|gnutls|ssl'
```

Test GnuTLS directly:

```bash
sudo apt update
sudo apt install gnutls-bin
```

```bash
timeout 30s gnutls-cli -p 443 github.com
```

Test with TLS 1.3 disabled:

```bash
timeout 30s gnutls-cli \
  --priority='NORMAL:-VERS-TLS1.3' \
  -p 443 github.com
```

If the TLS 1.2 handshake completes but Git HTTPS still hangs, Git over SSH can be used as a reliable workaround.

---

# Solution: Use GitHub SSH Authentication

## 1. Generate an SSH authentication key

Run:

```bash
ssh-keygen -t ed25519 -C "orange-pi-klipper"
```

Press Enter to accept the default path:

```text
/home/klipper/.ssh/id_ed25519
```

The generated files are:

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

Never share the private key:

```text
~/.ssh/id_ed25519
```

Only copy the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

---

## 2. Add the public key to GitHub

In GitHub, open:

```text
Settings
→ SSH and GPG keys
→ New SSH key
```

Choose:

```text
Key type: Authentication Key
```

Paste the complete output from:

```bash
cat ~/.ssh/id_ed25519.pub
```

A signing key is for signing commits and tags. An authentication key is required for cloning, pulling, and pushing over SSH.

---

## 3. Test GitHub SSH access

Run:

```bash
ssh -T git@github.com
```

On the first connection, SSH may ask:

```text
Are you sure you want to continue connecting?
```

Type:

```text
yes
```

A successful result should look similar to:

```text
Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.
```

---

## 4. Clone repositories over SSH

Instead of:

```bash
git clone https://github.com/Klipper3d/klipper.git
```

Use:

```bash
git clone git@github.com:Klipper3d/klipper.git
```

Example test:

```bash
rm -rf ~/test-small

git clone \
git@github.com:octocat/Hello-World.git \
~/test-small
```

---

# Automatically Convert GitHub HTTPS URLs to SSH

Many scripts, installers, and update managers use HTTPS GitHub URLs. Git can automatically rewrite them to SSH.

Run:

```bash
git config --global \
url."git@github.com:".insteadOf \
"https://github.com/"
```

After this command, Git automatically converts:

```text
https://github.com/OWNER/REPOSITORY.git
```

to:

```text
git@github.com:OWNER/REPOSITORY.git
```

Verify the setting:

```bash
git config --global --get-regexp '^url\.'
```

Expected output:

```text
url.git@github.com:.insteadof https://github.com/
```

Test it using an HTTPS URL:

```bash
rm -rf ~/test-small

git clone \
https://github.com/octocat/Hello-World.git \
~/test-small
```

Git should internally use SSH.

---

# Use GitHub SSH Through Port 443

Some internet providers, routers, or firewalls block SSH port 22. GitHub also supports SSH through port 443.

Create the SSH configuration directory:

```bash
mkdir -p ~/.ssh
```

Open the SSH configuration file:

```bash
nano ~/.ssh/config
```

Add:

```sshconfig
Host github.com
    HostName ssh.github.com
    Port 443
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

Save the file and set safe permissions:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

Test again:

```bash
ssh -T git@github.com
```

Show which host and port SSH will use:

```bash
ssh -G git@github.com | grep -E '^(hostname|port|user|identityfile)'
```

Expected values should include:

```text
hostname ssh.github.com
port 443
user git
```

---

# Change an Existing Repository from HTTPS to SSH

Enter the repository:

```bash
cd ~/klipper
```

Check its current remote:

```bash
git remote -v
```

Change the remote to SSH:

```bash
git remote set-url origin \
git@github.com:Klipper3d/klipper.git
```

Verify:

```bash
git remote -v
```

Test:

```bash
git fetch origin
```

---

# Remove Old Git HTTP Troubleshooting Settings

Old troubleshooting settings may cause Git to wait indefinitely or hide the original error.

Remove them:

```bash
git config --global --unset-all http.version 2>/dev/null || true
git config --global --unset-all http.lowSpeedLimit 2>/dev/null || true
git config --global --unset-all http.lowSpeedTime 2>/dev/null || true
git config --global --unset-all http.postBuffer 2>/dev/null || true
git config --global --unset-all http.sslVersion 2>/dev/null || true
git config --global --unset-all http.sslCipherList 2>/dev/null || true
git config --global --unset-all http.sslVerify 2>/dev/null || true
git config --global --unset-all http.sslBackend 2>/dev/null || true
```

Certificate verification remains enabled by default after removing `http.sslVerify`.

Inspect the remaining configuration:

```bash
git config --show-origin --show-scope --list
```

Show only HTTP-related settings:

```bash
git config --show-origin --show-scope \
--get-regexp '^(http|https)\.' \
2>/dev/null || echo "No custom Git HTTP settings"
```

---

# Remove the Automatic HTTPS-to-SSH Rewrite

To restore normal HTTPS behavior:

```bash
git config --global --unset-all \
url."git@github.com:".insteadOf
```

Verify:

```bash
git config --global --get-regexp '^url\.' \
|| echo "No Git URL rewrites configured"
```

---

# Important Security Notes

Do not disable TLS certificate verification:

```bash
git config --global http.sslVerify false
```

Do not share this private key:

```text
~/.ssh/id_ed25519
```

Only share or upload the public key:

```text
~/.ssh/id_ed25519.pub
```

The SSH key must be added to GitHub as an:

```text
Authentication Key
```

not a signing key.

---

# Summary

The system showed the following behavior:

```text
curl with OpenSSL       → HTTPS worked
Git with GnuTLS         → TLS handshake froze
GnuTLS with TLS 1.2     → handshake completed
Git HTTPS               → still froze
GitHub SSH              → worked
```

The practical workaround was:

```bash
ssh-keygen -t ed25519 -C "orange-pi-klipper"
```

Then configure GitHub SSH access and optionally rewrite all GitHub HTTPS URLs:

```bash
git config --global \
url."git@github.com:".insteadOf \
"https://github.com/"
```

This allows tools that use GitHub HTTPS clone URLs to transparently use SSH instead.
