# Team Mint for Boomerang Fu

Team Mint is a BepInEx mod that adds a fully playable third team to Boomerang Fu.

## Download Team Mint

Download the latest release from the repository’s **Releases** page:

[Download the latest Team Mint release](https://github.com/Nordic-maker/Boomerang-Fu-Team-Mint/releases)

Under **Assets**, download:

`Team.Mint.Public.v1.3.46.zip`

Do not download GitHub’s automatically generated **Source code** files if you only want to install the mod.

## Version

- Team Mint plugin version: `1.3.46`
- Release tag: `v1.3.46`
- Release name: **Team Mint Version 3**
- Loader requirement: BepInEx 5
- Platform: Windows
- Game: Boomerang Fu

## Features

- Adds Team Mint as a fully playable third team
- Adds a complete Team Mint area to the Pick Teams screen
- Supports keyboard and controller team switching
- Supports matches using any two teams or all three teams
- Automatically balances bots across Spicy, Chill, and Mint after a human chooses a team
- Includes selectable bot-assignment modes
- Supports compatibility with the separate B-Fu bot-team selector
- Adds Team Mint body colors and custom artwork
- Adds Mint-colored gameplay effects
- Adds green cut crumbs and death splatter
- Adds a green translucent silhouette when a Mint player is hidden behind scenery
- Adds Team Mint shields and other targeted effect colors
- Adds Team Mint scoring and score points
- Adds Team Mint round and match victory presentation
- Adds Team Mint player-card coloring on the results screen
- Adds a custom Team Mint banner
- Adds a custom triangle score icon
- Supports B-Fu Mod Manager metadata and preview images
- Preserves normal running dust and native-team effects

## Installation

1. Install BepInEx 5 for Boomerang Fu.
2. Start the game once after installing BepInEx.
3. Download `Team.Mint.Public.v1.3.46.zip` from the release’s **Assets** section.
4. Extract the ZIP.
5. Open the included `Plugins` folder.
6. Copy the `Team Mint` folder into the game’s `BepInEx\plugins` folder.
7. Remove or disable any older Team Mint or Third Team DLL.
8. Start Boomerang Fu.

The final installation path should look like:

`BepInEx\plugins\Team Mint\`

Keep these files together inside that folder:

- `BoomerangFuThirdTeam v3.0.0 Release.dll`
- `TeamMintBanner.png`
- `MintTriangleFlag.png`
- `info.json`
- `preview.png`

## Controls

On the Pick Teams screen:

- Move down with the controller stick to enter Team Mint.
- Move up from Team Mint to return to the previous team.
- The normal left and right controls select Spicy and Chill.
- Use the bot-assignment control to cycle through the available bot modes.
- F7 remains available as a manual bot-to-Mint fallback when compatible.

## Bot Assignment

After a human chooses a team, ready bots automatically populate the teams once and attempt to keep Spicy, Chill, and Mint balanced.

Available bot modes include:

- **Bots Join Both Teams**
- **Bots Join Spicy**
- **Bots Join All Teams**

When the separate B-Fu bot-team selector is detected, Team Mint disables its own bot-assignment controls to avoid conflicts.

## Supported Matchups

Matches may use:

- Spicy and Chill
- Spicy and Mint
- Chill and Mint
- Spicy, Chill, and Mint together

A match may begin when every ready player and bot has a team and at least two teams are occupied.

## Fixed in Version 2

- Fixed cut crumbs and death splatter using the character’s original body color
- Fixed Team Mint’s behind-scenery silhouette appearing red
- Fixed automatic bot balancing ignoring Team Mint
- Fixed repeated bot reassignment and lobby shuffling
- Corrected visible “Spicey” text to “Spicy”
- Improved targeted Mint coloring for gameplay effects
- Improved Team Mint shields
- Improved scoring and match-results presentation
- Improved controller navigation
- Improved B-Fu bot-team selector compatibility
- Corrected package metadata and preview-image support

## Compatibility and Package Information

Team Mint can run alongside unrelated BepInEx mods.

Only one Team Mint or Third Team DLL should be installed at a time. Remove older versions before installing this release.

The `info.json` file identifies the preview as `preview.png`, matching the image included in the package.

GitHub’s automatically generated source-code downloads are not installation packages. Use `Team.Mint.Public.v1.3.46.zip` from the release’s **Assets** section.

## Game-Version Note

This release was tested with the Boomerang Fu installation used during development on November 28, 2026. The exact Boomerang Fu build number has not been independently verified, so no unsupported game-version number is claimed.

## Bug Reports

When reporting a reproducible problem, please include:

- A description of what happened
- The steps that caused the problem
- A screenshot or video when possible
- The BepInEx log
- The Team Mint version number
- A list of other installed mods

## Credits

Created by Nordic (Scorch).

Thanks to Vulcan5757 (Killer Sushi) and everyone who tested Team Mint, reported issues, and suggested improvements.

## Disclaimer

Team Mint is an unofficial fan-made Boomerang Fu mod and is not affiliated with the developers or publishers of Boomerang Fu.
