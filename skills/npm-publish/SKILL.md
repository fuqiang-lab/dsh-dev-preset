---
name: npm-publish
description: "Publish a JavaScript/TypeScript package to the npm registry reliably. Triggers include: any request to publish, release, ship, or version a package on npm; E403 / ENEEDAUTH / 2FA errors during publish; 'npm publish' succeeded but the version is not on the registry; a package name that is already taken or occupied by a placeholder; deciding what to put in `files`; setting up tokens, registry, or `publishConfig`. Do NOT use for publishing to a private non-npm registry (Verdaccio/Artifactory) with custom auth flows, for publishing container images, or for deploying apps to hosting platforms."
---

# Publish a package to npm

Order matters. Every step below exists because skipping it produced a real failure.

## 0. Non-negotiables

- **Never trust `npm publish` output as proof.** `+ pkg@1.0.0` prints even when the publish later fails or the metadata has not landed. Always verify against the registry (Step 5). This is the single most common false-positive.
- **A published version is immutable.** You cannot overwrite it. Any change after publish — including metadata like `repository` — requires a new version.
- **`npm publish` is irreversible in effect.** Before running it, confirm the user actually wants the package public and has the right to publish everything included.

## 1. Inspect before changing

Read `package.json` and answer these before editing anything:

| Question | Why it blocks publish |
|---|---|
| Is `private: true` set? | Silently makes publish impossible. Remove it deliberately. |
| Is `name` a real, publishable name? | `@local/*`, `@yourname/*`, or any placeholder scope cannot publish. |
| Is the name already taken? | See Step 3. |
| Is `license` declared? | npm warns; a missing license is a legal gap for third-party content. |
| Are there bundled third-party files? | They need their own `NOTICE`/`LICENSE` retained and shipped. |

## 2. Curate the tarball

Use a `files` allowlist rather than a blocklist. A blocklist silently ships whatever is new in the tree.

```json
"files": ["dist/", "src/", "README.md", "LICENSE"]
```

Then **actually look at what would ship**:

```powershell
npm pack --dry-run --json | ConvertFrom-Json | ForEach-Object { $_.files } |
  Sort-Object size -Descending | Select-Object -First 10 @{n='KB';e={[math]::Round($_.size/1KB,1)}},path
```

Check the file count, the largest files, and the top-level directories. Anything unexpected (`.env`, test fixtures, a stray `node_modules`, a 30 MB data file) is a stop sign.

Note: `README.md` and `LICENSE` are always included regardless of `files`.

## 3. Check name availability against the right registry

The check must hit the registry you will publish to. A 404 means free; a 200 means already occupied by you or someone else.

```powershell
npm view <name> versions --registry=https://registry.npmjs.org/
```

**Occupied by a placeholder is not the same as occupied by a stranger.** Before publishing over it, fetch the full metadata and check the owner:

```powershell
npm view <name> --json --registry=https://registry.npmjs.org/
```

Compare `maintainers` / `_npmUser` against the user's own account. If the owner is **not** the user, **stop and ask** before publishing anything into that name — publishing into a name you do not control may be impossible, and publishing into a name you think you control but someone else registered is a supply-chain problem worth surfacing immediately. Do not "just publish anyway and see".

## 4. Configure registry and auth

### `publishConfig` pins the destination

An ambient `~/.npmrc` pointing at a mirror is common. A read-only mirror (e.g. `registry.npmmirror.com`) **cannot publish**. Pin the real registry in the manifest so the intent survives teammate environments:

```json
"publishConfig": {
  "registry": "https://registry.npmjs.org/",
  "access": "public"
}
```

`access: public` is required for scoped packages to be publicly installable.

### Token

```powershell
npm whoami --registry=https://registry.npmjs.org/
```

Must print the expected account before going further. `ENEEDAUTH` means no token; check `~/.npmrc` for `//registry.npmjs.org/:_authToken=...`.

An account with 2FA enabled rejects a plain token with:

```
E403 ... Two-factor authentication or granular access token with bypass 2fa enabled is required
```

