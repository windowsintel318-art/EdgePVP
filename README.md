# EdgeClient (Fabric, Minecraft 26.2)
Client-side combat-assist modules + click GUI. For use on your own private server.

Open the GUI with Right Shift. Modules: Auto Mace, Auto Stun Slam, Auto Breach Swap,
Auto S-Tap, Auto W-Tap, Auto Shield Break, Auto Spear Lunge, Spear Kill, Auto Sprint.

## Build the jar (GitHub)
1. Create a GitHub repo and push this folder.
2. Actions tab -> "Build" runs automatically (or Run workflow).
3. Download the `edgeclient-jar` artifact, put the jar in `.minecraft/mods` with Fabric Loader 0.19.1+ and Fabric API for 26.2.

## Local build
Java 25 + Gradle 9.3: `gradle wrapper && ./gradlew build` -> build/libs/edgeclient-1.0.0.jar
