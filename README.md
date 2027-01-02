<p align="center">
  <img src="assets/banner.svg" alt="JROtto5: Developer · AI &amp; Automation Specialist. AI tooling, automation, open source, Linux." width="100%">
</p>

<p align="center">
  <b>Developer · AI &amp; Automation Specialist</b><br>
  I build AI tooling and automation end to end, from the agent to the database to the app on top.<br>
  I maintain <a href="https://github.com/JROtto5/crucible">crucible</a>, an open-source AI code reviewer, and I fix bugs in the open-source tools I use every day.
</p>

<p align="center">
  <a href="https://github.com/JROtto5/crucible"><img src="https://img.shields.io/badge/crucible-AI_PR_reviewer-f97316?style=for-the-badge&labelColor=0b0b12"></a>
  <a href="#selected-open-source-contributions"><img src="https://img.shields.io/badge/87_PRs-merged_upstream-2ea043?style=for-the-badge&labelColor=0b0b12"></a>
  <a href="https://nfl-edge-kappa.vercel.app"><img src="https://img.shields.io/badge/●_LIVE-THE_EDGE_BOARD-2ef2c8?style=for-the-badge&labelColor=0b0b12"></a>
  <a href="https://dragon-front-delta-one.vercel.app/"><img src="https://img.shields.io/badge/▶_PLAY_THE_BETA-DRAGON_FRONT-ff2e63?style=for-the-badge&labelColor=0b0b12"></a>
</p>

<table>
<tr><td nowrap><b>crucible v0.5</b></td><td><b><a href="#crucible">crucible</a></b>, the open-source AI PR reviewer I build and maintain: every finding has to survive an attempt to disprove it before anyone reads it</td></tr>
<tr><td nowrap><b>87 PRs merged upstream</b></td><td>In 19 open-source projects (three-mesh-bvh, three-gpu-pathtracer, Lutris, MangoHud, MapLibre, Supavisor, colyseus, ProtonUp-Qt, GitPython, RustNet, pnpm, tox, atuin, pest, luma.gl, ghorg, pygit2, Sunshine, ludusavi), plus 5 fixes maintainers built from my reports</td></tr>
<tr><td nowrap><b>Day job</b></td><td>AI &amp; automation developer</td></tr>
<tr><td nowrap><b>Built for fun</b></td><td><a href="#products--tools">The Edge Board</a> (live NFL + college picks), <a href="https://github.com/JROtto5/draft-war-room">Draft War Room</a>, <a href="#linux">Sith OS</a>, and <a href="#dragon-front">Dragon Front</a>, a browser FPS with a <a href="https://dragon-front-delta-one.vercel.app/">playable web beta</a></td></tr>
<tr><td nowrap><b>Stack</b></td><td>Python · TypeScript/JavaScript · Rust · SQL/Postgres · AWS · Three.js/WebGPU · Linux</td></tr>
</table>

<p align="center">
  <b><a href="#crucible">crucible</a></b> ·
  <b><a href="#selected-open-source-contributions">Open source</a></b> ·
  <b><a href="#experience">Experience</a></b> ·
  <b><a href="#activity">Activity</a></b> ·
  <b><a href="#how-id-work-with-your-team">How I work</a></b> ·
  <b><a href="#products--tools">Products</a></b> ·
  <b><a href="#linux">Linux</a></b> ·
  <b><a href="#games">Games</a></b>
</p>

<p align="center">
  <a href="https://github.com/JROtto5/crucible"><img src="assets/cards/crucible.svg" width="49%" alt="crucible"></a>
  <a href="https://github.com/JROtto5/nfl-edge"><img src="assets/cards/nfl-edge.svg" width="49%" alt="The Edge Board"></a>
  <a href="https://github.com/JROtto5/draft-war-room"><img src="assets/cards/draft-war-room.svg" width="49%" alt="Draft War Room"></a>
  <a href="https://github.com/JROtto5/sith-os"><img src="assets/cards/sith-os.svg" width="49%" alt="Sith OS"></a>
</p>

---

## crucible

