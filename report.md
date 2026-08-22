# Compatibility Date Repro Report

## Issue summary

User-reported scenario:

- Around `2026-08-10 05:15` in Asia/Singapore (`UTC+08:00`), the user ran:
  - `pnpm create cloudflare@latest yunhanxiao --framework=astro`
- The generated `wrangler.jsonc` looked like:

```json
{
  "$schema": "./node_modules/wrangler/config-schema.json",
  "compatibility_date": "2026-08-09",
  "compatibility_flags": ["global_fetch_strictly_public"],
  "name": "yunhanxiao",
  "main": "@astrojs/cloudflare/entrypoints/server",
  "assets": {
    "directory": "./dist",
    "binding": "ASSETS"
  },
  "observability": {
    "enabled": true
  }
}
```

- An error occurred, but the user did not preserve the exact message.
- Changing `"compatibility_date"` from `"2026-08-09"` to `"2026-08-08"` fixed the issue.

Expected behavior:

- The generated Astro + Cloudflare project should work with the generated `compatibility_date`.

Actual behavior:

- `2026-08-09` fails, while `2026-08-08` works.

## Outcome

Status: reproduced

The failure is reproducible and is caused by a future-date rejection in the bundled Cloudflare runtime:

- `wrangler@4.120.0` bundles `workerd@1.20260801.1`
- the embedded runtime supports compatibility dates only up to `2026-08-08`
- `2026-08-09` is rejected exactly as the user described

## Key findings

### 1. What versions were current at the user’s reported time

The user’s reported local time `2026-08-10 05:15` Asia/Singapore corresponds to `2026-08-09 21:15 UTC`.

Using npm registry metadata:

- `create-cloudflare@2.70.18` was published on `2026-08-07T10:48:33.445Z`
- `create-cloudflare@2.71.0` was published later on `2026-08-11T19:22:10.828Z`
- Therefore `create-cloudflare@latest` at the reported time would have resolved to `2.70.18`

- `wrangler@4.120.0` was published on `2026-08-07T11:13:55.859Z`
- `wrangler@4.120.1` was published later on `2026-08-10T17:09:04.257Z`
- Therefore the latest `wrangler` available at the reported time was `4.120.0`

### 2. How `pnpm create cloudflare --framework=astro` reaches this config

From the published `create-cloudflare@2.70.18` package:

- It dispatches Astro framework creation to `create-astro@5.2.3`
- For Astro workers projects, C3 later runs:
  - `npx astro add cloudflare -y`

Evidence from the published `create-cloudflare@2.70.18` tarball:

- `/private/tmp/c3-inspect/extracted/package/dist/cli.js`
- `/private/tmp/c3-inspect/extracted/package/templates/astro/workers/c3.ts`

The generated `wrangler.jsonc` shape the user reported matches Astro’s `astro add cloudflare` stub, not a C3 static template:

- schema path
- `main: "@astrojs/cloudflare/entrypoints/server"`
- `assets.directory: "./dist"`
- `assets.binding: "ASSETS"`
- `observability.enabled: true`

This means the final `compatibility_date` in the user’s project came from Astro’s Cloudflare scaffolding step.

### 3. Why the generated date was `2026-08-09`, not `2026-08-10`

Astro’s Cloudflare scaffolding writes:

```ts
new Date().toISOString().slice(0, 10)
```

That uses the UTC calendar date, not the local machine date.

So if the user ran the command around:

- local time: `2026-08-10 05:15` Asia/Singapore
- UTC time: `2026-08-09 21:15`

then the generated date would correctly be:

- `2026-08-09`

not `2026-08-10`.

Evidence in repo:

- `packages/astro/src/cli/add/index.ts`

Historical evidence:

- commit `79d86b88ef199d6a2195584ec53b225c6a9df5f9` changed `astro add cloudflare` to use `new Date().toISOString().slice(0, 10)` directly, removing the previous logic that tried to derive a valid workerd date from local packages

### 4. Why `2026-08-09` fails but `2026-08-08` works

From npm metadata for `wrangler@4.120.0`:

- dependency `workerd: 1.20260801.1`

From the published `@cloudflare/workerd-darwin-arm64@1.20260801.1` binary:

- the binary contains both `2026-08-01` and `2026-08-08`
- this matches the known behavior that the local runtime only supports dates up to a short buffer after its build date

Direct binary evidence:

- `grep -a -n "2026-08-0" /private/tmp/workerd-bin-inspect/extracted/package/bin/workerd`

Relevant hit:

```text
... 2026-08-08 ... 2026-08-01 ...
```

