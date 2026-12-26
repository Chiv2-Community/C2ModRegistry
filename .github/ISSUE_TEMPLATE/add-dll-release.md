---
name: Add DLL Release to Registry
about: Register a native DLL plugin release in the registry
title: "[DLL RELEASE] PLUGIN_NAME Version PLUGIN_VERSION"
labels: ''
assignees: ''

---

- Commit [plugin.json](https://github.com/Chiv2-Community/zero-infra-mod-registry/blob/main/docs/plugin/README.md) at the repository root before tagging. A `plugin.json` release asset overrides that file.
- Register dependencies first. Publish a public GitHub release with a semantic version tag, e.g. `v1.0.0`. If present, the metadata `version` must be `1.0.0` for that tag.
- Attach the DLL. If the release has multiple DLLs, add a comma after the `release_tag` value and insert `"dll_file": "Example.dll"` before the closing brace. Replace `Example.dll` with the exact asset name, including capitalization.

Replace `PLUGIN_NAME` in the title and `USERNAME/PLUGIN_REPO_NAME` below. Replace `PLUGIN_VERSION` in the title and JSON with the exact release tag, including any `v`. Keep the code fences and `action`.

```json
{
  "action": "add-dll-release",
  "repo_url": "https://github.com/USERNAME/PLUGIN_REPO_NAME",
  "release_tag": "PLUGIN_VERSION"
}
```

The registry creates a pull request for approval by a registry admin. Every DLL version requires approval, including updates. Your DLL release is added and this issue closes when that pull request is merged.

DLLs run native code. Registry approval and hash checks do not make them safe.

If registration fails, fix the release or edit this issue, then comment here with just `retry`.
