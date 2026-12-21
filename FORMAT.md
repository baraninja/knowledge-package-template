# Formatet för kunskapspaket

Ett kunskapspaket samlar uppgifter om ett avgränsat ämne. Varje uppgift har en exakt källhänvisning,
ett granskningsdatum och en spårbar granskningsstatus. Paketet valideras och byggs till en
versionsmärkt JSON-export, som MCP-servern och granskningswebben läser.

Den här filen beskriver formatet (schemaversion 1.0). Den följer med varje paket som skapas från mallen.

## Filer

| Fil | Innehåll |
|---|---|
| `knowledge-package.yaml` | Manifest: paket-ID, titel, syfte, målgrupp, täckning (frågor, vad som ingår och inte ingår, vart man hänvisas), språk, ämnen, sökord, uppgiftstyper, schemaversion, mallversion och vilka motorversioner paketet fungerar med |
| `sources.yaml` | Källregistret: stabila käll-ID:n, utgivare, titel, länk, typ, utgåva, när källan lästes och en hash av texten som lästes |
| `facts/<id>.md` | En uppgift per fil. Frontmatter innehåller de strukturerade fälten. Markdown-delen är själva påståendet. |
| `notes/open-questions.yaml` | Öppna frågor, alltså det paketet inte kan besvara ännu |
| `notes/conflicts.yaml` | Källkonflikter: vad varje källa säger och hur konflikten har lösts |
| `notes/watch.yaml` | Bevakningspunkter: det som publiceras återkommande och ändrar uppgifter (valfri) |
| `maintenance/` | Underhållets kontrollresultat, rapporter och logg (`/maintain-knowledge-package`). Checkas in. |
| `snapshots/<käll-id>.txt` | Textkopior av det som lästes i källorna, för `kp verify-quotes`. Checkas inte in som standard. |
| `notes/searches.yaml` | Hur källorna letades fram: databas, sökord, datum, träffar och urval (valfri) |
| `agent-reviews/` | Oberoende granskning av AI-agenter, skild från den mänskliga (valfri). `kp agent-review import` skriver den. |
| `tests/fragor.yaml` | Testfrågor för `kp test` (valfri) |
| `answer-guidance.md` | Paketets egna råd om hur frågor i ämnet ska besvaras. Läggs sist i ämnesskillen (valfri, motor 0.1.11) |
| `reviews/` | Mänskliga granskningar. `kp review import` skriver dem. Ändra dem aldrig för hand. |
| `dist/knowledge-export.json` | Exporten som `kp build` skriver. Den checkas inte in. |
| `dist/leveranser/<utgåva>/<form>/` | Leveranser som `kp package` bygger och kontrollerar. De checkas inte in. |
| `distribution/publiceringar.yaml` | Var och när en leverans har publicerats (`kp record-publication`). Checkas in. |

## En uppgift

```markdown
---
id: datum-paskdagen
type: date_rule                # en nyckel under fact_types i manifestet
title: Hur påskdagen bestäms
topics: [datum]
aliases: [påsk]                # valfritt; andra ord för samma sak, bara för sökningen
value: {holiday: påskdagen, rule: computed}     # valfritt; kontrolleras mot typens value_schema
citations:
  - source: sfs-1989-253       # käll-ID i sources.yaml
    locator: {kind: provision, value: "2 §"}    # section, provision, table, api_field, page, paragraph, figure, other
    quote: "söndagen närmast efter den fullmåne …"
check:                         # agentens eller människans kontroll mot källan
  status: supported            # supported, partially_supported, unsupported, conflict, not_checked
  basis: direct                # valfritt: direct (standard) eller synthesis
  checked_on: 2026-12-06
  checked_by: agent
review_by: 2027-12-06          # valfritt; annars gäller källans review_by
valid_from: 2027-01-01         # valfritt; giltighet är något annat än granskningsdatum
---
Påskdagen är söndagen närmast efter den fullmåne som infaller på eller närmast efter den 21 mars.
```

Påståendet får innehålla enkel Markdown: stycken, punktlistor och numrerade listor, **fet** och *kursiv*
stil. Granskningswebben visar dem som listor och betoningar.

`provision` används för en bestämmelse i en författning eller ett avtal, till exempel "3 §" eller
"Bilaga 1 § 11".

