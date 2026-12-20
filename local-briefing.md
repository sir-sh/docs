# A morning briefing for one project

**Preview** · Run `sir routine --help` first. If that command is missing, your installed version does not include recurring checks. The [standard quick start](QUICKSTART.md) covers existing releases.

Use a trusted project with a root `package.json` or `composer.json` and the matching lockfile. On macOS or Linux, use a private home directory and PHP with PDO SQLite. Work from the same directory and OS account throughout. These checks run locally without a subscription, model, microphone or network.

## Check once

Save the following as `.sir/workflows/project-briefing.yml` in the project. If the file exists, compare the contents before changing anything. This definition matches the [workflow proposal](https://github.com/sir-sh/workflows/pull/5).

```yaml
description: Check root manifests, lockfiles and disk space without a model or network.
steps:
  - name: Validate root manifests
    task: project.manifests
  - name: Check for matching lockfiles
    task: project.lockfiles
  - name: Check available project storage
    task: project.capacity
```

```sh
sir run project-briefing --dry-run --non-interactive
sir run project-briefing --non-interactive
```

The dry run previews the steps. The second command checks the files. Each root manifest must be a regular, unlinked JSON object of at most 1 MiB. Sir checks lockfile presence only and requires 1 GiB of free space. In a monorepo, start from the directory with the shared lockfile.

## Ask Sir

Run `sir start` and open the private address in your terminal. Keep the URL on your computer. Try **Morning briefing**, **What needs attention?** or `@catalog find release`. The two local specialists answer a fixed set of commands. The conversation disappears when you leave the page. A normal terminal run does not create a dashboard request. To see recurring results, add a routine below.

Text routing and bundled catalog suggestions work offline. The live registry requires a connection. Review every proposed installation and approve requested runs separately from the terminal. If you opt into the existing provider voice input, microphone audio goes to OpenAI. Read-aloud requires a local English voice. Keep secrets out of messages.

## Schedule and inspect

```sh
sir routine add project-briefing --every=60
sir routine tick
sir routine list --json
sir routine preview project-briefing
```

The first tick runs the check immediately. Look for `succeeded` and one attempt. Repeating the tick a minute later skips this hourly check. Each tick covers **all due routines in the current project** and returns a nonzero exit code for new failures. The preview reconstructs only known task names, compares them with the bundled registry and uploads nothing.

Adding a routine does not start a timer. To keep it running, configure your OS scheduler under the same user. For example, adapt the paths in this cron entry for your trusted project, PHP and Sir installation. Check your scheduler's output handling before enabling it because routine names and timestamps may be private.

```cron
* * * * * cd /absolute/path/to/project && /absolute/path/to/php /absolute/path/to/sir routine tick --json
```

Missed intervals coalesce into one run. Scheduling accepts one to twenty input-free built-in project checks. Shell steps, methods and custom task arguments are ineligible.

## Resolve a failure

- **project.manifests** · Check for a missing or malformed root manifest, a symlink or an oversized file.
- **project.lockfiles** · Restore the appropriate lockfile using the project's normal dependency process.
- **project.capacity** · Check free space and filesystem access.
- **review_revision** · Inspect changes to the workflow and runner. Remove and add the routine again only after accepting the new definition.
- **interrupted** · A tick found an unfinished claim older than five minutes. Verify that no check is still running before resuming.

Sir groups repeated failures by check. A successful check clears its own issue. A later check that did not run stays unresolved. Inspect **Needs attention** on Home for these issues and recent failed dashboard requests. Routine state lives under `~/.sir/routines` and is bound to the project directory and its filesystem identity. Remove the schedule before moving the directory.

```sh
sir routine pause project-briefing
sir routine resume project-briefing
sir routine remove project-briefing
```

Resume makes the routine due at the next tick. Removal deletes its local counters. Disable the scheduler entry when nothing else needs it. Stop the dashboard with Ctrl+C.
