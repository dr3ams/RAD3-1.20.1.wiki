# How to install

RAD3 is a **Minecraft 1.20.1 Forge** modpack, published on [CurseForge](https://www.curseforge.com/minecraft/modpacks/roguelike-adventures-and-dungeons-3).

<!-- TO CONFIRM: memory amounts below. -->
**Memory:** allocate about 8 GB of RAM to the game. Your computer needs more than that in total.

## Playing (CurseForge app)

1. Install the [CurseForge app](https://www.curseforge.com/download/app) and choose Minecraft.
2. Search by typing the name "dreams01" (it will list all my packs) or the modpacks for **Roguelike Adventures and Dungeons 3** and click **Install**. This also installs the right Forge version.
3. Open the app settings, find the Minecraft section and raise **Allocated Memory** to about 8 GB.
4. Click **Play**, then sign in to the Minecraft launcher if asked.

The first start takes a while because the pack has a lot of mods.

## Setting up a server

1. On the CurseForge [Files page](https://www.curseforge.com/minecraft/modpacks/roguelike-adventures-and-dungeons-3/files), open the version you want and download its **server pack** from the additional files. Don't use the client pack.
2. Unpack it into an empty folder.
3. Start it:
   - **Windows:** run `start.bat`. Do not delete the `.ps1` files.
   - **Linux / macOS:** run `bash start.sh`.
4. Accept the Minecraft EULA when asked (or set `eula=true` in `eula.txt`) and start again.
5. Join with a client that has the **same pack version** as the server.

**Java:** Minecraft 1.20.1 runs on Java 17. If `variables.txt` has `JAVA=java`, the start script installs a suitable version itself.

**Recommended:**
- Give the server at least 8 GB of RAM.
- Set `allow-flight=true` in `server.properties`, so paragliding and other movement abilities don't get players kicked.

## Updating

Back up your world first.

- **Client:** update the modpack from its profile in the CurseForge app.
- **Server:** unpack the new server pack into a new folder, then copy over your world folder, `server.properties`, `ops.json` and `whitelist.json`. Re-apply any config changes you made.

## Next steps

Read [Tips & Tricks](Tips-&-Tricks) for early game survival and [Questing System](Questing-system) to learn how quests work.