This matches the Astro monorepo’s own Cloudflare fix note:

- commit `8cb1f42e378bfe6d2989f7c4edb3ccd45eca1f4f`
- comment says the bundled `workerd` binary can reject dates beyond its max supported date, with a roughly 7-day buffer from build date

## Reproduction setup

I created a minimal repro project:

- `triage/compat-date-2026-08-09/repro-minimal`

Files:

- `package.json`
- `src/index.ts`
- `wrangler-2026-08-09.jsonc`
- `wrangler-2026-08-08.jsonc`

Installed:

- `wrangler@4.120.0`

## Reproduction steps

### Step A: install the historical Wrangler version

In `triage/compat-date-2026-08-09/repro-minimal`:

```bash
npm install --save-dev wrangler@4.120.0
```

### Step B: run with the failing date

```bash
./node_modules/.bin/wrangler dev --config wrangler-2026-08-09.jsonc --port 8791
```

Observed result:

```text
⎔ Starting local server...
✘ [ERROR] service core:user:compat-date-repro: This Worker requires compatibility date "2026-08-09", but the newest date supported by this server binary is "2026-08-08".

✘ [ERROR] The Workers runtime failed to start. There was likely a problem with the workerd binary or your configuration.

Runtime stderr:
{"timestamp":"1787400207424","level":"error","source":"src/workerd/server/json-logger.c++:127","message":"service core:user:compat-date-repro: This Worker requires compatibility date \"2026-08-09\", but the newest date supported by this server binary is \"2026-08-08\".","context_depth":0}
```

This is a direct reproduction of the reported behavior.

### Step C: run with the working date

```bash
./node_modules/.bin/wrangler dev --config wrangler-2026-08-08.jsonc --port 8792
```

Observed result:

```text
⎔ Starting local server...
[wrangler:info] Ready on http://localhost:8792
```

So the one-day rollback from `2026-08-09` to `2026-08-08` is sufficient to make the local runtime start.

## Additional attempted paths

I also tested:

```bash
./node_modules/.bin/wrangler types --config wrangler-2026-08-09.jsonc
./node_modules/.bin/wrangler types --config wrangler-2026-08-08.jsonc
```

Both succeeded.

Conclusion:

- `wrangler types` is not the trigger
- the failure occurs when the local runtime is actually started, such as `wrangler dev`

## Related source observations

### Astro source

Current repo file:

- `packages/astro/src/cli/add/index.ts`

Relevant behavior:

- scaffolds `wrangler.jsonc` for Cloudflare
- writes `compatibility_date` as UTC “today”
- does not clamp to workerd’s max supported date

### C3 source

Published `create-cloudflare@2.70.18`:

- Astro workers setup runs `npx astro add cloudflare -y`
- so C3 inherits whatever compatibility-date policy Astro uses

The published C3 package also contains a helper named `getWorkerdCompatibilityDate()`, but in `2.70.18` it simply returns today’s UTC date rather than reading a true max-supported runtime date.

Relevant snippet from the published tarball:

```js
function getWorkerdCompatibilityDate(_projectPath) {
  const s = spinner();
  s.start("Retrieving current workerd compatibility date");
  const date = getTodaysCompatDate();
  s.stop(`${brandColor("compatibility date")} ${dim(date)}`);
  return date;
}
```

This is misleadingly named, but for the user’s final `wrangler.jsonc`, the important date source was still Astro’s `astro add cloudflare`.

## Root-cause theory

High confidence:

1. `create-cloudflare@2.70.18` used `create-astro@5.2.3`
2. C3’s Astro worker setup ran `astro add cloudflare -y`
3. Astro generated `wrangler.jsonc` with `compatibility_date = new Date().toISOString().slice(0, 10)`, which is UTC-based
4. At the user’s local time, the UTC date was still `2026-08-09`
5. The installed `wrangler@4.120.0` used `workerd@1.20260801.1`
6. That runtime only supported dates through `2026-08-08`
7. Therefore local runtime startup failed immediately for `2026-08-09`
8. Changing to `2026-08-08` brought the config back within the binary’s supported range

## Reproduction verdict

Reproduced.

Minimal reliable reproduction:

1. Install `wrangler@4.120.0`
2. Use a config with `compatibility_date: "2026-08-09"`
3. Run `wrangler dev`
4. Observe the exact runtime rejection:
   - requested `2026-08-09`
   - newest supported `2026-08-08`

Control case:

1. Change only the date to `2026-08-08`
2. Run `wrangler dev`
3. Observe successful local startup

## Diagnosis

