## About the game

**Is it free?** Yes. If you connect a paid model, you pay the provider for its use; free models exist on OpenRouter and locally.

**Can I play without a language model?** Partly. The map, sheets, many sheet actions and the turn cycle work. Orders in your own words, the Direct line and the written voice of the world need a model. See [Connecting a model](Connecting-a-Model).

**Which model is best?** One that follows instructions well and writes your interface language fluently. A mid-sized general model through OpenRouter or DeepSeek is a good start. Very small local models often break the response format.

**Does the model decide what happens?** No. It interprets and proposes; the engine checks and computes. See [Core ideas](Core-Ideas#registry-and-model).

**Can I play any country?** Yes. Twenty powers have courses and goals; any other state can be played without a set course.

**Multiplayer?** No. Polarity is single-player by design.

**Mobile?** The interface is built for a desktop screen of 1440×900 or larger.

**Is the source code available?** No. The repository publishes the build and the documentation. See [RIGHTS.md](https://github.com/alexxnep/polarity-game/blob/main/RIGHTS.md).

**Is this a forecast?** No. It is a designed model; parameters and scenario assumptions are part of the design.

## Troubleshooting

**The game loads forever.** Wait up to half a minute on slow machines. Then reload with cache cleared (Ctrl+Shift+R / Cmd+Shift+R). Check the browser console (F12 → Console) for red errors and include them in a [bug report](https://github.com/alexxnep/polarity-game/issues/new/choose).

**Everything feels slow.** Set **Motion on screen → Calm**; close other heavy tabs; use a Chromium-based browser if possible. Very large zoom-outs with many labels are the heaviest.

**Nothing responds to clicks while a dossier is open.** Fixed in 1.2. Make sure the title screen shows version 1.2 and reload.

**"No model is connected. Open settings."** Fill in the three model fields, or leave them empty only when playing inside Claude.

**Errors 401, 402, 404, 429, CORS.** See the table in [Connecting a model](Connecting-a-Model#errors).

**My saves are gone.** Saves live in browser storage, separately for each browser and for the online and offline versions. Clearing site data or using a private window deletes them. Export a file after important games. See [Saves and settings](Saves-and-Settings).

**My order was ignored.** Check the interpretation the chancellery gave before you confirmed; check the queue (capacity); some operations need time, capabilities or institutional status. See [How a turn works](How-a-Turn-Works#why-your-order-may-not-work).

**The world reacted implausibly.** Before 2001 that may be a bug or a data error; after that it may be the logic of your game. Describe the case in [Discussions → History and realism](https://github.com/alexxnep/polarity-game/discussions/categories/history-and-realism) or file a [data issue](https://github.com/alexxnep/polarity-game/issues/new/choose) if a fact is wrong.

**Some text is in the wrong language.** One loading line is still untranslated in 1.2. Report it through the [general bug report form](https://github.com/alexxnep/polarity-game/issues/new/choose).

**How do I check that my download is genuine?** Compare its SHA-256 with [SHA256SUMS.txt](https://github.com/alexxnep/polarity-game/blob/main/SHA256SUMS.txt):
- Windows: `certutil -hashfile index.html SHA256`
- macOS: `shasum -a 256 index.html`
- Linux: `sha256sum index.html`
