<p align="center"><img src="images/cover.jpg" alt="SkyRidge: a physics-based party game on floating islands"></p>

<p align="center"><b>Slap your rivals off the island. The last one standing wins.</b></p>

<p align="center"><a href="#the-game">The game</a> · <a href="#my-part">My part</a></p>

A physics-based party game set on floating islands, made with Unity 6. There are no weapons: you slap, shove, grab and throw your rivals over the edge. The last one standing wins.

![A slap sends a rival flying](images/slap.gif)

**Status:** in development. Matches are currently played against bots; online multiplayer is in the works. The source code is private; this page shows the game.

## The game

- Matches for 2 to 32 players: solo, duos, trios and squads
- Bridges built plank by plank, which a slap can break
- Islands that collapse as the play area shrinks
- Three maps: forest, desert and city
- Planned for Windows and macOS

| Forest | Desert | City |
|---|---|---|
| ![Forest map](images/forest.jpg) | ![Desert map](images/desert.jpg) | ![City map](images/city.jpg) |

| | |
|---|---|
| ![A slap in the desert](images/slap.jpg) | ![A rooftop fight](images/rooftop.jpg) |

Images are from real matches against bots, taken with a free camera. The game is played in first person by default.

## My part

SkyRidge is made by a team of two. I worked on:

- The Rigidbody character controller and the active ragdoll, driven by ConfigurableJoint muscles
- Health and stamina, the ability framework and slap combat
- Reviving teammates and the rules for team modes
- Automated tests and the macOS build

**Built with:** Unity 6, C#, URP, Input System, Cinemachine

[Baha Yenici](https://github.com/yenicibaha) · All rights reserved by the SkyRidge team.
