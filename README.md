# Mall för källbelagda kunskapspaket

**Svenska** · [English](README.en.md)

Ett kunskapspaket samlar uppgifter om ett avgränsat ämne. Varje uppgift har en exakt källhänvisning,
ett granskningsdatum och en spårbar granskningsstatus. Paketet valideras och byggs till en
versionsmärkt JSON-export. En MCP-server och en granskningswebb kan läsa exporten.

Mallversion: se `TEMPLATE_VERSION`. Mallen hör till verktygslådan
[knowledge-kit](https://github.com/baraninja/knowledge-kit), som har motorn `kp`, MCP-servern,
granskningswebben och skills för Claude Code. Formatet beskrivs i [FORMAT.md](FORMAT.md).

## Kom igång

Verktyget `kp` kommer från motorn `knowledge-kit-engine`. Installera det en gång. Därefter fungerar
allt offline. Vill du också ha MCP-servern och skillsen följer du installationen i knowledge-kit
(`install.sh`, eller `install.ps1` på Windows).

```sh
uv tool install "git+https://github.com/baraninja/knowledge-kit@v0.1.9#subdirectory=engine"
kp --version
```

Skapa ett nytt paket på något av följande sätt:

- **Med Claude Code:** `/create-knowledge-package <mapp> ämne=… målgrupp=… avgränsning=… källor=…`.
  Skillen kopierar mallen, fyller i manifestet och gör ett första underlag från dina källor.
- **Med `kp`:** `kp new <mapp> --id <id> --title "<titel>"`. Fyll sedan i `knowledge-package.yaml`.
- **På GitHub:** klicka på *Use this template*, klona det nya repot och kör `kp new .` i det. Då
  ersätts den här README-filen med paketets egen, och mallversionen förs in i manifestet. Ta bort
  `examples/`, `TEMPLATE_VERSION`, `PACKAGE_README.md` och `README.en.md`, och byt ut eller ta bort `LICENSE` (se
  *Licens* nedan).

Ett nytt paket får `FORMAT.md`, `CLAUDE.md` med regler för agenter, en egen `README.md` från
`PACKAGE_README.md`, `.gitattributes`, `.gitignore` och arbetsflödet för validering. Det får inte mallens
exempel, mallens README-filer eller mallens licens. (`README.en.md` lämnas kvar av kp 0.1.9 och senare.)

## Exempel

`examples/allmanna-helgdagar/` är ett litet, komplett paket som bygger på lagen (1989:253) om allmänna
helgdagar. Där finns sex uppgifter, en öppen fråga, en uppgift med bara delvis stöd i källan, frågor som
är kopplade till sina svar och en textkopia av lagen som citaten kontrolleras mot.

```sh
kp build -C examples/allmanna-helgdagar && kp status -C examples/allmanna-helgdagar
kp verify-quotes -C examples/allmanna-helgdagar
```

## Kontinuerlig validering

`.github/workflows/validate.yml` kör `kp validate`, `kp verify-quotes` och `kp build` vid varje push, och
gör samma sak med exemplen om de finns. Motorn hämtas från knowledge-kit på GitHub, i den version som
står i arbetsflödet. Det fungerar utan några inställningar. Källor vars textkopior inte är incheckade
hoppas över i kontrollen av citat.

Vill du använda en annan motor, till exempel en egen kopia, anger du den i repovariabeln
`KP_ENGINE_SOURCE`. Ligger den i ett privat repo använder du en `git+ssh://`-adress och lägger den privata
delen av en deploy key med läsrätt i hemligheten `KP_ENGINE_DEPLOY_KEY`.

## Licens

Mallen har licensen [CC0 1.0](LICENSE). Du får använda den hur du vill, utan att ange var den kommer
ifrån, och du väljer själv licens för ditt paket. `kp new` tar därför inte med mallens `LICENSE`. Använder
du *Use this template* på GitHub följer filen med, och då byter du ut den eller tar bort den.

Licensen för paketets innehåll gäller det du själv skriver: uppgifterna, sammanfattningarna och
anteckningarna. Citat ur källorna har sina egna villkor. Lagtext, förordningar och myndighetsbeslut är
fria enligt 9 § upphovsrättslagen (1960:729). För annat material, till exempel rapporter och
statistikpublikationer, gäller utgivarens villkor, så håll citaten korta och ange alltid källan.
