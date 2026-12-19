# Instruktioner för agenter i ett kunskapspaket

Formatet beskrivs i `FORMAT.md`.

## Var arbetet står

Kör `kp progress` först i en ny session. Kommandot visar vilka steg som är klara, från underlag och
granskning till leverans och publicering, och vad som är nästa steg.

Ber användaren dig att fortsätta med paketet, följer du skillen som `kp progress` anger som nästa steg.
Underlaget, frågorna, citaten, README och ämnesskillen görs med `/create-knowledge-package` (skillen i
`~/.claude/skills/create-knowledge-package/SKILL.md`). Granskningen görs med
`/create-knowledge-review-web`, MCP med `/create-knowledge-mcp` och leveranser med
`/distribute-knowledge-package`. Föreslå en commit när ett steg är klart, så att nästa session ser vad
som har gjorts.

## Källstöd

- Varje påstående i `facts/` måste ha stöd i en källa i `sources.yaml` med en exakt plats (`locator`).
  Hittar du inget verifierbart stöd sätter du `check.status: unsupported` och förklarar i `check.note`,
  eller låter bli att skriva uppgiften och lägger frågan i `notes/open-questions.yaml`.
- En uppgift som sammanställer flera källhänvisningar med fullt stöd får `check.basis: synthesis`, status
  `supported` och en förklaring i `check.note`. Använd inte `partially_supported` för den.
- Säger källor olika ska konflikten dokumenteras i `notes/conflicts.yaml`. Välj inte en källa i tysthet.
- Publiceras något återkommande som ändrar uppgifter, lägg en bevakningspunkt i `notes/watch.yaml`. Underhållet
  (`/maintain-knowledge-package`) ändrar bara datum utan en människa. Ändringar i sak blir förslag.
- Registrera kommentarer och vägledning som egna källor. Säger en kommentar något annat än en nyare
  primärkälla för du in det som en konflikt med primärkällan som `preferred_source`.
- En källa som inte går att nå (till exempel 404) används inte. För in den som en öppen fråga med länken
  och felet i `note`.
- Hämta källans text med `kp snapshot <käll-id> --url <adress>` och citera bara ur textkopian i
  `snapshots/`, aldrig ur en sammanfattning. Kör `kp verify-quotes`, rätta citat som inte hittas och för
  in hasharna med `kp verify-quotes --record-hashes`.
- Säger `kp verify-quotes` att ett citat står på en annan sida eller i en annan paragraf, rättar du platsen.
- Rubriken får inte säga mer än texten. Påhittade räkneexempel skrivs i `example`, aldrig i påståendet.
- Har du ändrat en uppgift kör du `kp basis`. Läs om de uppgifter som bygger på den innan du kör `kp basis --record`.
- Alla ID:n i paketet (uppgifter, källor, öppna frågor, konflikter) delar namnrymd.

## Tid

- `valid_from` och `valid_to` för det som gäller under en period, till exempel ett belopp för ett visst
  år. `observed_on` för det som beskriver läget en viss dag. `review_by` bara för när uppgiften ska
  kontrolleras igen.

## Granskning

- Sätt `check.checked_by: agent` när du har kontrollerat uppgiften. Skriv aldrig i `reviews/` och påstå
  aldrig att en människa har granskat något. Mänsklig granskning förs bara in med `kp review import`.
- En AI-agent som inte skrev uppgifterna kan granska dem med `kp agent-review`. Det är aldrig en mänsklig
  granskning, och posterna ligger i `agent-reviews/`. Låt rättade uppgifter granskas igen.
- Läs aldrig låsta jämförelsefrågor (filer under `tests/` som en `SHA256` i samma mapp låser) när du arbetar med
  innehållet, och ändra dem inte.
- Behåll käll-ID när en källa flyttas och ändra i stället `url`. Uppgifter som hänvisar till källan
  behöver då granskas igen, och det märks automatiskt.

## Innan du lämnar över

- Koppla frågorna i `coverage.questions` till uppgifter (`answered_by`) och öppna frågor (`open`).
- Kör `kp validate` efter varje ändring, och `kp verify-quotes` och `kp build` innan du lämnar över.
- Ändra aldrig i en byggd leverans under `dist/leveranser/`, utan bygg om den med `kp package`. Publicera
  ingenting utan att användaren ber om det, och för in publiceringen med `kp record-publication`.
