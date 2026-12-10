# Vergleich verschiedener Farbmessgeräte

Für die Qualitätskontrolle beim 3D-Druck werden zwei unterschiedliche Farbmessgeräte benötigt: eines für den Abgleich der gedruckten Objekte/Filamente, eines für die Kalibrierung der Monitore, an denen die Modelle vorbereitet und die Farben beurteilt werden. Beide wurden unter dem Gesichtspunkt der Beschaffbarkeit in Deutschland (deutscher Händler oder Amazon.de mit Rechnung/Garantie) verglichen.

## Objektfarbmessung (Filament/Druckteile)

Für die Qualitätskontrolle beim 3D-Druck (Farbabgleich zwischen Filament-Chargen, Kundenvorgaben) wurden neben dem 3nh NR200 folgende Geräte verglichen. Auswahlkriterium war insbesondere die Beschaffbarkeit in Deutschland, da der NR200 selbst praktisch nur über AliExpress/chinesische Händler zu bekommen ist.

 Nr. | Gerät                | Messprinzip                          | Genauigkeit                     |          Preis | Beschaffbar in DE                          | Link
 :-: | --------------------- | ------------------------------------- | -------------------------------- | --------------: | ------------------------------------------- | ----------------------------
  1  | 3nh NR200[^nr200]      | 8/d-Geometrie, Φ8mm Apertur           | ΔE*ab ≤ 0,08 (30fach-Messung)    |   ca. 100–150 € | Nein – nur AliExpress/China-Direktversand, keine dt. Rechnung/Garantie | [3nh.com][1]
  2  | Nix Mini 2[^mini2]     | Kontaktsensor, eigene LED-Lichtquelle | herstellerseitig nicht spezifiziert, für Filament-/Objektvergleich in der Praxis ausreichend | 89,00 € zzgl. MwSt (≈ 105,91 € inkl.) | Ja – dtf-drucken.de, auch Amazon.de        | [dtf-drucken.de][2]
  3  | Nix Pro 2[^pro2]       | Kontaktsensor, D65-Simulation, Weißkalibrierung per Referenzkachel | höher als Mini-Serie, professionelle Farbmessung | ca. 330–380 € (Preis vor Bestellung prüfen) | Ja – Amazon.de                             | [amazon.de][3]

### Empfehlung

Der **Nix Mini 2** bietet das beste Verhältnis aus Preis, praxistauglicher Genauigkeit für den Abgleich von Filamentfarben und unkomplizierter Beschaffung (deutscher Händler mit Rechnung und Gewährleistung, keine Einfuhr aus China). Er wird daher für den Förderantrag vorgeschlagen. Der Nix Pro 2 bleibt als genauere, aber deutlich teurere Option für den Fall vorgemerkt, dass sich höhere Anforderungen an die Farbmessung ergeben.

## Monitorkalibrierung

Damit die am Bildschirm beurteilten Farben (Slicer-Vorschau, Modellvorbereitung) mit dem tatsächlichen Druckergebnis übereinstimmen, wird zusätzlich ein Kalibrierungsgerät für Monitore benötigt. Das ist technisch ein anderes Gerät als die Objektfarbmessung oben (misst emittiertes statt reflektiertes Licht) und wird direkt an den Bildschirm gehalten.

Im Makerspace laufen die Arbeitsplätze u. a. unter Linux/GNOME. Die dortige Kalibrierung (Einstellungen → Farbe) läuft über den Systemdienst `colord`, der Sensoren auf zwei Arten anspricht:

