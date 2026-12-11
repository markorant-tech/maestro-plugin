# Maestro – postopki

Plugin vsebuje postopke, po katerih Claude uporablja konektor Maestro (javni slovenski in evropski pravni in podatkovni viri), in povezavo na konektor (`.mcp.json`, https://maestro.rantnalozbe.si/mcp). Ob prvi uporabi se uporabnik prijavi z Googlom, Microsoftom ali kodo po e-pošti; za uporabo je potrebna naročnina na Maestro (https://rantnalozbe.si/maestro/paketi). Maestro zagotavlja RANT NALOŽBE, d.o.o.

## Delitev znanja

Znanje o virih (katera orodja obstajajo, kaj vsebujejo, kako se navaja vir, znane težave) je le v Maestru: v navodilih konektorja, v zemljevidu virov, v temeljnih dokumentih po področjih in v vodnikih po portalih. Claude prikaže le prvih 4.096 znakov navodil konektorja, zato so tam le temeljna pravila in orodja po področjih; podrobnosti so v zemljevidu virov in v opisih orodij. Plugin ga ne ponavlja. Skilli vsebujejo le postopek, preverjanja in obliko odgovora. Ob dodajanju ali spremembi vira se zato popravi le Maestro.

## Skilli

| Skill | Kdaj se sproži |
|---|---|
| `pravna-vprasanja` | pravno vprašanje po slovenskem pravu ali pravu EU, sodna praksa, presoja priložene pogodbe ali vloge |
| `sodni-in-upravni-postopki` | prejeto pisanje, pravno sredstvo in rok, pristojnost, taksa, obresti, zastaranje, stroški, vloge, izvršba, prijava terjatve, osnutki sodb in odločb |
| `davki-in-racunovodstvo` | davčne stopnje, pragovi, olajšave, DDV, SRS, obrazci za eDavke (napovedi, REK-O, DDV, DDPO, prispevki), letno poročilo AJPES |
| `pregled-podjetja` | javni pregled poslovnega subjekta, kontakti s spletne strani subjekta, razčlenitev priloženih izpiskov, razširjeni pregled stranke |
| `listine` | izvršnica, pogodba o zaposlitvi, listine ob prenehanju, pogodba z upokojencem |
| `postopki-pri-organih` | kje in kako kaj urediti: eUprava, SPOT, AJPES, eDavki, e-Sodstvo, ZZZS, UJP, GURS, javna naročila |
| `podatki-in-statistika` | statistični in makroekonomski podatki, primerjave, napovedi |
| `javna-uprava` | javni razpis ali javni poziv za dodelitev proračunskih sredstev (pred objavo in po prejemu vlog), predlog zakona ali novele z nomotehničnim pregledom |

## Ni strokovni nasvet

Maestro daje splošne informacije na podlagi javnih virov in pripravlja osnutke. Odgovori niso pravni, davčni, računovodski ali drug strokovni nasvet in ne nadomeščajo odvetnika, davčnega svetovalca ali računovodje, ki pozna okoliščine posameznega primera. Za odločitve, ki jih uporabnik sprejme na podlagi odgovorov, odgovarja sam. Postopki zato vsak pravni, davčni in računovodski odgovor ter vsako listino sklenejo s tem opozorilom.

## Zahteve

Naročnina na Maestro. Orodja, ki jih uporabnikov paket ne vključuje, postopki preskočijo in to povedo. Za tuje pravo po želji še konektor Legal Data Hunter.

## English

This plugin bundles the Maestro connector (https://maestro.rantnalozbe.si/mcp) with eight workflows (skills) that tell Claude how to use it well: Slovenian and EU legal questions with case law, court and administrative procedures, tax and accounting with eTax (eDavki) filings, company checks, legal documents, procedures at public authorities, statistics, and public calls and draft legislation for the public sector. The workflows are in Slovenian, the language of the sources; Claude answers in the user's language. A Maestro subscription is required (https://rantnalozbe.si/maestro/paketi). Provided by RANT NALOŽBE, d.o.o., Slovenia; support: maestro@rantnalozbe.si.

**Not professional advice.** Maestro provides general information based on public sources and prepares drafts. Its output is not legal, tax, accounting or other professional advice and does not replace a lawyer, tax adviser or accountant who knows the facts of a particular case. The legal, tax and accounting workflows and the document workflow end every answer with this statement.

## Spremembe

- 0.6.4 (11. 12. 2026, Claude): jezik vprašanja kot namig o pravnem redu – v hrvaščini najprej hrvaški viri in odgovor v hrvaščini, v slovenščini slovenski za vse vrste virov (navodila strežnika; skilli pravna-vprasanja, pregled-podjetja, sodni-in-upravni-postopki, podatki-in-statistika; različici za ChatGPT).
- 0.6.3 (8. 12. 2026, Claude): oznake namesto osebnih podatkov ([Oseba A], [PODJETJE 1] …) v skillih pravna-vprasanja, listine in sodni-in-upravni-postopki: pomočnik jih ne razrešuje, ne vpisuje v iskanja in jih nespremenjene prenese v listine.
- 0.6.2 (8. 12. 2026, Claude): skill pravna-vprasanja predstavi sodno prakso kot pregled gradiva (prevladujoče stališče, ključne odločbe z oznako in razlogom, zakaj so pomembne) in uporablja povzetek iskanja (razporeditev po sodiščih in obdobjih, pomembnejše odločbe). Različica za ChatGPT se posodobi ob naslednji oddaji.
- 0.6.1 (7. 12. 2026): paket za ChatGPT vzame skilla sodni-in-upravni-postopki in pravna-vprasanja iz mape `chatgpt/skills` (brez določanja pravnega sredstva in roka v uporabnikovi zadevi; napotek na pravni pouk v pisanju, veljavni člen in odvetnika); dolgi opis brez »legislative observatory« in z izjavo, da Maestro ne daje pravnega nasveta. Paket zgradi `scripts/chatgpt_paket.sh`.
- 0.6.0 (7. 12. 2026): skill davki-in-racunovodstvo opisuje en pripomoček za vse obrazce eDavki (z izračunom, kjer ga obrazec ima) in Pravni letopis ter Notarski vestnik med strokovnimi viri (pravna-vprasanja); paket za ChatGPT z opombami k ponovni oddaji (brez orodja pravno_sredstvo_doloci, združena orodja, hrvaški viri).
- 0.5.2 (29. 11. 2026): skilla pregled-podjetja in sodni-in-upravni-postopki napotita na stanje zadeve pred hrvaškim sodiščem (e-Predmet).
- 0.5.1 (29. 11. 2026): skill sodni-in-upravni-postopki zajema kazenski postopek (napoved pritožbe, pritožba, kaznovalni nalog, pripor); skill pregled-podjetja zajema listine sodnega registra, objave po ZGD-1 ter hrvaške subjekte (sodni register in stečajne objave po OIB).
- 0.5.0 (28. 11. 2026): manifest za ChatGPT (`.codex-plugin/plugin.json`, predstavitev, začetni pozivi, barva znamke) in logotip `assets/logo.png` (basovski ključ RANT NALOŽBE, enako kot ikona konektorja v imeniku Claude); kategorija Business & Operations, opisi zmožnosti, opis brez omembe naročnine (smernice OpenAI).
- 0.4.4 (28. 11. 2026): ikona basovski ključ (logotip Maestra, enako kot pri vtičniku za ChatGPT).
- 0.4.3 (28. 11. 2026): izjava, da odgovori niso pravni ali davčni nasvet, v README, opisu vtičnika in v postopkih za pravna vprašanja, sodne in upravne postopke, davke in računovodstvo ter listine.
- 0.4.2 (28. 11. 2026): ime vtičnika maestro-by-rant (ime »maestro« je v imeniku zasedeno), ikona, obvestilo o varstvu podatkov, opisi postopkov v narekovajih.
- 0.4.1 (28. 11. 2026): krajši opis vtičnika (imenik dovoli največ 500 znakov).
- 0.4.0 (28. 11. 2026): povezava na konektor (`.mcp.json`), avtor RANT NALOŽBE, d.o.o., angleški opis, ravnanje z orodji zunaj paketa, brez sklicev na notranje vtičnike.
