# AI Disclosure: Aarush Bhat, Scripts

The scripts referenced from [[AI Disclosure: Aarush Bhat]], reproduced verbatim.

## commit_gate.py

```python
#!/usr/bin/env python3
"""Commit gate: fails a branch whose history looks swallowed.

Stdlib only, so it needs no install. Lives in the kit and is run by absolute path from
inside the lane's worktree or the project repo; it is never committed to a project.
Usage: python <KIT>/tools/commit_gate.py --base main --head my-branch [threshold flags]
Exit code 0 = pass, 1 = fail, 2 = could not run.
Override thresholds with flags (see --help) and log the change in the decision log.
"""
import argparse
import math
import re
import subprocess
import sys

# Default thresholds. Override per project with the matching command-line flags.
DOMINANCE_MIN_LINES = 100     # only check dominance on branches at least this big
DOMINANCE_MAX_SHARE = 0.60    # one commit may not hold more than this share of changed lines
COUNT_MIN_LINES = 40          # below this, a single commit is fine
LINES_PER_COMMIT = 200        # expected minimum commits = max(2, ceil(lines / this))
SRC_NEEDS_TESTS_LINES = 20    # source changes this big need a touched test file
MAX_FILES_PER_COMMIT = 25

SUBJECT = re.compile(r"^(feat|fix|test|docs|refactor|perf|style|build|ci|revert|chore)(\([\w./-]+\))?!?: \S")
TEST_PATH = re.compile(
    r"(^|/)(tests?|__tests__|spec|e2e|fixtures?|snapshots?)(/|$)"
    r"|(^|/)test_[^/]*$|[._-](test|spec)\.[A-Za-z0-9]+$"
)
DOC_PATH = re.compile(r"(\.md$|\.rst$|\.txt$|^docs/|\.(png|jpg|jpeg|gif|svg)$)")
LOCKFILE = re.compile(r"(^|/)(package-lock\.json|pnpm-lock\.yaml|yarn\.lock|uv\.lock|Cargo\.lock|poetry\.lock|go\.sum)$")


def git(*args):
    out = subprocess.run(["git", *args], capture_output=True, text=True)
    if out.returncode != 0:
        print(f"git {' '.join(args)} failed: {out.stderr.strip()}", file=sys.stderr)
        sys.exit(2)
    return out.stdout


def commits(base, head):
    raw = git("log", "--reverse", "--format=%H%x1f%s%x1f%b%x1e", f"{base}..{head}")
    result = []
    for rec in raw.split("\x1e"):
        rec = rec.strip("\n")
        if not rec:
            continue
        sha, subject, body = rec.split("\x1f", 2)
        result.append((sha, subject.strip(), body.strip()))
    return result


def numstat(sha):
    files = []
    for line in git("show", "--numstat", "--format=", sha).splitlines():
        parts = line.split("\t")
        if len(parts) != 3:
            continue
        added, deleted, path = parts
        lines = 0 if added == "-" or deleted == "-" else int(added) + int(deleted)
        files.append((path, lines))
    return files


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--base", default="main")
    ap.add_argument("--head", required=True)
    ap.add_argument("--dominance-min-lines", type=int, default=DOMINANCE_MIN_LINES)
    ap.add_argument("--dominance-max-share", type=float, default=DOMINANCE_MAX_SHARE)
    ap.add_argument("--count-min-lines", type=int, default=COUNT_MIN_LINES)
    ap.add_argument("--lines-per-commit", type=int, default=LINES_PER_COMMIT)
    ap.add_argument("--src-needs-tests-lines", type=int, default=SRC_NEEDS_TESTS_LINES)
    ap.add_argument("--max-files-per-commit", type=int, default=MAX_FILES_PER_COMMIT)
    args = ap.parse_args()

    cs = commits(args.base, args.head)
    failures = []
    if not cs:
        failures.append(f"no commits between {args.base} and {args.head}")

    per_commit = []
    total = 0
    src_lines = 0
    test_touched = False
    for sha, subject, body in cs:
        files = [(p, n) for p, n in numstat(sha) if not LOCKFILE.search(p)]
        lines = sum(n for _, n in files)
        total += lines
        short = sha[:7]
        per_commit.append((short, subject, lines))

        if not SUBJECT.match(subject):
            failures.append(f"{short} subject is not 'type(scope)?: description': {subject!r}")
        if body:
            failures.append(f"{short} has a message body; commits are single-line")
        if len(files) > args.max_files_per_commit:
            failures.append(f"{short} touches {len(files)} files (max {args.max_files_per_commit})")

        paths = [p for p, _ in files]
        is_test = [bool(TEST_PATH.search(p)) for p in paths]
        is_doc = [bool(DOC_PATH.search(p)) for p in paths]
        if any(is_test):
            test_touched = True
        src_lines += sum(n for (p, n), t, d in zip(files, is_test, is_doc) if not t and not d)

        kind = subject.split(":", 1)[0].split("(")[0].rstrip("!")
        if kind == "test" and paths and not all(is_test):
            failures.append(f"{short} is 'test:' but touches non-test files")
        if kind == "docs" and paths and not all(is_doc):
            failures.append(f"{short} is 'docs:' but touches non-doc files")
        if kind in ("feat", "fix", "refactor") and paths and all(is_test):
            failures.append(f"{short} is '{kind}:' but touches only test files; use 'test:'")

    if total >= args.dominance_min_lines:
        for short, subject, lines in per_commit:
            if lines / total > args.dominance_max_share:
                failures.append(
                    f"{short} holds {lines}/{total} changed lines "
                    f"({lines * 100 // total}%), over the {int(args.dominance_max_share * 100)}% cap"
                )
    if total >= args.count_min_lines:
        needed = max(2, math.ceil(total / args.lines_per_commit))
        if len(cs) < needed:
            failures.append(f"{len(cs)} commit(s) for {total} changed lines; expected at least {needed}")
    if src_lines >= args.src_needs_tests_lines and not test_touched:
        failures.append(f"{src_lines} source lines changed and no test file touched on this branch")

    print(f"commit gate: {len(cs)} commits, {total} changed lines")
    for short, subject, lines in per_commit:
        print(f"  {short} {lines:>5}  {subject}")
    if failures:
        print("FAIL")
        for f in failures:
            print(f"  - {f}")
        sys.exit(1)
    print("PASS")


if __name__ == "__main__":
    main()
```

