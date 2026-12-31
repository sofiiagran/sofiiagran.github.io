# Nyttårs-Jeopardy 2026 · Unhinged Glitter Edition

En frontend-only nyttårsquiz med norsk grensesnitt og rosa disco-design. Alle quizspørsmål, svar og partyutfordringer er på engelsk. Inneholder animasjoner, lyd (aktiveres etter brukerinteraksjon), lag/scoring, 2026-fakta, Twister-randomizer, challenge roulette, «Hvem i rommet?»-pekelek, 2026-soundtrack roulette, finale og rampenisse.

## Kjør lokalt
Åpne `index.html` i en nettleser. Ingen installasjon eller byggesteg.

## GitHub Pages
1. Legg `index.html` og denne README-filen i repoets rot.
2. Gå til **Settings → Pages**.
3. Velg **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. Lagre og åpne GitHub Pages-lenken.

## Rediger spørsmål
Finn `const categories = [...]` i `index.html`. Hver kategori har fem spørsmål og svar på engelsk i formatet `["question", "answer"]`.

## Spillfunksjoner
- 2–4 lag, redigerbare lagnavn og sletting av lag.
- Klikk et allerede besvart felt for å endre vinner; poeng flyttes automatisk.
- Nullstill poeng og brett uten å slette lag.
- Twister of Doom trekker kroppsdel + farge.
- Chaos Challenge trekker en 2026-inspirert utfordring.
- «Hvem i rommet?» trekker en tilfeldig pekelek-påstand laget for vennegjenger rundt 24–25 år.
- «2026 Soundtrack» trekker en låt som preget 2026 + en liten sang-/danseutfordring. Søk opp låten i Spotify/YouTube.
- Final Boss lager en finalerunde.
- Lyd kan slås av/på. Ingen lyd starter før en bruker trykker.
- Rampenissen dukker opp hvert femte minutt.

Quizfakta er valgt fra publiserte 2026-årskavalkader og offisielle oppsummeringer. Se kildehenvisninger i ChatGPT-svaret som fulgte med prosjektet.


### Rampenissebilder
Popupen viser tilfeldige ekte rampenissebilder: tre bilder levert av brukeren og flere eksterne fotoeksempler. Eksterne bilder lastes fra bildekildene når nettsiden åpnes. Hvis en ekstern bildekilde ikke svarer, faller popupen tilbake til et av brukerens egne bilder.
