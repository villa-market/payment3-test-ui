# Dependencies

The manifests and lockfiles are the source of truth. Generate the inventory from the same checkout you are documenting:

```sh
git ls-tree -r --name-only HEAD | awk '/(^|\/)(package[.]json|package-lock[.]json|yarn[.]lock|pnpm-lock[.]yaml|deno[.]jsonc?|deno[.]lock|requirements[.]txt|pyproject[.]toml|Gemfile|Cargo[.]toml)$/ { found=1; print } END { if (!found) print "No package manifests or lockfiles tracked." }'
```

## Generated inventory

```text
No package manifests or lockfiles tracked.
```

There are no installed package dependencies or pinned package versions. The browser provides HTML, CSS, DOM and Fetch APIs. The optional full-flow path loads the external KBank sandbox SDK v2 at runtime. Villa Payment3 development API and the callback destination are external services, not packages. Python 3 is an optional local static-server tool, not an application dependency. Run the command above again when adding a package manifest or lockfile.
