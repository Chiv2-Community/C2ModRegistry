---
name: Add Release to Registry
about: Request approval for a pak mod release, including a first release
title: "[RELEASE] MOD_NAME Version MOD_VERSION"
labels: 'mod-release'
assignees: ''

---

Use this template for both your mod's first release and later versions. Each release requires approval by a registry admin through a generated pull request.

- Commit [mod.json](https://github.com/Chiv2-Community/zero-infra-mod-registry/blob/main/docs/mod/README.md) at the repository root before tagging. A `mod.json` release asset overrides that file.
- Use `mod_dependencies` for paks (`[]` if none) and `plugin_dependencies` for DLLs. Each dependency needs a `repo_url` and `version` matching a registered release.
- Publish a public GitHub release with a semantic version tag, e.g. `v1.1.0`. If present, the metadata `version` must be `1.1.0` for that tag.
- Attach exactly one file ending in lowercase `.pak`. For a DLL, use the separate DLL template.

Replace `MOD_NAME` in the title and `USERNAME/MOD_REPO_NAME` below. Replace `MOD_VERSION` in the title and JSON with the exact release tag, including any `v`. Keep the code fences and `action`.

```json
{
  "action": "add-package-release",
  "repo_url": "https://github.com/USERNAME/MOD_REPO_NAME",
  "release_tag": "MOD_VERSION"
}
```

Watch for the approval PR link. If registration fails, fix the release or edit this issue, then comment here with just `retry`.