## launch-emulator.bat

```bat
@echo off
setlocal

set "AVD=%~1"
if "%AVD%"=="" set "AVD=Pixel_6_NoAuth"

set "SDK=D:\Android\Sdk"
set "PATH=%SDK%\emulator;%SDK%\platform-tools;%PATH%"
set "ANDROID_SDK_ROOT=%SDK%"
set "ANDROID_AVD_HOME=D:\android-avd"

echo Starting %AVD% ...
echo (Pixel_6_NoAuth = no auth dialog, TalkBack already enabled)
echo (Pixel_6_A11y = Play Store image, will show the "Allow USB debugging" dialog)
echo.

emulator -avd %AVD%
```

## install-and-run.bat

```bat
@echo off
if "%~1"=="" (
    echo Usage: install-and-run.bat path\to\your-app.apk
    echo   e.g. install-and-run.bat MyProject\app\build\outputs\apk\debug\app-debug.apk
    exit /b 1
)
powershell -NoProfile -ExecutionPolicy Bypass -File "%~dp0install-and-run.ps1" -ApkPath "%~1"
```

## install-and-run.ps1

```powershell
param(
    [Parameter(Mandatory=$true)][string]$ApkPath
)

$sdk = "D:\Android\Sdk"
$env:ANDROID_SDK_ROOT = $sdk
$env:Path = "$sdk\platform-tools;$env:Path"

if (-not (Test-Path $ApkPath)) {
    Write-Error "APK not found: $ApkPath"
    exit 1
}

$aaptDir = Get-ChildItem "$sdk\build-tools" -Directory | Sort-Object Name -Descending | Select-Object -First 1
$aaptExe = Join-Path $aaptDir.FullName "aapt.exe"

$badging = & $aaptExe dump badging $ApkPath
$pkgMatch = $badging | Select-String "^package: name='([^']+)'"
$actMatch = $badging | Select-String "^launchable-activity: name='([^']+)'"

if (-not $pkgMatch -or -not $actMatch) {
    Write-Error "Could not read package/activity from that APK via aapt."
    exit 1
}

$pkg = $pkgMatch.Matches[0].Groups[1].Value
$act = $actMatch.Matches[0].Groups[1].Value

Write-Output "Package:  $pkg"
Write-Output "Activity: $act"
Write-Output "Installing..."
& adb install -r $ApkPath
if ($LASTEXITCODE -ne 0) {
    Write-Error "adb install failed - is the emulator running? (launch-emulator.bat)"
    exit 1
}

Write-Output "Launching..."
& adb shell am start -n "$pkg/$act"
```

## launch-app.bat

```bat
@echo off
setlocal

set "SDK=D:\Android\Sdk"
set "PATH=%SDK%\platform-tools;%PATH%"
set "ANDROID_SDK_ROOT=%SDK%"

if "%~1"=="" (
    echo Usage: launch-app.bat com.example.yourpackage
    echo   Find the package name in your project's app\build.gradle.kts,
    echo   on the applicationId line. Only works for an app already installed
    echo   on the running emulator - use install-and-run.bat for a fresh build.
    exit /b 1
)

set "PKG=%~1"
set "COMPONENT="
for /f "skip=1 delims=" %%i in ('adb shell cmd package resolve-activity --brief %PKG%') do (
    if not defined COMPONENT set "COMPONENT=%%i"
)

if not defined COMPONENT (
    echo Could not resolve a launchable activity for %PKG% - is it installed on the emulator?
    exit /b 1
)

echo Launching %COMPONENT% ...
adb shell am start -n %COMPONENT%
```