- **nativ**: Huey/Huey Pro, X-Rite DTP94, Hughski ColorHug/ColorHug2 – ohne Zusatzsoftware, aber alle drei mittlerweile eingestellt/nicht mehr neu erhältlich.
- **über die `sensor-argyll`-Brücke**: colord startet im Hintergrund ArgyllCMS' `spotread`, das Gerät erscheint aber ganz normal im GNOME-Kalibrierungsassistenten. Das ist der Standardweg für praktisch jedes aktuell kaufbare Gerät und wird auch von der offiziellen GNOME-Hilfe so referenziert (Verweis auf die ArgyllCMS-Geräteliste). Voraussetzung ist nur das einmalige Installieren der Argyll-udev-Regeln.

 Nr. | Gerät                             | Besonderheiten                                                   |   Preis | Beschaffbar in DE                                    | Linux/GNOME | Link
 :-: | ---------------------------------- | ----------------------------------------------------------------- | ------: | ------------------------------------------------------ | ------------ | ----------------------------
  1  | Datacolor SpyderX Pro[^spyderxpro] | etablierter Standard, LED/OLED, Software für Basis- & Expertenmodus | 219,00 € | Ja – Foto Erhardt GmbH (Amazon.de/eBay.de)             | Ja, über `sensor-argyll` – in ArgyllCMS-Geräteliste explizit als „SpyderX/X Pro/X Elite" geführt | [Foto Erhardt][4]
  2  | Calibrite Display Pro HL[^cdphl]   | zusätzlich HDR-Unterstützung                                       | 219,00 € | Ja – Kamera Express, foto-leistenschneider.de           | Vermutlich ja, über `sensor-argyll` als „i1Display Pro/Plus" bzw. „ColorChecker Display/Pro/Plus" (Nachfolgegerät derselben X-Rite-Technik) – Gerätename „HL" nicht wörtlich in der Argyll-Liste bestätigt, vor Kauf gegenchecken | [Kamera Express][5]
  3  | Datacolor SpyderX Elite[^spyderelite] | erweiterter Funktionsumfang (u. a. Umgebungslichtmessung, Video-Kalibrierung) | ab 175,00 € (Preisstand 2025, vor Bestellung prüfen) | Ja – diverse dt. Fotohändler | Ja, über `sensor-argyll`, gleiche Gerätefamilie wie SpyderX Pro | [Geizhals][6]

### Empfehlung

Der **Datacolor SpyderX Pro** wird vorgeschlagen: bewährtes, breit dokumentiertes Gerät zum gleichen Preis wie die Alternative, bei einem etablierten deutschen Fotofachhändler (Foto Erhardt) mit Rechnung und Garantie erhältlich – und als einziges der drei Geräte mit in der ArgyllCMS-Geräteliste namentlich bestätigter Linux/GNOME-Unterstützung.

[1]: http://www.3nh.com/en/product/162-133.html
[2]: https://www.dtf-drucken.de/nix-mini2-farbsensor.html
[3]: https://www.amazon.de/Nix-Sensor-Pro-2-Farbsensor/dp/B07ND647G6
[4]: https://geizhals.de/datacolor-spyderx-pro-a1987052.html
[5]: https://geizhals.eu/calibrite-display-pro-hl-ccdis3hl-a3013749.html
[6]: https://geizhals.de/datacolor-spyderx-elite-a1987055.html

[^nr200]: 3nh NR200 – Referenzgerät, siehe [3nh.com](http://www.3nh.com/en/product/162-133.html)
[^mini2]: Nix Mini 2 – auch bei [Amazon.de](https://www.amazon.de/Nix-Mini-2-Farbsensor/dp/B084Z62KX3) erhältlich
[^pro2]: Nix Pro 2 – Herstellerangabe UVP $349, siehe [Datenblatt](https://www.nixsensor.com/wp-content/uploads/2022/04/Nix_Pro-2_Spec-Sheet_v1-3.pdf)
[^spyderxpro]: Datacolor SpyderX Pro – Preis lt. Geizhals-Preisvergleich, Anbieter Foto Erhardt GmbH, Stand 2026-08-31
[^cdphl]: Calibrite Display Pro HL – Preis lt. Geizhals-Preisvergleich, Anbieter Kamera Express/foto-leistenschneider.de, Stand 2026-08-31
[^spyderelite]: Datacolor SpyderX Elite – Preisangabe auf Geizhals war zum Zeitpunkt der Recherche mit Stand 2025 markiert, vor Bestellung erneut prüfen
