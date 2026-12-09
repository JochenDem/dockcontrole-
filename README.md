# dockcontrole

Pagina om de klaargezette routes aan het dok af te vinken. Eén bestand, `index.html`, zonder bibliotheken.

- De routes komen uit de tabel `dock_routes` in het Supabase-project **work-sap** (TU als sleutel). Inloggen met dezelfde work-sap-login als de andere pagina's.
- Per HU maar één keuze: 6m, 6.5m of `?` (niet gevonden, de rij wordt oranje). Een lengtevakje aanvinken zet het andere vakje in dezelfde rij uit.
- Bij **W5 en W6** (WPC-paletten) is de keuze **6m of 4m** in plaats van 6m of 6.5m: 6m blijft in de kolom 6m, 4m staat in de plaats van 6.5m. Het totaal 4m staat bij de lengtes en in de samenvatting per klant; naar Supabase als `d` per HU.
- S0-labels (bijpicking zonder eigen container) toewijzen aan een S1 van dezelfde klant via een tweede dropvenster; de S0 springt dan compact in onder die S1 (zonder HU-type en gewicht, code in het klein). Het vinkje **gezien** blijft.
- Klanten met meerdere subnamen op hetzelfde adres tellen als één klant (lijst `KLANTGROEPEN` in `index.html`, opgemaakt uit de TMS-partnerlijst van 25/11/2026: o.a. GAUME, ARBO, KURO, MAAS JACOBS, PLOEG KOZIJNEN, DESCHACHT Zedelgem). Een S0 kan bij elke S1 van die klant en de samenvatting telt ze samen. Dezelfde naam in een andere gemeente blijft apart (DESCHACHT Tielt / Hoogstraten / Zedelgem, APOK-filialen).
- Stukgoed (B- en P-types) werkt zoals de stillages: HU-type kiezen in het dropvenster en een vinkje **gezien**.
- Het palettentotaal telt mee volgens het gekozen HU-type en het ingevulde **aantal**: P3 = Europalet, P1 = Gasket 80×80, P2/P4 = Blokpalet 120×120, B1 = dozen.
- De dock is aanpasbaar; alles wat je aanduidt wordt automatisch teruggeschreven.
- **Controle afgerond** waarschuwt als er nog HU's zonder keuze zijn, zet de route op afgewerkt (met tijdstip en e-mailadres) en maakt daarna de velden leeg.
- De kolom `volledig_gekeurd` in `dock_routes` wordt `true` zodra elke HU een keuze heeft (6m, 6.5m, ?, of gezien).

Zet GitHub Pages aan op de branch `main`, map `/ (root)`.
- Knoppen: **Openen** (geel) in de routelijst, **Controle afgerond (naar pc)** (groen) onderaan.
- Totalen: **containers** = S1 (DEC big), S2 (DEC small), S3 (Inoutic), S7 (Euro), per type en samen (S0 telt nooit mee); **Twinson-paletten** = alle W-types, aparte telling; **paletten** = P1–P4, aparte telling. De samenvatting per klant toont HU's, containers, 6m, 6.5m, Twinson en paletten.
- Stukgoed: per HU een veld **aantal**, in de eenheid van het gekozen HU-type (bv. P3 → aantal Europaletten, B1 → aantal dozen). Leeg = 1 bij B1 en P1–P4, anders 0. De subtotalen (Europalet, Blokpalet, Gasket, Dozen, totaal paletten en paletten per klant) zijn de som van die aantallen. Naar Supabase gaat het per HU als `aantal`; `pd` bevat enkel nog het aantal dozen bij B1.
- Afdrukken/PDF: altijd op **1 A4-pagina**. De pagina verkleint automatisch en meet na het verkleinen opnieuw tot alles op één blad past (geen lege 2de pagina meer).
- **Dock** aanpasbaar: standaard het dock uit de data (dock_routes). Staat de lading op een ander dock, typ het juiste dock in; dat wordt mee bewaard in dock_routes voor die route.
- **5. Opmerkingen:** toont de opmerking die op de pc is ingevuld (alleen lezen) en heeft een knop **Foto nemen** (camera van de telefoon). Max. 3 foto's per route, verkleind tot 800 px langste zijde (JPEG, kwaliteit 0,6). Ze gaan mee in `dock_routes.crossdock.fotos` als `[{d: data-URL, t: tijdstip, door: e-mail}]`; de pc haalt ze op met **Controle ophalen** en drukt ze klein af. Een foto verwijderen kan met ×.
- In **5. Opmerkingen** staan ook de geel gemarkeerde opmerkingen uit **Transportplanning** (mail en transportagenda). Transportplanning schrijft ze automatisch per TU in de tabel `dock_opmerkingen` (TU als sleutel, met de laaddag; een rij wordt pas gewist 2 dagen na de laaddag, zonder laaddag na 7 dagen); deze pagina leest ze bij het openen van een route en daarna elke minuut.
- Opruimen `dock_routes`: 2 dagen na de laaddag (kolom `laaddag`, ingevuld door Transportplanning uit de transportagenda of de plandatum); zonder laaddag 7 dagen na de laatste wijziging.
- Bij **Dock** en **TU** staan ook de **laaduur** (met de laaddag) en de gele opmerkingen uit Transportplanning (kolommen `laaduur`, `laaddag` en `opmerkingen` in `dock_opmerkingen`). De laaduur staat ook op de samenvattingsafdruk.
- De **containers** staan, net als het stukgoed, altijd in een eigen klapvenster.
- De opmerkingen uit Transportplanning staan in een klapvenster (standaard open) en komen niet op de afdruk; enkel de vrije tekst van de pc en de foto's worden afgedrukt.
- **Crossdock** telt mee bij 3. Totalen (eigen vakje Crossdock, in totaal containers, 6m/6.5m en paletten). De crossdock-opmerking staat op de afdruk onder de totalen; sectie 4 zelf komt niet meer op papier.
- **5. Opmerkingen** heeft een vrij tekstveld **Opmerking controle**; het gaat mee in `dock_routes.crossdock.opmcontrole`, de pc toont het na **Controle ophalen** en drukt het af.
- **3. Totalen** en **4. Crossdock** staan in een klapvenster (standaard dicht, keuze bewaard in de browser, op papier altijd open). Dichtgeklapt toont 3. Totalen een beknopt subtotaal (containers, 4m/6m/6.5m, paletten, Twinson).
