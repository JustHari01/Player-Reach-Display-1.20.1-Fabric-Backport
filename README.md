# Player Reach Display (UNOFFICIAL)

A Fabric 1.20.1 client backport of [Player Reach Display by KikiJiji](https://modrinth.com/mod/player-reach-display), based on [version 2.0.0 for 1.21.1](https://github.com/K1kiJiji/Player-Reach-Display/tree/2867a0e563b07a084fb92a12befd32ba5df747db). The original MIT license is included.

The HUD measures from your camera position to the closest point on the targeted entity’s bounding box at the time of a local attack. The reading cannot establish whether a server accepted a hit. This mod leaves combat mechanics unchanged.

## Installation

Install Java 17 or later, Fabric Loader 0.16.14 or later and Fabric API for Minecraft 1.20.1. Install Mod Menu 7.2.2 for the settings screen or edit config/player-reach-display.json while the game is closed. Only the client needs this mod.

Choose HUD position, scale, distance color bands and entity filters. Keep the latest reading or reset it after a delay. The port adapts HUD rendering, scrolling, screen backgrounds, texture identifiers and Java collection operations to 1.20.1 and Java 17.

## Build

Use Gradle 8.14.3 and JDK 21. Run gradle build. The JAR in build/libs targets Java 17.

AI tools assisted with the backport, testing, icon design and documentation.
