# {{title}}

Ett källbelagt kunskapspaket (`{{id}}`). Varje uppgift har en exakt källhänvisning, ett granskningsdatum
och en spårbar granskningsstatus.

## Om paketet

*Skriv här vad paketet ska hjälpa till med, vem det är till för och vilka frågor det besvarar.
`/create-knowledge-package` fyller i avsnittet.*

## Använda paketet

```sh
kp validate && kp build        # validera och bygg dist/knowledge-export.json
kp status                      # frågorna, granskningsläget, öppna frågor och källkonflikter
kp search "<fråga>"            # sök bland uppgifterna
```

Formatet beskrivs i [FORMAT.md](FORMAT.md) och reglerna för agenter i [CLAUDE.md](CLAUDE.md). Verktygen
kommer från [knowledge-kit](https://github.com/baraninja/knowledge-kit).
