<!--
  EDITING THIS PAGE
  - Keep the Games table sorted A-Z by title.
  - Copy a row below, fill it in, and update the counts in the Summary table.
  - Status badges are defined at the bottom of the page: use ![Playable][playable], ![Ingame][ingame],
    ![Intro][intro], ![Loadable][loadable] or ![Nothing][nothing].
  - "Updated" = date of the test + the Eglantine build it was tested on (release tag build-N).

  | Game Title | 1.0.0 | ![Playable][playable] | YYYY-MM-DD · [build N](https://github.com/Djihads80/Eglantine/releases/tag/build-N) | Short note, [#issue](https://github.com/Djihads80/Eglantine/issues/N) |
-->

There are currently **7** games listed on this page.

This list shows how well games run on Eglantine. It changes often as new builds come out, so check back regularly. A game's status is what testers saw on the build named in the **Updated** column; your results can differ with your hardware, drivers and settings.

To add a game or report a status change, see [Submitting a report](#submitting-a-report).

## Summary

| Status | Games | Share |
|:--|--:|--:|
| ![Playable][playable] | 5 | 14.28% |
| ![Ingame][ingame] | 5 | 85.71% |
| ![Intro][intro] | 0 | 0% |
| ![Loadable][loadable] | 0 | 0% |
| ![Nothing][nothing] | 1 | 14.29% |
| **All** | **7** | **100%** |

## Status legend

| Status | Meaning |
|:--|:--|
| ![Playable][playable] | Games that can be completed with playable performance and no game-breaking glitches |
| ![Ingame][ingame] | Games that go in-game but can't be finished, have serious glitches or run too slowly |
| ![Intro][intro] | Games that show an image but don't make it past the menus |
| ![Loadable][loadable] | Games that boot to a black screen while the FPS counter in the status bar keeps moving |
| ![Nothing][nothing] | Games that don't start, don't load at all and/or crash the emulator |

## Games

| Game Title | Game Version | Status | Updated | Notes |
|:--|:--|:--|:--|:--|
| Donkey Kong Bananza | — | ![Ingame][ingame] | 2026-11-04 · [build 212](https://github.com/Djihads80/Eglantine/releases/tag/build-212) | Purple screen and freezes fixed in build 206 ([#506](https://github.com/Djihads80/Eglantine/pull/506)). In-game fps locked at 20 ([#530](https://github.com/Djihads80/Eglantine/issues/530)); crashes on AMD RX 6000 on Windows ([#511](https://github.com/Djihads80/Eglantine/issues/511)) |
| Fire Emblem: Fortune's Weave | — | ![Ingame][ingame] | 2026-11-04 · [build 206](https://github.com/Djihads80/Eglantine/releases/tag/build-206) | Crash after defeating Lind when skipping cutscenes ([#519](https://github.com/Djihads80/Eglantine/issues/519)); black ground in some battles ([#336](https://github.com/Djihads80/Eglantine/issues/336)); low fps in Dagsion ([#417](https://github.com/Djihads80/Eglantine/issues/417)) |
| Hyrule Warriors: Age of Imprisonment | — | ![Ingame][ingame] | 2026-11-03 · [build 189](https://github.com/Djihads80/Eglantine/releases/tag/build-189) | Second mission is pitch black, the flashlight doesn't render ([#482](https://github.com/Djihads80/Eglantine/issues/482)); crashes in early fights ([#484](https://github.com/Djihads80/Eglantine/issues/484), [#487](https://github.com/Djihads80/Eglantine/issues/487)) |
| Mario Kart World | 1.8.0 | ![Playable][playable] | 2026-11-04 · [build 206](https://github.com/Djihads80/Eglantine/releases/tag/build-206) | Runs at decent to full speed. Crashes during play on build 206, build 196 reported stable ([#510](https://github.com/Djihads80/Eglantine/issues/510)); crash after finishing a cup ([#442](https://github.com/Djihads80/Eglantine/issues/442)) |
| Nintendo Switch 2 Welcome Tour | — | ![Nothing][nothing] | 2026-11-03 · [build 178](https://github.com/Djihads80/Eglantine/releases/tag/build-178) | Crashes right after boot ([#450](https://github.com/Djihads80/Eglantine/issues/450)). Only report so far: Linux, Intel integrated graphics |
| Pokémon Pokopia | 2.1.0 | ![Ingame][ingame] | 2026-11-04 · [build 188](https://github.com/Djihads80/Eglantine/releases/tag/build-188) | Audio becomes robotic over time ([#515](https://github.com/Djihads80/Eglantine/issues/515)); crash when using Cut ([#214](https://github.com/Djihads80/Eglantine/issues/214)) |
| Splatoon Raiders | — | ![Ingame][ingame] | 2026-11-04 · [build 206](https://github.com/Djihads80/Eglantine/releases/tag/build-206) | Upgrade Tanks menu freezes the game ([#174](https://github.com/Djihads80/Eglantine/issues/174)); garbled graphics on AMD with OpenGL ([#255](https://github.com/Djihads80/Eglantine/issues/255)) |

## Submitting a report

Open a [Gameplay Bug issue](https://github.com/Djihads80/Eglantine/issues/new?template=game_bug.yml) with the details below. Only test games you have legally dumped from your own console.

```
Game Title:
Game Version (update):
Eglantine build (Help > About):
GPU and driver version:
OS:
Status: Playable / Ingame / Intro / Loadable / Nothing
What happens: (how far you got, glitches, FPS)
Log: (attach the log file)
```

[playable]: https://img.shields.io/badge/Playable-1ebc61?style=flat-square
[ingame]: https://img.shields.io/badge/Ingame-f9b32f?style=flat-square
[intro]: https://img.shields.io/badge/Intro-e08a1e?style=flat-square
[loadable]: https://img.shields.io/badge/Loadable-e74c3c?style=flat-square
[nothing]: https://img.shields.io/badge/Nothing-455556?style=flat-square
