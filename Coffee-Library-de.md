> **Sprache:** [English](Coffee-Library) | **Deutsch**

# Kaffee-Bibliothek

Der **Bibliothek**-Tab in der oberen Navigation öffnet die Bibliothek. Der **Bibliothek**-Shortcut (Kaffeetassen-Icon) im Annotationspanel springt direkt dorthin.

![Kaffee-Bibliothek mit Bohnenkarten](images/library.png)

## Bohnen

Kaffeebohnen werden gespeichert mit:
- **Name** — für die Autovervollständigung im Annotationsfeld
- **Rösterei** — optional
- **Röstdatum** — befüllt das Annotationsfeld automatisch, wenn eine passende Bohne gewählt ist und das Feld leer ist; steuert außerdem das **Röstfrische-Badge** (Tage seit Röstung, eingefärbt nach Degassing-/Peak-/Fading-Fenster) auf der Bohnenkarte
- **Herkunftsland** — Auswahl aus einer Liste von Kaffeeanbauländern, angezeigt mit Flagge + lokalisiertem Namen (intern ISO 3166-1 alpha-2 — der Schlüssel für die Weltkarte). Eine Bohne kann mehr als ein Herkunftsland haben (ein Blend), jeweils mit optionalem Gewichtungs-Prozentsatz, der die Shots auf der Analytics-Weltkarte anteilig aufteilt. Die vollständigen Mehrfach-Herkunfts-Daten (`origins[]`) werden außerdem über `GET /api/orders/active-beans` bereitgestellt, sodass die [Order Card](Exports-de) die Länder eines Blends einzeln statt nur eines anzeigen kann.
- **Spezies** — ein begrenztes Dropdown (nicht gesetzt / Arabica / Robusta / Liberica / Blend), getrennt von der Varietät. Bestehende Bohnen, deren Varietät-Feld bisher „Arabica"/„Robusta"/„Blend" enthielt, wurden beim ersten Start nach dem Update automatisch in dieses Feld migriert
- **Kategorie** — ein zweistufiges Dropdown (Normal / Speciality, Standard: Normal), rein manuell ohne Auto-Klassifizierung — zum Gruppieren von Alltags- und besonderen/hochwertigen Bohnen. Wird über `GET /api/orders/active-beans` und `GET /api/library/beans-info` bereitgestellt, sodass die [Order Card](Exports-de) ihre Bohnenliste nach Kategorie gruppieren kann (seit v2.18.0)
- **Varietät** — Freitext mit Vorschlägen (jetzt nur noch Sorten — Geisha, Bourbon, Typica, Caturra, SL28, …; Spezies wie Arabica/Robusta/Blend liegen jetzt im neuen Spezies-Feld)
- **Aufbereitung** — Freitext mit Vorschlägen (Washed, Natural, Honey, Anaerobic, …)
- **Geschmacksnoten** — eine Chips-Eingabe (Enter/Komma fügt ein Tag hinzu, ✕ entfernt es); Importe befüllen sie automatisch, sie speist auch das [Aroma-Rad](#kaffee-aroma-rad)
- **Notizen** — Freitext, bleibt für persönliche Anmerkungen
- **Röstung** — Espresso / Filter / Omni, als kleines Badge angezeigt; wird aus Shop-Tags importiert, wo verfügbar
- **Anbau-Region** — Freitext (z.B. „Sidama, Bensa"); wird serverseitig via Nominatim zu Kartenkoordinaten aufgelöst (siehe [Analytics](Analytics-de) → Kaffee-Weltkarte)
- **Produktbild** — beim Import einmalig aus dem Shop heruntergeladen, als Thumbnail auf der Karte und groß im Aroma-Rad angezeigt; ein Klick auf das Thumbnail öffnet es als Vollbild-Lightbox wie bei Shot-Fotos (seit v2.9.0)
- **Höhenlage (m)**, **Importeur**, **Ernte**, **Preis (€)**, **Produzent**, **Zertifizierung** — optionale Felder, nur angezeigt wenn gesetzt
- **Zubereitungsempfehlung** — Temperatur (°C), Verhältnis (Freitext, z.B. „1:2.2"), Zeit (s) und ein kurzer Hinweis; rein manuell, nur angezeigt wenn mindestens ein Feld gesetzt ist. Keine Import-Quelle liefert das als strukturierte Daten — kaffeebraun.com, hoppenworth-ploch.de und elbgold.com geprüft, elbgold verlinkt nur auf eine generische (nicht bohnenspezifische) Brewguide-Seite
- **Entkoffeiniert**-Flag
- **Robuster Verbrauchsabgleich (v2.12.2)** — Shots werden über eine stabile interne `beanId` der Bohne zugeordnet, mit der sie gebrüht wurden, nicht nur über den frei eingegebenen Kaffeenamen — Verbrauch/Statistik bleiben so auch dann korrekt, wenn eine Bohne gelöscht und später unter demselben Namen neu importiert wird. Bestehende Shots werden automatisch nachbefüllt; ein Shot, dessen ursprüngliche Bohne wirklich gelöscht wurde, fällt weiterhin auf den Namensabgleich zurück.
- **Chargen-Tracking** — Röstdatum + Anfangsgewicht pro Packung; Verbrauch wird pro aktiver Packung erfasst und über alle Packungen summiert. Jede Packung kann außerdem eine optionale **Chargennummer** tragen — Röstereien vergeben pro Röstdurchgang eine, die sich zwischen Packungen derselben Bohne aus unterschiedlichen Käufen unterscheiden kann, deshalb liegt sie auf der Packung statt auf der Bohne. Editierbar im Bohnenformular (synchronisiert mit der aktiven Packung, wie Röstdatum/Bestand) und im „+ Neue Packung"-Formular; angezeigt in der Packungshistorie. Nur manuelle Eingabe — kein Import liefert dieses Feld.
- **Portionen einfrieren (v2.14.0, verfeinert in v2.15.0/v2.15.1)** — eine oder mehrere datierte, gewogene Portionen aus der aktiven Packung einfrieren (Gramm + Anzahl), z. B. vakuumierte Einzelportionen; das Einfrierdatum kann rückwirkend erfasst werden statt immer „jetzt" zu sein. Das Einfrieren rührt den Bestand der Packung nicht an — es wird nichts verbraucht. Das **Röstfrische-Badge** der Packung zeigt immer die reine, tatsächliche Zeit seit der Röstung und wird durch das Einfrieren nie reduziert (v2.15.1 — zuvor zog es fälschlich die eingefrorene Zeit vom Badge der gesamten Packung ab und unterschätzte so das Alter von nie eingefrorenem Kaffee). Stattdessen führt jede eingefrorene Portion ihr eigenes effektives Alter in ihrem eigenen Tooltip: es läuft normal bis zum Einfrieren, pausiert währenddessen und läuft nach dem Auftauen weiter. Auftauen (ab v2.15.0: jeweils eine Portion aus einer Mehr-Portionen-Charge, bleibt in der Packungshistorie erhalten, wird nicht gelöscht) setzt die Alterung dieser Portion ab diesem Zeitpunkt fort. Anzahl/Gewicht/Einfrierdatum einer Portion lassen sich nachträglich korrigieren, falls falsch erfasst. Frost-Badges zeigen das Einfrierjahr sowie verbleibende/gesamte Portionsanzahl, plus (**seit v2.35.0**) ein farbiges **Paused-Age-Badge** für das eigene effektive Alter dieser Portion — unabhängig vom und nie abgezogen vom Frische-Badge der Packung, damit eine auf Eis liegende Portion nicht mehr so aussieht, als würde sie im gleichen Tempo altern wie der Rest der Packung. **Shots können festhalten, welche Portion verwendet wurde (v2.17.0)** — siehe [Nutzung](Usage-de#eingefrorene-portion-bei-einem-shot); das Speichern dieser Wahl reduziert automatisch den Restbestand der Portion hier, bei Änderung der Wahl wieder rückgängig gemacht.
- **Mehrere Packungen pro Bohne (v3.3.0)** — eine Bohne kann mehrere Packungen gleichzeitig halten, als Warteschlange: die aktuelle Packung, eine Liste kommender voller Packungen, die du per Ziehen umsortieren kannst (Griff **Reihenfolge ändern (ziehen)**), und vergangene Packungen, jeweils mit eigenem Bestand. Eine Packung lässt sich als leer markieren (**Als leer markieren**) und ihr Bestand anpassen (**Bestand anpassen**); die Summen der Bohne addieren sich über alle Packungen.

Gespeicherte Bohnen erscheinen als Autovervollständigungs-Vorschläge im **Kaffee / Bohne**-Annotationsfeld. Die Auswahl eines passenden Eintrags befüllt das Röstdatum automatisch, wenn das Feld leer ist.

Ein Klick auf den Namen einer Bohne auf ihrer Karte filtert außerdem die Shot-Historie in der Seitenleiste auf genau die Shots dieser Bohne (kombiniert mit der eigenen Textsuche der Seitenleiste), mit einem anklickbaren Löschen-Symbol oberhalb der Liste — ein schneller Weg von der Bibliothek direkt in die Shot-Historie dieser Bohne.

Bohnen mit mindestens einem bewerteten Shot zeigen eine **Sterne-Bewertung** auf der Karte — rein berechnet als Mittelwert der Shot-Bewertungen dieser Bohne (per Namen, case-insensitive); es gibt kein manuelles Bewertungsfeld.

Bei ausreichend Shot-Historie zeigt die Bohnenkarte zusätzlich die **beste Mühle-plus-Mahlgrad-Kombination** (z.B. „Beste Kombo: Niche Zero @ 18 · Ø Score 92") — berechnet durch Gruppierung der Shots der Bohne nach Mühle und Mahlgrad (auf 0,5 gerundet) und Mittelung des Shot-Scores je Gruppe. Eine Gruppe braucht mindestens 3 Shots, bevor sie angezeigt wird, damit der Durchschnitt nicht verrauscht ist; pro Bohne wird nur die eine beste Kombination angezeigt.

## Regal und Bohnen-Sheet

![Bohnen-Detail-Sheet mit Packungen, Bestand und Aktionen](images/bean-sheet.png)

Der Bohnen-Tab ist ein einziges **Regal**:

- Jede Bohne steht als Kachel mit ihrem Packungsfoto da, dazu ein Bestandsbalken für die offene Packung und — wenn dahinter weitere volle Packungen warten — ein Packungsstapel mit dem Hinweis **+N voll**. Bohnen, die du gerade trinkst (eine angebrochene Packung mit Rest), stehen zuerst und tragen das Badge **offen**; der übrige Bestand folgt unter **Vorrat**. Eingefrorene Portionen erscheinen mit Schneeflocke und Gramm, und eine eingefrorene Bohne hängt Eiszapfen unter ihre Packung.
- Bohnen, die aufgebraucht sind (nichts mehr übrig und nichts im Gefrierfach) oder archiviert wurden, räumen sich selbst in den eingeklappten Bereich **Leer & Archiv** auf; archivierte tragen das Etikett **Archiviert**.
- Die Werkzeugleiste über dem Regal hat ein Suchfeld (**Bohne, Röster, Herkunft**), Filter-Chips für alle Bohnen, Espresso, Filter (inklusive Omni-Röstungen) und entkoffeiniert, eine Sortierung (**Zuletzt geröstet**, **Name**, **Meiste übrig**) und einen Umschalter zwischen **Regal** und **Liste** (kompakte Liste statt Foto-Kacheln). Ansicht, Filter und Sortierung folgen dir über alle Geräte.
- Wurde die Bohne von einer Shop-Seite importiert, öffnet **Nachbestellen** in ihrer Bestandszeile diese Seite.

Ein Tipp auf eine Bohne öffnet ihr **Detail-Sheet**: oben Foto, Herkunft, Name, Badges und Bestand, darunter die Schaltflächen **Shot-Log** (filtert die Shot-Historie auf diese Bohne), **Neue Packung** und **Einfrieren** sowie ein Menü **Weitere Aktionen** (⋯) mit Bearbeiten, Profil aus dieser Bohne erstellen, Geführtes Einwählen, QR-Code, Archivieren/Wiederherstellen und Löschen. Darunter folgt die vollständige Bohnenkarte mit Packungen und Details sowie das Aroma-Rad im Abschnitt **Aromen**: Ein kleines Rad markiert die Aromen der Bohne, und ein Tipp darauf öffnet das große Rad im Vollbild mit der vollen Übersicht, lesbaren Beschriftungen und einer Legende. Auf dem Smartphone schließt sich das Sheet mit einer Wischgeste nach unten; am Desktop passt es ins Fenster, und die Kopfzeile bleibt immer sichtbar.

**Archivieren** ersetzt den unten unter *Bohne aktivieren/deaktivieren* beschriebenen Augen-Toggle: Eine archivierte Bohne wandert in den Archiv-Bereich, statt ausgeblendet zu werden, und **Wiederherstellen** stellt sie zurück ins Regal.

Bohnen werden im Sheet **Neue Bohne** angelegt, mit dem Foto oben und immer erreichbarem **Speichern**. Beim Bearbeiten einer vorhandenen Bohne, Mühle, eines Siebs, Puck Screens oder Rezepts gibt es keinen Speichern-Knopf: Jede Änderung wird von selbst gespeichert, und das Formular zeigt, ob sie gespeichert wurde oder nicht gespeichert werden konnte. Ein Foto lässt sich schon beim Anlegen der Bohne hinzufügen. **Speichern und Packung hinzufügen** speichert die Bohne und öffnet das Packungsformular. Bohnenfotos werden im 3:4-Format der Packung zugeschnitten. Beim Speichern einer neuen Bohne fragt GLP gleich nach der Packung, das Röstdatum ist vorausgefüllt. Gespeicherte Fotos lassen sich jederzeit neu zuschneiden; GLP behält das Original.

### Foto als Sticker

Im Bohnenformular macht **Als Sticker freistellen** aus dem Foto der Bohne einen transparenten Sticker, der ohne Hintergrund im Regal steht. Das Freistellen läuft komplett in deinem Browser mit zwei kleinen Modellen, die in der App mitgeliefert werden — es verlässt nichts dein Netzwerk; ein Fortschrittsbalken zeigt den aktuellen Schritt (**Schritt n von 3**), und das erste Freistellen dauert länger als spätere. Im Editor lässt sich das Ergebnis mit den Pinseln **Hinzufügen** und **Wegnehmen** nachbessern (**Pinselgröße**, **Rückgängig**, **Neu beginnen**), mit dem **Original** vergleichen, per Pinch zoomen und **Einpassen**; **Sticker übernehmen** ersetzt das gespeicherte Foto. Lässt sich ein Foto nicht freistellen, kannst du es trotzdem so verwenden. Shop-Produktfotos auf einfarbigem oder transparentem Hintergrund werden sauber freigestellt, weil zuerst die Packung gefunden wird und nur dieser Ausschnitt an die Modelle geht.

Eingefrorene Bohnen, die flachen Akzentfarben und die zum Theme passenden Badges gehören zum selben ruhigeren Look.

## Zwei Bohnen vergleichen (v3.9.0)

**Vergleichen** im ⋯-Menü einer Bohne stellt sie neben eine zweite Bohne, die du aus der Bibliothek auswählst (der Eintrag erscheint, sobald die Bibliothek zwei Bohnen enthält). Der Vergleich öffnet sich in der Bibliothek: Zurück führt zum Detail-Sheet der ersten Bohne, die Taste in der oberen Leiste tauscht die beiden Seiten, und ein Tippen auf das Foto der rechten Bohne wählt eine andere Bohne. Oben steht, welche Bohne bei dir besser passt und warum (zum Beispiel gleiche Mühle und weniger Shots bis zu einem guten), mit dem Unterschied im Ø Score als großer Zahl; solange eine der Bohnen weniger als 3 bewertete Shots hat, steht dort das statt eines Siegers. Darunter vergleichen Zeilen die beiden Bohnen: **Ergebnisse** (Ø Score, bester Shot, Bewertung, Anzahl der Shots, häufigster Geschmack), **Einwählen** auf der Mühle, mit der beide Bohnen am häufigsten liefen (bester Mahlgrad, durchschnittliche Dosis und Ausbeute, typische Bezugszeit, Shots bis zum ersten mit Score 80 oder mehr), **Aromen** (beide Aroma-Räder, gemeinsame Aromen hervorgehoben und gezählt) und **Bohne** (Herkunft, Röstalter der aktuellen Packung, Preis pro Shot aus dem Grammpreis der Packung und der durchschnittlichen Dosis, Restmenge). Ein kleiner Punkt markiert den besseren Wert in den Zeilen, in denen einer besser ist. Bezüge mit mehreren Bohnen zählen nicht mit, wie bei den anderen Werten pro Bohne.

## Bohne aktivieren/deaktivieren

Jede Bohnenkarte hat einen Augen-Toggle neben Bearbeiten und Löschen. Deaktivieren unterscheidet sich vom Löschen: Eine deaktivierte Bohne bleibt vollständig auf der Karte sichtbar, behält ihren Bestand, ihre Shot-Historie und alle Felder bleiben editierbar — sie wird nur aus der Bohnenauswahl entfernt, die die Order-Karte und andere „Bohne zum Bestellen/Erfassen wählen"-Listen nutzen. Nützlich, um eine Bohne, die gerade nicht auf Lager ist, ausgelistet wurde oder derzeit nicht angeboten wird, vorübergehend auszublenden, ohne ihre Daten zu verlieren oder vergangene Shots zu beeinträchtigen, die sie referenzieren (die Shot-Historie zeigt immer die tatsächlich gebrühte Bohne, unabhängig vom Aktivierungsstatus). Löschen einer Bohne entfernt sie dagegen vollständig. Bohnen sind standardmäßig aktiviert — für bestehende Bohnen ändert sich nichts, bis man eine manuell deaktiviert. **Seit v2.36.0** gilt dasselbe automatisch für den Restbestand: Eine Bohne mit **Restbestand null** taucht ebenfalls nicht mehr in der Bohnenauswahl der Shot-Annotation auf, ohne dass sie dafür manuell deaktiviert werden muss.

## Kaffee-Aroma-Rad

Jede Bohne mit Geschmacks-Tags zeigt einen 🎡-Button. Er öffnet ein Sunburst-Diagramm der Kaffee-Aroma-Hierarchie — die Kategorienstruktur folgt dem SCA/WCR *Coffee Taster's Flavor Wheel* (2016); dies sind GLPs eigens abgeleitete Daten, übersetzt in alle 6 UI-Sprachen (DE, EN, IT, FR, ES, NL), nicht die Original-Grafik. Die Geschmacks-Tags der Bohne werden gegen das Rad gematcht (exakter Label-Treffer in jeder der 6 Sprachen → deutsche Alias-Tabelle für zusammengesetzte/umgangssprachliche Begriffe → Wortgrenzen-Textcontainment, diakritika-unempfindlich). Nur der Treffer-Pfad — die tatsächlichen Aromen der Bohne plus ihre übergeordneten Kategorien — wird groß, vollfarbig und beschriftet gezeigt; alles andere bleibt ein schmaler, gedämpfter, unbeschrifteter Streifen — das komplette Rad bleibt als Kontext sichtbar, ohne mit den Treffern um Aufmerksamkeit zu konkurrieren. Getroffene Segmente erscheinen in den echten offiziellen SCA/WCR-Posterfarben (nicht mehr prozedural generierten Farbtönen), mit weißem Glow-Rand, damit sie sich vom gedämpften Rest des Rads abheben. Top-Kategorien-Labels sitzen horizontal im eigenen Segment; getroffene Mittel-/Außenring-Labels sind entlang des eigenen Segment-Speichens gedreht (ECharts' native radiale Beschriftung), genau wie beim gedruckten Poster — da nur getroffene Aromen überhaupt beschriftet werden, gibt es kein Dichte-Problem, egal wie viele Aromen gleichzeitig getroffen werden. Nicht zugeordnete Aromen werden als einfache Chips unter dem Diagramm gelistet, damit nichts stillschweigend verloren geht. Das Rad-Modal scrollt nie — es passt sich immer an den Bildschirm an — und schließt über das ✕ oder per Klick/Tap außerhalb.

Tippen oder Klicken auf ein Segment mit Unterkategorien zoomt hinein — der ganze Kreis füllt sich mit diesem Zweig, sodass gematchte Labels genug Platz zum Lesen haben — der Breadcrumb-Pfad über dem Diagramm springt zu jedem übergeordneten Punkt zurück. Beides funktioniert identisch per Touch und mit der Maus. Fallen alle gematchten Aromen einer Bohne unter einen einzigen Zweig (der Normalfall), öffnet sich das Rad direkt dorthin gezoomt statt in die volle 9-Kategorien-Übersicht.

![Interaktives Aroma-Rad für eine Bohne](images/flavor-wheel.png)

## URL-Import

Auf **🔗 URL** neben „Bohne hinzufügen" klicken und eine Produkt-URL einfügen. Drei Shops haben eigene, besonders vollständige Parser:

| Shop | Datenquelle | Hinweise |
|---|---|---|
| [kaffeebraun.com](https://kaffeebraun.com) | Serverseitiger HTML-Scrape | Name, Rösterei („Kaffee Braun"), Geschmacks-Tags, Herkunft (gemappt wenn eindeutig), Aufbereitung, Röstgrad. |
| [hoppenworth-ploch.de](https://hoppenworth-ploch.de) | Shopify-Produkt-JSON | Strukturierter „Auf einen Blick"-Block — Geschmack, Herkunft (aus dem Titel), Region, Varietät, Aufbereitung, Röstung (aus Espresso/Filter-Tags), Decaf, Importeur, Ernte, Höhenlage, Preis, Bild. Vollständigste Import-Quelle. |
| [elbgold.com](https://elbgold.com) | Shopify-Produkt-JSON | Keine Spec-Tabelle — freier deutscher Fließtext, daher **Best-Effort**: Geschmack aus einem „Noten von …"-Satz, Region aus einer „Herkunft – …"-Überschrift, Herkunftsland per Einzeltreffer-Textscan der gesamten Beschreibung (Blends bleiben ungemappt), Röstung aus Tags, Decaf aus dem Titel, Höhenlage aus Fließtext, Preis aus dem Shop-Preisfeld. Das vorbefüllte Formular vor dem Speichern immer prüfen. |

**Jeder andere Shop funktioniert jetzt auch.** Eine URL von einer beliebigen Rösterei einfügen — eine generische Fallback-Kette läuft automatisch: (1) der Shopify-Produkt-JSON-Endpunkt (`<url>/products/<handle>.js`), den jeder Shopify-Shop bereitstellt — nutzt dieselbe Varianten-/Preis-Extraktion wie die eingebauten Parser; (2) `application/ld+json`-Markup vom Typ `Product`, falls die Seite es liefert; (3) `og:title` / `og:image` / `og:description`-Meta-Tags als letzte Stufe, mit derselben Geschmacks-Keyword- und Herkunftsland-Extraktion auf dem gefundenen Text. Diese letzte Stufe liest jetzt zusätzlich Rösterei-Name und Preis aus den `og:site_name`/`og:price:amount`-Tags, und scannt — falls der Beschreibungstext zu dünn für brauchbare Treffer ist — stattdessen den sichtbaren Seiteninhalt nach Herkunfts-/Aroma-Keywords, statt einfach nichts zu liefern. Das Import-Ergebnis zeigt, welche Methode die Daten geliefert hat — alles außer einem eingebauten Parser sollte vor dem Speichern als Ausgangspunkt betrachtet und geprüft werden, da generische Extraktion grundsätzlich Best-Effort ist.

**Seit v2.7.0 reichert die generische Shopify-Stufe zusätzlich aus dem HTML der Produktseite an.** Manche Shopify-Themes rendern Aufbereitung/Varietät/Produzent/Region/Herkunft/Höhenlage/Röstart und eine Zubereitungsempfehlung nur in das Seiten-Markup, nicht in das `.js`-JSON — live verifiziert gegen sproutcoffeeroasters.art. Bleiben diese Felder im JSON leer, holt ein begrenzter, SSRF-geprüfter Zweit-Abruf der Produktseite Accordion-Zeilen im Format Label:Wert, die Geschmacksnoten-Unterzeile und einen eventuellen Zubereitungs-Block und füllt die Lücken in die Notizen der Bohne — ohne jemals einen bereits aus dem JSON stammenden Wert zu überschreiben. `roastType` wird jetzt außerdem aus den eigenen Optionen/Tags des JSON abgeleitet, und die Höhenlagen-Erkennung berücksichtigt neben dem bisherigen deutschen Tausenderpunkt-Format auch reine Ziffern-/MASL-Angaben.

**v2.8.0 rundet denselben Importer ab**, ground-truthed an einem echten Re-Import von sproutcoffeeroasters.art/products/flower-power: die Temp/Zeit/Ratio-Zeilen der Zubereitungsempfehlung werden jetzt auch in die strukturierten **Zubereitungsempfehlung**-Felder übernommen (Temperatur/Verhältnis/Zeit, Bereiche werden über den Mittelwert aufgelöst), statt nur im Freitext der Notizen zu landen; der **Rösterei-Name** bevorzugt jetzt einen echten Namen (`og:site_name` oder das `alt`-Attribut eines Header-Logos) gegenüber der bloßen Shop-Domain; das **Produzent**-Feld, zuvor geparst aber vor dem Import-Dialog stillschweigend verworfen, wird jetzt angewendet; die Textextraktion fügt an `<br>`/`<p>`/`<div>`/`<li>`/Überschrift/`<tr>`-Grenzen Zeilenumbrüche ein, damit benachbarte HTML-Blöcke (z. B. „Espresso" neben „In: 19,7g" neben „Out: 48g") nicht mehr stillschweigend zu einer unleserlichen Zeile verschmelzen; und das heruntergeladene Produktbild wird jetzt bis **4 MB** akzeptiert (vorher bei 1,5 MB gedeckelt, wodurch manche echten Shopify-Fotos stillschweigend verworfen wurden).

**v2.12.0: Zubereitungsempfehlungen mit mehreren Rezepten können jetzt auch die übrigen importieren.** Manche Röster listen im Brew-Guide-Accordion mehr als ein Rezept (z. B. „Espresso" und „Milky Espresso") — bisher wurde nur das erste für die Zubereitungsempfehlung-Felder der Bohne übernommen, jeder weitere Block stillschweigend verworfen. Der Import-Dialog zeigt jeden verworfenen Block jetzt als ankreuzbare Checkbox an (standardmäßig aktiviert, z. B. „Auch als Rezept importieren: Milky Espresso"); beim Speichern der Bohne wird für jede noch angehakte Checkbox ein passender Eintrag im Rezepte-Tab weiter unten angelegt (Dosis, Yield, Zeit, Wassertemperatur, mit der Bohne verknüpft). Zubereitungsempfehlungen im Pour-Over-Format mit anderem Feld-Layout werden davon noch nicht erfasst.

Über das Zahnrad-Symbol neben **🔗 URL** öffnen sich die **Import-Einstellungen**: einzelne der 3 eingebauten Parser lassen sich deaktivieren, oder eigene bekannte Shopify-Shop-Domains hinzufügen, damit diese den strukturierten Shopify-JSON-Weg statt der generischen Fallback-Kette nutzen.

Importierte Bohnen zeigen eine kleine Zeile **„Importiert von \<Shop\> · Datum"** auf der Karte, damit man immer weiß woher die Daten stammen und wann. Stimmt die Quell-URL der importierten Bohne, oder Name + Rösterei, mit einer bereits vorhandenen Bohne überein, erscheint ein nicht-blockierender Hinweis **„⚠ Eventuell schon in deiner Bibliothek"** neben dem Import — Speichern ist trotzdem möglich (z.B. für einen neuen Beutel derselben Bohne).

## Mühlen

Mühlennamen speichern für die schnelle Auswahl im **Mühle**-Annotationsfeld und im Mühle-Dropdown des Geführten-Einwählen-Assistenten, plus:
- **Mahlwerk-Typ** — Freitext mit Vorschlägen (Konisch Stahl/Keramik, Flach Stahl/Keramik)
- **Kaufdatum** — Freitext, gleiche Konvention wie das Röstdatum der Bohne
- **Foto** — direkter Upload vom eigenen Gerät (es gibt keinen URL-Import für Mühlen wie bei Bohnen), mit Zoom/Pan-Zuschnitt vor dem Speichern (derselbe Zuschneide-Editor wie bei Shot-/Bohnenfotos); geprüft gegen dieselbe Content-Type-Whitelist und Größenbeschränkung wie Bohnenbilder; ein Klick auf das Thumbnail öffnet es als Vollbild-Lightbox wie bei Shot-/Bohnenfotos (seit v2.9.0)
- **Mahlscheiben-Verschleiß** — eine Zeile „🔩 N Shots · X g seit letztem Mahlscheiben-Wechsel", getrennt vom kalender-/shot-basierten Reinigungsplan unter [Wartung](Features-de#wartungs-tracker) erfasst, da Mahlscheiben durch kumulativen Durchsatz stumpf werden, nicht durch Zeit. Ein „Mahlscheiben erneuert"-Button setzt den Zähler zurück.

### Mahlgrad-Skala (v3.10.0)
Eine Mühle kann eine **Mahlgrad-Skala** haben: gestuft, stufenlos oder **Einstellrad**. Eine Einstellrad-Skala passt zu Mühlen, die in Teilen ablesen, etwa eine Zahl mit Strichen (`8.3`, dazwischen `8.2,5`), Umdrehung.Zahl.Klick (`1.2.3`) oder eine Zahl mit Buchstabe (`12E`). Das Mühlenformular zeigt nur die Felder der gewählten Skala, eine Auswahl **Gängiges Layout** füllt sie für die üblichen Layouts, und eine Beispielzeile zeigt, wie Einstellungen geschrieben werden. Mahlgrad-Empfehlung und geführtes Einwählen zählen in der kleinsten Stufe des Rads.

## Siebe & Puck Screens

Zwei weitere Bibliotheks-Tabs katalogisieren deinen Sieb- und Puck-Screen-Bestand nach demselben Liste-plus-Bearbeiten/Löschen-plus-Foto-Muster wie Mühlen:
- **Siebe** — ein **Wandtyp** (Solid / Precision / Dual-wall) und eine **Form** (Rund / D-Form), beides feste Dropdowns, plus ein direkt hochgeladenes Foto (derselbe Zuschneide-Editor und dieselbe Lightbox wie bei Bohnen-/Mühlenfotos).
- **Puck Screens** — eine **Dicke** (festes Dropdown), plus ein direkt hochgeladenes Foto.

Beide lassen sich im Shot-Annotationsbereich direkt neben der Bohnenauswahl mit einem Shot verknüpfen — nach demselben ID-basierten Prinzip wie bei Bohnen, sodass das Umbenennen eines Siebs oder Puck Screens auch jeden verknüpften Shot aktualisiert. Einmal verknüpft, erscheint das Sieb/der Puck Screen auf dem Rezept-Chip des Shots, im CSV-Export und im `.shot`-Label-Export.

## Maschinenprofil-Editor

Ein **Profile**-Tab listet die auf der Maschine gespeicherten Brühprofile mit Bearbeiten/Löschen. Bei einer Multi-Machine-Installation (ab v2.2.0) zeigt dieser Tab die **Profile der aktiven Maschine** aus der Kopfzeile und wechselt sofort beim Maschinenwechsel — frühere Versionen zeigten unabhängig vom Maschinen-Schalter immer die Profile der Standardmaschine. Ein voller visueller Phasen-Editor lässt dich Name, Wassertemperatur, Rezept (Dosis/Ausbeute/Ratio) und Phasen — jede mit Typ (Flow/Druck/Manuell), Ziel-Kurve, Restriktion und Stop-Bedingungen — mit Live-Vorschau-Chart bearbeiten und direkt über die WebSocket-API der Maschine senden (die Maschine hat keinen REST-Endpunkt zum Schreiben von Profilen). Ein „🎛 Profil erstellen"-Button auf einer Bohnenkarte befüllt einen Vorschlag anhand der Decaf-/Verarbeitungs-/Röst-Eigenschaften dieser Bohne vor — dabei wird eine bewährte 4-Phasen-Struktur (adaptive Preinfusion → Bloom → Druckrampe → abfallendes Flow-Finish) wiederverwendet statt für jede Bohne eine neue zu erfinden.

## Geführtes Einwählen (Wizard)

Ein 🎯-Button auf einer Bohnenkarte (oder der Einwählen-Tab) öffnet einen Schritt-für-Schritt-Wizard, der durch den Einwähl-Kreislauf führt — Mahlgrad einstellen, Shot ziehen, konkrete nächste Anpassung erhalten, wiederholen — bis der Shot konvergiert. Siehe [Features](Features-de#geführtes-einwählen-wizard) für die vollständige Algorithmus-Beschreibung.

Die hier gespeicherten Bohnen, Mühlen, Siebe, Puck Screens und Rezepte bietet das Panel **Bezug einstellen** der Live-Ansicht vor dem Bezug an (v3.3.0): Bohne, Dosis, Mühle, Mahlgrad, Sieb, Puck Screen und Rezept wählen — sie werden automatisch am Shot gespeichert.

## Speicherung

Die Bibliothek wird in der SQLite-Datenbank gespeichert (`/data/glp.db`, Tabelle `library`) und bleibt über App-Updates und Neustarts hinweg erhalten. Bohnenbilder liegen unter `/data/bean-images/<bean-id>.<ext>`.

## Feldgrenzen (serverseitig)

| Feld | Max. Länge / Bereich |
|---|---|
| Name, Rösterei, Importeur, Produzent, Zertifizierung | 200 Zeichen |
| Röstdatum | 10 Zeichen |
| Notizen | 1000 Zeichen |
| Region, Varietät, Aufbereitung | 200 Zeichen |
| Geschmacks-Tags | 20 Tags × 50 Zeichen, dedupliziert |
| Ernte | 50 Zeichen |
| Höhenlage | 0–3000 m |
| Preis | 0–500 € |
| Bohnenbild | 1,5 MB, nur JPEG/PNG/WebP/GIF, von einem erlaubten Shop-Host |
| Brühtemperatur | 80–100 °C |
| Brühverhältnis | 20 Zeichen |
| Brühzeit | 5–300 s |
| Zubereitungshinweis | 300 Zeichen |
| Mühlen-Mahlwerk-Typ | 200 Zeichen |
| Mühlen-Kaufdatum | 10 Zeichen |
| Mühlenbild | 1,5 MB, nur JPEG/PNG/WebP/GIF, direkter Upload vom eigenen Gerät |
| Sieb-Wandtyp, -Form | festes Dropdown |
| Siebbild | 1,5 MB, nur JPEG/PNG/WebP/GIF, direkter Upload vom eigenen Gerät |
| Puck-Screen-Dicke | festes Dropdown |
| Puck-Screen-Bild | 1,5 MB, nur JPEG/PNG/WebP/GIF, direkter Upload vom eigenen Gerät |
