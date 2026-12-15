# PickUp – prototyp (ESN Hradec Králové)

Prototyp aplikace pro plánování služby PickUp (vyzvednutí přijíždějících zahraničních studentů dobrovolníky ESN).
Semestrální projekt předmětu OMO1, UHK – úkol Ú6. Vychází z TO-BE modelu (Ú4) a analytického zadání (Ú5).

**Autoři:** Vilém Pýcha, [jméno]

## Spuštění

- Online: GitHub Pages (odkaz v popisu repozitáře).
- Lokálně: stačí otevřít `index.html` v prohlížeči, nic se neinstaluje.

## Co prototyp umí

| Role | Funkce |
|---|---|
| Student | registrace příjezdu s povinnými poli, změna času, zrušení příjezdu |
| Dobrovolník | zadání dostupnosti (do uzávěrky), přehled PickUpů, Potvrdit / Nemůžu, Dokončeno / Student nedorazil |
| Koordinátor | uzávěrka a vygenerování plánu, ruční přiřazení s varováním, označení „nezajištěn“, schválení plánu |

- DMN tabulka „Určit obsazení PickUpu“ (Hit Policy UNIQUE) je ve funkci `urcitObsazeni`.
- Algoritmus přiřazení je ve funkci `vygenerujPlan`: dostupnost, kapacita, nováček nesmí jet bez zkušeného, přednost mají už nasazení dobrovolníci.
- Po 3 dokončených PickUpech se dobrovolník automaticky stává zkušeným.

## Zjednodušení oproti zadání

- Žádný server ani databáze: data jsou v `localStorage` prohlížeče (cílová verze: Spring Boot + PostgreSQL).
- E-maily se neposílají, jen se zapisují do panelu „Odeslané notifikace“.
- Přihlášení je simulované výběrem uživatele.
- Časovače (urgence po 24 h) nejsou implementované.

Tlačítko „Obnovit testovací data“ vrátí ukázková data (5 studentů, 5 dobrovolníků).
Tlačítko „Vygenerovat data“ vytvoří náhodné studenty a dobrovolníky (výchozí 100 a 20) pro test na větším objemu.
