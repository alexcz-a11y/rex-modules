---
name: rex-modules
description: Build, update, debug, test, and release Rex media modules in this repository. Use for WidgetMetadata, Rex Widget runtime APIs, catalog/search/detail, playback sources, subtitles, danmu, music or audiobooks, module actions, and Rex import compatibility.
---

# Rex module development

This dedicated repository produces modules for the Rex app. These are standalone JavaScript files for Rex, not ChatGPT plugins, browser extensions, or Node packages.

## Source of truth

- [Current Rex module guide](https://modules.rexnow.app/guide/): read the relevant sections before implementing or changing a module. Use the online guide for current runtime contracts and minimum engine versions.
- [Official Rex development skill and toolkit](https://modules.rexnow.app/skill/): upstream distributes one skill package, containing the full guide snapshot, examples, fixtures, a scaffolder, a validator, and an entry-point runner. For tasks that need those resources, download the [official ZIP](https://modules.rexnow.app/skill/rex-modules.zip) into a task-local temporary directory, inspect its contents, and use the extracted files without committing them. Read the extracted SKILL.md and the scripts' usage before running them; if upstream cannot be reached, state what could not be checked. The toolkit requires Node 18 or newer. Prefer the live guide if an older bundle differs.
- Use the official web tester linked from the guide for diagnostics, then use the target Rex app/device for actual import and playback. Do not upload secrets, private fixtures, or unpublished code to external test or encryption services without authorization.

## Build

1. Identify the target media type, authorized data source, documented authentication, intended entry points, and minimum target Rex version. Don't guess a service's request or response fields. Keep the development tooling separate from the deliverable.
2. Produce one standalone .js file per module. Declare a global `var WidgetMetadata` and top-level entry functions; align function names, types, parameter declarations, and return values with the guide. Select the applicable contracts for lists, search, details, playback sources, subtitles, danmu, music, audiobooks, or UI actions. Keep published module IDs stable, bump version on changes, and set requiredVersion to the oldest engine that supports the module's required features.
3. Use the documented `Widget` APIs for requests, HTML parsing and storage. Do not use Node imports, `require`, browser `fetch`, DOM, or filesystem APIs in a shipped module. Note that `Widget.http` returns `data` and `statusCode`, while `Widget.tmdb.get` returns the parsed body directly. Handle empty results, upstream errors, and pagination. Use synthetic or redacted fixtures and never commit credentials, cookies, or logs containing them.

## Test and release

1. Run `node --check` on each changed module. Use upstream's validator and offline runner with fixtures, then test official fields and relevant entry points, including empty/error cases. Do permitted live checks only when needed; use temporary local environment variables if credentials are required.
2. Where possible, verify card rendering and returned data in Rex's tester, and separately verify real App import, playback or native UI on the target platform. Neither the local runner nor the web tester proves real playback or native UI. Report skipped checks explicitly.
3. Keep the public repository limited to original project code, its own documentation, and safe test material. Link rather than mirroring upstream docs or tooling. If publishing a release for the user, point to the actual module JS (prefer a version-pinned URL for a release) and include tested features and minimum Rex engine version. Do not publish an unfinished module merely to test setup.