### Fält för den som behöver dem (motor 0.1.10)

```yaml
example: "Anta 10 anställda och 50 sjukdagar …"   # påhittade tal; visas för sig och räknas aldrig som en uppgift
citations:
  - source: oversikt-2025
    locator: {kind: page, value: "12"}
    assessment: {outcome: sjukdagar, certainty: high}   # bedömningen i just den här källan; typens assessment_schema
check:
  based_on: {uppgift-a: "…"}   # skrivs av kp basis --record
```

Ange en sida som `{kind: page, value: "12"}` eller `"12–13"`, räknat efter `[sida N]` i textkopian. Då kan
`kp verify-quotes` kontrollera att citatet står där. En bestämmelse kontrolleras på samma sätt när platsen skrivs som
`"2 kap. 3 §"`.

## ID:n

Uppgifter, källor, öppna frågor, konflikter och frågor i `coverage.questions` har ID med gemener, siffror
och bindestreck. **Alla ID:n delar namnrymd**, så samma ID får bara finnas en gång i paketet. Ge gärna
källor ett prefix efter utgivaren (`csn-villkor`, `skr-kom-kr`) och öppna frågor prefixet `oq-`.

## Manifestet i övrigt

```yaml
owner: Exempelkommunen                  # organisationen bakom paketet
coverage:
  in_scope: ["Förebyggande insatser för anställda som har arbete"]
  out_of_scope:
    - topic: Uppsägning och arbetsbrist
      refer_to: {name: Omställningsfonden, url: "https://www.omstallningsfonden.se/"}
  refer_to:
    - {name: SKR, url: "https://skr.se/", note: Frågor om avtalets tolkning}
topics:
  - {id: avtal, label: Avtalet}
fact_types:
  figure:
    label: Uppgift med värde
    value_schema: {type: object, required: [amount, unit], properties: {amount: {type: number}, unit: {type: string}}}
    value_required: true
```

### Uppgiftstyper

En typ kan ha flera frivilliga inställningar:

| Fält | Betydelse |
|---|---|
| `value_schema`, `value_required` | Vad `value` får innehålla (JSON Schema). Med `if`/`then` kan ett fält begränsa ett annat, till exempel att en effekt kräver en kontrollerad studie. |
| `search_fields` | Fält i `value` som följer med varje sökträff. Standard är alla uppräkningar och ja/nej-fält på första nivån. `[]` stänger av det. |
| `search_weight` | Vikt i sökningen, 0,1–5. Standard är 1. |
| `fact_refs` | Fält i `value` som är uppgifts-ID, till exempel `["known[].facts[]"]`. `kp validate` kontrollerar att de finns, och `kp basis` om de har ändrats. |
| `assessment_schema` | Vad `citations[].assessment` får innehålla |

`kp fact-types` visar färdiga typer: `finding` (forskningsresultat), `measure` (mått), `legal_rule` (rättsregel) och
`synthesis` (samlad bild). `kp fact-types finding --add` kopierar typen till manifestet, där den får ändras.

## Källregistret och anteckningarna

