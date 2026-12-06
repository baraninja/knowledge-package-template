# Instruktioner för agenter i ett kunskapspaket

- Varje påstående i `facts/` måste ha stöd i en källa i `sources.yaml` med en exakt plats (`locator`).
  Hittar du inget verifierbart stöd sätter du `check.status: unsupported` och förklarar i `check.note`,
  eller låter bli att skriva uppgiften och lägger frågan i `notes/open-questions.yaml`.
- Säger källor olika ska konflikten dokumenteras i `notes/conflicts.yaml`. Välj inte en källa i tysthet.
- Sätt `check.checked_by: agent` när du har kontrollerat uppgiften. Skriv aldrig i `reviews/` och påstå
  aldrig att en människa har granskat något. Mänsklig granskning förs bara in med `kp review import`.
- Behåll käll-ID när en källa flyttas och ändra i stället `url`. Uppgifter som hänvisar till källan
  behöver då granskas igen, och det märks automatiskt.
- Kör `kp validate` efter varje ändring och `kp build` innan du lämnar över.
