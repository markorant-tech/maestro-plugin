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

## Zahteve

Naročnina na Maestro. Orodja, ki jih uporabnikov paket ne vključuje, postopki preskočijo in to povedo. Za tuje pravo po želji še konektor Legal Data Hunter.

## English

This plugin bundles the Maestro connector (https://maestro.rantnalozbe.si/mcp) with eight workflows (skills) that tell Claude how to use it well: Slovenian and EU legal questions with case law, court and administrative procedures, tax and accounting with eTax (eDavki) filings, company checks, legal documents, procedures at public authorities, statistics, and public calls and draft legislation for the public sector. The workflows are in Slovenian, the language of the sources; Claude answers in the user's language. A Maestro subscription is required (https://rantnalozbe.si/maestro/paketi). Provided by RANT NALOŽBE, d.o.o., Slovenia; support: maestro@rantnalozbe.si.

## Spremembe

- 0.4.0 (28. 11. 2026): povezava na konektor (`.mcp.json`), avtor RANT NALOŽBE, d.o.o., angleški opis, ravnanje z orodji zunaj paketa, brez sklicev na notranje vtičnike.
- 0.4.2 (28. 11. 2026): ime vtičnika maestro-by-rant (ime »maestro« je v imeniku zasedeno), ikona, obvestilo o varstvu podatkov, opisi postopkov v narekovajih.
- 0.4.1 (28. 11. 2026): krajši opis vtičnika (imenik dovoli največ 500 znakov).
