# Git and GitHub Configuration on Ubuntu

This guide documents the Git and SSH setup successfully used on an Ubuntu 26.04.1 LTS development workstation alongside Windows 11.

## 1. Install Git

```bash
sudo apt update
sudo apt install -y git openssh-client
git --version
```

## 2. Configure Git

Replace the example name and email with your own GitHub commit identity. You can use the private commit email provided in GitHub settings.

```bash
git config --global user.name "Your Name"
git config --global user.email "YOUR_GITHUB_EMAIL"
git config --global init.defaultBranch main
git config --global core.autocrlf input
git config --global core.editor nano
git config --global --list
```

`core.autocrlf input` normalizes CRLF to LF when committing text files, subject to repository attributes. It does not convert LF to CRLF on checkout. The default branch setting applies to newly initialized repositories.

## 3. Generate an SSH key

Check for existing keys first:

```bash
ls -al ~/.ssh
```

If no key exists, generate an Ed25519 key:

```bash
ssh-keygen -t ed25519 -C "YOUR_GITHUB_EMAIL"
```

Accept the default path (`~/.ssh/id_ed25519`) and set a secure passphrase. Do not overwrite an existing key unintentionally.

```bash
ls -al ~/.ssh
```

| File | Purpose |
| --- | --- |
| `id_ed25519` | Private key — never share or commit it |
| `id_ed25519.pub` | Public key — add this to GitHub |

## 4. Configure the SSH agent

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
ssh-add -l
```

Enter your passphrase when prompted. The agent may need to be started or the key loaded again in a new login session.

## 5. Add the public key to GitHub

```bash
cat ~/.ssh/id_ed25519.pub
```

1. Copy the entire public key.
2. Open [GitHub SSH and GPG keys](https://github.com/settings/keys).
3. Select **New SSH key**.
4. Enter a descriptive title, such as `Lenovo Ubuntu Development Workstation`.
5. Select **Authentication Key**.
6. Paste the public key and select **Add SSH key**.

## 6. Verify SSH authentication

```bash
ssh -T git@github.com
```

On the first connection, compare the displayed host fingerprint with [GitHub's official SSH fingerprints](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints). Accept the host only if it matches.

Expected response:

```text
Hi YOUR_GITHUB_USERNAME! You've successfully authenticated, but GitHub does not provide shell access.
```

This confirms authentication; GitHub does not offer an interactive shell. This test can return exit status 1 even when authentication succeeds.

## 7. Clone a repository

Create a repository on GitHub, then select **Code > SSH** and copy its clone URL.

```bash
mkdir -p ~/development
cd ~/development
git clone git@github.com:YOUR_USERNAME/linux-development-workstation.git
cd linux-development-workstation
git status
git remote -v
```

Replace `YOUR_USERNAME` and the repository name as necessary. Confirm that the remote uses SSH.

## 8. Security best practices

- Never publish private SSH keys, passphrases, tokens or `.env` secrets.
- Use a passphrase-protected SSH key.
- Verify unfamiliar SSH host fingerprints before accepting them.
- Revoke lost or compromised keys in GitHub settings.
- Use separate keys for different devices where practical.

## References

- [Git documentation](https://git-scm.com/doc)
- [GitHub: Connecting with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

## Verification status

Git configuration, SSH key generation, GitHub key registration, SSH authentication and repository cloning were confirmed completed during the workstation setup. Exact Git version, fingerprints and account details are intentionally not recorded.
