# Two GitHub accounts on one machine

These steps are written for Git Bash on Windows.

**Accounts:**
- **N-Subramanya** (subbu123mysore@gmail.com) uses `~/.ssh/id_ed25519` and the host `github.com`.
- **subs007** (subs007n@gmail.com) uses `~/.ssh/id_ed25519_subs007` and the host `github-subs007`.

## 1. Check what's already set up
```bash
git remote -v                      # where the repo pushes
git config --list | grep user      # commit identity
ls ~/.ssh                          # existing keys
ssh -T git@github.com              # which account the default key logs in as
```

## 2. Create a separate SSH key for the second account
```bash
ssh-keygen -t ed25519 -C "subs007n@gmail.com" -f ~/.ssh/id_ed25519_subs007 -N ""
```
`-N ""` creates the key without a passphrase. Leave it out if you want one.

## 3. Create `~/.ssh/config` with one host name per account
```
# Account 1: N-Subramanya (default)
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519
  IdentitiesOnly yes

# Account 2: subs007
Host github-subs007
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_subs007
  IdentitiesOnly yes
```
`IdentitiesOnly yes` makes SSH use only the key listed for that host. Without it, SSH may try the wrong key and log you in as the wrong account.

## 4. Add the public key to the subs007 account on GitHub
```bash
cat ~/.ssh/id_ed25519_subs007.pub
```
1. Copy the output.
2. Sign in to GitHub as **subs007**.
3. Go to **Settings → SSH and GPG keys → New SSH key**, paste it and save.

## 5. Test both accounts
```bash
ssh -T git@github.com          # → Hi N-Subramanya!
ssh -T git@github-subs007      # → Hi subs007!
```

## 6. Point the repo at the right account

git remote get-url --push origin

```bash
cd GitHub-Actions-Basics-To-Production
git remote set-url origin git@github-subs007:subs007/GitHub-Actions-Basics-To-Production.git
git config user.name  "subs007"
git config user.email "subs007n@gmail.com"
```

## 7. Push
Create the empty repo on GitHub under subs007 first if it doesn't exist yet.
```bash
git push -u origin main
```

## Starting new repos later

| Account | Clone with | Then run inside the repo |
|---|---|---|
| N-Subramanya | `git clone git@github.com:N-Subramanya/<repo>.git` | `git config user.email subbu123mysore@gmail.com` |
| subs007 | `git clone git@github-subs007:subs007/<repo>.git` | `git config user.email subs007n@gmail.com` |

The only difference is the host part of the URL: `github.com` for N-Subramanya, `github-subs007` for subs007.

## Optional: `gh` CLI for both accounts
```bash
gh auth login              # log in to the second account
gh auth switch             # switch between logged-in accounts
```
