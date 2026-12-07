# {{title}}

Ett källbelagt kunskapspaket (`{{id}}`). Varje uppgift har en exakt källhänvisning, ett granskningsdatum
och en spårbar granskningsstatus.

## Om paketet

*Skriv här vad paketet ska hjälpa till med, vem det är till för och vilka frågor det besvarar.
`/create-knowledge-package` fyller i avsnittet.*

## Läget och nästa steg

```sh
kp progress                    # vilka steg som är klara och vad som är nästa steg
```

Arbetet kan avbrytas efter vilket steg som helst. Starta Claude Code i mappen och skriv
`/create-knowledge-package` för att fortsätta.

1. **Underlag:** `/create-knowledge-package` skriver uppgifter med källhänvisningar.
2. **Granskning:** `/create-knowledge-review-web`. En sakkunnig markerar Stämmer, Fel eller Oklart.
   Bedömningarna förs in med `kp review import`.
3. **MCP:** `/create-knowledge-mcp` kopplar en skrivskyddad MCP-server för Claude Code.
4. **Leverans:** `/distribute-knowledge-package` bygger och kontrollerar en Copilot-ZIP, ett Claude
   Code-plugin eller fjärr-MCP från en utgåva. Publiceringen är ett eget steg och förs in i
   `distribution/publiceringar.yaml`.

## Använda paketet

```sh
kp validate && kp build        # validera och bygg dist/knowledge-export.json
kp status                      # frågorna, granskningsläget, öppna frågor och källkonflikter
kp search "<fråga>"            # sök bland uppgifterna
```

Formatet beskrivs i [FORMAT.md](FORMAT.md) och reglerna för agenter i [CLAUDE.md](CLAUDE.md). Verktygen
kommer från [knowledge-kit](https://github.com/baraninja/knowledge-kit).