Fix by generating a **granular access token with "Bypass two-factor authentication" checked** (read-and-write). Do not try to route a 30-second OTP through a chat conversation — it expires mid-handoff.

### Mirror trap

npm's `replace-registry-host=npmjs` rewrites mirror requests back to npmjs. A confusing 404 that cites `registry.npmjs.org` while your config shows a mirror is usually this. Always pass `--registry=` explicitly rather than reasoning from the configured value.

### Cache

If the default cache is not writable, point it somewhere that is:

```powershell
--cache "$env:TEMP\npmcache"
```

Failing to do this surfaces as `EPERM` on `_cacache` and looks like a registry or permission problem when it is neither.

## 5. Publish, then verify

```powershell
npm publish --registry=https://registry.npmjs.org/
```

Then poll the registry — do not declare success from the publish output:

```powershell
npm view <name> versions --json --registry=https://registry.npmjs.org/ --prefer-online
npm view <name> dist-tags --json --registry=https://registry.npmjs.org/ --prefer-online
```

**The metadata lands asynchronously.** A `PUT` returning `202 Accepted` followed by `npm view` reporting "not found" for several minutes is normal, not a failure. Poll for up to ~5 minutes before concluding anything. Use a fresh cache directory for each independent check (`--cache` a new path) so you are not reading your own stale answer.

Confirm three things: the version is listed, `dist-tags.latest` points at it, and `dist.fileCount` matches Step 2.

### Verify by installing

The registry metadata can be right while the package is broken. Install it into a scratch directory and exercise the real entry points:

```powershell
npm install <name>@latest --prefix $scratch --registry=https://registry.npmjs.org/
```

Then require/resolve it the way consumers will, and assert that files your runtime depends on actually resolve. For a package that computes a path at runtime (e.g. `require.resolve('pkg/package.json')` followed by `dirname`), test **that exact expression**, not just "the file exists in node_modules". A renamed package silently breaks hardcoded self-references.

## 6. Renaming a package: search for self-references

If you change `name`, grep the whole repo for the old name before publishing. Self-references break silently because nothing fails at build time:

```powershell
Select-String -Path (Get-ChildItem -Recurse -File -Include *.js,*.ts,*.json,*.yml,*.md) -Pattern '@old-scope/old-name'
```

Typical offenders: `require.resolve('<self>/...')`, dynamic import paths, docs installation snippets, and example configs. Update all of them, then re-verify resolution with the new name (Step 5).

## 7. Git hygiene around publishing

- Decide the line-ending policy **before** the first commit. A Windows checkout with `core.autocrlf=true` against a repo storing LF will make every file look modified. If a diff claims hundreds of changed files, verify with `git diff --raw` and compare one file byte-for-byte before touching anything — do not start "fixing" line endings you never changed.
- Do feature changes and any bulk reformat in **separate commits**, so review stays readable and a bulk reformat can be reverted alone.
- Confirm `git diff origin/main --name-only` equals exactly the files you intended before pushing.
- If a credential helper fails under a restricted environment, prefer a scoped one-shot credential over editing global config:
  ```powershell
  $tok = (gh auth token)
  git -c credential.helper= push "https://x-access-token:$tok@github.com/<owner>/<repo>.git" <branch>
  ```
  Then verify the token did not get written into `.git/config`.

## 8. Finish: metadata on the page

`repository`, `bugs`, and `homepage` are what make the npm page useful, and they cannot be added to an already-published version. Set them **before** the first publish. If you had to add them later, publish a new patch version rather than assuming the old one will update.

## Reporting to the user

State plainly:

1. The version that is actually on the registry, with the verification command output — not the publish command's echo.
2. Anything that did not go cleanly, including steps you got wrong and how you detected it.
3. Leftover cleanup: placeholder versions on the name, unverified runtime claims in the README, missing `repository`.

If a publish reported success but the registry does not show the version, say so explicitly rather than presenting it as done.

## Companion file

`CHECKLIST.md` in this directory is the condensed pre-flight and post-flight checklist, plus a table mapping the common error messages to their real causes. Use it as the fast path once the reasoning above is understood.