# Why make another library?

I decided to write this library because I was tired of writing the same thing over and over again in my datapacks.
Why not just use existing libraries? In my opinion, they are bad. Some of them are too complicated, some are prematurely optimized, and some are just suck ass🥀
I wanted to find a middle ground between optimization, develop time, and simplicity of use. So I created another library, yeah😓

# Codestyle

## Architecture

This library has a modular structure that separates the API and internal components. This makes it easy to maintain the library and [import only the necessary modules](https://github.com/JustJabka/JustLib/wiki/About%E2%9D%93#using-cli-recommended) into projects, which allows to reduce the file size and decreases the load on the server.

Good example of this architecture is the [Health Module](https://github.com/JustJabka/JustLib/wiki/Health-Module%E2%9D%A4%EF%B8%8F):
```sh
.
├── api
│   └── health
│       ├── get
│       │   ├── current.mcfunction
│       │   ├── max.mcfunction
│       │   └── percent.mcfunction
│       └── heal.mcfunction
└── internal
    └── health
        ├── heal
        │   ├── calc.mcfunction
        │   ├── reset.mcfunction
        │   └── set.mcfunction
        ├── heal.mcfunction
        └── load.mcfunction
```

## Entrypoints

The Library has entry points for various functions, all of which are located in `justlib:tags/function/`.

Some of the main entrypoints are:
- `tick` - functions in this tag run at the beginning of every tick.
- `load` - functions in this tag run when the world loads or after a reload.
- `tick_player` - functions in this tag run at the beginning of every tick `as at players`.
- `load_player` - functions in this tag run `as at players` who have entered the world for the first time.

> [!IMPORTANT]
> You should use JustLib entrypoints `tick` and `load` instead of vanilla ones (`minecraft:tags/function/load & tick`) to make sure that JustLib is loaded first, and then your project, to avoid bugs.

## Scoreboards

Meaning of scoreboard prefixes and examples:
- `#` - Used internally. After the function ends, this value is no longer used and will be overwritten by another function (`#temp main`, `#distance main`).
- `$` - Used in api requests (`$in justlib.math`, `$out justlib.math`).
- `*` - Can be changed by the player in the game using a dialog, function, trigger, etc. (datapack config).

# Installation

## Using CLI (Recommended)

The key advantage of this method is that you select only needed modules, without any unnecessary stuff💅

1. Clone the repository: `git clone https://github.com/JustJabka/JustLib.git` (or simply click “Code” > “Download ZIP”).
2. Open the utils directory.
3. Install requirements (`pip install -r requirements.txt`).
4. Run `python justlib-builder -m shared health ... etc.` (you can list all commands by running `python justlib-builder --help`).

## From release

Justlib releases are available on [Modrinth](https://modrinth.com/datapack/justlib/versions). In each release, you will find datapack and resourcepack.

> [!NOTE]
> Please note that while the datapacks from releases are stable, they might not include the very latest features or fixes that are available in the source code. If you want the most up-to-date version of JustLib, consider installing from source.

## From source 

```shell
git clone https://github.com/JustJabka/JustLib.git
cd JustLib
```