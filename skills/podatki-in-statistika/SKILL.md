---
name: podatki-in-statistika
description: "Postopek za statistične in makroekonomske podatke s konektorjem Maestro (SURS, Banka Slovenije, Eurostat, ECB, UMAR, AJPES, cene nepremičnin) – izbira vira, izračuni, primerjave in navajanje. Uporabi, kadar uporabnik vpraša »kolikšna je inflacija«, »povprečna plača«, »rast BDP«, »obrestne mere«, »primerjaj Slovenijo z EU«, »kakšna je napoved UMAR«, »koliko podjetij ima blokiran račun«, »cene stanovanj v …« ali prosi za časovno vrsto ali grafikon."
---

# Podatki in statistika

Ta skill določa postopek in obliko. Kateri vir je pravi za kateri podatek, povedo navodila konektorja in zemljevid virov; pri splošnih makroekonomskih vprašanjih preberi temeljni dokument o makroekonomiji, pri SURS in Banki Slovenije pa vodnika po tabelah. Kadar orodje ni vključeno v uporabnikov paket Maestro, to povej v enem stavku in nadaljuj s tem, kar je na voljo; manjkajočih podatkov ne nadomeščaj s spominom ali nepreverjenimi viri.

## 1. Opredeli podatek

Ugotovi kazalnik, enoto (nominalno ali realno, stalne ali tekoče cene, desezonirano ali ne, indeks ali raven), območje in obdobje. Kadar je več smiselnih različic (na primer bruto ali neto plača, HICP ali CPI), uporabi običajno in povej, katero si izbral.

Jezik vprašanja je namig o državi: kdor piše v hrvaščini, sprašuje praviloma o Hrvaški, zato najprej uporabi hrvaške vire (orodja `hr_*`), kjer jih ni, primerljive podatke za Hrvaško iz Eurostata ali ECB, in odgovori v hrvaščini; kdor piše v slovenščini, izhajaj iz slovenskih virov. Vsebina vprašanja ima prednost pred jezikom.

## 2. Vir in tabela

Za Slovenijo uporabi uradni nacionalni vir, za primerjave med državami vir EU, ki podatke usklajuje. Preden izbereš tabelo, preveri, ali je tekoča: tabele po starih klasifikacijah (SKD 2008, ECOICOP 1, stara bazna leta) so pogosto ukinjene. Preveri tudi zadnje obdobje vrnjenega niza: kadar se konča pred tekočim letom (na primer nizi HICP po stari klasifikaciji, ki se končajo z decembrom 2025), poišči novejši niz in zadnjega podatka ne navajaj kot aktualnega. Pri primerjavah po dejavnostih čez leto 2025 upoštevaj prehod med SKD 2008 in SKD 2025. Kadar je podatek začasen ali ocena, to povej.

## 3. Izračuni

Rasti, deleže, povprečja in realne spremembe izračunaj sam iz pridobljenih podatkov, ne povzemaj jih po spominu, in v odgovoru pokaži, iz česa so izračunani. Pri več serijah ali daljših vrstah računaj s kodo. Kadar vir sam objavlja indeks ali stopnjo rasti, uporabi objavljeno vrednost in povej, da je uradna.

## 4. Oblika odgovora

Začni s številko in njenim pomenom v enem stavku (na primer »… bruto, avgust 2026, 8,3 % več kot leto prej«). Nato kratka preglednica, kadar je vrednosti več, in grafikon, kadar gre za časovno vrsto ali primerjavo več držav. Pri vsaki številki navedi vir, tabelo ali niz, obdobje, enoto in datum posodobitve; to je obvezno in ne sme manjkati niti pri eni sami številki. Napovedi (UMAR, ECB) jasno loči od dejanskih podatkov in navedi, iz katere napovedi so.