```yaml
# sources.yaml
- id: csn-villkor
  publisher: CSN
  title: Villkor för att få omställningsstudiestöd
  url: https://www.csn.se/…
  kind: web_page            # web_page, legislation, statistics, dataset, api, document, other
  edition: "2026"           # valfritt: år, version, SFS-ändring
  accessed_on: 2026-12-07
  review_by: 2027-12-07     # valfritt
  content_hash: sha256:…    # valfritt; kp verify-quotes --record-hashes för in den
  snapshot: snapshots/csn-villkor.txt   # valfritt; standard är snapshots/<id>.txt
  snapshot_url: https://…   # valfritt: adressen kp snapshot hämtar, om den inte är den läsaren ska använda
  interest: "…"             # valfritt: avsändarens eget intresse i frågan; visas i sökträffar
  licence: CC-BY-4.0        # valfritt
  study: forsok-2019        # valfritt: samma namn på källor som bygger på samma studie
  notes: "…"                # valfritt

# notes/open-questions.yaml
- id: oq-avtalstext
  question: Vad säger avtalstexten om förebyggande insatser?
  status: open              # open, answered, wont_answer
  raised_on: 2026-12-07
  facts: [forebyggande-insatser]    # valfritt
  sources: [skr-kom-kr]             # valfritt
  note: "…"                 # valfritt; answer: "…" när den är besvarad

# notes/conflicts.yaml
- id: konflikt-belopp
  subject: Högsta beloppet
  facts: [belopp-2027]
  observations:             # minst två
    - {source: csn-belopp, locator: {kind: section, value: "Bidrag"}, value: "…"}
    - {source: osf-studiestod, value: "…"}
  resolution:
    status: open            # open, resolved, both_valid_in_context
    preferred_source: csn-belopp      # valfritt
    explanation: "…"

# notes/watch.yaml (valfri)
- id: bev-belopp-2028
  what: Nya belopp för 2028
  source: csn-belopp        # källan där det publiceras
  facts: [belopp-2027]      # valfritt: uppgifterna som ändras
  cadence: varje höst       # valfritt
  expected: {from: 2027-10-01, to: 2027-12-15}   # valfritt: när det väntas
  last_checked: 2027-10-15  # kp recheck import för in det

# notes/searches.yaml (valfri)
- id: sok-pubmed-1
  where: PubMed
  query: '"sick leave" AND "supervisor training"'
  searched_on: 2026-12-01
  hits: 214                 # valfritt
  criteria: "Kontrollerade studier från 2010, på engelska"   # valfritt
  included: [oversikt-2025] # valfritt: käll-ID
  excluded: "Studier utan jämförelsegrupp"                   # valfritt
```

## Fyra begrepp som hålls isär

- **Källkontroll** (`check`): vad agenten eller en människa såg när uppgiften jämfördes med källan.
  `unsupported`, `partially_supported` och `conflict` måste förklaras i `check.note`.
- **Mänsklig granskning** (`reviews/`): Stämmer, Fel eller Oklart om en viss version av uppgiften. Bara
  en granskning med **Stämmer** av den aktuella versionen ger status *Granskad och godkänd av människa*.
- **Oberoende AI-granskning** (`agent-reviews/`): en AI-agent som inte skrev uppgiften har läst den mot källan. Den
  ändrar aldrig uppgiftens status och ersätter aldrig den mänskliga granskningen. Ändras uppgiften behöver den läsas igen.
- **Datum:** `review_by` anger när uppgiften ska kontrolleras mot källan igen. Ett passerat datum betyder
  "kontrollera igen", inte att uppgiften har slutat gälla.

## Uppgifter som sammanställer flera källor

En uppgift som lägger ihop vad flera källhänvisningar säger, till exempel en jämförelse, får
`check.basis: synthesis`. Varje del ska ha fullt stöd i sin källa. Då är status `supported`, inte
`partially_supported`. En sådan uppgift kräver minst två källhänvisningar och en förklaring i
`check.note` av hur de hänger ihop. Bygger den på andra uppgifter i paketet använder du hellre typen `synthesis`
(`kp fact-types`). Har flera källor samma `study` varnar `kp validate`, så att studien inte räknas två gånger. Varningen
försvinner när `check.note` nämner studien och säger hur den har räknats. MCP-servern och granskningswebben visar att uppgiften är en
sammanställning. `partially_supported` betyder fortfarande att källan inte bär uppgiften fullt ut.

## Tid: giltighet, iakttagelse och granskning

| Fält | Använd för | Exempel |
|---|---|---|
| `valid_from`, `valid_to` | Det som gäller under en viss period | Ett belopp för 2026: `valid_from: 2026-01-01`, `valid_to: 2026-12-31`. Ett belopp per år blir en uppgift per år. |
| `observed_on` | Det som beskriver läget en viss dag, inte en varaktig regel | "Ansökan är stängd" med `observed_on: 2026-12-07` |
| `review_by` | När uppgiften ska kontrolleras mot källan igen | Ett år efter att källan lästes |

`observed_on` ingår i fingeravtrycket, men `review_by` gör det inte.

## Frågor som paketet ska besvara

`coverage.questions` kan vara vanlig text. Det är bättre att skriva dem som objekt och koppla dem till
svaren:

