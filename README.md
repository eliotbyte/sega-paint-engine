# Sega Paint: engine

What the [editor](https://github.com/eliotbyte/sega-paint) and the [magazine](https://github.com/eliotbyte/sega-paint-magazine) of Sega Paint share:

- sound: the chips (`ym2612`, `sn76489`, `renderer`, `worklet`), the song format (`song`, `songpack`, `vgm`), playing and loading songs (`playback`, `songs`);
- drawing: `pixel`, `gui`, `press`, `dialog`, `settings`, `lang`, `screen.css`, pictures and fonts in `art/`.

Plain ES modules, no build, no page of its own. An app takes this repository in as a git submodule, at the version it has chosen, and
says where the parts are in its `config.js`, as an import map: `engine/` is this repository, `songs/` is
[sega-paint-songs](https://github.com/eliotbyte/sega-paint-songs). A change here reaches an app when the app moves its submodule.
