# dockcontrole

Pagina om de klaargezette routes aan het dok af te vinken. Eén bestand, `index.html`, zonder bibliotheken.

- De routes komen uit de tabel `dock_routes` in het Supabase-project **work-sap** (TU als sleutel). Inloggen met dezelfde work-sap-login als de andere pagina's.
- Per HU maar één keuze: 6m, 6.5m of `?` (niet gevonden, de rij wordt oranje).
- S0-labels (bijpicking zonder eigen container) toewijzen aan een S1 van dezelfde klant via een tweede dropvenster; de S0 springt dan compact in onder die S1 (zonder HU-type en gewicht, code in het klein). Het vinkje **gezien** blijft.
- Klanten met meerdere subnamen op hetzelfde adres tellen als één klant (lijst `KLANTGROEPEN` in `index.html`, opgemaakt uit de TMS-partnerlijst van 25/11/2026: o.a. GAUME, ARBO, KURO, MAAS JACOBS, PLOEG KOZIJNEN, DESCHACHT Zedelgem). Een S0 kan bij elke S1 van die klant en de samenvatting telt ze samen. Dezelfde naam in een andere gemeente blijft apart (DESCHACHT Tielt / Hoogstraten / Zedelgem, APOK-filialen).
- Stukgoed (B- en P-types) werkt zoals de stillages: HU-type kiezen in het dropvenster en een vinkje **gezien**.
- Het palettentotaal telt mee volgens het gekozen HU-type: P3 = Europalet, P1 = Gasket 80×80, P2/P4 = Blokpalet 120×120, B1 = dozen.
- De dock is aanpasbaar; alles wat je aanduidt wordt automatisch teruggeschreven.
- **Controle afgerond** waarschuwt als er nog HU's zonder keuze zijn, zet de route op afgewerkt (met tijdstip en e-mailadres) en maakt daarna de velden leeg.
- De kolom `volledig_gekeurd` in `dock_routes` wordt `true` zodra elke HU een keuze heeft (6m, 6.5m, ?, of gezien).

Zet GitHub Pages aan op de branch `main`, map `/ (root)`.
- Knoppen: **Openen** (geel) in de routelijst, **Controle afgerond (naar pc)** (groen) onderaan.