```yaml
coverage:
  questions:
    - id: vilka
      text: Vilka dagar är allmänna helgdagar?
      answered_by: [helgdagar-vilka]
    - id: avtal
      text: Hur behandlas aftnar i kollektivavtal?
      open: [oq-aftnar-avtal]       # öppna frågor som står i vägen för ett svar
    - id: ta-reda-pa
      text: Vad behöver arbetsgivaren ta reda på innan beslutet?
      open: [oq-aftnar-avtal, oq-lokalt-avtal]
      open_as_answer: true          # de öppna frågorna är svaret
```

`kp validate` kontrollerar att ID:na finns. `kp status`, exporten och MCP-servern visar vilka frågor som
är besvarade, delvis besvarade eller inte besvarade. En fråga med en öppen fråga som fortfarande är öppen
är delvis besvarad, utom när `open_as_answer: true` säger att de öppna frågorna är svaret.

## Sökord

`search_aliases` i manifestet är grupper av ord som sökningen behandlar som samma sak, och `aliases` på en
uppgift är andra ord för just den uppgiften. Sökningen hittar dessutom böjda former (helgdagarna –
helgdag) och sammansatta ord med samma efterled (lönekostnader – personalkostnader).

```yaml
search_aliases:
  - [lönekostnad, personalkostnad]
  - [fridag, helgdag]
```

Ett ord som bara finns i några få uppgifter väger tyngre än ett som finns i de flesta, och en synonym väger mindre än
ordet självt. Skriv därför rubriker med de ord som skiljer uppgiften från de andra.

## Testfrågor

```yaml
# tests/fragor.yaml
- id: paskdagen
  question: När är påskdagen?
  searches: [påskdagen, "påsk datum"]      # valfritt: sökningar som en användare eller agent gör
  facts: [datum-paskdagen]                 # uppgifter som ska hittas
  notes: [oq-aftnar-avtal]                 # valfritt: källkonflikter och öppna frågor som ska synas
  must: ["söndagen efter fullmånen"]       # valfritt: vad ett bra svar har med
  must_not: ["anger ett fast datum"]       # valfritt: vad ett svar inte får säga
  category: fakta                          # valfritt
- id: utanfor
  question: Vilka dagar är helgdagar i Norge?
  outside: true                            # paketet ska inte kunna svara
```

`kp test run` provar sökningen. `must` och `must_not` används när svar bedöms, med `kp test questions`, `blind` och
`tally`. Frågor som används för att förbättra paketet kan inte också mäta hur bra det är. Lägg därför
jämförelsefrågor i en egen fil, till exempel `tests/jamforelse/fragor.yaml`, och lås den med `kp test lock`. Läs den
inte när du förbättrar paketet.

## Källor

- **Ett stabilt käll-ID.** Behåll ID:t när en källa flyttas och ändra i stället `url`. Uppgifter som
  hänvisar till källan behöver då granskas igen, och det märks automatiskt.
- **Kommentarer och vägledning** registreras som egna källor, skilda från de författningar, avtal och
  beslut som de tolkar. Säger en kommentar något annat än en nyare primärkälla förs det in i
  `notes/conflicts.yaml` med primärkällan som `preferred_source`.
- **En källa som inte går att nå**, till exempel en länk som ger 404, används inte som källa. Den förs in
  som en öppen fråga med länken och felet i `note`.

### Textkopior och kontroll av citat

Hämta källans text med `kp snapshot`, som sparar den i `snapshots/<käll-id>.txt`, eller i sökvägen i
källans `snapshot`. Kommandot gör om HTML, PDF och artikel-XML till ren text. En PDF får sidmarkeringar, `[sida N]`. Med `--doi` hämtas
en öppen artikel från PubMed Central, med tabellerna. En spärr- eller inloggningssida sparas inte.
En lokal fil läses med `--file`. Kommandot noterar varifrån varje textkopia kommer i
`snapshots/.kp-snapshots.json`. `kp verify-quotes` och `kp progress` säger till om en textkopia inte är
hämtad så, eftersom den då kan vara ett utdrag eller en sammanfattning och inte källans egen text.
Kör sedan:

```sh
kp snapshot <käll-id> [--url <adress>]   # hämtar källans text (standard: källans url)
kp verify-quotes                         # letar upp varje citat i textkopian av dess källa
kp verify-quotes --record-hashes         # för in content_hash där den saknas
```

