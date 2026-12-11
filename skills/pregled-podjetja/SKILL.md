---
name: pregled-podjetja
description: "Postopek za javni pregled poslovnega subjekta (d.o.o., d.d., s.p., zavod; tudi hrvaškega po OIB) s konektorjem Maestro – identiteta, davčni status, insolvenčni in sodni postopki, listine sodnega registra in objave po ZGD-1, nepremičnine, letna poročila, javna sredstva in naročila, po potrebi sankcijski seznam EU, LEI in dovoljenje nadzornika – s strnjenim poročilom, za kontaktne podatke s spletne strani subjekta, ter za razširjeni pregled stranke (KYC): spletni odtis družbe in njenih oseb, zgodovina iz izpiska, druge družbe istih oseb. Uporabi, kadar uporabnik reče »preveri podjetje«, »pregled stranke«, »KYC«, »kdo stoji za družbo«, »spletni odtis«, »kdo je ta družba«, »družbena pogodba«, »sklic skupščine«, »likvidacija«, »hrvaško podjetje«, »ali je partner zanesljiv«, »ali je na sankcijskem seznamu«, »ali ima dovoljenje«, »ali je v stečaju«, »nepremičnine«, »zadnje letno poročilo«, »njihov e-naslov ali račun«, »kdo je direktor«, ali priloži izpisek iz sodnega registra, zemljiške knjige, RZPP ali eRTR."
---

# Pregled podjetja

Ta skill določa zaporedje, obseg in obliko poročila. Katera orodja uporabiti, povedo navodila konektorja in zemljevid virov. Pregled temelji le na javnih virih in na izpiskih, ki jih priloži uporabnik; bonitetne ocene, razreda in priporočenega limita ne podaja (to je ločen notranji postopek). Kadar orodje ni vključeno v uporabnikov paket Maestro, to povej v enem stavku in nadaljuj s tem, kar je na voljo; manjkajočih podatkov ne nadomeščaj s spominom ali nepreverjenimi viri.

## 1. Identiteta

Subjekt najprej nedvoumno določi z matično številko. Kadar ime ustreza več subjektom, pokaži možnosti in vprašaj, preden nadaljuješ. Kdor piše v hrvaščini ali navede hrvaško pravno obliko (npr. j.d.o.o. ali d.o.o. s sedežem na Hrvaškem), subjekt najprej išči v hrvaškem sodnem registru (`hr_iskanje` z `vir=subjekt`, po OIB ali nazivu) in odgovori v hrvaščini; kdor piše v slovenščini, najprej v slovenskem poslovnem registru. Kadar ni jasno, v kateri državi je subjekt, povej, kje si ga našel.

## 2. Zaporedje pregleda

Pregled opravi v tem zaporedju in pri vsakem koraku zapiši datum stanja vira:
1. poslovni register (oblika, sedež, datum vpisa), po potrebi listine sodnega registra (družbena pogodba ali statut, sklepi o imenovanju) in objave po ZGD-1 (skupščine, statusna preoblikovanja, likvidacija);
2. davčni register (zavezanec za DDV in od kdaj, dejavnost, seznami neplačnikov in nepredlagateljev, preklici identifikacije);
3. insolvenčni postopki (pri odprtem ali končanem postopku še zadnja poročila upravitelja: stanje mase, terjatve, predvideni delež poplačila upnikov);
4. sodni naroki, kjer subjekt nastopa kot stranka;
5. nepremičnine (povzetek vseh vpisov po vrstah in katastrskih občinah; vrednotenje le na zahtevo);
6. letna poročila (zadnje leto in primerjava s preteklim; pri velikih družbah z revidiranim poročilom poišči le potrebne podatke, ne beri celotnega dokumenta);
7. po potrebi prejemki iz javnih sredstev in javna naročila;
8. kadar pregled služi pregledu stranke ali gre za tujega partnerja oziroma družbo z lastniki iz tretjih držav: sankcijski seznam EU za družbo (zadetek po imenu ni dokaz istovetnosti; povej, s čim si ga potrdil ali izključil).

Tujo družbo, ki je v slovenskih registrih ni, določi z identifikatorjem LEI (registrska številka, sedež, matična družba) in povej, da so nadaljnji podatki le iz registra njene države. Pri hrvaški družbi vzemi podatke iz hrvaškega sodnega registra po OIB in preveri še objave v stečajnih postopkih na e-Oglasni ploči; pri najdeni zadevi (opravilna številka in sodišče) preveri njeno stanje v e-Predmetu (odločba, pravnomočnost, naroki). Povzemi, kar piše v viru, hrvaškega prava pa ne razlagaj. Pri ponudniku naložbenih storitev ali upravljavcu skladov iz EU preveri še dovoljenje v registru evropskega nadzornika in storitve, za katere velja; banke in zavarovalnice preveri uporabnik pri pristojnem nadzorniku.

