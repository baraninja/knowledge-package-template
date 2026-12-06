# Mall för källbelagda kunskapspaket

Ett kunskapspaket samlar uppgifter om ett avgränsat ämne. Varje uppgift har en exakt källhänvisning,
ett granskningsdatum och en spårbar granskningsstatus. Paketet valideras och byggs till en
versionsmärkt JSON-export. En MCP-server och en granskningswebb kan läsa exporten.

Mallversion: se `TEMPLATE_VERSION`. Mallen hör till verktygslådan
[knowledge-kit](https://github.com/baraninja/knowledge-kit), som har motorn `kp`, MCP-servern,
granskningswebben och skills för Claude Code.

## Kom igång

Verktyget `kp` kommer från motorn `knowledge-kit-engine`. Installera det en gång. Därefter fungerar
allt offline. Vill du också ha MCP-servern och skillsen följer du installationen i knowledge-kit.

```sh
uv tool install "git+https://github.com/baraninja/knowledge-kit@v0.1.1#subdirectory=engine"
kp --version
```

Skapa ett nytt paket på något av följande sätt:

- **Med Claude Code:** `/create-knowledge-package`. Skillen kopierar mallen, fyller i manifestet och
  gör ett första underlag från dina källor.
- **För hand:** Klicka på *Use this template* på GitHub, eller kopiera mappen utan `examples/` och `.git/`.
  Fyll sedan i `knowledge-package.yaml`, och byt ut eller ta bort `LICENSE` (se *Licens* nedan).

## Filer

| Fil | Innehåll |
|---|---|
| `knowledge-package.yaml` | Manifest: paket-ID, titel, syfte, målgrupp, täckning (frågor, vad som ingår och inte ingår, vart man hänvisas), språk, ämnen, uppgiftstyper, schemaversion, mallversion och vilka motorversioner paketet fungerar med |
| `sources.yaml` | Källregistret: stabila käll-ID:n, utgivare, titel, länk, typ, utgåva och när källan lästes |
| `facts/<id>.md` | En uppgift per fil. Frontmatter innehåller de strukturerade fälten. Markdown-delen är själva påståendet. |
| `notes/open-questions.yaml` | Öppna frågor, alltså det paketet inte kan besvara ännu |
| `notes/conflicts.yaml` | Källkonflikter: vad varje källa säger och hur konflikten har lösts |
| `reviews/` | Mänskliga granskningar. `kp review import` skriver dem. Ändra dem aldrig för hand. |
| `dist/knowledge-export.json` | Exporten som `kp build` skriver. Den checkas inte in. |

### En uppgift

```markdown
---
id: datum-paskdagen
type: date_rule                # en nyckel under fact_types i manifestet
title: Hur påskdagen bestäms
topics: [datum]
value: {holiday: påskdagen, rule: computed}     # valfritt; kontrolleras mot typens value_schema
citations:
  - source: sfs-1989-253       # käll-ID i sources.yaml
    locator: {kind: provision, value: "2 §"}    # section, provision, table, api_field, page, paragraph, figure, other
    quote: "söndagen närmast efter den fullmåne …"
check:                         # agentens eller människans kontroll mot källan
  status: supported            # supported, partially_supported, unsupported, conflict, not_checked
  checked_on: 2026-12-06
  checked_by: agent
review_by: 2027-12-06          # valfritt; annars gäller källans review_by
valid_from: 2027-01-01         # valfritt; giltighet är något annat än granskningsdatum
---
Påskdagen är söndagen närmast efter den fullmåne som infaller på eller närmast efter den 21 mars.
```

Tre begrepp hålls isär:

- **Källkontroll** (`check`): vad agenten eller en människa såg när uppgiften jämfördes med källan.
  `unsupported`, `partially_supported` och `conflict` måste förklaras i `check.note`.
- **Mänsklig granskning** (`reviews/`): Stämmer, Fel eller Oklart om en viss version av uppgiften. Bara
  en granskning med **Stämmer** av den aktuella versionen ger status *Granskad och godkänd av människa*.
- **Datum:** `review_by` anger när uppgiften ska kontrolleras mot källan igen. Ett passerat datum betyder
  "kontrollera igen", inte att uppgiften har slutat gälla. Det anger `valid_to`.

## Validera, bygga och granska

```sh
kp validate                    # schema, unika ID:n, hänvisningar, datum, uppgiftstyper, motorversion
kp build                       # validerar och skriver dist/knowledge-export.json med utgåve-ID
kp status                      # täckning, granskningsläge, öppna frågor, källkonflikter
kp show <uppgifts-id>          # en uppgift med källor och granskningshistorik

kp review import granskning.json            # torrkörning: visar vad som kan föras in
kp review import granskning.json --apply    # skriver nya granskningsposter till reviews/
kp build                                    # nästa utgåva, med den nya granskningsstatusen
```

**Utgåve-ID.** Utgåve-ID:t är en hash av paketets innehåll, inklusive granskningarna. Samma innehåll ger
alltid samma ID. Därför visar MCP-servern och granskningswebben samma ID när de läser samma export.

**Fingeravtryck.** Varje uppgift får ett fingeravtryck som bygger på:

- påståendet, titeln, typen, värdet och giltighetsperioden
- varje källhänvisning (käll-ID, plats i källan och citat)
- de citerade källornas utgivare, titel, länk, typ och utgåva

Ändras något av detta krävs en ny granskning. Fingeravtrycket påverkas inte av vem som kontrollerade
uppgiften, kontrolldatum, granskningsdatum, ämnen eller när källan lästes.

**Import.** En import ändrar aldrig faktafilerna. Den lägger bara till nya poster i `reviews/`. Om samma
export importeras igen händer ingenting. En granskning av en äldre version av uppgiften förs inte in, och
uppgiften visas som "behöver granskas igen". Tidigare granskningar finns kvar i historiken.

## Exempel

`examples/allmanna-helgdagar/` är ett litet, komplett paket som bygger på lagen (1989:253) om allmänna
helgdagar. Där finns sex uppgifter, en öppen fråga och en uppgift med bara delvis stöd i källan.

```sh
kp build -C examples/allmanna-helgdagar && kp status -C examples/allmanna-helgdagar
```

## Kontinuerlig validering

`.github/workflows/validate.yml` kör `kp validate` och `kp build` vid varje push, och bygger exemplen om
de finns. Motorn hämtas från knowledge-kit på GitHub, i den version som står i arbetsflödet. Det
fungerar utan några inställningar.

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
