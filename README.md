# vamr-team.github.io

The SLAM Dunk website, served by GitHub Pages.

- `pair.html` (`/pair`): where the hub's pairing code leads when the app isn't
  installed. The code is a link, `https://vamr-team.github.io/pair#v=1&hub=…`;
  see `docs/phone-transfer.md` in
  [slam_smartphone](https://github.com/VAMR-Team/slam_smartphone).
- `.well-known/assetlinks.json`: lets that link open the app (Android App
  Links). It lists the package `ch.vamr.slamdunk` and the SHA-256 of the
  certificates it's signed with: the release key, and a debug key for
  development. Add a developer's debug key here for links to open their builds.
- `.nojekyll`: serve the files as they are, including `.well-known`.
