# C2ModRegistry

The Chivalry 2 mod and plugin registry consumed by UnchainedLauncher. GitHub
releases host pak and DLL assets; this repository stores indexed metadata,
dependencies, manifests, download URLs, hashes and sizes.

## Register a release

Use the same process for a first release and each update. Choose the row for
your asset. If you ship both kinds in one release, submit two requests.

| Asset on your public GitHub release | File at the repository root | Open this issue |
| --- | --- | --- |
| Exactly one file ending in lowercase `.pak` | [mod.json](https://github.com/Chiv2-Community/zero-infra-mod-registry/blob/main/docs/mod/README.md) | [Add Release to Registry](https://github.com/Chiv2-Community/C2ModRegistry/issues/new?template=add-release-to-registry.md) |
| A native DLL. If there are several, select one by exact filename with `dll_file`. | [plugin.json](https://github.com/Chiv2-Community/zero-infra-mod-registry/blob/main/docs/plugin/README.md) | [Add DLL Release to Registry](https://github.com/Chiv2-Community/C2ModRegistry/issues/new?template=add-dll-release.md) |

1. Register dependencies first. Commit the metadata **before tagging**.
   If you include `version`, use `1.2.3` for tag `v1.2.3`. An attached
   `mod.json` or `plugin.json` takes precedence over the file at the tag.
2. Publish the GitHub release and attach the actual pak or DLL. Check the
   release and assets are accessible while signed out.
3. Open the matching issue above. Keep the JSON block and `action`. Set
   `repo_url` to `https://github.com/Owner/Repository` and `release_tag` to
   the exact tag, including any `v`. For automation, see the optional
   [release-request action](https://github.com/Chiv2-Community/zero-infra-mod-registry/blob/main/docs/plugin/release-requests.md).
4. Watch the issue for **Approval request** and follow the pull request.
   Each version needs maintainer review. The merge closes the issue. Once
   publication succeeds, refresh the launcher catalog and check the version.

## If registration fails

Open the workflow log linked in the issue. Check the tag, asset count, metadata
and dependency versions. Correct the release or edit the original issue body,
then post a new comment containing only `retry` **on the issue**. The workflow
reads the current issue body. Comments on the pull request are ignored.

Already registered? Publish a new tag for changed files and submit a new request.
DLLs run native code; hashes identify the reviewed bytes, but cannot guarantee safety.

## Registry automation

Workflow files here define triggers, permissions, concurrency and destination
branches. Shared actions and workflows come from
[zero-infra-mod-registry](https://github.com/Chiv2-Community/zero-infra-mod-registry).

- Registration issues create validated approval PRs.
- Pull requests validate both databases and DLL downloads.
- Pushes to `main` validate and publish snapshots to `db` and the temporary
  `update-registry-format` compatibility branch.

See [registry setup and action inputs](https://github.com/Chiv2-Community/zero-infra-mod-registry/blob/main/docs/registry/README.md).
Enable Actions PR creation in repository settings.
Reusable workflows and `tool_ref` use the floating upstream `v1` tag.