### Root cause

The scaffolded Cloudflare config is writing `compatibility_date` from the current UTC day, not from a date that is known to be accepted by the bundled `workerd` binary.

In Astro, that happens in [`packages/astro/src/cli/add/index.ts`](../../packages/astro/src/cli/add/index.ts):

- `compatibilityDate` is set with `new Date().toISOString().slice(0, 10)`
- the generated `wrangler.jsonc` is then filled from that value

For the user’s run, that UTC date was `2026-08-09`.

The local runtime in `wrangler@4.120.0` bundled `workerd@1.20260801.1`, and that binary only accepted compatibility dates through `2026-08-08`. The runtime error therefore happens when `wrangler dev` starts the worker, not when the config is generated.

### Why this is the failure mode

The exact repro output from `wrangler dev` says:

- requested date: `2026-08-09`
- newest supported date: `2026-08-08`

So the generated config is valid JSON, but invalid for the runtime binary shipped with that Wrangler version.

### Affected code paths

- [`packages/astro/src/cli/add/index.ts`](../../packages/astro/src/cli/add/index.ts:67-81)
  - generates the Cloudflare scaffold
  - sources `compatibility_date` from UTC "today"

- [`packages/integrations/cloudflare/src/wrangler.ts`](../../packages/integrations/cloudflare/src/wrangler.ts:7-12,65-75)
  - shows the adapter-side mitigation pattern
  - uses a hard-coded conservative default date instead of "today"

- [`packages/astro/CHANGELOG.md`](../../packages/astro/CHANGELOG.md:2162-2164)
  - documents the earlier policy change that switched `astro add cloudflare` to today's date
  - that simplification is what makes the scaffold sensitive to runtime lag

- [`packages/integrations/cloudflare/CHANGELOG.md`](../../packages/integrations/cloudflare/CHANGELOG.md:540)
  - records the same class of failure in the Cloudflare adapter path
  - confirms the underlying issue is a `workerd` maximum-date mismatch

### Affected cases

This hits any newly scaffolded Astro + Cloudflare project when the generated UTC date is newer than the maximum compatibility date accepted by the installed `workerd` binary.

It is not specific to C3 itself. `create-cloudflare` just invokes the Astro Cloudflare setup path and inherits the generated `wrangler.jsonc`.

### Suggested fix approach

Stop treating "UTC today" as the authoritative compatibility date for scaffolding.

Safer options are:

1. clamp the generated date to the newest date supported by the installed `workerd`/`wrangler` bundle, or
2. reuse a conservative default date that is known to work with the bundled runtime

The current adapter-side default already follows the conservative approach.

### Confidence

High.

The repro is direct, the runtime error is explicit, and the source path that emits the date is isolated. The only caveat is that the exact cutoff date depends on the specific Wrangler/workerd pair that `create-cloudflare` pulled in at install time.

## Verification verdict

Claim under verification:

- A freshly generated Astro + Cloudflare project should work with the scaffolded `compatibility_date` value.

Verdict:

- `bug`

Confidence:

- `high`

Why this is a bug:

- The scaffold in [`packages/astro/src/cli/add/index.ts`](../../packages/astro/src/cli/add/index.ts#L201-L208) writes `compatibility_date` from `new Date().toISOString().slice(0, 10)`, so it assumes the UTC day is always safe.
- The changelog for that change says it was intentional at the time because today’s date was believed to be supported by the Workers runtime via workers-sdk PR 13051 (`packages/astro/CHANGELOG.md` line 2164).
- That assumption was incomplete: the runtime binary can lag behind UTC and reject a “today” date if its embedded maximum compat date is still behind.
- The later follow-up fix in [`packages/integrations/cloudflare/src/wrangler.ts`](../../packages/integrations/cloudflare/src/wrangler.ts#L7-L12) explicitly documents this same release-lag failure mode and hard-codes a conservative default instead.

External evidence that matches the diagnosis:

- Cloudflare’s own issue tracker records that `workerd` has a maximum supported compatibility date and that running a worker past that date should fail rather than silently adjusting the date: https://github.com/cloudflare/workers-sdk/issues/12374
- `workerd` documents that its version number is effectively the newest compatibility date it supports, so “today” is not guaranteed to be valid on older binaries: https://github.com/cloudflare/workerd

Bottom line:

- This is not an intended failure mode for new Astro scaffolding.
- It is a release-lag bug caused by using the current UTC date as the default without checking whether the bundled runtime can actually accept it.
- The user’s one-day rollback to `2026-08-08` worked because it moved the config back inside the binary’s supported range.