**[crucible](https://github.com/JROtto5/crucible)** is the AI code reviewer I built and maintain. Every open-source PR I send goes through it first; it never posts, I submit. MIT, Python standard library only.

| Version | What it added |
|---|---|
| **v0.1** | The core loop: a reviewer on a different model from the one that wrote the change, a verification pass that tries to disprove every finding, verdicts pinned to one commit, and an answer (fixed, refuted, deferred) for every finding |
| **v0.2** | Runs the project's own build and tests, learns its house style and maintainer rules from merged PRs, executes code to verify a finding, and checks PR readiness (linked issue, tests, description) |
| **v0.3** | A labelled eval of planted bugs that every change is scored against, tiered verification (a cheap model first, the strong one on what survives: same recall, 24% cheaper), and incremental re-review of only what changed |
| **v0.4** | Reads past the diff: the docs, comments and call sites elsewhere in the repo that a change affects. Verified nits for copied blocks, dead code and security hardening gaps. A warning when another change defines the same symbols or adds out-of-order migrations. A per-call model fallback when an account hits a spend limit |
| **v0.5** | Ready for other people: a [GitHub Action](https://github.com/JROtto5/crucible#run-it-on-pull-requests-github-action) that reviews a pull request and posts the report as a comment, `crucible doctor` to say what a new install is missing, `crucible demo` for a 5-minute first review, and findings that also point at the other places a changed function is called |
| **next** | API-design checks (a new pattern beside the repo's existing one), reliability (error paths, retries, cleanup), and one-command install |

**A recent catch.** It flagged a signal race in Valve's gamescope reaper. The same window was in another contributor's fix for that bug; they reproduced it under gdb, fixed it and credited me ([`Reported-by`](https://github.com/ValveSoftware/gamescope/pull/2541#issuecomment-6690538950)).

```sh
pipx install git+https://github.com/JROtto5/crucible
```

---

## Selected open-source contributions

<p align="center">
  <a href="https://github.com/JROtto5/upstream-card"><img src="assets/upstream-card.svg" alt="Merged pull requests in other people's open-source projects, by project" width="495"></a>
</p>

**Highlights**

| Project | What I fixed or built | PR |
|---|---|---|
| **three-gpu-pathtracer** (WebGPU) | Per-scene feature detection so the path-tracing kernels leave out unused material code: 28.9 → 38.5 samples/s on a fog-free scene, renders identical pixel for pixel. The maintainer asked for the same guard on six more features, and all of them merged | [#1010](https://github.com/gkjohnson/three-gpu-pathtracer/pull/1010) |
| **atuin** (Rust) | Fish history import split commands with a literal `\n` over two lines; the importer now reads each escape in one pass, as fish does. Approved by the project lead | [#4825](https://github.com/atuinsh/atuin/pull/4825) |
| **colyseus** (TypeScript) | The matchmaker told clients a room was "already full" whatever the real failure was. Released in `@colyseus/core` 0.18.28 | [#1001](https://github.com/colyseus/colyseus/pull/1001) |
| **Lutris** (Python/GTK) | A 0.5.23 regression that could stop the main window from opening at all. Reworked to the maintainer's smaller design | [#7031](https://github.com/lutris/lutris/pull/7031) |
| **GitPython** | `Submodule.update()` ignored Git's `branch = .` rule. Eight merged fixes in this project, each with a test that fails on the old code under both backends | [#2362](https://github.com/gitpython-developers/GitPython/pull/2362) |
| **MangoHud** (C++) | A segfault when an X11 app calls `eglGetDisplay()`: 5/5 crashes on master, 0/5 with the fix, on NVIDIA and Mesa | [#2226](https://github.com/flightlessmango/MangoHud/pull/2226) |
| **pest** (Rust) | Malformed grammar escapes made `pest_meta` panic; they now report a grammar error on the literal's span | [#1245](https://github.com/pest-parser/pest/pull/1245) |

**Credited in maintainers' own fixes:** a Lutris bug open for 2½ years, fixed by its maintainer from my diagnosis ("I never figured out what was going on there", [#5258](https://github.com/lutris/lutris/issues/5258)); Janus AudioBridge, where my 22-minute stream test confirmed the sequence-wrap fix before merge ([#3706](https://github.com/meetecho/janus-gateway/pull/3706)); FreeSWITCH, where my test caught a regression in an Opus negotiation change and my case went into its unit tests ([#3064](https://github.com/signalwire/freeswitch/pull/3064)); and Valve's gamescope ([`Reported-by`](https://github.com/ValveSoftware/gamescope/pull/2541#issuecomment-6690538950)).

<details>
<summary><b>All merged PRs, with details</b> (newest first)</summary>

<!-- New merged PRs go at the TOP of this list (lane-prompt "MERGED -> PROFILE"). Add one to Highlights only if it beats one there. -->

- **[ghorg](https://github.com/gabrie30/ghorg)** (Go): `ghorg reclone --list` printed each `cmd:` line with the `-t`/`--token` value in plain text; the list now goes through the same token masking as the reclone run, with a new test that fails without the fix. Follow-up to #745. [#759](https://github.com/gabrie30/ghorg/pull/759), merged as submitted.
- **[pygit2](https://github.com/libgit2/pygit2)** (Python): `RemoteCollection` had no `__contains__`, so `'origin' in repo.remotes` compared the name against `Remote` objects and was always `False`, even though `repo.remotes['origin']` worked. Added `remotes.get(name)` like `Branches` and `References`, with `in` built on it and `TypeError` for non-string keys, as the maintainer asked over two review rounds. Fixes a user report (#1080); the new asserts fail on master, full suite 756 passed. [#1553](https://github.com/libgit2/pygit2/pull/1553), merged.
- **[pygit2](https://github.com/libgit2/pygit2)** (C/Python): when a Python filter's `check()` raised `Passthrough`, the `Filter` instance built for the check was never freed, because libgit2 never calls `cleanup` for a filter that passes through; 210k `load_filter_list()` calls left all 210k instances alive (max RSS 31 → 59 MB on 3.11). The passthrough path now shares the existing cleanup, none stay alive and RSS stays flat; the new `WeakSet` test fails on master. [#1551](https://github.com/libgit2/pygit2/pull/1551), merged as submitted.
- **[pygit2](https://github.com/libgit2/pygit2)** (C/Python): `Filter.check()` stored `None` for unset attributes with `PyList_SetItem()`, which steals a reference, without taking one first, so every check dropped a reference to `None`; Python 3.12+ hides it (immortal `None`), but on 3.11 a loop loading a filter list aborted the interpreter with `deallocating None` after about 6.7k calls. With the missing incref, 200k calls run with a flat refcount; the new test fails on master under 3.11. [#1544](https://github.com/libgit2/pygit2/pull/1544), merged as submitted.
- **[ghorg](https://github.com/gabrie30/ghorg)** (Go): the reclone log masked the token only for the exact strings `-t=`, `-t `, `--token=` and `--token `, so `-t  TOKEN` (two spaces) or `-tTOKEN` printed the token in full, an org name ending in `-t` was taken for the flag, and a second token flag stayed unmasked. One regex now matches `-t`/`--token` at the start of a word in every form pflag accepts and masks every occurrence; all 5 new test cases fail without the fix. [#745](https://github.com/gabrie30/ghorg/pull/745), merged as submitted.
- **[pygit2](https://github.com/libgit2/pygit2)** (C/Python): a path-like whose `__fspath__` returns bytes, passed to any API built on the `pgit_borrow_fsdefault` helper (`status_file`, `create_blob_fromdisk`, `Odb.add_disk_alternate`, tree lookups, reference names), raised a vague "bad argument type" `TypeError` on CPython and an `AttributeError` on PyPy; it now raises `TypeError: expected str or os.PathLike[str], not bytes` on both, and the test needs no per-interpreter workaround. Follow-up the maintainer agreed to on #1537; full suite green on CPython (725 passed) and PyPy (707 passed). [#1538](https://github.com/libgit2/pygit2/pull/1538), merged as submitted.
- **[MangoHud](https://github.com/flightlessmango/MangoHud)** (C++, Linux performance overlay): under a comma-decimal locale (e.g. de_DE with `setlocale(LC_ALL, "")`), the HUD showed AVG but silently dropped the 1% / 0.1% lows, because `std::stof` read "0.01" as 0, and the log summary wrote 16 values under its 19 headers, shifting every column after them; the metrics now parse with the classic-locale parser the config already uses, so all 19 summary fields line up again. Part of #2110. [#2232](https://github.com/flightlessmango/MangoHud/pull/2232)
- **[ludusavi](https://github.com/mtkennerly/ludusavi)** (Rust, game save backup): with `scan.redirectWine` on, a restore scan panicked (exit 101) whenever the backup held a game whose title had since been renamed in the manifest; the generic launcher scan now treats a missing title like a game without `installDir` instead of indexing the manifest blindly, with a unit test built from the issue's names that panics on master. Fixes a user report (#712); merged the same day it opened, with a patch release promised for it. [#714](https://github.com/mtkennerly/ludusavi/pull/714)
- **[Sunshine](https://github.com/SunshineStream/Sunshine)** (C++, Linux audio): a `sink-sunshine-*` null sink defined natively in PipeWire has no owner module, so Sunshine counted it but still loaded a duplicate `module-null-sink` (6 sinks instead of 3) and captured audio from the host sink's monitor; listed sinks are now reused as they are and only missing ones are loaded, with new sink-discovery tests that run without a PulseAudio server. Addresses a user report (#5985). [#6145](https://github.com/SunshineStream/Sunshine/pull/6145)
- **[pygit2](https://github.com/libgit2/pygit2)** (C/Python typing): the stubs still typed the remaining path parameters (13 APIs, incl. `status_file` and `submodules.add`) as `str` although the C code accepts `os.PathLike` (and bytes where it uses the filesystem converter), so mypy rejected `pathlib.Path` arguments that work at runtime; the annotations and C docstrings now match what the code takes, cutting mypy errors on a path-like probe from 14 to 0, with str and bytes path-like tests for each API. Follow-up the maintainer asked for after #1534. [#1537](https://github.com/libgit2/pygit2/pull/1537), merged.
- **[pygit2](https://github.com/libgit2/pygit2)** (Python docs): the git-show recipe diffed a commit against `commit.parents[0]`, which raises `IndexError` on a root commit; a commit with no parents now diffs its tree against an empty tree (`swap=True`), and the snippet's patch matches `git show --format=` for both the root and a child commit. Fixes a user report (#1201). [#1531](https://github.com/libgit2/pygit2/pull/1531), merged as submitted.
- **[three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer)** (WebGPU): the alpha test reads (vertex color alpha, map and alpha map) are now left out of the WebGPU traversal when no material is transparent or alpha tested; megakernel 13.4 → 30.5 samples/s on an opaque scene, renders identical to main pixel for pixel. [#1037](https://github.com/gkjohnson/three-gpu-pathtracer/pull/1037), closed at first, then reopened and merged by the maintainer three weeks later ("I'm deciding to merge this one, actually. Thanks again!").
- **[three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer)** (WebGPU): `reset()` on the WebGPU path tracer cleared the GPU targets right away, so a frame that called several `update*()` methods paid for every set of clears; the clears are now deferred to the next render, so five reset-triggering calls in one frame dispatch 2 clears instead of 10, while the sample count still reads 0 at once and renders match main pixel for pixel. [#1076](https://github.com/gkjohnson/three-gpu-pathtracer/pull/1076), merged as submitted ("Thanks!").
- **[Lutris](https://github.com/lutris/lutris)** (Python/GTK): "Copy system info to clipboard" put the feature lines (Vulkan support … In Flatpak, YES/NO) in the UI language, so a Persian user's bug report came out unreadable to the maintainer; the names are now marked `N_()` and translated only in the Preferences grid, so the copy is always English while the window stays translated (checked with the real `fa.po`: master copied Persian, the fix copies `Vulkan support: NO`; xgettext gives the same 16 msgids, no translation lost). Fixes a user report (#7112); two new tests fail on master. [#7114](https://github.com/lutris/lutris/pull/7114), merged as submitted.
- **[pygit2](https://github.com/libgit2/pygit2)** (C/Python): `status(untracked_files="no", ignored=True)` still returned ignored files, although the docs say `ignored` has no effect then and `git status --untracked-files=no --ignored` lists none; the ignored flag is now cleared before calling libgit2 in that case. Fixes a user report (#1358); the new test fails on master. [#1530](https://github.com/libgit2/pygit2/pull/1530), merged as submitted.
- **[pygit2](https://github.com/libgit2/pygit2)** (C/Python): added `Repository.merge_bases()`, which wraps `git_merge_bases()` and returns every merge base as a list, like `git merge-base --all`; `merge_base()` only gave one, so criss-cross histories had no way to get the others. Closes a user request (#1462); the result matches the git CLI and 300k calls show 0.0 MiB growth. [#1529](https://github.com/libgit2/pygit2/pull/1529), merged as submitted.
- **[pygit2](https://github.com/libgit2/pygit2)** (C/Python): `discover_repository()` returned `None` without taking a reference, so every failed lookup dropped one reference to `None`; on Python 3.11 a loop of misses aborted the interpreter after about 6.5k calls. With the fix 2M calls run and the refcount stays flat; the new test fails on master under 3.11. [#1528](https://github.com/libgit2/pygit2/pull/1528), merged as submitted.
- **[pygit2](https://github.com/libgit2/pygit2)** (C/Python): `Mailmap.resolve_signature(commit.author)` leaked on every call: the resolved signature was created with the input's owner, so it was never freed and kept the commit object alive. 500k calls grew peak memory by 53.5 MiB on master and 0.0 MiB with the fix; the new refcount test fails on master. [#1527](https://github.com/libgit2/pygit2/pull/1527), merged as submitted.
- **[ghorg](https://github.com/gabrie30/ghorg)** (Go): `--topics` and `--github-filter-language` kept the space after each comma, so `--github-filter-language "go, rust"` compared against `" rust"` and dropped every Rust repo. Entries are now trimmed and empty ones skipped through one shared helper with the prefix filters; all 4 new test cases fail without the fix. [#731](https://github.com/gabrie30/ghorg/pull/731), merged as submitted.
- **[ghorg](https://github.com/gabrie30/ghorg)** (Go): `--match-prefix` and `--exclude-match-prefix` used each comma-separated piece as-is, so a trailing comma (`test,`) added an empty prefix that every repo name matches: the exclude filter dropped every repo and the match filter kept every repo, and `test, lib` never matched `lib`. Entries are now trimmed and empty ones skipped; 3 of the 4 new table-test cases fail without the fix. [#730](https://github.com/gabrie30/ghorg/pull/730), merged as submitted.
- **[Lutris](https://github.com/lutris/lutris)** (Python): after the main window was maximized it could no longer be made narrower, because a resize handler kept the search box's minimum width tied to the window width (on master the window stayed at about 1,220 px after unmaximizing); the handler is gone and the search box gets a fixed preferred-width cap in the window's .ui file, so the window returns to 706 px. Measured on the real Lutris window. [#7077](https://github.com/lutris/lutris/pull/7077), merged after reworking it to the maintainer's simpler suggestion.
- **[Lutris](https://github.com/lutris/lutris)** (Python): Lutris.net account sync added one game several times when the remote library listed the same slug under different runners, platforms or services, because slugs created during a sync weren't remembered for the rest of it; the first record now wins, the same as when the game is already local. The new sync test fails on master (2 games instead of 1). [#7079](https://github.com/lutris/lutris/pull/7079), merged as submitted.
- **[pest](https://github.com/pest-parser/pest)** (Rust): a leading `|` is allowed at the start of any grammar expression, but only the rule body skipped it, so `(| "x")` or `PUSH(| "x")` made `pest_meta` panic; every expression now drops the leading `|` the same way and parses like the rule without it, including the multi-line layouts the maintainer asked to cover. The new meta and derive tests fail on master. [#1247](https://github.com/pest-parser/pest/pull/1247), merged as submitted.
- **[luma.gl](https://github.com/visgl/luma.gl)** (TypeScript): glTF models that store normals as normalized 8- or 16-bit three-component vectors (`KHR_mesh_quantization`, e.g. Khronos `MeshoptCubeTest`) failed WebGPU pipeline creation, because WebGPU has no three-component 8/16-bit vertex formats; `makeInterleavedGeometry()` can now pad them to four components, keeping normalization and the default layout. Covered by WebGPU pixel-readback tests. [#4265](https://github.com/visgl/luma.gl/pull/4265), merged after the maintainer made the padding opt-in in review.
- **[Lutris](https://github.com/lutris/lutris)** (Python): the MAME runner recreated an empty `~/.mame` folder on every launch, and pointed MAME at it, because `mame -createconfig` ignores `-inipath` and wrote the config to the runner folder instead; the config now stays in the runner folder, and once the runner's own `mame.ini` exists it always wins. Checked with the runner's MAME 0.258 build; the new regression test fails on the earlier commit. [#7067](https://github.com/lutris/lutris/pull/7067), merged after the change the maintainer asked for ("Thanks, this is a nice catch").
- **[Lutris](https://github.com/lutris/lutris)** (Python): since 0.5.23 the package metadata required python-magic and protobuf although nothing imports them (libmagic goes through Lutris's own ctypes wrapper, Battle.net data through its own decoder), and python-magic can't be installed next to the file-magic module other apps need, which broke Fedora packaging. Dropped both from pyproject.toml and the build lists that mirror it; all 946 tests give the same result with the modules made unimportable. [#7073](https://github.com/lutris/lutris/pull/7073), merged as submitted.
- **[ProtonUp-Qt](https://github.com/DavidoTek/ProtonUp-Qt)** (Python): when fetching a tool's releases failed (a Codeberg 503 HTML page gave `JSONDecodeError`, an unreachable host `ConnectionError`), the install dialog stayed locked with its dropdowns and Install button disabled until closed; it now shows a warning naming the tool and unlocks with an empty list. New dialog tests, 192 passing. [#685](https://github.com/DavidoTek/ProtonUp-Qt/pull/685), merged as submitted.
- **[MangoHud](https://github.com/flightlessmango/MangoHud)** (C++): added RAM temperature to the rewrite on the `next` branch: `[RAM, TEMP]` reports the hottest DDR5 module from the spd5118 hwmon driver (38 °C for four modules at 36.75 to 38.25 °C), and the cell stays empty when no module has a readable sensor. [#2251](https://github.com/flightlessmango/MangoHud/pull/2251), merged as submitted.
- **[MangoHud](https://github.com/flightlessmango/MangoHud)** (C++): brought the `cpu_sensor` option (formerly `cpu_custom_temp_sensor`) to the `next` branch: `<hwmon name>,<input>` picks the CPU temperature sensor ahead of the built-in list, falls back with a warning when it is missing, and re-applies when the config reloads. Tested on an i9-14900KF with an NVMe sensor swapped in live. [#2229](https://github.com/flightlessmango/MangoHud/pull/2229), merged after the rename and the squash the maintainer asked for.
- **[colyseus/schema](https://github.com/colyseus/schema)** (TypeScript): with `useDefineForClassFields` on (TypeScript's default for ES2022+ targets), class fields hid the accessors `@type()` puts on the prototype, so state changes were never synced and `encode()` later crashed with an unrelated `Symbol.metadata` error. The encoder now names the field and the tsconfig fix up front (an error for the root state, a one-time warning for child schemas), with no change in the benchmarks. Merged with the maintainer's follow-ups and released in 5.0.53. [#256](https://github.com/colyseus/schema/pull/256)
- **[Lutris](https://github.com/lutris/lutris)** (Python): a Steam game installed with a Lutris installer was imported a second time on every Steam sync, and the dedup pass then deleted whichever copy had no playtime (in the report, the game's Steam shortcut; a never-played game lost both entries). The import now also matches an existing game by its Steam app ID; the new tests fail on master. [#7066](https://github.com/lutris/lutris/pull/7066), merged as submitted.
- **[ProtonUp-Qt](https://github.com/DavidoTek/ProtonUp-Qt)** (Python): two compatibility tools with the same version sort key overwrote each other, so old Proton-GE folders like `Proton-6.21-GE-1`/`Proton-6.21-GE-2` vanished from the installed list, the batch update dialog and the Steam game tool choices (a 6-tool folder listed 4); every tool now shows, order unchanged otherwise. [#682](https://github.com/DavidoTek/ProtonUp-Qt/pull/682), merged as submitted.
- **[Lutris](https://github.com/lutris/lutris)** (Python): with desktop integration off (the default), Lutris replaced a Wine shell folder the user had linked elsewhere, such as a relative `Documents -> ../../../../../Documents` shared between prefixes, with an empty folder at launch; it now replaces only the absolute links Wine and Lutris make, plus dangling ones. Fixes #4410, open since 2022; the new keep-link tests fail on master. [#7014](https://github.com/lutris/lutris/pull/7014), merged as submitted ("OK, this looks pretty solid").
- **[Lutris](https://github.com/lutris/lutris)** (Python): when the GOG downloader (gogdl) crashed, the install error showed only its generic last line, `Failed to execute script 'cli' due to unhandled exception!`; it now names the exception (e.g. `json.decoder.JSONDecodeError: ...`) and logs the full traceback. The 4 new tests fail on master. [#7058](https://github.com/lutris/lutris/pull/7058), merged as submitted an hour after opening ("This is worth having").
- **[pest](https://github.com/pest-parser/pest)** (Rust): a grammar with an escape that doesn't unescape (`"\u{110000}"`, `"\u{D800}"`) or a `PEEK[..]` index past `i32` made `pest_meta` panic instead of reporting a grammar error; these now give an error on the literal's span, with the messages pest already used. Four of the panics from the issue and three more cases now give errors, with one test per case. Merged after one review round. [#1245](https://github.com/pest-parser/pest/pull/1245)
- **[atuin](https://github.com/atuinsh/atuin)** (Rust): importing fish history turned a literal `\n` inside a command into a real newline, so `printf 'a\nb'` or `cd C:\new` came back split over two lines; the importer now reads each escape in one pass, as fish does. 3 of the 6 new test cases fail on main. Approved by the atuin lead the day it opened. [#4825](https://github.com/atuinsh/atuin/pull/4825)
- **[three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer)** (WebGPU): the emissive triangle light sampling is now left out of the WebGPU kernels when no material emits light; renders identical to main pixel for pixel, cold compile to first frame 9.0 to 7.6 s on the wavefront path tracer and 12.5 to 11.7 s on the megakernel. [#1050](https://github.com/gkjohnson/three-gpu-pathtracer/pull/1050)
- **[three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer)** (WebGPU): the wavefront path tracer now skips its subsurface walk dispatches when no material scatters light, the last guard on the maintainer's list; wavefront 16.9 to 17.6 samples/s without subsurface scattering, renders identical to main pixel for pixel. Merged as submitted. [#1049](https://github.com/gkjohnson/three-gpu-pathtracer/pull/1049)
- **[three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer)** (WebGPU): the transmission lobe, plus the thin wall and dispersion code that only applies with it, is now left out of the WebGPU kernels when no material uses transmission; 11.7 KB less megakernel WGSL in that case, renders identical to main pixel for pixel. Merged after one review round. [#1045](https://github.com/gkjohnson/three-gpu-pathtracer/pull/1045)
- **[Lutris](https://github.com/lutris/lutris)** (Python): when GitHub's CDN answered a runtime download with a non-standard `618 jwt:expired` status, Lutris saved the HTML error page as the umu archive and every Windows install stopped at "Install umu to use Proton"; any non-2xx status is now an HTTP error, retried three times and never written to disk. Fixes #7045; the new test fails on master. [#7046](https://github.com/lutris/lutris/pull/7046), merged.
- **[three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer)** (WebGPU): the anisotropy direction read and tangent frame are now left out of the WebGPU kernels when no material uses anisotropy, the fourth guard from the maintainer's list; megakernel 13.8 to 15.3 samples/s without anisotropy, renders identical to main pixel for pixel. Merged after one review round. [#1034](https://github.com/gkjohnson/three-gpu-pathtracer/pull/1034)
- **[three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer)** (WebGPU): the iridescence thin-film code, including its branch inside the glass lobe's Fresnel, is now left out of the WebGPU kernels when no material uses iridescence, the third guard from the maintainer's list; renders identical to main pixel for pixel. Merged after the maintainer regrouped the surface-record reads by feature. [#1023](https://github.com/gkjohnson/three-gpu-pathtracer/pull/1023)
- **[three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer)** (WebGPU): the sheen lobe, and the sheen and clearcoat texture reads and frame setup, are now left out of the WebGPU kernels when no material uses them, so a scene without clearcoat no longer builds a clearcoat frame at all; renders identical to main pixel for pixel. Merged after two review rounds; the maintainer suggested a layer-based BRDF system as the next step. [#1020](https://github.com/gkjohnson/three-gpu-pathtracer/pull/1020)
- **[tox](https://github.com/tox-dev/tox)** (Python): a cycle in `depends` made the error list every environment tox walked through to find it, not just the cycle (`a | b | c` where only `b` and `c` form the loop), pointing users at an environment whose edit fixes nothing; the cycle search now returns only the loop, so the message reads `b | c`. Merged after the maintainer folded the new tests into a parametrized set. [#4479](https://github.com/tox-dev/tox/pull/4479)
- **[Lutris](https://github.com/lutris/lutris)** (Python/GTK): with a modal dialog open (Help > About will do), the `lutris --submit-issue` window took no keyboard or mouse input until that dialog closed, because both windows shared GTK's default window group; the issue window now gets its own group, as Lutris's modeless dialogs already do. Fixes a bug reported in 2024; key presses reached the window 0/3 times before and 3/3 after. [#7038](https://github.com/lutris/lutris/pull/7038), merged as submitted.
- **[Lutris](https://github.com/lutris/lutris)** (Python/GTK): if the main window failed to open at startup, clicking the tray icon raised an `AttributeError` (and the error dialog failed too, since it needs that window); a click now retries building the window and starts the runtime updates as a normal launch does. Second half of the #7029 fix; 3 new tests, 2 fail on master. [#7035](https://github.com/lutris/lutris/pull/7035), merged as submitted.
- **[RustNet](https://github.com/domcyrus/rustnet)** (Rust): DHCP host names from Windows clients showed a trailing NUL (`DESKTOP-ABC\0`), because Windows zero-terminates option 12 and the parser kept it; trailing NULs are now dropped, as RFC 2132 asks receivers to handle. The new test fails on the old code. [#760](https://github.com/domcyrus/rustnet/pull/760), merged as submitted.
- **[tox](https://github.com/tox-dev/tox)** (Python): fixed the override how-to, whose `testenv:3.13.package=editable` example is the `tox.ini` spelling and is silently ignored by `tox.toml` and `pyproject.toml` projects; it now shows the key for all three config formats. [#4464](https://github.com/tox-dev/tox/pull/4464), merged as submitted.
- **[three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer)** (WebGPU): fixed energy loss on anisotropic materials by looking up the multiscatter compensation at the RMS of the two roughness alphas instead of the base roughness. In the white furnace test a fully anisotropic metal went from 0.611 to 1.045 of the environment (1.0 is ideal), isotropic materials unchanged, no new lookup tables. [#1016](https://github.com/gkjohnson/three-gpu-pathtracer/pull/1016), merged.
- **[three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer)** (WebGPU): the clearcoat lobe is now left out of the WebGPU kernels when no material uses it, the second guard from the maintainer's list; megakernel 38.4 to 44.4 samples/s without clearcoat, renders identical pixel for pixel. [#1018](https://github.com/gkjohnson/three-gpu-pathtracer/pull/1018), merged.
- **[three-gpu-pathtracer](https://github.com/gkjohnson/three-gpu-pathtracer)** (WebGPU): left the fog code out of the WebGPU path tracing kernels when no material uses fog; features are now detected per scene and the kernels rebuild only when the set changes. The megakernel went from 28.9 to 38.5 samples/s on a fog-free scene, with renders identical to main pixel for pixel. The maintainer asked for the same guard on six more material features next. [#1010](https://github.com/gkjohnson/three-gpu-pathtracer/pull/1010), merged.
- **[RustNet](https://github.com/domcyrus/rustnet)** (Rust): kept a STUN `SOFTWARE` value when the 128-byte cap cuts a multi-byte UTF-8 character in half; the whole value used to be dropped. The parser now keeps the complete characters before the cut and still rejects invalid UTF-8; the new test fails on the old code. [#753](https://github.com/domcyrus/rustnet/pull/753), merged after one review round.
- **[GitPython](https://github.com/gitpython-developers/GitPython)**: made `Remote.push()` return results for sources that aren't refs (`<hash>:refs/heads/x`, `HEAD~1:...`); they were silently dropped, so such a push returned an empty list (#1624). The results now carry `local_ref=None` and a new `PushInfo.local_hash`. [#2364](https://github.com/gitpython-developers/GitPython/pull/2364), merged.
- **[GitPython](https://github.com/gitpython-developers/GitPython)**: made the submodule branch accessors resolve `branch = .` to the superproject's current branch (they returned `.` and `refs/heads/.`), the follow-up the maintainer suggested on #2363; four new tests. [#2365](https://github.com/gitpython-developers/GitPython/pull/2365), merged.
- **[pnpm](https://github.com/pnpm/pnpm)** (Rust): made `cacheDir: ~/...` in the global `config.yaml` (or `PNPM_CONFIG_CACHE_DIR=~/...`) expand to the home directory the way `storeDir` already did; before, the metadata cache landed in a literal `./~/` folder under the current directory. Three of the four tilde tests fail on the old code. [#18460](https://github.com/pnpm/pnpm/pull/18460), merged as submitted.
- **[RustNet](https://github.com/domcyrus/rustnet)** (Rust): added Alt+Left / Alt+Right to step back and forward through the tabs you visited, as the maintainer suggested in #274; a 16-tab back stack plus a forward stack that every tab switch goes through, with 4 new tests. The maintainer added Alt+b/Alt+f for macOS terminals on top and merged it. [#752](https://github.com/domcyrus/rustnet/pull/752), merged.
- **[GitPython](https://github.com/gitpython-developers/GitPython)**: made a submodule's `branch` setting read back the same after `set_parent_commit()` or a cache clear as on first load: `branch = 1.10` came back as the float `1.1` (so `branch_name` raised `TypeError`), `2` as an int, `true` as `True`, and `dev` without its `refs/heads/` prefix. Both the `cli` and `gix` read paths now keep it as a string and give the full ref; a valueless `branch` key, which Git itself rejects, now raises `ValueError`. The new test's four affected values fail on the old code under both backends. [#2363](https://github.com/gitpython-developers/GitPython/pull/2363), merged after a review commit from the maintainer.
- **[GitPython](https://github.com/gitpython-developers/GitPython)**: made `Submodule.update(to_latest_revision=True)` honor `branch = .` in `.gitmodules`, which Git defines as "the superproject's current branch": with the superproject on `dev`, `git submodule update --init --remote` checks out the submodule's `dev` tip, but GitPython looked for a remote branch literally named `.` and stayed on the default branch. The branch is now resolved to the superproject's active branch before the lookup. Two new tests fail on the old code under both the `cli` and `gix` backends. [#2362](https://github.com/gitpython-developers/GitPython/pull/2362), merged after the maintainer extended it to follow the current branch on later updates and honor superproject overrides.
- **[GitPython](https://github.com/gitpython-developers/GitPython)**: stopped `Remote.fetch(prune=True)` logging a "Cannot decode fetch result" warning for every pruned ref: the ` - [deleted]` lines went through the ref decoder, which tried to resolve a ref the prune had just removed. They are now skipped before decoding, and nothing changes in what `fetch()` returns. The new offline test fails on the old code under both the `cli` and `gix` backends. [#2357](https://github.com/gitpython-developers/GitPython/pull/2357), merged after a review commit from the maintainer.
- **[GitPython](https://github.com/gitpython-developers/GitPython)**: fixed `Commit.iter_parents(paths=...)` dropping the newest matching parent when the commit itself doesn't touch those paths (or doesn't match `author=`/`grep=`): the method always passed `--skip=1` to leave the commit out, but rev-list only lists it when it matches, so the skip removed a real parent. On `A1 <- A2 <- B` with only `B` outside the path, it returned `[A1]` where `git rev-list B^` gives `A2 A1`. The new fixture case fails on the old code under both the `cli` and `gix` backends. [#2355](https://github.com/gitpython-developers/GitPython/pull/2355), merged after a review commit from the maintainer.
- **[MangoHud](https://github.com/flightlessmango/MangoHud)**: fixed Wayland keybinds with Shift never firing (`toggle_hud=Shift_L+6`): the key listener stored only the shifted keysym (`asciicircum`), so the binding never matched; pressed keys now keep their keysyms at every shift level, as on X. In a nested KWin test the binding fired 3/3 times with the fix and 0/3 on master. [#2228](https://github.com/flightlessmango/MangoHud/pull/2228), merged as submitted 48 minutes after opening, fixes [#2039](https://github.com/flightlessmango/MangoHud/issues/2039).
- **[MangoHud](https://github.com/flightlessmango/MangoHud)**: fixed a segfault when an X11 app (SDL3) calls `eglGetDisplay()`: the hook read the display's first pointer as a `wl_interface*` and followed junk; it now compares the address with `&wl_display_interface`, as Mesa does. Crashed 5/5 runs on master, 0/5 with the fix, on NVIDIA and Mesa. [#2226](https://github.com/flightlessmango/MangoHud/pull/2226), merged as submitted, fixes [#2205](https://github.com/flightlessmango/MangoHud/issues/2205).
- **[GitPython](https://github.com/gitpython-developers/GitPython)**: fixed `Diff` losing the blob ids (and, without a mode change, the modes) of files that `git diff -B` reports as rewritten: Git writes a `dissimilarity index N%` line before the `index` line and the header pattern stopped there. The new test uses real `git diff -B --full-index` output and fails on the old parser under both the `cli` and `gix` backends. [#2353](https://github.com/gitpython-developers/GitPython/pull/2353), merged as submitted about 3 hours after opening.
- **[GitPython](https://github.com/gitpython-developers/GitPython)**: fixed `FetchInfo.note` always coming back empty after `Remote.fetch()`: Git writes the note (for example `(forced update)`) after two spaces, but the result pattern expected four, so the optional group silently matched nothing; the bug predates the 3.2 rewrite. Two tightened tests fail on the old code and pass with the fix under both the `cli` and `gix` backends. [#2351](https://github.com/gitpython-developers/GitPython/pull/2351), merged.
- **[MangoHud](https://github.com/flightlessmango/MangoHud)**: fixed the FPS limit snapping back to its first value when switching presets: `toggle_preset` rebuilt the limiter and dropped the limit picked with `toggle_fps_limit`. It now keeps that choice when the new preset has the same `fps_limit` list (30 -> 60 -> 30 on master, 30 -> 60 -> 60 with the fix in a glxgears test). [#2203](https://github.com/flightlessmango/MangoHud/pull/2203), merged as submitted, fixes [#2065](https://github.com/flightlessmango/MangoHud/issues/2065).
- **[MangoHud](https://github.com/flightlessmango/MangoHud)**: removed the empty strip under the last row of the `hud_compact` overlay: the window ended a fixed 11 px past the text even with zero padding. It now ends at the last line (plus room for descenders and the outline); the gap under the text went from 4/3/2 px to 0 at font sizes 16/24/64, other layouts unchanged. [#2201](https://github.com/flightlessmango/MangoHud/pull/2201), merged as submitted, fixes [#2111](https://github.com/flightlessmango/MangoHud/issues/2111).
- **[MangoHud](https://github.com/flightlessmango/MangoHud)**: fixed `cpu_custom_temp_sensor=coretemp,temp1` reading the wrong sensor: the prefix match picked `temp10_input` (Core 8 on an i9-14900KF) over the package temperature in `temp1_input`; it now prefers the exact input name. [#2204](https://github.com/flightlessmango/MangoHud/pull/2204), merged.
- **[ProtonUp-Qt](https://github.com/DavidoTek/ProtonUp-Qt)**: the main window now remembers its size, maximized state and (on X11) its position across restarts, closing a feature request open since 2024. Shared save/restore helpers for other windows, a maximized window keeps its normal size, and a stored size larger than the current screen is clamped; the test suite went from 162 to 171. [#669](https://github.com/DavidoTek/ProtonUp-Qt/pull/669), merged as submitted. A checksum mismatch on a downloaded Proton archive now shows a "Download Error!" dialog instead of leaving the progress bar stuck at 99% (one new parametrized test, 178 passing) [#672](https://github.com/DavidoTek/ProtonUp-Qt/pull/672), and the Proton-RTSP description tells users about the one-time `steam://unlockh264/` step without which most videos fail to play [#671](https://github.com/DavidoTek/ProtonUp-Qt/pull/671); both merged as submitted.
- **[three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh)**: fixed parallel BVH worker builds of geometry whose arrays are views into a larger buffer (as GLTFLoader produces): the workers got the rest of the buffer as extra vertices, or threw a RangeError when its length wasn't a multiple of 4. A new test matrix field covers it; 81 of its 576 cases failed before the fix, all pass after. [#1002](https://github.com/gkjohnson/three-mesh-bvh/pull/1002), merged.
- **[three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh)**: made the BVH worker builds copy the geometry buffers by default instead of transferring them, so the mesh stays readable while a build runs and interleaved or normalized positions now build correctly in the workers (normalized ones used to be read as raw integers); the copy costs 44 ms on a 4M-triangle mesh and transferring stays available as an opt-in. Reworked to the maintainer's design over two review rounds; worker tests cover indexed, non-indexed, interleaved and normalized geometry. [#979](https://github.com/gkjohnson/three-mesh-bvh/pull/979), merged.
- **[three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh)**: matched `PointsBVH` and `LineSegmentsBVH` raycasting to three.js r188, which now scales the point/line hit threshold by the object's largest world-space scale; without it the BVH and three.js disagree on hits for non-uniformly scaled objects. Follows my three.js report on the same bug; master fails the 4 new tests under r188. [#983](https://github.com/gkjohnson/three-mesh-bvh/pull/983), merged.
- **[Lutris](https://github.com/lutris/lutris)**: fixed a 0.5.23 regression where Lutris could fail to open its main window: building the libretro runner downloaded RetroArch's core info at startup on the UI thread, even for people who never installed RetroArch, and a timed-out download killed window creation; also fixed cores like mgba getting no platform. Reworked to the maintainer's smaller design in review, 4 tests (2 fail on master). [#7031](https://github.com/lutris/lutris/pull/7031), merged.
- **[MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js)**: fixed Arabic and Persian map labels looking cut at every letter join when drawn with a thin text halo, a regression from the 5.24.0 single-pass halo speedup; only tiles that contain cursive-script labels go back to a separate halo pass, so Latin-only maps keep the faster path (worker parse bench within noise). New render test fails on main. [#9009](https://github.com/maplibre/maplibre-gl-js/pull/9009), merged, fixes [#8949](https://github.com/maplibre/maplibre-gl-js/issues/8949).
- **[Supavisor](https://github.com/supabase/supavisor)**: made the Supabase connection pooler tell clients when it drops startup options it doesn't pass on to Postgres (for example `options=-c statement_timeout=…`), which used to be ignored silently: one NOTICE lists every unknown option, as the maintainer asked; reworked to his design in review (Elixir). [#1273](https://github.com/supabase/supavisor/pull/1273), merged, fixes [#1272](https://github.com/supabase/supavisor/issues/1272).
- **[three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh)**: added compressed WebGPU vertex attribute types (`oct16` normals/tangents, `2x16float` uvs, `4x16float` colors), cutting the path tracer vertex layout from 68 to 36 bytes per vertex; decoded directions within 2e-4 radians in the GPU tests. [#982](https://github.com/gkjohnson/three-mesh-bvh/pull/982), merged.
- **[Lutris](https://github.com/lutris/lutris)**: fixed Wine desktop integration for the Templates folder (open since 2022): new prefixes no longer link it to `~/Templates`, and turning integration on no longer fails with an IndexError on every launch; 4 tests, 3 fail without the fix. [#7010](https://github.com/lutris/lutris/pull/7010), merged.
- **[three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh)**: packed the index and vertex attributes into one WebGPU storage buffer, freeing one of the shader's limited storage bindings (the default limit is 8 per stage) for kernels already at the limit, and added a `getTriangleIndices` shader function used by raycasts and closest-point queries; a requested follow-up to #969, written to the maintainer's plan. [#980](https://github.com/gkjohnson/three-mesh-bvh/pull/980), merged.
- **[three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh)**: packed WebGPU vertex attributes tightly into one `u32` buffer and added `getVertex`/`getVertexPosition` shader functions; a second UV set used to read zeros from padding, and a position + two UV sets now takes 28 bytes per vertex instead of 48. The maintainer is porting his path tracer to it. [#969](https://github.com/gkjohnson/three-mesh-bvh/pull/969), merged.
- **[colyseus](https://github.com/colyseus/colyseus)**: stopped the matchmaker from telling clients a room was "already full" whenever a seat reservation failed for another reason (a throwing remote room, an IPC timeout on a healthy process, a local throw); the real cause now reaches the client, 3 new MatchMaker tests fail without the fix. [#1001](https://github.com/colyseus/colyseus/pull/1001), merged and released in @colyseus/core 0.18.28.
- **[three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh)**: made a failed parallel BVH build reject instead of hanging, which also left the worker stuck for every later build; reworked to the maintainer's single-handler design in review, worker change down to ~25 lines, new WorkerPool tests (2 of 3 fail without the fix). [#963](https://github.com/gkjohnson/three-mesh-bvh/pull/963), merged.
- **[three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh)**: made WebGPU geometry packing copy vertex attributes straight from their backing arrays instead of through per-vertex accessors: 2.1x faster for positions and up to 7.2x with normals and UVs on 12.6M vertices, byte-identical output. [#958](https://github.com/gkjohnson/three-mesh-bvh/pull/958), merged.
- **[Lutris](https://github.com/lutris/lutris)**: repaired broken Pango markup that left nine UI strings blank in five translations (Greek, French, Brazilian Portuguese, both Chinese), plus a test that parses every translated markup string. [#7006](https://github.com/lutris/lutris/pull/7006), merged.
- **[Lutris](https://github.com/lutris/lutris)**: stopped a missing Wine version from silently upgrading a game's plain Wine prefix to Proton, a one-way conversion; reworked to the maintainer's narrower rule in review, 7 tests (3 fail without the fix). [#7004](https://github.com/lutris/lutris/pull/7004), merged.
- **[three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh)**: fixed WebGPU camera rays losing precision far from the world origin (up to 42 px off at 1080p). [#956](https://github.com/gkjohnson/three-mesh-bvh/pull/956), merged.
- **[MangoHud](https://github.com/flightlessmango/MangoHud)**: added `cpu_max_core_load`, so a single-thread bottleneck shows up next to the averaged CPU load. [#2198](https://github.com/flightlessmango/MangoHud/pull/2198), merged.
- **[colyseus/schema](https://github.com/colyseus/schema)**: found an `ArraySchema.sort()` client desync with a differential fuzzer; co-author of the fix in 5.0.44, with my regression tests in the release ([#250](https://github.com/colyseus/schema/pull/250)). Also reported a `splice()` desync, fixed in 5.0.45 ([#252](https://github.com/colyseus/schema/issues/252)).

</details>

---

## Experience

**Day job:** AI & automation developer · May 2025 – present. <sub>Proprietary work, so no details here; glad to talk about it in person.</sub>

**Before that:** financial audit at PwC, 2024 – May 2025.

**Open-source maintainer · [crucible](https://github.com/JROtto5/crucible)**
I design, evaluate and release an AI code reviewer. Changes are measured against a labelled bug eval and a public review benchmark with bars I set before each run, and the results go in the open, wins and losses alike.

**Open-source contributor** · 87 merged PRs in 19 projects, in Rust, Python, TypeScript, C++, C, Go, Elixir and WGSL: [all of them above](#selected-open-source-contributions).


**Education:** University of Dayton, B.S.B.A. in Accounting, 2023

**Stack I use daily:** Python, TypeScript/JavaScript, SQL (PL/pgSQL) · PostgreSQL/Supabase (migrations, row-level security, PostgREST) · AWS Lambda, SAM, EventBridge, SQS, CloudWatch · React, Vite, Tailwind, shadcn/ui · Vercel · GitHub Actions, Docker, pytest, Playwright · LLM agents, MCP servers, eval harnesses

---

## Activity

<p align="center">
  <img src="assets/stats.svg" width="100%" alt="Contribution telemetry, last 12 months">
</p>
<p align="center">
  <img src="assets/activity.svg" width="49%" alt="Contributions per month">
  <img src="assets/breakdown.svg" width="49%" alt="Activity breakdown: commits, PRs, issues, reviews">
</p>

<sub>Many of these PRs are opened by coding agents I orchestrate. Every one gets AI review and a human approval before it merges. Generated from the GitHub API by <a href="tools/gen_stats.py">tools/gen_stats.py</a>.</sub>

---

## How I'd work with your team

- **I write it down first.** Changes to customer-facing paths start with a short design note and a golden-output diff.
- **I reproduce before I fix.** Every upstream PR above comes with a test that fails on the old code, or a measured before/after.
- **I measure before I automate.** Shadow mode, precision targets, then rollout.
- **I work across the whole stack**: rendering and netcode, Postgres and AWS, kernel and driver debugging.
- **I use AI tools with guardrails**, and I can tell you exactly where they help and where they don't.

---

## Products & tools

<table>
<tr>
<td width="62%" valign="top">

### 📊 [The Edge Board](https://nfl-edge-kappa.vercel.app) · [source](https://github.com/JROtto5/nfl-edge)
A just-for-fun project: **every NFL and college play coming up**, with the best DraftKings/FanDuel price, in one clean list. Picks only, no betting service. It's an installable PWA that works offline.
- **One list, one card**: spreads, totals, moneylines and player TDs, split into plays and leans, with search by team, player or market ("niners", "cfp" and "kansas city" all work).
- **Its own model**: least-squares power ratings blended with a matchup model, adjusted for weather, injuries, rest and line movement. College percentages are shown **calibrated**, because the raw model was overconfident.
- **Honest record**: every pick is frozen when published and graded against the final score and the closing line. The headline is the fair test since the rules were set, not the flattering replay.
- **Parlay maker**, a price-change log, and an abstain rule: no play when no signal clears the bar.

<sub>JS · Vercel serverless + cron grading · Vercel Blob · web push · Lighthouse 100 performance on mobile · MIT</sub>

</td>
<td width="38%" valign="top">
<a href="https://nfl-edge-kappa.vercel.app"><img src="assets/edge-plays.jpg" width="100%" alt="The Edge Board: upcoming plays with DraftKings and FanDuel prices"></a>
</td>
</tr>
</table>

**🃏 [upstream-card](https://github.com/JROtto5/upstream-card)**: a GitHub Action and CLI that turns your merged PRs in other people's projects into a profile card (the one above). It counts public repos only, splits GitHub's 1,000-result search cap into date windows, and has zero dependencies.

**🏈 [Draft War Room](https://github.com/JROtto5/draft-war-room)**: a fantasy-football decision tool. It runs Monte Carlo survival and title odds, builds a start/sit consensus across three providers, and has a waiver radar and trade sims. It's an MIT-licensed, zero-build PWA that auto-deploys to Vercel.


---

## Linux

### [SITH OS](https://github.com/JROtto5/sith-os): my own Arch Linux distribution
It's built with `archiso`: an installable live ISO with a Calamares graphical installer, **~240 curated packages and 11 custom commands**, themed end to end from bootloader to Plymouth, SDDM, KDE Plasma and the Kitty terminal.

I daily-drive Arch on a 4-monitor RTX 5070 Ti workstation, write my own **Plasma 6 widgets** and **KWin effect patches**, and debug the kernel/driver/compositor stack myself. One example: tracing a multi-monitor lag problem to an nvidia-open driver regression that dropped the GPU's PCIe link to Gen 1.

---

## Games

What I build for fun: a browser FPS with its own multiplayer server, browser games you can play now, and a short film rendered from code.

<p align="center">
  <a href="https://www.dotslayer.live"><img src="https://img.shields.io/badge/▶_PLAY-DOTSLAYER-00c8ff?style=for-the-badge&labelColor=0b0b12"></a>
  <a href="https://jrotto5.github.io/neon-spin/"><img src="https://img.shields.io/badge/▶_PLAY-NEON_SPIN-ff2e63?style=for-the-badge&labelColor=0b0b12"></a>
  <a href="https://dragon-front-delta-one.vercel.app/"><img src="https://img.shields.io/badge/▶_PLAY-DRAGON_FRONT_BETA-ff2e63?style=for-the-badge&labelColor=0b0b12"></a>
</p>

<p align="center">
  <a href="case-studies/dragon-front.md"><img src="assets/cards/dragon-front.svg" width="49%" alt="Dragon Front"></a>
  <a href="https://github.com/JROtto5/dot-universe"><img src="assets/cards/dot-universe.svg" width="49%" alt="Dot Universe"></a>
  <a href="https://github.com/JROtto5/neon-spin"><img src="assets/cards/neon-spin.svg" width="49%" alt="NEON SPIN"></a>
</p>

### Dragon Front

<p align="center">
  <img src="assets/dragon-front-trailer.webp" alt="Dragon Front trailer: Forbidden Court, Neon Kowloon, Great Wall Pass" width="100%">
</p>

<p align="center">
  <a href="https://dragon-front-delta-one.vercel.app/"><img src="https://img.shields.io/badge/▶_PLAY_THE_WEB_BETA-in_your_browser-ff2e63?style=for-the-badge&labelColor=0b0b12"></a>
  <a href="https://github.com/JROtto5/dragon-front-releases"><img src="https://img.shields.io/badge/RELEASES-dragon--front--releases-2ef2c8?style=for-the-badge&labelColor=0b0b12"></a>
</p>

**A fast, boots-on-the-ground military FPS that runs in the browser.** Jade Dragons vs Crimson Tigers, 2049. It has Steamworks integration and a [web beta you can play now](https://dragon-front-delta-one.vercel.app/); builds and notes are in [dragon-front-releases](https://github.com/JROtto5/dragon-front-releases), and the source stays private until launch. There's no engine: Three.js plus plain ES modules, so I own the render loop and the network loop.

<table>
<tr><td nowrap>📈 <b>Scale</b></td><td><b>1,190+ commits · 324 modules · 94k lines of JS · 150 test scripts</b> · 35 design docs (art bible, balance, campaign scripts, store page, release checklist)</td></tr>
<tr><td nowrap>🌐 <b>Netcode</b></td><td>My own <b>authoritative Node match server</b> (~5k lines): binary delta-snapshot codec, client prediction, lag compensation, lobby host hand-off, server browser, parties, spectator/caster mode, bot backfill, and a packaged dedicated server</td></tr>
<tr><td nowrap>🎮 <b>Content</b></td><td>10-mission campaign with cutscenes · <b>20 maps</b> · 52 weapons · Domination, Hardpoint, S&amp;D, CTF, Gun Game, Infected, Gunfight 2v2 · Ranked seasons · <b>Dynasty Defense</b> co-op horde · <b>Ground War</b>: 20v20 with bot backfill, five flags, vehicles</td></tr>
<tr><td nowrap>🤖 <b>AI</b></td><td>Squad-level bot director (attack/defend orders) and per-bot LOD (frustum + distance tiers) for 40-combatant Ground War matches</td></tr>
<tr><td nowrap>✨ <b>Rendering</b></td><td>Custom post pipeline (GTAO, bloom, SMAA, color grade), procedural PBR textures, HDRI lighting, per-map weather</td></tr>
<tr><td nowrap>🕹️ <b>Platforms</b></td><td>Gamepad with aim assist and rumble · Steamworks, Workshop and Steam Input · Steam Deck mode · touch controls for phones</td></tr>
<tr><td nowrap>🧪 <b>Quality</b></td><td>Headless bots that play matches and screenshot them · map validators · perf harnesses · a deterministic trailer pipeline (the clip above is its output)</td></tr>
<tr><td nowrap>📜 <b>Licensing</b></td><td>Every third-party asset is logged with its source and license, with CC0/CC BY credits in game</td></tr>
</table>

<p align="center">
  <img src="assets/dragon-front-keyart.jpg" width="98.5%" alt="Dragon Front key art">
  <img src="assets/dragon-front-kowloon.jpg" width="49%" alt="Neon Kowloon in a thunderstorm">
  <img src="assets/dragon-front-groundwar.jpg" width="49%" alt="Ground War on Yangtze Front">
</p>

**→ [Read the engineering case study](case-studies/dragon-front.md)**: the netcode, the bot AI, rendering budgets and automated playtesting. I'm happy to demo it live.

### More games & creative code

<table>
<tr>
<td width="50%" valign="top">

### 🔵 [Dot Universe](https://github.com/JROtto5/dot-universe) · [**▶ play**](https://www.dotslayer.live)
Two browser games on one account: **DotSlayer**, a 150-floor roguelike shooter with 6 classes, a boss every 10 floors, challenge modes and global leaderboards, and **Dot Clicker**, an idle empire with prestige. Progress in each one boosts the other.

<a href="https://www.dotslayer.live"><img src="assets/dotslayer-gameplay.jpg" width="100%" alt="DotSlayer gameplay"></a>

<sub>Next.js 14 · Phaser 3 · Supabase auth, cloud saves, leaderboards</sub>

### 🎰 [NEON SPIN](https://github.com/JROtto5/neon-spin) · [**▶ play**](https://jrotto5.github.io/neon-spin/)
An idle/incremental game in **one self-contained HTML file with no build step**: up to 7 reels, 40 upgrades, 39 achievements, VIP perks and an Ascension prestige layer.

</td>
<td width="50%" valign="top">

### 🎬 LUMEN: a short film rendered from code
A **4-minute animated short** where every frame is drawn in Python (pycairo + numpy, 1080p/24fps). It uses a timeline-driven scene system, synthesized voices, and a mixed score and SFX. A tiny robot lighthouse keeper gives up its own heart to light the lamp.

<img src="assets/lumen.gif" width="100%" alt="LUMEN lighthouse in a storm">
<img src="assets/lumen-still.jpg" width="100%" alt="LUMEN still">

</td>
</tr>
</table>

---
<p align="center">
  <b>Developer · AI &amp; Automation Specialist.</b> Open to AI, automation, platform and game dev roles. I'm happy to walk through crucible, my upstream work or any architecture above.
</p>