Citatet återger källans text som den står, med fotnotssiffror: "personalkostnader2". Vill du utelämna en
fotnotssiffra eller en del av meningen markerar du det med `[…]`. Textkopian från `kp snapshot` är hela
källan, även när den är stor som en hel lag. Korta inte ned den för hand: då stämmer den inte längre med
det som hämtades, och `kp verify-quotes` säger till.

Kontrollen tål skillnader som uppstår när text hämtas ur en PDF eller en webbsida: mjuka bindestreck,
avstavning vid radslut, typografiska citattecken och blanktecken. Ett citat som utelämnar något med `…`
hittas när delarna står i rätt ordning.

Kommandot skriver ut en hash av varje textkopia. `--record-hashes` lägger in den som `content_hash` i
källregistret. Om
textkopian senare inte stämmer med hashen, till exempel för att källan har hämtats igen och ändrats,
säger `kp verify-quotes` till. Då ska uppgifterna som bygger på källan kontrolleras igen.

`snapshots/` checkas inte in som standard, eftersom rapporter och liknande har utgivarens upphovsrätt.
Lagtext, förordningar och myndighetsbeslut är fria enligt 9 § upphovsrättslagen (1960:729), och de
kopiorna kan checkas in. Ta då bort raden `/snapshots/*` i `.gitignore` eller lägg till ett undantag
under den, till exempel `!/snapshots/sfs-*.txt`. Undantaget fungerar bara om raden utesluter filerna i mappen
(`/snapshots/*`) och inte hela mappen (`/snapshots/`).

## Validera, bygga och granska

```sh
kp validate                    # schema, unika ID:n, hänvisningar, datum, uppgiftstyper, frågor, motorversion
kp verify-quotes               # citaten mot textkopiorna
kp build                       # validerar och skriver dist/knowledge-export.json med utgåve-ID
kp status                      # frågorna, granskningsläget, öppna frågor och källkonflikter
kp show <uppgifts-id>          # en uppgift med källor och granskningshistorik
kp search "<fråga>"            # samma sökning som MCP-servern
kp progress                    # vilka steg som är klara och vad som är nästa steg
kp upgrade-template [--apply]  # paketet till mallens senaste version (torrkör utan --apply)
kp diff <tagg>                 # nya, ändrade och borttagna uppgifter sedan en tidigare version
kp basis                       # uppgifter som bygger på andra uppgifter, och om underlaget har ändrats
kp agent-review status         # den oberoende AI-granskningen
kp test run                    # testfrågorna
kp recheck queue               # vilka källor som ska kontrolleras igen nu

kp review import granskning.json            # torrkörning: visar vad som kan föras in
kp review import granskning.json --apply    # skriver nya granskningsposter till reviews/
kp build                                    # nästa utgåva, med den nya granskningsstatusen
```

**Ny mallversion.** `kp upgrade-template` jämför paketet med den mallversion det skapades från och med
den nya. Filer som paketet inte har ändrat, som `CLAUDE.md` och `FORMAT.md`, byts mot den nya texten. Nya
filer läggs till. I `.gitignore` läggs mallens nya rader till, och rader som mallen har tagit bort tas bort
om de står kvar oförändrade i paketet. De nya raderna hamnar där den borttagna raden stod, så att paketets
egna undantag under den fortsätter att gälla (kräver kp 0.1.7). Filer som både paketet och mallen har ändrat visas
som en diff att föra in för hand, liksom ändringar i mallens README för paket. Paketets uppgifter, källor,
anteckningar och granskningar rörs aldrig. Manifestet får den nya `template_version`, `template_source`
och, om paketet inte har ändrat det, `engine`.

**Underhåll.** `/maintain-knowledge-package` kontrollerar uppgifterna mot källorna igen, manuellt eller
schemalagt. Den väljer källor vars granskningsdatum har passerat eller närmar sig, och bevakningspunkter vars
väntade fönster är öppet. En agent per källa jämför uppgifterna med källans text, och `kp recheck import`
för in resultatet efter en torrkörning. En uppgift får nytt kontrolldatum bara när källstödet är verifierat:
alla källor den citerar är bekräftade, textkopian är hämtad med `kp snapshot` samma dag och citaten finns i
den. Ändringar i sak blir förslag för sakkunnig granskning. Inställningarna står i manifestet:

