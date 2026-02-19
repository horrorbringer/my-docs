# Setting Up an SSH Key for GitHub (Work Account) – macOS

GitHub recommends **ed25519** keys in 2025–2026 (more secure, faster, smaller).

## Recommended One-Liner (custom filename for work)

```bash
ssh-keygen -t ed25519 -C "your.work.email@company.com" \
  -f ~/.ssh/id_ed25519_work
Then continue with:
Basheval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_work
pbcopy < ~/.ssh/id_ed25519_work.pub
Step-by-step

Open Terminal
(Optional) Check what keys you already haveBashls -al ~/.ssh
Generate the key (recommended – separate file for work)Bashssh-keygen -t ed25519 -C "your.work.email@company.com" \
  -f ~/.ssh/id_ed25519_work
Press Enter to accept default passphrase (or better: type a strong passphrase twice)
Or leave empty if you want no passphrase (less secure)

Start ssh-agent and add the keyBasheval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_work
Copy the public key to clipboardBashpbcopy < ~/.ssh/id_ed25519_work.pub
Add it to GitHub
Go to: https://github.com/settings/keys
Click New SSH key → Add SSH key
Title: MacBook – Work ed25519 (or any clear name)
Paste the key (⌘V)
Click Add SSH key

Test itBashssh -T git@github.comYou should see:textHi yourusername! You've successfully authenticated, but GitHub does not provide shell access.
