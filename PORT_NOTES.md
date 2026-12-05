# Port notes: NeoForge 1.21.1 -> Forge 1.20.1

- Replaced NeoForge event bus, annotations, lifecycle/chat/command event imports with Forge 1.20.1 equivalents.
- Switched the config directory lookup to Forge `FMLPaths`.
- Added Forge `META-INF/mods.toml` and removed the NeoForge metadata template.
- Set Minecraft to 1.20.1, Forge to 47.4.28 (the recommended 1.20.1 build), and the Java target to 17.
- Changed player locale lookup to `ServerPlayer#getLanguage()`, which is available in 1.20.1.
- Removed `HttpClient#close()` calls because that method is not part of Java 17; the custom executors are still shut down.
- Updated the Mixin compatibility level to Java 17 and configured a refmap for ForgeGradle/MixinGradle.

## Verification status

The project files and version metadata were converted, but `./gradlew build` could not be completed in the packaging environment because it could not reach `services.gradle.org` to download Gradle 8.8. The output JAR has therefore not been compiled or runtime-tested here.
