# Published repository package alignment

The current repository compiler target is **Aspose.Email 26.10.0 on .NET 8**.
Both the shared GitHub workflow and `ExampleRunner.csproj` use that version.
The existing rendering dependency matches the approved generator reference:
Aspose.Words 26.11.0 with SkiaSharp native assets 4.152.1. Existing PKCS and
HtmlAgilityPack dependencies are pinned consistently in both paths.

## Verified delivery

- Fifteen unchanged V4 sources have fresh official-NuGet builds, execution and
  task-specific native-output readback. See `local-report.json` and reproduce
  with `python3 v4/validation/run.py`.
- The always-run SDK smoke check verifies real Email/Words assembly versions,
  local EML/MSG save/reload, Unicode content and exact MSG attachment bytes.
  Its local result is `package-upgrade-smoke.json`; GitHub CI independently runs
  the same source on Linux, even for configuration-only updates.
- Inventory checks bind all fifteen sources and synthetic fixtures to their
  committed hashes, validate discovery counts/paths, and reject version drift
  between the workflow, project and metadata.
- All 3,083 older source files are unchanged from `main`. This bounded delivery
  does not claim their full compatibility with the new target or a fresh
  whole-corpus pass.

## Discovery metadata and provenance

Root `package_version` and `target_package_version` identify the current
26.10.0 target. Older per-example `package_version: 26.7.0` fields retain their
historical validation provenance; their explicit `target_package_version`
identifies the current target. Historical validation is not silently promoted
to current-version verification.

Root `last_updated` is the package/discovery metadata update date. The separate
`example_sources_last_updated` retains the earlier source-delivery date. The
new source-bound proof is separately dated in the validation report.

The global readiness flag does not claim complete current-version validation;
bounded V4 native validation and historical evidence are separate signals.
After merge, the landing-page maintainer can resynchronize the published main
branch to refresh its version, count and metadata date.

## Existing dependency patch

NuGet restore identified the existing PKCS 10.0.5 pin as affected by
[GHSA-2fmv-rv2c-59x7](https://github.com/advisories/GHSA-2fmv-rv2c-59x7) and
[GHSA-846f-f764-76mx](https://github.com/advisories/GHSA-846f-f764-76mx).
The existing dependency is updated to stable 10.0.16, above the documented
10.0.13 patched boundary. No new package dependency is introduced.
