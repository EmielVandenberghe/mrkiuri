# Mr. Kiuri

Site van Mr. Kiuri, sushi en Nikkei-keuken in Cusco (Spaanstalig): een statische `index.html` met beelden.
Live op https://www.mrkiuri.com.

## Commando's

- lokaal: `npx serve .`; geen build of tests

## Projectregels

- Elke push naar `main` gaat meteen live via Vercel. Werk op een taakbranch; Emiel bekijkt de preview en merget.
- Teksten op de site in het Spaans (Peru).

<!-- dev-hub:werkwijze v2. Beheerd door dev-hub/scripts/sync-context.mjs, pas de template aan, niet dit blok. -->
## Werkwijze voor Claude en Codex

Productiebranch: `main`. Een push naar `main` gaat meteen live via Vercel; andere branches krijgen een preview.

**Start.** `git fetch -q; git status -sb`. Lees `.ai/status.md`. Lopende taken staan op hun eigen branch, niet op
`main`: `git branch -r --list 'origin/task/*' 'origin/claude/*' 'origin/codex/*'`, handoff lezen met
`git show origin/<branch>:.ai/handoff/<branch-met-streepjes>.md`. Verder werken: die branch uitchecken en de
handoff volgen. Nieuwe taak: branch `task/<onderwerp>` vanaf `origin/main`. Is een handoff minder dan
2 uur oud en van een andere agent: niet op die branch werken zonder akkoord.

**Tijdens.** Lees enkel wat de taak vraagt, zoek gericht (`rg`). Sla `node_modules`, build-output, lockfiles en
gegenereerde bestanden over. Filter lange output tot de fouten. Meer context: `.ai/context.md`, `.ai/decisions.md`.

**Checkpoint** (na elk afgewerkt stuk, en altijd voor je stopt of een limiet nadert): werk
`.ai/handoff/<branch-met-streepjes>.md` bij (taak, doel, branch, agent, datum, klaar, nog te doen, bestanden in
bewerking, beslissingen, problemen, tests, volgende stap; max ongeveer 500 tokens), commit enkel je eigen bestanden,
push de taakbranch en controleer met `git status -sb` dat niets nog ahead staat. Wat niet gepusht is, bestaat
niet voor een andere agent.

**Einde.** Build en tests draaien (geen build of tests vastgelegd). `.ai/status.md` bijwerken als de stand veranderde. Enkel blijvende keuzes
(architectuur, diensten, afspraken met de klant) in `.ai/decisions.md`, geen taakverloop. Handoff-bestand verwijderen, commit, push,
pull request naar `main`. Niet zelf mergen: `main` gaat mogelijk meteen live. Emiel merget na de preview.

Altijd: Nederlands, geen gedachtestreepjes, geen emoji. Commit als `Emiel <vandenemiel@gmail.com>`. Geen geheimen in git.
<!-- /dev-hub:werkwijze -->
