# UniChat (NeoForge, Minecraft 26.3)

Local/global chat, Discord integration, stream alerts, mutes and vanish.

## Building

- JDK 25 (Minecraft 26.x requires Java 25)
- `./gradlew build` — the jar is written to `build/libs/`

## Notes for 26.3

- Minecraft is unobfuscated since 26.1, so Parchment mappings are no longer used.
- `src/main/resources/META-INF/accesstransformer.cfg` opens `ChunkMap#entityMap` and
  `ChunkMap$TrackedEntity`; `VanishManager` needs them to re-show a vanished player.
- Optional integrations (LuckPerms, Simple Voice Chat) are `compileOnly` and loaded reflectively/guarded at runtime.
