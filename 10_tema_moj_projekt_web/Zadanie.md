# Snowflow – odpratávanie snehu v Oravskej Lesnej a Zákamennom

## 1. Účel
Jednostránkový web pre mobilné odpratávanie snehu (pluhom, frézou, lopatou) a posyp z ulíc, chodníkov a dvorov **prioritne v Oravskej Lesnej a Zákamennom**. Sme menšia firma, preto pri kalamite chodíme postupne podľa poradia prijatých objednávok. Okolité obce berieme iba výnimočne v prípade voľnej kapacity, keď práve nie je práca v primárnych obciach. Zákazník si na webe pozrie služby, porovnanie pred/po, recenzie a objedná si službu telefonicky alebo cez objednávkový formulár.

## 2. Hlavný návštevník stránky a CTA
- **Návštevník:** obyčajný človek, správca ulice alebo starosta, ktorý chce príležitostne odhrnúť a odhádzať sneh bez vlastnej námahy.
- **Hlavné CTA (len 2):**
  1. **Zavolať** (primárne – klikateľné `tel:` číslo aj na mobile)
  2. **Vyplniť objednávkový formulár** (sekundárne)

## 3. Používateľské príbehy
1. Ako zákazník chcem vidieť ponúkané služby, vedieť, že prídete v rámci Oravskej Lesnej alebo Zákamenného a že sa mi nepoškodí dlažba.
2. Ako nový potenciálny zákazník chcem vidieť realizované práce (Pred/Po) a pod nimi recenzie od zákazníkov.
3. Ako návštevník stránky chcem z mobilu aj počítača jednoducho zavolať alebo vyplniť objednávku.

## 4. Štruktúra sekcií
- [ ] Hlavička (logo, stručné menu, klikateľné telefónne číslo)
- [ ] Hero sekcia (výrazné pozadie, lokalita, 2 CTA: *Zavolať* a *Objednať cez formulár*)
- [ ] Služby (pluh, fréza, lopata, posyp + garancia nepoškodenia dlažby; zatiaľ bez reálnych fotiek – placeholdery)
- [ ] Ako to funguje (jednoduchý postup + info o poradí objednávok pri kalamite)
- [ ] CTA (výzva na zavolanie / objednávku)
- [ ] Cenník (cena dohodou – primeraná práci)
- [ ] Fotografie Pred / Po (galéria na porovnanie; v 1. verzii placeholdery)
- [ ] Recenzie (umiestnené pod galériou Pred / Po)
- [ ] Objednávkový formulár (len na objednávky)
- [ ] Kontakt + päta (Oravská Lesná a Zákamenné, okolité obce len výnimočne pri voľnej kapacite, klikateľné číslo, e-mail)

*(Bez FAQ sekcie a bez rozdeľovania cieľovej skupiny.)*

## 5. Postup tvorby webu
1. Pôjdeme postupne krok po kroku.
2. Najprv dizajn loga, až potom samotné kódovanie.
3. Sekcie budeme tvoriť postupne.
4. Prvá verzia je statická (HTML + CSS + JS) – žiadne prihlasovanie ani online platba kartou, formulár slúži len na objednávky (bez backendu).

## 6. Vizuál, inšpirácia a farby
- **Inšpirácia:** https://carfresh.sk/ (tmavý moderný štýl, výrazná hero sekcia s obrázkom na pozadí, čisté rozloženie, vysoký kontrast).
- **Navrhnutá farebná paleta (tmavý zimný štýl):**
  - Hlavné pozadie: `#0B111E` (hlboká nočná bridlicová)
  - Karty a sekundárne bloky: `#131C2E` (tmavá polnočná modrá)
  - Hlavný text: `#F8FAFC` (snehová biela)
  - Vedľajší text: `#94A3B8` (chladná šedomodrá)
  - Primárny akcent (CTA tlačidlá): `#F97316` (výrazná cestárska oranžová – silný kontrast pre „Zavolať“ / „Objednať“)
  - Zimný akcent (ikony, detaily, okraje): `#38BDF8` (ľadová modrá)
- **Fotky:** Prvá verzia bude zatiaľ s maketami / placeholder obrázkami.

## 7. Technicky
- **Mobile-first** responzívny dizajn (klikateľné `tel:` telefónne číslo na mobile).
- Čisté **HTML + CSS** + **JavaScript** (na interaktívne porovnanie Pred/Po a validáciu/odoslanie objednávkového formulára na strane klienta).
