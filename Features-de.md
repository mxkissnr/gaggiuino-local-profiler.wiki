> **Sprache:** **Deutsch** | [English](Features)

# Features

## Erststart-Onboarding & Demo-Modus
Ist der konfigurierte `machine_host` nicht erreichbar **und** enthält die Datenbank noch keine Shots, zeigt ein dismissbares Banner den konfigurierten Host, damit Einrichtungsprobleme sofort auffallen — erst beide Bedingungen zusammen verhindern, dass das Banner bei erfahrenen Nutzern wieder auftaucht, nur weil die Espressomaschine zwischen Bezügen ausgeschaltet ist. Dieselbe Bedingung „keine Shots vorhanden" steuert auch ein Onboarding-Panel in der Shots-Ansicht mit einem **„Demo-Daten laden"**-Button, der einen statischen Beispieldatensatz einspielt (~12 Shots, 3 Bohnen inkl. Blend, 1 Rezept), damit Shots, Analytics und das Aroma-Rad vor dem Anschluss echter Hardware ausprobiert werden können. Ein „Demo-Modus"-Badge mit „Demo beenden" entfernt genau die eingespielten Zeilen wieder.

## Multi-Machine (ab v2.0.0)
Verwalte mehr als eine Espressomaschine aus einer einzigen Add-on-Instanz — **Einstellungen → Maschinen** zum Hinzufügen, Bearbeiten, Testen und Entfernen von Maschinen. Ein Maschinen-Schalter in der Kopfzeile (erscheint sobald mehr als eine Maschine registriert ist) filtert Shots, Analytics und Bestellungen auf eine bestimmte Maschine oder "Alle Maschinen"; die Shot-Anzahl pro Maschine steht direkt in der Einstellungen-Liste. Bestehende Einzelmaschinen-Installationen aktualisieren sich automatisch — die Standard-Maschine behält ihre bisherigen Shot-IDs und ihr Verhalten unverändert, vor der Migration wird einmalig ein Datenbank-Backup geschrieben. Zwei Maschinentypen werden unterstützt: **Gaggiuino** (vollständig unterstützt) und **[GaggiMate](https://github.com/jniebuhr/gaggimate)** (⚠ **Experimentell** — Live-Status und Shot-Historie-Sync funktionieren, Profile sind nur lesbar, Brühen kann aus GLP heraus nicht gestartet werden, da GaggiMates eigene API dafür keinen Befehl hat, und es wurde noch nicht gegen echte GaggiMate-Hardware verifiziert). Siehe [Kompatibilität](Compatibility-de) für den vollständigen Vergleich. **Seit v2.2.0 läuft der Shot-Sync für jede registrierte Maschine** (nicht mehr nur für die Standardmaschine) — frühere Versionen synchronisierten eine zweite Maschine trotz scheinbar korrekter Konfiguration nie tatsächlich; die Live-Ansicht bleibt weiterhin auf die Standardmaschine beschränkt und zeigt dort einen erklärenden Hinweis statt veralteter Daten. Der „Profile"-Tab des Maschinenprofil-Editors und die **Wartung** (Entkalken/Backflush/Gruppenkopf/Dichtungen) folgen jetzt ebenfalls der aktiven Maschine — siehe unten. Die Bohnen-/Mühlenlisten der [Kaffee-Bibliothek](#kaffee-bibliothek) sind maschinenübergreifend global (Bohnen und Mühlen sind geteilte Ausrüstung, nicht an eine Maschine gebunden). **Seit v2.24.0** kann jede Maschine außerdem ihr eigenes **Farbthema** bekommen — 8 kuratierte Presets (Amber Americano, Ruby Ristretto, Copper Cortado, Twilight Turkish, Marbled Macchiato, Ember Espresso, Mulberry Mocha, Frosty Flat White) oder eine eigene flache Farbe bzw. ein Zweifarben-Verlauf über den Farb-Picker im Maschinenformular. Das Farbthema färbt ein neues, detailliertes Gaggia-artiges Maschinensymbol ein, das in der Maschinenliste, der Live-Vorschau des Maschinenformulars und im Maschinen-Umschalter der Kopfzeile erscheint; eine Maschine ohne gesetztes Farbthema wird weiterhin in der Akzentfarbe der App dargestellt.

## Navigation (ab v2.7.0, aktualisiert in v2.8.0, v2.10.0)
Am Desktop sitzt eine horizontale Icon+Label-**Tab-Leiste in der Kopfzeile** (Shots/Live/Bibliothek/Statistiken/Dial-In/Wartung/Bestellungen/Einstellungen) in `#content-topbar` neben dem Multi-Maschinen-Umschalter. **Das ersetzt die einklappbare linke Navigations-Rail aus v2.6.0**, die nach echten Tests im Home-Assistant-Ingress wieder entfernt wurde — sie stapelte dort ein zweites linkes Menü über Ingress' eigener Sidebar. Die Button-IDs der Navigation sind unverändert, sodass die übrige Shell-Logik (Active-State-Umschaltung, Sichtbarkeits-Steuerung für Live/Bestellungen) unverändert weiterläuft. Wer die Rail mochte, darf das gern im Repo kommentieren. **Seit v2.8.0 zeigt die Kopfzeile kein separates GLP-Markenicon mehr** — es war neben den Tabs redundant, da die App bereits durch das eigene Ingress-Panel von HA gerahmt ist; am Mobilgerät war es schon vorher ausgeblendet, jetzt auch am Desktop. Auf schmalen Bildschirmen wird die Tab-Leiste ausgeblendet, stattdessen übernimmt standardmäßig eine **Bottom-Navigation** (Shots/Live/Bibliothek/Statistiken plus ein „Mehr"-Sheet für Dial-In/Wartung/Einstellungen/Bestellungen) — jeder Eintrag hat ein Icon, keine Emoji in der Navigation. **Seit v2.8.0 öffnet der Shots-Tab direkt die Shot-Detailansicht** (den zuletzt ausgewählten Shot, in `localStorage` gemerkt, ersatzweise den neuesten) statt der Shot-Liste — die Shot-Liste selbst ist ausschließlich über den **Burger-Drawer** erreichbar, ein Overlay (schließbar per Swipe-nach-links oder Tap auf den Backdrop), erreichbar aus jeder Ansicht neben der Bottom-Navigation; ein Tap auf einen Shot dort schließt den Drawer und öffnet dessen Detailansicht. **Seit v2.10.0 sind die 4 Hauptziele der mobilen Bottom-Navigation konfigurierbar** unter Einstellungen → „Mobile Navigationsleiste": eine Checkbox pro Ziel zum Ein-/Ausblenden plus Pfeile nach oben/unten zum Umsortieren (kein Drag-and-Drop); Shots ist als Pflicht-Ziel fest auf Platz 1; sobald 4 ausgewählt sind, deaktivieren sich weitere Checkboxen statt eine frühere Auswahl zu verdrängen; alles nicht Ausgewählte landet automatisch im „Mehr"-Sheet. Bestehende Freischaltungs-Bedingungen (Live nur bei eingeschalteter Maschine, Bestellungen nur bei aktivierter Funktion) gelten weiterhin zusätzlich. Die Auswahl wird nur im Browser gespeichert (`localStorage`, Schlüssel `glp_bottom_nav_config`); ein fehlender/fehlerhafter Wert greift auf genau die oben beschriebene Standardbelegung zurück. Die Desktop-Kopfzeile ist davon nicht betroffen.

## Shot-Archiv
Alle vom Gaggiuino-Controller synchronisierten Shots in einer Seitenleiste mit Druck-, Fluss-, Gewichts- und Temperaturkurven. Seit v2.6.0 ist jede Sidebar-Karte eine reichhaltige 3-Zeilen-Ansicht (Thumbnail, Profilname + Score-Pill + Maschinen-Badge, Kaffee + Dosis, Sternebewertung + Mühle + Mahlgrad + Tageszeit) über einen `groupShotsByDay()`-Helper — teilweise eine Rücknahme der auf 2 Zeilen abgeflachten Reihen aus v2.4.0. Seit v2.7.0 ist diese Gruppierung **hybrid**: aktuelle Shots (heute/gestern, bis etwa zu den letzten 14 Tagen) behalten eigene Tages-Trennzeilen, ältere Shots fassen sich zu Monats-Trennzeilen zusammen (z. B. „Juli 2026"), statt endlos eine Trennzeile pro Tag anzusammeln — seit v2.9.0 ist jede Monats-Trennzeile wieder ein einklappbarer **▸/▾-Accordion-Button**, standardmäßig eingeklappt mit für den Rest der Sitzung erhaltenem Aufklapp-Zustand (das war das Verhalten vor v2.6.0, das beim hybriden Gruppierungs-Redesign in v2.7.0 verloren ging und in v2.9.0 wiederhergestellt wurde). Der Vergleichen-Button erscheint nur bei Hover/Fokus der Zeile auf Zeigegeräten (auf Touch immer sichtbar). **Seit v2.8.0** ist der primäre mobile Einstieg zu einem Shot dessen Detailansicht (siehe Navigation oben) statt der Liste; die Bohne-&-Mühle-Rezeptkarte der Shot-Detailansicht zeigt jetzt auch den **Mahlgrad**, und beim neuesten Shot einer Bohne erscheint ein **„Letzter Mahlgrad"**-Baseline-Chip mit dem zuletzt erfassten Mahlgrad dieser Bohne.

## Live-Modus
Echtzeit-Anzeige mit direktem Polling des Controllers via `/api/system/status` im Sekundentakt. Brew-Start-Erkennung ist sofort. Der Shot-Timer tickt smooth alle 100ms.

## Auto-Sync
Neue Shots werden automatisch geladen wenn `sensor.gaggiuino_latest_shot_id` steigt (erfordert die [Gaggiuino HA-Integration](https://github.com/mxkissnr/glp-integration)). Manueller Sync ebenfalls möglich.

## Vergleichsmodus
Zwei Shots überlagert im Chart. **⇄**-Button klicken, dann Shot B aus der Sidebar wählen.

## Notizen & Bewertung
Shot-spezifische Notizen: Kaffee/Bohne, Mühle, Mahlgrad, Dosis (g), Röstdatum, TDS %, Freitext, Getränktyp. Sternebewertung 1–5. Felder werden **automatisch gespeichert** 1 Sekunde nach der letzten Eingabe — einen separaten Speichern-Button gibt es nicht mehr (in v2.8.0 entfernt, da redundant zum Auto-Save); eine Statusanzeige („Speichert…" → „Gespeichert" mit Häkchen) begleitet den Speichervorgang, der zusätzlich sofort geflusht wird bei Fokusverlust, Tab-/Seitenwechsel oder Shot-/Moduswechsel, sodass keine ausstehende Änderung verloren geht. **Seit v2.8.0** ist außerdem behoben, dass Speichern ohne gewählten Getränktyp (`drinkType: null`, der Normalfall ohne konfiguriertes Bestellmenü) fehlschlug — jeder Speicherversuch scheiterte zuvor still an der Validierung.

## Kaffee-Bibliothek
Persistente Bohnen- und Mühlendatenbank: Herkunftsland (Flagge + lokalisierter Name), Varietät, Aufbereitung, Geschmacks-Tags, Röstung, Anbau-Region (für die Weltkarte geocodet), ein Produktbild, berechnete Sterne-Bewertung sowie optionale Felder für Höhenlage/Importeur/Ernte/Preis/Produzent/Zertifizierung. Gespeicherte Bohnen erscheinen als Autocomplete-Vorschläge; Röstdatum wird automatisch befüllt. Bohnen direkt von kaffeebraun.com, hoppenworth-ploch.de oder elbgold.com importieren, oder von jedem anderen Shopify-Shop / jeder Seite mit strukturierten Produktdaten über einen generischen Fallback-Importer — seit v2.4.0 deckt das Aroma-Vokabular des generischen Importers mehr Specialty-Begriffe ab (Lychee, tropisch, milchig-säuerlich, Guave, Passionsfrucht, Papaya) und benötigt keine elbgold-artige „Sensorik/Geschmack"-Überschrift mehr, um sie zu finden. Seit v2.7.0 holt der Importer, wenn das JSON des Shops Aufbereitung/Varietät/Produzent/Region/Herkunft/Höhenlage/Röstart oder eine Zubereitungsempfehlung leer lässt, per begrenztem, SSRF-geprüftem Zweit-Abruf der Produktseite diese Felder aus deren HTML — Lücken werden in die Notizen der Bohne gefüllt, ohne je einen bereits aus dem JSON stammenden Wert zu überschreiben (live verifiziert gegen sproutcoffeeroasters.art). **Seit v2.8.0**: der Importer bevorzugt einen echten Rösterei-Namen (`og:site_name`/Header-Logo-alt) gegenüber der bloßen Shop-Domain; die Temp/Zeit/Ratio-Zeilen der Zubereitungsempfehlung werden in die strukturierten Felder `brewTempC`/`brewTimeS`/`brewRatio` der Bohne übernommen (plus Hinweissatz in den Notizen); das Produzent-Feld, zuvor geparst aber verworfen, wird jetzt angewendet; die Textextraktion ist gegen stillschweigendes Verschmelzen benachbarter HTML-Blöcke abgehärtet; und das heruntergeladene Produktbild wird bis 4 MB akzeptiert (vorher 1,5 MB). Bei einer Multi-Machine-Installation werden die Bohnen-/Mühlenlisten unabhängig vom Maschinen-Schalter in der Kopfzeile immer global angezeigt — Bohnen und Mühlen sind geteilte Verbrauchsgüter/Ausrüstung, nicht an eine Maschine gebunden (ein kurzzeitiger Filter ab v2.1.0, der ungenutzte Bohnen/Mühlen auf der aktiven Maschine ausblendete, wurde in v2.2.0 zurückgenommen). Siehe [Kaffee-Bibliothek](Coffee-Library-de).

## Kaffee-Aroma-Rad
Sunburst-Diagramm der Kaffee-Aroma-Hierarchie (Struktur und Farben nach dem echten SCA/WCR *Coffee Taster's Flavor Wheel*-Poster, 2016), das die Geschmacksnoten einer Bohne und ihre übergeordneten Kategorien hervorhebt — Treffer werden in voller Poster-Farbe mit weißem Glow-Rand und radialer Beschriftung entlang des Segment-Speichens gezeigt, alles andere bleibt ein gedämpfter, unbeschrifteter Streifen, damit die tatsächlichen Treffer nicht mit ~100 fremden Segmenten konkurrieren. Siehe [Kaffee-Bibliothek](Coffee-Library-de#kaffee-aroma-rad).

## Interaktive Weltkarte
Zoombare/verschiebbare Choropleth-Karte deiner Bohnen-Herkunftsländer mit einem Punkt pro Bohne an der geocodeten Anbau-Region. Siehe [Analytics](Analytics-de#kaffee-weltkarte).

## Shot-Score
Automatischer 0–100 Score aus Extraktionsdruck, Temperaturstabilität, Dauer, Ratio und Channeling — seit v2.12.0 zielen Temperatur und Ratio auf die eigene Zubereitungsempfehlung der Bohne aus der Bibliothek, sofern gesetzt, statt nur auf ein generisches Band; seit v2.13.0 zeigt ein Zielsymbol-Badge neben der Verdict-Überschrift, wann das für den gerade angezeigten Shot der Fall war. Seit v2.4.0 als Score-Ring im **Verdict-Header** der Shot-Detailansicht dargestellt — eine Klartext-Dial-In-Überschrift mit Unterzeile ersetzt das alte grüne Dial-In-Banner und das separate Score-Badge. Darunter sind die Kennzahlen in eine **Rezept**-Zone (Dosis→Yield, Ratio+EY, Dauer+Phasen, Bohne & Mühle) über dem Chart und eine **Prozess**-Zone (Druck/Fluss/Temperatur) darunter gruppiert; eine Shot-zu-Shot-Delta-Ansicht gibt es noch nicht — das ist als Folgeschritt geplant. Siehe [Shot-Score](Shot-Score-de).

## Analytics
Score-Trend, Shot-Kalender-Heatmap, Bohnen-Auswertung, Profil-Performance, eine Wochentag × Uhrzeit-Heatmap, eine sortierbare Bohnen-Rangliste, ein Maschinenvergleich (ab ≥2 registrierten Maschinen) und ein Dial-In-Verlauf pro Bohne. Siehe [Analytics](Analytics-de).

## Sidebar-Sortierung
Shots sortieren nach: **Neueste / Score / Bewertung / Dauer**. Aktiven Button nochmals klicken zum Umkehren (↑/↓).

## Analyse-Metriken
- Dose → Yield → Ratio (z.B. 18 g → 36 g · 1:2,0)
- Extraction Yield % (EY) aus TDS und Dosis
- Temperaturstabilität (±σ)
- Phasen-Erkennung: Preinfusion und Extraktion mit Zeitangaben
- Channeling-Warnung (Druckabfall > 1,5 bar)

## P·Q Diagramm
Alternativer Chart-Tab: Druck (Y) vs. Pumpenfluss (X). Zeigt die Extraktionssignatur des Pucks.

## Mahlgrad-Empfehlung

| Bezugsdauer | Empfehlung |
|---|---|
| < 18 s | Feiner mahlen |
| 18–22 s | Leicht feiner mahlen |
| 23–42 s | Mahlgrad passt |
| 43–50 s | Leicht gröber mahlen |
| > 50 s | Gröber mahlen |
| Channeling erkannt | Puck-Vorbereitung prüfen |

## Röstdatum & Frische
Tage seit Röstung als farbiger Badge. Grün = 7–21 Tage (optimales Fenster). **Seit v2.14.0** pausiert die Tageszählung des Badges für die Zeit, die [eingefrorene Portionen](Coffee-Library-de) einer Packung eingefroren waren — siehe [Kaffee-Bibliothek](Coffee-Library-de).

## Shot-Suche
Sidebar-Filter nach Profilname, Kaffee/Bohne oder Mühle — live beim Tippen. **Seit v2.14.0** setzt ein Klick auf den Namen einer Bohne in der [Kaffee-Bibliothek](Coffee-Library-de) zusätzlich einen anklickbar entfernbaren Bohnenfilter in der Sidebar, kombiniert mit der Textsuche.

## Vollbild-Chart
**⤢**-Button erweitert den Chart auf Vollbild, dreht automatisch auf Querformat auf Mobile.

## Mehrsprachige Oberfläche
DE / EN / IT / FR / ES / NL wählbar per Dropdown in der Sidebar-Fußzeile. Automatisch aus Browsersprache erkannt, in `localStorage` gespeichert.

## Steckdosen-Steuerung
Optional: Maschine per HA-Switch ein-/ausschalten. Siehe [Konfiguration](Configuration-de).

## Aufheiz-Timer
Nach dem Einschalten zeigen Fortschrittsbalken + Countdown die konfigurierte Aufheizzeit; ein „brühbereit"-Badge erscheint, wenn fertig. Smart-Reset ignoriert kurze Aus/Ein-Zyklen, solange die Maschine noch warm ist. Bei gesetztem Barista-Notify-Gerät wird einmal pro Aufheizzyklus eine lokalisierte „Maschine bereit"-Benachrichtigung gesendet.

## Wartungs-Tracker
Ein Dashboard (ab v2.3.0) für Maschinen-Wartung — Entkalken, Backflush, Gruppenkopf, Dichtungen, Wasserfilter — und Mühlen-Reinigung, je mit konfigurierbarer Shot-/Tages-Schwelle und Status (ok / bald / fällig / nie). Summenkacheln zeigen Anzahl Fällig/Bald/OK plus Protokoll-Einträge dieses Jahr, ein „Als Nächstes"-Banner nennt die dringendste fällige Aufgabe mit direktem Erledigt-Button. Ein pro Ansicht eigener **Maschinenfilter** (unabhängig vom Topbar-Schalter) scopt das gesamte Dashboard auf eine Maschine oder „alle"; bei einer Multi-Machine-Installation werden Entkalken/Backflush/Gruppenkopf/Dichtungen **pro Maschine** geführt, während Wasserfilter und Mühlenreinigung **global** bleiben („geteilt"-Tag), da diese Ausrüstung tatsächlich maschinenübergreifend geteilt wird. Schwellenwert-Eingabe, Shots/Tage-Umschalter und die **geführte Anleitung** (Schritt-für-Schritt-Checkliste, die den Erledigt-Button erst freischaltet, wenn alle Schritte abgehakt sind) liegen jetzt hinter einem „Details"-Ausklapper pro Kachel. Unterhalb der Kacheln protokolliert ein filterbares **Wartungsprotokoll** (Datum/Aufgabe/Maschine/Shots/Notiz) jede Erledigung (mit dem tatsächlichen Mühlennamen, nicht der internen ID). Status ist auch als HA-Sensoren verfügbar und kann direkt aus der GLP Lovelace-Karte als erledigt markiert werden. **Ab v2.22.0 synchronisieren sich Entkalken/Backflush auf Gaggiuino-Firmware-Build 7889b7d+ zusätzlich automatisch mit dem nativen Wartungsprotokoll der Maschine** — meldet die Maschine ein neueres Entkalk-/Backflush-Ereignis als GLP zuletzt kannte, wird die Aufgabe automatisch erledigt markiert (rückdatiert auf den echten Maschinen-Zeitpunkt) und auf der Kachel mit „Auto" gekennzeichnet; ältere Firmware bleibt unberührt.

## Mühlen-Mahlscheiben-Verschleiß
Eine Mühlenkarte zeigt Shots und gemahlene Gramm seit dem letzten Mahlscheiben-Wechsel — getrennt vom kalender-/shot-basierten Reinigungsplan oben erfasst, da Mahlscheiben durch kumulativen Durchsatz stumpf werden, nicht durch Zeit. Ein „Mahlscheiben erneuert"-Button setzt den Zähler zurück.

## Bestellverwaltung
Barista-Backend für Espresso-Bestellungen: konfigurierbares Menü (Emoji + Getränk, Varianten, Bohnen- oder Milch-basierte Varianten, „neu"/„trending"-Badges), Warteschlange mit Annehmen-und-ETA / Fertig / Ablehnen, Push-Benachrichtigungen pro Kunde und Milch-Bestandsabzug bei Bestellabschluss (Milchsorten ohne Restbestand verschwinden aus der aktiven Liste, genau wie bei Bohnen). Kunden bestellen über die [GLP Order Card](https://github.com/mxkissnr/glp-order-card); der Barista kann die Warteschlange auch aus der GLP Lovelace-Karte verwalten.

## Dial-in-Assistent
Vergleicht einen Ziel-Shot mit jüngsten Versuchen derselben Bohne + Mühle + Profil und empfiehlt feiner/gröber je nachdem, welche Mahlgrad-Einstellung historisch am besten bewertet wurde.

## Geführtes Einwählen (Wizard) ⚠ Experimentell
Ein Schritt-für-Schritt-Ablauf „Mahlgrad einstellen → Shot ziehen → Auswerten → nächster Mahlgrad", geöffnet über den Einwählen-Tab oder einen 🎯-Button auf einer Bohnenkarte. Schlägt einen Start-Mahlgrad aus deiner besten historischen (Mühle, Mahlgrad)-Kombi für diese Bohne vor und nähert sich dann binäre-Suche-artig dem Ziel-Extraktionsfenster (25–32s) — jedes Überschießen halbiert die Schrittgröße — bis zwei Shots hintereinander im Fenster landen, oder zwei Scores ≥80 innerhalb eines halben Mahlgrad-Schritts übereinstimmen. Ein neuer Shot wird nie automatisch der Session zugeordnet — du bestätigst ihn explizit, damit ein Shot für einen Gast mitten in der Session den Ablauf nicht durcheinanderbringt. Einmal eingewählt, kannst du den gefundenen Mahlgrad als bekannte Einstellung für die Bohne speichern. Das Mühle-Feld ist ein Dropdown mit den Mühlen aus deiner Kaffee-Bibliothek (mit Freitext-Fallback). **Dieses Feature ist noch in Arbeit — die Vorschläge sind ein Ausgangspunkt, keine Garantie für ein gutes Ergebnis.**

## Maschinenprofil-Editor
Ein „Profile"-Tab in der Kaffee-Bibliothek listet die Brühprofile auf der Maschine mit Bearbeiten/Löschen, und ein voller visueller Phasen-Editor lässt dich Name, Wassertemperatur, Rezept und Phasen (Typ, Ziel-Kurve, Restriktion, Stop-Bedingungen, plus optionalem Ziel-Volumen und einer phasen-eigenen Temperatur-Übersteuerung) eines Profils mit Live-Vorschau-Chart bearbeiten und direkt über die WebSocket-API an die Maschine senden. Ein „🎛 Profil erstellen"-Button auf einer Bohnenkarte befüllt einen Vorschlag anhand der Decaf-/Verarbeitungs-/Röst-Eigenschaften dieser Bohne vor — dabei wird eine bewährte Phasen-Struktur (adaptive Preinfusion → Bloom → Druckrampe → abfallendes Flow-Finish) wiederverwendet statt für jede Bohne eine neue zu erfinden. ⚠ **Experimentell — noch in Arbeit:** der Vorschlag ist ein Ausgangspunkt zum Feintunen, keine Garantie.

## Profil-Dial-In-Assistent
Geschwister-Assistent zum Geführten Einwählen, geöffnet über einen 🧪-Button auf jedem Profil in der Profile-Tab-Liste — stimmt die Phasen eines Maschinenprofils anhand echter Test-Shots ab statt des Mahlgrads. Jede Runde: Test-Shot bestätigen (nie automatisch zugeordnet), Score sehen, und einordnen wie er geschmeckt hat (ausgewogen/sauer/bitter/wässrig/Channeling). Die Einordnung ergibt genau eine konkrete Phasen-Anpassung (z. B. Preinfusion verlängern, Ramp-Druck erhöhen/senken, Fluss-Restriktion der Decline-Phase anziehen), fachlich fundiert, mit einer Schrittgröße die sich bei Richtungswechsel halbiert. Eine angenommene Runde sendet das aktualisierte Profil sofort an die Maschine — live gegen echte Hardware verifiziert.

## Barcode-/QR-Scanner
Kaffeebeutel-Barcodes (EAN/UPC) per Kamera scannen — Name und Rösterei werden bei Open Food Facts nachgeschlagen. Jede Bohnen-Karte erzeugt einen teilbaren GLP-QR-Code für den Bohnen-Import zwischen Installationen.

## Rösterei-URL-Import
Produkt-URL von kaffeebraun.com, hoppenworth-ploch.de oder elbgold.com einfügen — Name, Rösterei, Geschmacksnoten, Herkunft, Varietät, Aufbereitung, Röstung, Anbau-Region, Bild sowie (wo verfügbar) Importeur/Ernte/Höhenlage/Preis werden automatisch importiert. Jeder andere Shop läuft über eine generische Fallback-Kette (Shopify-Produkt-JSON → JSON-LD `Product`-Markup → OpenGraph-Tags), sodass der Import praktisch von jeder Rösterei-Produktseite funktioniert, nicht nur den 3 eingebauten. Ein Einstellungs-Panel (Zahnrad neben 🔗 URL) erlaubt, einzelne eingebaute Parser zu deaktivieren oder eigene Shopify-Shop-Domains zu registrieren.

## Themes
Fünf Akzentfarben (Amber, Ocean, Aurora, Ember, Forest) plus Hell/Dunkel-Umschalter; beides in `localStorage` gespeichert. Eine passende `glp-ha-theme.yaml` stylt die übrige HA-Oberfläche.

## Exporte
- **.shot-Export** — Decent Espresso Format, kompatibel mit Visualizer.coffee
- **CSV-Export** — aktueller Shot mit allen Annotationsfeldern

## Löschen / Papierkorb
Trash-Button verschiebt Shots in den Papierkorb (30 Tage TTL). Wiederherstellen oder endgültig löschen jederzeit möglich. Gelöschte Shots werden nie erneut synchronisiert.