```yaml
maintenance:                # valfritt
  horizon_days: 30          # hur många dagar framåt granskningsdatumen räknas
  max_sources: 8            # högst så många källor per körning
  pull_request: draft       # none (standard) eller draft: förslagen blir en utkast-PR
  base_branch: main
  branch_prefix: underhall/
```

**Utgåve-ID.** Utgåve-ID:t är en hash av paketets innehåll, inklusive granskningarna. Samma innehåll ger
alltid samma ID. Därför visar MCP-servern och granskningswebben samma ID när de läser samma export.

**Fingeravtryck.** Varje uppgift får ett fingeravtryck som bygger på:

- påståendet, titeln, typen, värdet, giltighetsperioden och `observed_on`
- varje källhänvisning (käll-ID, plats i källan och citat)
- de citerade källornas utgivare, titel, länk, typ och utgåva

Ändras något av detta krävs en ny granskning. Fingeravtrycket påverkas inte av vem som kontrollerade
uppgiften, kontrolldatum, `check.basis`, granskningsdatum, ämnen, sökord eller när källan lästes.

**Import.** En import ändrar aldrig faktafilerna. Den lägger bara till nya poster i `reviews/`. Om samma
export importeras igen händer ingenting. En granskning av en äldre version av uppgiften förs inte in, och
uppgiften visas som "behöver granskas igen". Tidigare granskningar finns kvar i historiken.

## Leveranser

`kp package <form>` bygger en leverans av den aktuella utgåvan och kontrollerar den. Formerna är
`copilot`, `claude-plugin` och `remote-mcp`. Alla tre kopierar samma export, och utgåve-ID:t står i
ämnesskillen, i `release.json` och i `leverans.json`. Det frivilliga blocket `distribution` i manifestet
styr hur leveranserna presenterar paketet:

```yaml
owner: Exempelkommunen                  # visas som utgivare
distribution:
  when_to_use: "röda dagar, helgdagar, klämdagar"   # när klienten ska välja ämnesskillen
  description: "…"                      # ersätter den genererade beskrivningen
  license: CC-BY-4.0                    # licensen för paketets innehåll, i pluginet
  homepage: https://example.org/paketet
```

**Paketets egna svarsråd.** Ämnesskillen skrivs av motorn (`kp topic-skill`) och har samma svarsregler i alla
paket. Har ämnet egna behov, till exempel hur sammansatta frågor ska byggas upp, skriver du dem i
`answer-guidance.md` i paketets rot. Motorn lägger dem sist i skillen under rubriken ”Paketets egna svarsråd”,
både i `kp topic-skill` och i alla leveranser, så att råden inte försvinner när skillen skapas om. Skriv kort
och utan egen huvudrubrik. Reglerna om källor och märkning av egna slutsatser står redan i skillen. Filen
kräver motor 0.1.11. En äldre motor bortser från den. Råden räknas in i Copilots gräns för skillens längd.

**Beskrivningen för Copilot.** Copilot har inget `when_to_use`. Copilot väljer skillen bara utifrån
beskrivningen, och den består av `description` följd av "Använd vid frågor om:" och `when_to_use`. Den
sammanslagna texten får vara högst 1 024 byte i UTF-8, inte 1 024 tecken. Å, ä och ö tar två byte var, så
en svensk text som håller sig under 1 024 tecken kan ändå vara för lång. Håll därför båda fälten korta:
en eller två meningar i `description` och en lista med paketets viktigaste begrepp i `when_to_use`.

Saknas fälten skriver `kp` en kort text utifrån titeln, ämnena och `search_aliases`. Blir texten ändå för
lång kortas den, och då godkänns inte Copilot-leveransen (från motor 0.1.5). Skriv i så fall egna
fält.

Blocket kräver motor 0.1.3 eller senare. Ändringar i manifestet ger ett nytt utgåve-ID, men påverkar inte
uppgifternas fingeravtryck, så granskningarna gäller fortfarande. Hur leveranserna används står i
`engine/docs/distribution.md` i knowledge-kit.

## Radslut

`.gitattributes` gör att alla textfiler checkas in med LF, så att diffar ser likadana ut på Windows,
macOS och Linux. Motorn normaliserar radslut själv, så fingeravtrycken påverkas inte i något fall.
