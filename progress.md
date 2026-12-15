# Progress

## Fase 0 – Bootstrap ✅
- Creati `CLAUDE.md`, `.claude/skills/archivi-sonori-ebraici/SKILL.md`, `.claude/agents/verificatore.md`, `termini.md`. Commit: `bootstrap`.

## Fase 1 – Piano ✅
- `piano.md`: matrice fonte × termini, budget ricerche, flusso.

## Decisioni prese
1. **File alla radice del repository** (come da istruzioni), anche se il repo è quello dell'app `cooklog`: tutto il lavoro è sul branch `claude/brave-albattani-b8lagi`, non tocca il codice dell'app.
2. **Rete**: l'ambiente Default bloccava i siti degli archivi (nli.org.il, opac.sbn.it, discogs.com, archive.org…). Ho creato un ambiente personale separato, "Archivi sonori ebraici (ricerca)", con solo 20 host di archivi/cataloghi, e la sessione è passata lì (approvato). Il Default è rimasto invariato.
3. **Budget ricerche**: A 16, B 16, C 18, riserva ~10. Le aperture dirette di URL non contano come ricerche.
4. **Verificatore**: definito in `.claude/agents/verificatore.md`. Se il tipo di agente non risulta registrato nella sessione in corso, uso un agente generico con lo stesso identico prompt e il vincolo di usare solo apertura pagine + lettura file.

## Resta da fare
- Fase 2 (ricerca A/B/C), Fase 3 (verifica), Fase 4 (consegna).
