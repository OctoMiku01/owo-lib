# oωo (owo-lib)

Utility-, UI- (`owo-ui`/Braid), Config- und Networking-Bibliothek für Fabric (Mod-ID `owo`, liefert außerdem `owo-impl` und `owo-lib`). Inoffizieller **Minecraft-26.3-Port** im öffentlichen Fork `OctoMiku01/owo-lib` (Basis: Upstream `wisp-forest/owo-lib` PR #500 / Branch `26.2`), genutzt von eigenen Mods wie `friends-for-life` bis zum offiziellen 26.3-Release.

## Tech-Stack & Architektur

- **Toolchain**: Java 25, Gradle `9.8.1` (verifizierter Wrapper), Fabric Loom `1.16.3` (non-remapping), Minecraft `26.3` (exakt), Fabric Loader `0.19.5`, Fabric API `0.161.0+26.3`.
- **Module** (`settings.gradle`):
  - Root-Projekt `owo-lib` (`rootProject.name = 'owo-lib'` – wichtig für JitPack!): `src/main` (Bibliothek), `src/test` (JUnit 5), `src/testmod` (Dev-Testmod).
  - Subprojekt `owo-sentinel`: optionales Hinweis-Modul für Endnutzer.
  - `braid-reload-agent/` liegt zusätzlich im Repo, ist aber nicht in `settings.gradle` eingebunden.
- **Eingebettete Abhängigkeiten** (`include api`): `io.wispforest:endec` (`0.1.12` + `netty`/`gson`/`jankson`), `blue.endless:jankson:1.2.2`, `com.github.kdl-org:kdl4j:1.0.1` (JitPack). Optionale Compile-Compat: ModMenu `21.0.0`, REI, EMI, Server Translations API (alle Pins in `gradle.properties`).
- **Hauptpakete & Manifest**:
  - `src/main/java/io/wispforest/owo/`: `ui`, `braid`, `config`, `network`, `serialization`, `registration`, `itemgroup`, `particles`, `command`, `compat`, `client`, `mixin`, `text`, `ops`, `util`.
  - `src/main/resources/fabric.mod.json`: Entrypoints (`Owo`, `OwoClient`, REI/EMI/ModMenu-Plugins), Mixin-Config `owo.mixins.json`, Access Widener `owo.accesswidener` sowie `loom:injected_interfaces`.

## Build, Test & Ausführung

- **JDK 25 für Gradle**: Falls System-Java älter ist, vor `.\gradlew.bat` `JAVA_HOME` auf JDK 25 setzen.
- **Bibliothek bauen**: `.\gradlew.bat :build` (Jars inkl. Sources unter `build/libs/`).
- **Unit-Tests ausführen**: `.\gradlew.bat test`.
- **Testmod starten**: `.\gradlew.bat runTestmodClient` bzw. `.\gradlew.bat runTestmodServer`.
- **Lokal veröffentlichen** (ohne Remote-Maven-Credentials):
  - Nach `~/.m2`: `.\gradlew.bat :build publishToMavenLocal -x test`
  - In ein lokales Verzeichnis-Repo: `.\gradlew.bat :build :publishMavenJavaPublicationToPortDependenciesRepository -PportDependencyRepository="<pfad>"`
- **Dev-Hinweis (Loom 1.16.3 auf MC 26.3)**: Bei zufälligen OpenGL-Shader-Abstürzen im Dev-Client `-XX:StackShadowPages=32` für die Loom-Runs ergänzen.

## Branches, Versionierung & Release

- **Remotes (Achtung, ungewöhnliche Benennung!)**:
  - `origin` = `https://github.com/wisp-forest/owo-lib.git` (Upstream!)
  - `fork` = `https://github.com/OctoMiku01/owo-lib.git` (eigener Fork – immer explizit `fork` nutzen!)
- **Aktiver Branch**: `port/26.3` (aus `pr-500` entstanden; nicht mit `braid-ui` verwechseln).
- **Versionierung**: `mod_version=0.13.1-port.1` → Mod-Version `0.13.1-port.1+26.3`. Das `-port.1`-Prerelease sortiert absichtlich **unter** einem künftigen offiziellen `0.13.1+26.3`, damit Fabric Loader das offizielle Release bevorzugt, sobald es installiert ist.
- **JitPack-Release**: `jitpack.yml` installiert Java `25.0.1-tem` via SDKMAN und baut mit `./gradlew :build publishToMavenLocal -x test`. Ein neuer JitPack-Release entsteht automatisch durch das Pushen eines neuen Git-Tags nach `fork`.
  - Aktiver Tag: `0.13.1-port.1-26.3-r2` → Koordinaten `com.github.OctoMiku01.owo-lib:owo-lib:0.13.1-port.1-26.3-r2`.
  - Tag `0.13.1-port.1-26.3` (ohne `-r2`) nicht verwenden (hatte vor Commit `574c877d` das falsche `artifactId` `"build"`).

## Wichtige Konventionen & Besonderheiten

- **`AGENTS.md` immer mitpflegen:** Sie ist die geräteübergreifende Erinnerung für dieses Projekt. Bei jeder Änderung an Architektur, Befehlen, Versionen, Branches, Entscheidungen oder Stolperfallen im selben Commit aktualisieren und Veraltetes ersetzen statt nur anzuhängen; keine Secrets oder privaten Daten eintragen. Gepusht wird nur nach Freigabe des Nutzers.
- **Keine Modrinth-/CurseForge-Releases**: Dieser Fork wird ausschließlich über GitHub/JitPack als Übergangs-Abhängigkeit für eigene Mods genutzt. Sobald Wisp Forest offiziell 26.3 veröffentlicht, werden abhängige Mods wieder auf `io.wispforest:owo-lib` umgestellt.
- **Kontakt-Links**: `src/main/resources/fabric.mod.json` verweist auf `OctoMiku01/owo-lib`; keinen Upstream-Discord-Link wieder aufnehmen.
- **Technische Port-Doku**: Details zu RenderPearl, SDL-Input, Uniform-Accessoren, Rezept-Parsing und Mixin-Audits stehen in `PORTING_26_3.md`.
- **Gradle-Wrapper**: Nicht durch unverifizierte Wrapper-Jars aus Upstream-PRs ersetzen (aktuell verifiziertes Gradle `9.8.1`).
- **Git & Freigabe**: Niemals ohne ausdrückliche Nutzerfreigabe committen, taggen oder nach `fork` pushen.