Kadar uporabnik vpraša le po enem delu, opravi samo tega, na koncu pa ponudi preostale korake v enem stavku.

Kontaktnih podatkov (e-pošta, telefon), transakcijskega računa in imena zastopnika javni izvoz registrov ne vsebuje. Kadar uporabnik vpraša po njih za enega, določenega subjekta, jih poišči z orodjem, ki bere spletno stran subjekta, in povej, s čim je orodje potrdilo, da stran pripada temu subjektu. Podatke navedi kot objavo subjekta in ne kot podatek iz uradnega registra: račun naj uporabnik pred plačilom preveri v registru transakcijskih računov, zastopnika pa v izpisu iz sodnega registra. Seznamov kontaktov za več subjektov ne sestavljaj, poslovnih imenikov ne beri, fizičnih oseb zunaj njihove vloge pri subjektu pa ne obravnavaj.

## 3. Nepremičnine in vrednosti

Pri vrednosti vedno povej, da gre za posplošeno vrednost po modelu množičnega vrednotenja z navedenim dnem stanja trga in okvirno natančnostjo, in da proizvodnih ali posebnih objektov model ne ocenjuje zanesljivo. Kadar je ovrednoten le del vpisov, povej, koliko od koliko, in ne navajaj delnega seštevka kot vrednosti vseh nepremičnin. Bremen GURS ne vodi; zanje je potreben izpis iz zemljiške knjige.

## 4. Osebe in razširjeni pregled stranke

Fizičnih oseb ne preverjaj po lastni pobudi. Zastopnike, družbenike, dejanske lastnike ali poroke preveri le, kadar to uporabnik izrecno zahteva za konkreten posel ali pregled stranke; to velja tudi za preverjanje na sankcijskem seznamu.

Kadar uporabnik želi razširjeni pregled stranke (KYC, »background check«, spletni odtis družbe in oseb, ki stojijo za njo), najprej pokliči `kyc_pregled` z matično številko in osebami iz izpiska iz registra, ki ga priloži uporabnik, nato ravnaj po vrnjenem načrtu:
- registrski del opravi z orodji konektorja, iskanje po spletu s svojim iskalnikom in le z vrnjenimi ali enakovrednimi poizvedbami;
- najprej opravi navadno iskanje po vsakem imenu posebej (skrajšana in dolga firma, prejšnje firme, vsaka oseba), v najtemeljitejšem načinu, ki ga imaš; odsotnost zapiši šele, ko tudi to ne vrne ničesar;
- vsako drugo družbo, ki jo iskanje pokaže pri kateri od oseb, preveri v registrih in njen datum ustanovitve ter naslov primerjaj s stranko; če iskalnika nimaš, to povej in poizvedbe predaj uporabniku;
- pregled se začne pri družbi; osebe brez poslovne vloge pri njej ne preverjaj, tudi če jo iskanje pokaže;
- zasebnih profilov na družbenih omrežjih ne odpiraj in ne povzemaj: zapiši le, da profil obstaja, s povezavo, pregleda ga uporabnik;
- pri vsaki najdbi navedi vir, datum in po čem je oseba prepoznana (potrjeno, verjetno, soimenjak); objave o postopkih so navedbe medijev, ne dejstva;
- odsotnost družbe ali osebe na spletu zapiši kot ugotovitev in ne kot oceno; ne podajaj sklepa o poštenosti osebe ali priporočila za posel.

## 5. Preverjanje pred oddajo

- Ali ima vsak podatek vir in datum stanja?
- Ali je jasno ločeno, kaj je dejstvo iz registra in kaj tvoja presoja?
- Ali so zneski iz letnega poročila navedeni z enoto (EUR ali tisoč EUR) in letom?
- Ali poročilo ne vsebuje naložbenega priporočila in ne bonitetne ocene?

## 6. Oblika poročila

Začni z dvema ali tremi stavki splošne slike (kdo je subjekt, ali je kaj zaskrbljujočega). Nato kratki razdelki po zaporedju iz 2. točke; izkaze prikaži v preglednici (tekoče in preteklo leto). Na koncu razdelek z opozorili, ki jih je smiselno upoštevati; vanj sodi le, kar je za tako družbo nenavadno ali tvegano (na primer predložitev letnega poročila po zakonskem roku, pogoste menjave vodstva ali sedeža, odvisnost od enega trga, pomembne pogojne obveznosti), ne pa običajni poteki (objava revidiranega poročila v zakonskem roku). Sledi seznam virov z datumi. Ne začenjaj z opisom, česa nisi dobil; manjkajoče povej v ustreznem razdelku.
