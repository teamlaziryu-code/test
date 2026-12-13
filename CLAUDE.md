# Two GitHub accounts on Krish's Windows PC

Krish has two GitHub accounts and one PC (Windows, PowerShell). Each account has its own SSH key and its own SSH host alias. Always pick the alias that matches the account the repo belongs to.

## Accounts

| Purpose | GitHub username | SSH host alias | Key file (in C:\Users\krish\.ssh) | Commit name | Commit email |
|---|---|---|---|---|---|
| Personal | krishkumarravidas | github-personal | id_personal | Krish Kumar Ravidas | ask Krish (his personal email) |
| Laziryu Games studio | teamlaziryu-code | github-laziryu | id_laziryu | Laziryu Games | teamlaziryu@gmail.com |

The file C:\Users\krish\.ssh\config already defines both aliases (HostName github.com, User git, IdentityFile for the matching key, IdentitiesOnly yes). Both aliases were tested and answer "Hi <username>!".

## Rules

1. Never use a plain `github.com` remote URL. Always use the alias form:
   - Laziryu: `git@github-laziryu:teamlaziryu-code/REPO.git`
   - Personal: `git@github-personal:krishkumarravidas/REPO.git`
2. Set the commit name and email per repo (inside the repo folder). Never use `--global`, because that would put one identity on every repo.
3. If Krish does not say which account a project belongs to, ask. Studio and Laziryu Games projects go to teamlaziryu-code. His personal and college projects go to krishkumarravidas.
4. Never read, print, copy, or upload private key files (id_personal, id_laziryu). Only the .pub files are ever shared, and only by Krish pasting them into GitHub.
5. Replace every placeholder (REPO, REPO-NAME) with a real repo name before running a command. A past mistake: `REPO-NAME` was left in a remote URL, so `origin` pointed to a repo that did not exist.

## Set up a project folder (Laziryu example)

Run inside the project folder:

```
git init
git config user.name "Laziryu Games"
git config user.email "teamlaziryu@gmail.com"
git remote add origin git@github-laziryu:teamlaziryu-code/REPO.git
git branch -M main
```

If `git remote add` says "remote origin already exists", run `git remote set-url origin <address>` instead, then check with `git remote -v`.

## Push

```
git add .
git commit -m "message"
git push -u origin main
```

Use `-u origin main` on the first push, because otherwise Git says the branch has no upstream. Later pushes can use plain `git push`.

## Check which account a repo uses

```
git remote -v
git config user.name
git config user.email
ssh -T git@github-laziryu
ssh -T git@github-personal
```

The two `ssh -T` lines should answer "Hi teamlaziryu-code!" and "Hi krishkumarravidas!". The line "GitHub does not provide shell access" is normal and means success.

## Troubleshooting

- `Permission denied (publickey)`: the key for that alias is not added to the matching GitHub account (Settings, SSH and GPG keys), or the remote URL does not use the alias.
- `Repository not found`: wrong repo name, wrong account, or the repo was not created on GitHub yet.
- Push rejected because the remote has files: the GitHub repo was not empty (it was made with a README). Run `git pull --rebase origin main`, then push.
- Commits do not show on the right GitHub profile: the commit email is not a verified email on that account. Check `git config user.email` in the repo.

## Unreal Engine projects

Before the first `git add .` in a UE5 project:
- Add a `.gitignore` that skips Binaries, Intermediate, Saved, DerivedDataCache, and .vs.
- Run `git lfs install` and track large asset types (for example *.uasset, *.umap) so the push does not fail on size.

## Style when helping Krish

- Give commands he can paste into PowerShell, one small step at a time.
- Say which folder to be in before commands that depend on it.
- Keep explanations short and in simple English.
