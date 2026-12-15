# Quickstarts: RimWorld dev quicktest scenarios

[![Steam Workshop](https://img.shields.io/badge/Steam_Workshop-Quickstarts-1b2838?logo=steam&logoColor=white)](https://steamcommunity.com/sharedfiles/filedetails/?id=3793646067)
[![Discord](https://img.shields.io/badge/Discord-Cryptiks_Mods-5865F2?logo=discord&logoColor=white)](https://discord.gg/tbcKN8e4mZ)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=RimWorks_Rimworld-Quickstarts&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=RimWorks_Rimworld-Quickstarts)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=RimWorks_Rimworld-Quickstarts&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=RimWorks_Rimworld-Quickstarts)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=RimWorks_Rimworld-Quickstarts&metric=coverage)](https://sonarcloud.io/summary/new_code?id=RimWorks_Rimworld-Quickstarts)

<img src="https://raw.githubusercontent.com/RimWorks/Rimworld-Quickstarts/main/About/ModIcon.png" alt="Quickstarts icon" width="96" align="right">

Quickstarts is a RimWorld developer tool that skips the menus and boots you into a colony that's already set up. It swaps the vanilla dev quicktest button for your own C# scenarios, and you launch them from the dev menu or a command line flag.

Vanilla's quicktest picks a random map and colonists, but a quickstart is the same colony every time, so it doubles as a smoke test. Run it with a flag and the game asserts against the live simulation. It writes a JSON report and JUnit XML, then exits with a pass or fail code.

You need Harmony or Concord, and Quickstarts prefers Concord when both are active.

![Quickstarts preview card](https://raw.githubusercontent.com/RimWorks/Rimworld-Quickstarts/main/About/Preview.png)

## Install

Subscribe on the Workshop or drop a release zip into your `Mods` folder, but Quickstarts only does anything with dev mode on.

## Define a quickstart

Add a reference to `RimWorks.Quickstarts.Ref` and subclass `AbstractQuickstart`. Quickstarts finds every non-abstract subclass with a parameterless constructor on its own.

```csharp
using RimWorks.Quickstarts;
using RimWorks.Quickstarts.Verification;
using RimWorld;
using Verse;

public class TinyColony : AbstractQuickstart {
  public override TaggedString description => "One small map, three colonists, paused.";

  public override int mapSize => 50;

  public override void PrepareColonists(List<Pawn> pawns) {
    foreach (Pawn pawn in pawns) {
      pawn.playerSettings.hostilityResponse = HostilityResponseMode.Attack;
    }
  }

  public override QuickstartVerification Verify() {
    QuickstartVerification verification = new QuickstartVerification();
    verification.Assert("colonists spawned", () => Find.CurrentMap.mapPawns.FreeColonistsSpawnedCount > 0);
    return verification;
  }
}
```

The hooks run in this order:

| Hook | When it runs |
| --- | --- |
| `PostStart` | Before generation, while the menu is still up. Good for dev toggles. |
| `PostApplyConfiguration` | World exists, pawns not generated yet. Good for pawn counts. |
| `PostConfigured` | After the scenario finishes its own setup. Nothing can undo you here. |
| `PrepareColonists` | Map is live, colonists are spawned. |
| `PostLoaded` | Last, just before the pause. |

## Launch one

Three ways, in the order they win:

1. `-quickstart=TinyColony` on the command line.
2. The `RIMWORLD_QUICKSTART` environment variable.
3. The default set in the mod's settings.

With none of those, the game starts normally and the main menu's dev quicktest button opens a picker instead.

## Fix the world seed

By default every launch generates a new planet, so you can't replay a CI failure. Override `seed` on the quickstart, or pass `-quickstartseed=abc123` to beat whatever the quickstart says. The seed that ran goes into both the log and the JSON report.

```csharp
public override string? seed => "abc123";
```

Two runs on one seed give you the same planet, landing tile, map, and colonists. A seed only holds within one build of the mod, though.

## CI mode

Add `-quickstartverify` to run `Verify()` and exit 0 or 1. Adding `-quickstartreport=<path>` also writes a JSON report and turns on verify by itself.

```bash
scripts/run-quickstart.sh TinyColony /tmp/report.json
```

By default `Verify()` runs against a map nothing has happened on yet, so override `ticksBeforeVerify` to drive the simulation first. That's where most tick-path bugs turn up.

```csharp
public override int ticksBeforeVerify => 2500;   // about 40 in-game seconds
```

A run also fails when the game logs a red error, even if every assertion holds, which catches a broken mod interaction. Errors from before the launch, during mod and def loading, get their own field in the report and never fail the run.

```csharp
public override bool failOnLogError => false;                  // turn the check off
public override int allowedLogErrors => 2;                     // tolerate a known-noisy dependency
public override IEnumerable<string> ignoredLogErrors => ["null hediff"];   // substrings, no case
```

An ignored error still shows up in the report, but it doesn't count against the budget.

The report looks like this:

```json
{
  "quickstart": "TinyColony",
  "seed": "abc123",
  "ticksRun": 2500,
  "passed": true,
  "logErrors": 0,
  "logWarnings": 3,
  "logTruncated": false,
  "preLaunchErrors": 0,
  "total": 1,
  "failed": 0,
  "results": [
    { "label": "colonists spawned", "passed": true, "detail": null }
  ],
  "errors": []
}
```

RimWorld keeps the last 1000 log lines and collapses a message repeated in a row into a `repeats` count. That makes `logErrors` a floor rather than an exact total, and `logTruncated` tells you when the queue dropped older lines.

## Timeouts

`scripts/run-quickstart.sh` wraps the game in `timeout` so a wedged run can't hang CI, and you can set `QUICKSTART_TIMEOUT` to change the limit from the default 600 seconds.

The script also arms an in-game watchdog 30 seconds inside that limit with `-quickstarttimeout=<seconds>`. It fires first and writes a report naming the stage the run died in, which `timeout` alone can't tell you.

| Code | Meaning |
| --- | --- |
| 0 | every assertion passed and the log was clean. |
| 1 | an assertion failed, or the error budget blew. |
| 2 | the in-game watchdog fired. a report exists, with `stage`. |
| 124 | `timeout` fired. probably no report. |
| 137 | `timeout` needed SIGKILL |

Stages, in order: `configuring`, `generating-world`, `generating-map`, `ticking`, `verifying`.

## JUnit output

`-quickstartjunit=<path>` writes the same run as JUnit XML, which GitHub Actions and most other CI tools read natively. A failed assertion becomes an annotation on the PR instead of a line in a log nobody opens. It's separate from the JSON, so a run can write both, either or neither.

```xml
<testsuites tests="4" failures="0" errors="0">
  <testsuite name="ScenarioTestQuickstart" tests="4" failures="0" errors="0">
    <testcase classname="ScenarioTestQuickstart" name="a game exists" />
    <testcase classname="ScenarioTestQuickstart" name="no log errors" />
  </testsuite>
</testsuites>
```

Each assertion is one `<testcase>` and the error budget is a synthetic `no log errors` case. Captured errors go in `<system-err>`, and a watchdog timeout is an `<error>`. Publish it with:

```yaml
- uses: mikepenz/action-junit-report@v5
  if: always()
  with:
    report_paths: /tmp/quickstart-junit.xml
```

This doesn't feed SonarCloud, because the .NET scanner wants VSTest TRX or Sonar's generic format, not JUnit.

## Build

```bash
gamecrate steam build rimworld --beta public         # 1.6 assemblies to compile against
gamecrate steam build rimworld --beta version-1.5    # and 1.5
gamecrate steam build rimworld --beta version-1.7    # and 1.7
dotnet build Quickstarts.slnx -c Release -p:GameVersion=1.6
scripts/build-versions.sh                            # or every version loadFolders.xml declares
```

A build needs no `npm install`, since `node_modules` only holds the release tooling and the msbuild properties live in `Source/Directory.Build.props`.

`GameVersion` also picks the runtime. 1.5 and 1.6 build for `net472`, the framework Unity's mono runs, and 1.7 builds for `net10.0`, which is what WaylithCLR runs.

Output goes to `1.6/Assemblies/`, `1.6/Harmony/Assemblies/` and `1.6/Concord/Assemblies/`, one folder per game version. `loadFolders.xml` loads only the backend folder whose library is active, so the other one never has to resolve.

## More modding tools from RimWorks

| Tool | What it does |
| --- | --- |
| [Pickle](https://github.com/RimWorks/Rimworld-Pickle) | Run Gherkin tests in a live session. |
| [RimLogging](https://github.com/RimWorks/rimworld-logging-framework) | Structured logging and an in-game log viewer. |

## License

MIT.
