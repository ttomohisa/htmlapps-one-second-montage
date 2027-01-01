# Third-Party Notices

The default generated starter application contains no bundled third-party library code.

Browser APIs and system fonts are used directly. The GitHub Actions workflows reference their respective GitHub-maintained actions under the terms published by those projects.

When adding a package to `dependencies.json`:

1. Add its name, exact version, license, and homepage to this file.
2. Sync and commit the corresponding `dependencies.lock.json` entry.
3. Include every copyright notice and license text required for redistribution.
4. Update both README files when the dependency materially affects privacy, size, or capability.
5. Commit the regenerated `dist/dependency-manifest.json` only if the repository policy chooses to track generated artifacts.

Do not assume that a package being available from npm makes it compatible with MIT redistribution.

## Built-in music in One Second Montage

`Soft Steps` and `Warm Pulse` are lightweight original loops synthesized by code in this repository. They do not include or load third-party audio recordings or music assets.

## README screenshots

The sample thumbnails in both screenshots use [Yellowstone National Park photographs](https://www.nps.gov/yell/index.htm) by Jacob W. Frank, Brett Raeburn, Jim Peaco, and Neal Herbert of the U.S. National Park Service. The app does not include or download the sample files.
