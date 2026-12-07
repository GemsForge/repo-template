# repo-template

Starting point for new GemsForge repositories.

```sh
gh repo create GemsForge/<name> --private --template GemsForge/repo-template --clone
```

## Guides

- [Start a new client website](docs/client-website-onboarding.md): repository path, Cloudflare, secrets, client content, branding, staging and production release for the reusable website template.

## Included

- `.github/workflows/` — the standard caller workflows. They contain no logic; the real workflows live in [GemsForge/.github](https://github.com/GemsForge/.github) and update everywhere when its `v1` tag moves. Do not edit them here.
- `.github/pull_request_template.md` — reminds you to link the story with `Closes #N`.

## After creating a repository

1. **Labels:** Actions → *Sync repository labels* → *Run workflow*.
2. **Project board (optional):** copy a classic PAT to the clipboard, then from a `GemsForge/.github` checkout:
   ```sh
   scripts/bootstrap-project-board.sh GemsForge/<name> <project-number> ~/GitRepositories/<name>
   ```
3. **Branch protection:** require `branch / Branch and issue linkage`, `labels / Require type-compatible story label`, and `commits / Commit policy`.
4. **Different PR base or stricter linking:** set repository variables `ALLOWED_BASE_BRANCHES` or `REQUIRE_CLOSING_KEYWORD=true`.
5. Add the repository's own build and test workflow next to the callers.
6. **Cloudflare Worker site (client websites):** from a `GemsForge/.github` checkout run `scripts/install-callers.sh --cloudflare-site <checkout>`. It adds site checks, staging and production deploys and smoke checks that call the shared workflows; edit only their `with:` values. Client values go in GitHub environments, never in the repository. Setup, gates and rollback: [Cloudflare site lifecycle](https://github.com/GemsForge/platform/blob/staging/standards/cloudflare-site-lifecycle.md).

Conventions: branches `<type>/<issue>-<description>`; commit subjects and PR titles `type(scope): #issue imperative description`.
