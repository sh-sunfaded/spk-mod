# spk-mod — A pet mod for Minecraft Forge 1.20.1

English | [日本語](README.ja.md)

## Overview

- A mod for Minecraft Forge 1.20.1 (Java 17, official mappings)
- Adds a pet mob `SpkPet` that follows you once tamed
- Behavior equivalent to a wolf (taming, following, healing with food)
- Model created with Blockbench (`spk_pet.bbmodel` / `spk_pet.java`)

## Requirements

- Java 17
- Gradle (wrapper included: `./gradlew`)

## Build

```sh
./gradlew build      # Generate the JAR
./gradlew runClient  # Launch the development client
```

## Limitations

- Sitting, wild spawning, and breeding are out of scope (obtainable only via spawn egg)

## License

Not specified.
