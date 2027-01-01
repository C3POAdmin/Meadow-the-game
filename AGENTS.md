# Meadow

Use Blood for game code and project tooling. Read the installed Blood skill before editing Blood. Follow the [upstream agent guide](https://github.com/anomalyco/blood/blob/dev/AGENTS.md) where applicable to application work. Local references live under ~/.blood/ in AGENTS.md, style.md and invariants.md. Compiler CI and release procedures apply only to work in the compiler repository.

## README and releases

Keep the major version at zero until Chris explicitly requests v1. Increment the minor number for each release, so v0.9 becomes v0.10, then v0.11, and v0.99 becomes v0.100. Use matching 0.N.0 versions in package.blood and startup.blood and tag the release v0.N.

Keep the README short and stable. Change it only when the game description or download information needs updating. Release notes list only new player-facing features. Keep coding instructions, development guidelines, regression discussions and project ethos out of both the README and release notes.

## Short iterations

Follow Blood's prescribed short iteration guidelines.

1. Identify the observable result. Inspect existing code and use blood map or blood show --docs to find reusable APIs. Pick the smallest change that can demonstrate the result.
2. Add a focused test or reproduce the failure. For gameplay, separate deterministic state updates from rendering and input so rules can be tested quickly.
3. Edit and run blood test -k 'name' path/to/file_tests.blood. Keep the store warm. Blood tracks edits and checks code reached by selected tests. Iterate on failures immediately. Broaden tests as shared behavior changes.
4. Finish each task with the relevant tests, blood check and blood lint. For binaries run blood build and exercise the changed behavior, including main and visible game interactions where applicable. Fix failures and repeat affected checks. Report what worked and what remains unverified.

## Local builds and release packaging

Do not launch Meadow automatically. Only run the game when Chris explicitly asks. Use automated tests and inspect the built files for other tasks.

Use `blood build --dev -o MeadowDev.exe` for Codex development and verification. Always specify the output. Keep the icon out of package.blood so Blood can reuse test verdicts. Only build the separate MeadowTest.exe mini-game picker when requested.

Chris tests with meadow.exe. Refresh it once when gameplay changes are ready for Chris to test and when preparing a release. Keep it out of the development loop. Run this command from the project root in PowerShell with the Windows Blood toolchain.

    cmd.exe /d /c 'set "LINK=assets\Meadow.res" && blood build --release -o meadow.exe'

Package meadow.exe. The child shell scopes LINK to this build even on failure. Verify the castle icon before publishing. If the artwork changes, regenerate Meadow.res from Meadow.rc and Meadow.ico in assets using the Windows SDK resource compiler.

Build the per-user installer from the same release executable using WiX 4.0.6. Run from the project root after verifying the icon.

    $version = [regex]::Match((Get-Content package.blood -Raw), 'version: "([0-9.]+)"').Groups[1].Value
    wix build -arch x64 -d "MeadowVersion=$version" -pdbtype none -o dist\MeadowSetup.msi assets\Meadow.wxs

Starting with v0.11, publish only MeadowSetup.msi as a release asset. Keep meadow.exe local and inside the MSI. Keep the README download pointed at the latest installer. Leave existing releases intact. Keep the installer UpgradeCode stable and leave Meadow.scores outside Windows Installer ownership.

Test the MSI upgrade path and the in-game verification of MeadowSetup.msi. Players on v0.10 need to install the first MSI-only update manually.

## Keep changes maintainable

- Give each rule one owner. Extend that implementation and update callers, tests and docs together.
- Use explicit pub and priv visibility, declare effects and failures, and keep ownership clear. Avoid unsafe code.
- Profile before optimizing and measure the same workload afterward.
- If repeated attempts hit the same obstacle, revisit the design and isolate the cause before adding workarounds.

On this Windows installation, if a running shell predates setup, prepend the tool directories for that session with PowerShell:

    $env:Path = "$HOME\.blood\bin;$HOME\.blood\llvm\bin;$env:Path"

## Blood first

Before choosing an implementation, check the installed Blood skill, standard library, packages and target platform support. Use Blood for all project code, including native bindings. Check what dependencies actually compile. Prefer direct Blood extern services for OS APIs when a package would require other source languages. Only depart from Blood when necessary. If feasibility, performance or tradeoffs make that decision borderline, explain the evidence and ask Chris to decide before taking that path.

## Character visuals

Show fallen characters through their pose and animation. Never add an X marker to any fallen character, including future characters.

## Zoomed-out rendering

Apply anti-aliasing and smooth subpixel movement to all new artwork by default. Use the filtered character atlas for moving actors and cached mipmaps for static scenery. Keep full detail at close zoom. Invalidate scenery caches when their content changes.

## Modular artwork

Use the Level 4 castle in assets/Meadow.svg as the style reference for new icons and illustrations. Start with a clear silhouette, then add smooth outlines, layered shading, small structural details and restrained glow. Keep each design readable at its smallest displayed size and preserve the palette of its world.

The SVG is the castle master. Export transparent 32-bit PNG layers at 16, 20, 24, 32, 40, 48, 64, 96, 128 and 256 pixels into assets/Meadow.ico. Render at 1024 pixels before downsampling. Keep full colour and alpha. Rebuild assets/Meadow.res as described above and check the 256-pixel splash layer against the master.

Build new scenes from reusable shapes and small components drawn in Blood. Vary the layout, palette, lighting, furnishings, character features and equipment to give each location its own identity. Keep full-scene images as design references. For station interiors, extend the shared fixtures and characters in shop_set.blood and shop_people.blood. Cache static artwork separately from animated displays and preserve existing shop IDs in saved games.
