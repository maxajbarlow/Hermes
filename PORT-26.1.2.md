# Hermes — Minecraft 26.1.2 status

Link 3 of the remaining chain.

## How

Upstream already maintains a **`26.1+` branch** built with **Stonecutter** that explicitly lists
`26.1`, `26.1.1`, `26.1.2` as target versions (`vcsVersion = "26.1.2"`, Mojang mappings, Java 25,
Kotlin + KSP + fletching-table). **No source changes were required** — this branch is the port.

## Build + verification

The full `build` compiles all three versions; build just the 26.1.2 variant:

```
# Launch Gradle on JDK 25 (Gradle 9.4.1 runs on it; Kotlin harmlessly targets JVM 24).
JAVA_HOME=<jdk-25> ./gradlew :26.1.2:build
# -> versions/26.1.2/build/libs/hermes-0.13.0+MC26.1.2.jar
```

**Runtime-verified** via `:26.1.2:runClient` on a live 26.1.2 client: `hermes 0.13.0+MC26.1.2`
loaded alongside `hermes-core 0.3.2` (the runtime dependency resolved), all Hermes mixins applied
with **no failures**, and the client reached the title screen + resource reload with no crash.

Note: build/run the 26.1.2 variant with a JDK 25 launch (the build sets source release 25 and has
no toolchain auto-provision). HermesCore (`com.github.DuncanRuns:HermesCore:v0.3.2`) and SpeedRunIGT
(compile-only) resolve from jitpack.
