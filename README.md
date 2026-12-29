# infinity-deps

**English** · [Português](README.pt-BR.md)

The catalogue of emulators and recompilations for [Infinity](https://github.com/abimaelmiranda/infinity). The app
downloads `catalog.json` from here when it opens, from version 1.0.0-beta.6 on, so a new game shows up without updating
the app.

There are only recipes here: where to download each project, from its official page, and how to install it. No game, BIOS
or firmware is included.

| Where | What it is |
| --- | --- |
| `recomps` | one entry per recompiled game |
| `emulators` | one entry per console |
| `translator.json` | where Mozilla's translator comes from, with the SHA-256 of each file |
| `texts` | translations of the texts in the entries; Portuguese is the key |
| `catalog.json` | everything together, generated; the only file the app downloads |

## Publishing a change

1. Change or copy an entry. The file name is the identifier, and it doesn't change once published.
2. Translate the new texts in `texts/en.json` and `texts/es.json`.
3. In Infinity's folder, next to this one, run `cargo run --example catalogo -- ../infinity-deps`. It says what is wrong
   and, when everything is right, writes `catalog.json`.
4. Push. The app uses the new one the next time it opens.

## Minimum version

If an entry uses something only a newer Infinity understands, put that version in it:

```json
"requires": "1.0.0-beta.7"
```

In earlier versions, the game shows "update Infinity". If they already had the old entry, they keep using it.

## A recompilation

Copy one of the files in `recomps` and change the data. `title` is the name in the library, when it is another one.
`proof` is where it says that someone went from start to finish; without it, the game shows up as "Ingame". `needs`
completes the sentence "Needs…". Update `checked` with the day you checked it.

`install` is the recipe. Without it, only the project's page is offered:

```json
"install": {
  "steps": [
    { "do": "download", "package": "opengoal-windows" },
    { "do": "run", "program": "extractor.exe", "args": ["{jogo}", "--extract", "--game", "jak1"] }
  ],
  "file": ["iso"],
  "program": "gk.exe",
  "args": "--game jak1 --portable"
}
```

| Step | What it does |
| --- | --- |
| `download` | downloads the .zip from the latest version with `package` in its name, checks it and opens it in the game's folder; `sha256` is for old versions, for which GitHub doesn't give one, `beta` accepts test versions, and `keep` lists the settings files in the package that an update leaves alone |
| `setup` | downloads the project's .exe installer, opens it and waits for the person to finish; `into` is the folder it suggests, relative to the user folder |
| `copy` | copies the file the person chose to `to` |
| `settings` | writes the values in `set` to the project's .json `file`, leaving the others alone |
| `run` | runs a program or `.ps1` script that came in the package and waits; what it writes goes to `instalacao.log` |

`file` lists the extensions of the file the person chooses, and `{jogo}` is its path. `program` and `args` open the
game. Paths start from the game's folder and never leave it. The effort shown on screen ("one tap", "asks for your
copy of the game", "opens the project installer") comes from the steps. `shares` points to another game that already comes in the
same program.

`folder` accepts a folder as the copy of the game and lists the files it must have; an empty list accepts any. When
`run` has `problems`, the program is expected to report in lines of JSON: `fraction`, from 0 to 1, moves the bar, and
each `error` shows the text written there. `again` has the arguments for an update, when the project keeps the copy and
doesn't need it chosen again.

`launcher` is the program, in the same folder, that opens the project's options window.

`tuning` has the quick settings. `file` starts from the game's folder or, with `base`, from `roaming` (`%APPDATA%`) or
`local` (`%LOCALAPPDATA%`). `format` is `ini` (also for TOML), `compact` (`key=value`), `words` (`key value`) or `json`,
where `section` is the path to the object. `needs_file` waits for the project to create the file. Each option lists the
values in the file and how they appear on screen, which need translations. Check the names and the default in the
project's code.

## An emulator

| Field | What it is |
| --- | --- |
| `name`, `emulator` | the console and the emulator's name |
| `origin` | `{ "github": { "repository", "package", "end" } }`, with part of the package's name and how it ends, or `"dolphin"` |
| `program`, `args` | how the program's name starts and how it opens a game; `{}` is the game's path |
| `portable` | how it keeps everything in its own folder: `"already"`, `{ "file" }` or `{ "folder" }`, which the app creates |
| `firmware` | `"none"`, `"ps3"` or `{ "bios": "folder" }` |
| `setup` | a configuration file ready to use, with its lines |
| `games` | `{ "files": [extensions] }` or `{ "folder": { "program", "info" } }`, for games that are a folder |
| `tuning` | the quick settings, like a recompilation's |

## Licence

[MIT](LICENSE). Each project and each game belongs to its owners.
