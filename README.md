# source-caption-creator
Tool for creating, managing and compiling captions/subtitles for the Source Engine.

It takes JSON data as input and outputs .txt, .dat or .kv3 resource files.

> [!NOTE]
> For more information on Closed Captions in the Source Engine, visit the [Valve Developer Community](https://developer.valvesoftware.com/wiki/Closed_Captions).

> [!NOTE]
> The tool is currently only available as CLI, the GUI version is a work-in-progress.

## Arguments (CLI)
|Option(s)|Type|Description|
|-|-|-|
|`-game`|String|Path to output game directory|
|`-json`|String|Path to .json file|
|`--to-kv3`, `-kv3`|String (multi-use)|Convert .json to `<type>_<lang>.kv3` | e.g. `subtitles_<lang>.kv3`|
|`--to-txt`, `-txt`|String (multi-use)|Convert .json to `<type>_<lang>.txt` | e.g. `subtitles_<lang>.txt`|
|`--to-dat`, `-dat`|String (multi-use)|Compile .txt to `<type>_<lang>.dat` | e.g. `subtitles_<lang>.dat`|

## Supported keys
|Key|Type|Description|
|-|-|-|
|`txt`|String|Caption message|
|`dn` |String|Display name|
|`ndn`|Bool|Hides display name
|`clr`|String|Color as `"R,G,B"` or `"#HEX"`|
|`playerclr`|List|`["client_color", "other_color"]`|
|`sfx`|String|Marks line as a sound effect|
|`bold`|Bool|Makes caption bold|
|`italic`|Bool|Makes caption italic|
|`len`|Int|Overrides display duration (seconds)|
|`norepeat`|Int|Sets how often a line can repeat|
|`nocatinkey`|Bool|Removes `category.` prefix from output key|

## Building
1. Clone the repository:
`git clone https://github.com/timmycelle/source-caption-creator`
2. Create virtual environment:
`python3 -m venv venv`
3. Activate virtual environment:
Linux: `source venv/bin/activate` | Windows: `.\venv\Scripts\activate.ps1`
4. Install required modules:
`pip install -r requirements.txt`
5. Build executable:
Linux: `./build.sh` | Windows: `.\build.bat`

## Example

Input (`.json`)
```json
{
    "info": "My Epic Portal 2 Mod | 2026 timmycelle",
    "variables": {
        "color1": "#ff00ff",
        "color2": "#ffff00",
        "color3": "#ff0000"
    },
    "data": {
        "subtitles": {
            "shared": {
                "glados": {
                    "clr": "${color1}",
                    "lines": {
                        "mod-2-yellow": {
                            "clr": "${color2}",
                            "ndn": true
                        },
                        "mod-3-red": {
                            "clr": "${color3}",
                            "bold": true
                        }
                    }
                }
            },
            "english": {
                "glados": {
                    "dn": "GLaDOS",
                    "lines": {
                        "mod-1-magenta": {
                            "txt": "I'm magenta."
                        },
                        "mod-2-yellow": {
                            "txt": "I'm yellow and I won't show you my name!"
                        },
                        "mod-3-red": {
                            "txt": "I'm red and I'm...bold?"
                        }
                    }
                }
            }
        }
    }
}
```
Output (`subtitles_english.txt`)
```
"lang"
{
	"Language" "english"
	"Tokens"
	{
		"glados.mod-2-yellow" "<clr:255,255,0>I'm yellow and I won't show you my name!"
		"glados.mod-3-red" "<clr:255,0,0><B>GLaDOS:<B> <B>I'm red and I'm...bold?"
		"glados.mod-1-magenta" "<clr:255,0,255><B>GLaDOS:<B> I'm magenta."
	}
}

// My Epic Portal 2 Mod | 2026 timmycelle

// Generated with source-caption-creator INDEV by timmycelle
// See https://www.github.com/timmycelle/source-caption-creator for more info

```