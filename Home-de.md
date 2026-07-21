> **Sprache:** **Deutsch** | [English](Home)

# Gaggiuino Local Profiler — Dokumentation

Lokales Shot-Profiling-Dashboard für [Gaggiuino](https://gaggiuino.github.io/)- und [GaggiMate](https://github.com/jniebuhr/gaggimate)-basierte Espressomaschinen. Synchronisiert Shots automatisch, visualisiert Extraktionsprofile und bietet einen Echtzeit-Live-Modus — direkt aus Home Assistant.

> **Wichtig — setzt eine Maschine mit Gaggiuino- oder GaggiMate-Firmware voraus.** GLP funktioniert nicht mit unveränderten Espressomaschinen. [Gaggiuino](https://gaggiuino.github.io/) und [GaggiMate](https://github.com/jniebuhr/gaggimate) sind Open-Source-Hardware-Mods für Gaggia Classic und ähnliche Maschinen. Falls deine Maschine noch keine der beiden Firmwares hat, fang dort an. Seit v2.0.0 kann GLP **mehrere Maschinen** aus einer einzigen Add-on-Instanz verwalten — Gaggiuino wird vollständig unterstützt, GaggiMate-Unterstützung ist **experimentell**.

## Seiten

| | |
|---|---|
| [Architektur](Architecture-de) | Wie Add-on, Integration und Lovelace-Karte zusammenspielen |
| [Features](Features-de) | Vollständige Feature-Übersicht |
| [Installation & Konfiguration](Configuration-de) | Einrichtung, Optionen, Steckdosen-Steuerung |
| [Verwendung](Usage-de) | Shot-Archiv, Live-Modus, Vergleich, Vollbild |
| [Shot-Score](Shot-Score-de) | Wie der 0–100 Score berechnet wird |
| [Analytics](Analytics-de) | Score-Trend, Kalender-Heatmap, Bohnen-Auswertung, Profil-Performance |
| [Kaffee-Bibliothek](Coffee-Library-de) | Bohnen- und Mühlendatenbank mit Autocomplete |
| [Exporte](Exports-de) | .shot-Export, CSV-Export |
| [Kompatibilität](Compatibility-de) | Unterstützte Firmware und Hardware |
| [Daten & Sicherheit](Data-and-Security-de) | Speicherstruktur, API-Endpunkte, Sicherheitsmodell |

## GLP-Ökosystem

GLP besteht aus vier Komponenten — alle installieren für das vollständige Erlebnis:

| Komponente | Beschreibung | Installation |
|---|---|---|
| **GLP Add-on** | Kern — Shot-Speicher, Kaffee-Bibliothek, Web-UI, REST-API | Dieses Add-on |
| **GLP HA-Integration** | HA-Sensoren, Events, Automationen, REST-Proxy für die Karten | [HACS](https://github.com/mxkissnr/glp-integration) |
| **GLP Lovelace-Karte** | Maschinenstatus- und Shot-Karte fürs Dashboard | [HACS](https://github.com/mxkissnr/glp-lovelace-card) |
| **GLP Order Card** | Kundenseitige Bestellkarte fürs Dashboard | [HACS](https://github.com/mxkissnr/glp-order-card) |

→ Siehe [Architektur](Architecture-de) für das vollständige Diagramm und die Erklärung.

## Schnellstart

1. Repository zu Home Assistant hinzufügen: **Einstellungen → Apps → App Store → ⋮ → Repositories**
2. **Gaggiuino Local Profiler** installieren
3. `machine_url` auf die API-URL des Controllers setzen (z.B. `http://192.168.1.42/api/shots`)
4. Add-on starten und Dashboard über **Web-Oberfläche öffnen** aufrufen

```bash
# Verbindung im HA-Terminal testen:
curl http://<gaggiuino-ip>/api/shots/latest
```

## Was ist neu?

Version 2.6.0 ist eine App-Shell-Neugestaltung, „Rail + Panel": Am Desktop ersetzt eine einklappbare Icon+Label-**Navigations-Rail** die alte horizontale Tab-Leiste komplett (Einklapp-Zustand wird gespeichert und beim Neuladen wiederhergestellt), der Multi-Maschinen-Umschalter und der eigene Wiederausklapp-Button der Shot-Sidebar wandern in eine schmale Kopfleiste über dem Inhaltsbereich. Die **Shot-Sidebar** kehrt zu reichhaltigen 3-Zeilen-Karten zurück (Thumbnail, Profilname + Score-Pill + Maschinen-Badge, Kaffee + Dosis, Sternebewertung + Mühle + Tageszeit), gruppiert unter Tages-Trennzeilen („Heute"/„Gestern"/Datum) — teilweise eine Rücknahme der auf 2 Zeilen abgeflachten Reihen aus v2.4.0. Am Mobilgerät ist die **Shot-Liste jetzt der primäre „Shots"-Screen** statt eines Drawers/Overlays — ein Tap auf einen Shot wechselt zur Detailansicht, ein Zurück-Pfeil führt zur Liste zurück — und die Icons in Bottom-Nav/„Mehr"-Sheet sind jetzt Stroke-SVG statt Emoji. Neben der Shell-Arbeit: **Verdict-Header und Shot-Listen-Text sind jetzt in hellen Themes lesbar** (Crema eingeschlossen) — beide hatten hartcodierten weißen Text, der vor dem hellen Hintergrund unsichtbar war — und die verbliebenen dekorativen Emoji in der Shell-Chrome (Favicon, Empty-State-Icon, Live-Idle-Icon, Preheat-Flamme, Bohnen-/Milch-Umschalter im Bestellmenü) sind jetzt Stroke-SVG-Icons in derselben Bildsprache wie die Rail selbst. Ein Folge-Issue bleibt bewusst offen: eine umfassendere Emoji-Bereinigung in den View-Inhalten (über die hier bearbeitete Shell-Chrome hinaus) wird separat verfolgt und ist nicht Teil dieser Runde. Siehe [Features](Features-de).

Version 2.4.0 ist eine Runde zur UI-Hierarchie: Die Shot-Detailansicht startet jetzt mit einem **Verdict-Header** — ein Score-Ring plus der Dial-In-Hinweis als Klartext-Überschrift mit Unterzeile — statt des alten grünen Dial-In-Banners und separaten Score-Badges, mit Kennzahlen neu gruppiert in eine **Rezept**-Zone (Dosis→Yield, Ratio+EY, Dauer+Phasen, Bohne & Mühle) über dem Chart und eine **Prozess**-Zone (Druck/Fluss/Temperatur) darunter. Diese Runde ist vorerst nur die Header-/Gruppierungs-Neugestaltung — eine Shot-zu-Shot-Delta-Ansicht gibt es noch nicht, das ist als Folgeschritt geplant. Die **Sidebar-Shotliste** wurde als feste 2-Zeilen-Datenreihen neu gebaut (Name + Score, dann Dosis→Yield · Dauer · Datum), der Vergleichen-Button erscheint jetzt nur bei Hover/Fokus (auf Touch immer sichtbar). Darunter vereinheitlicht ein gemeinsames **Design-Token-Fundament** die Eckenradien, die 3-stufige Score-Farbskala (Grün/Gelb/Rot, ersetzt fünf separate Schwellenwert-Implementierungen), Tabellenziffern für alle Zahlen sowie eine als Segmented-Pills gestaltete Tab-Leiste, plus angehobenen Label-Kontrast. Außerdem: der **Bohnen-URL-Import** bekam ein erweitertes Aroma-Vokabular (Lychee, tropisch, milchig-säuerlich, Guave, Passionsfrucht, Papaya), das jetzt auch bei Shops ohne eine elbgold-artige „Sensorik/Geschmack"-Überschrift funktioniert, und der generische Shopify-Parser fällt auf die Shop-Domain für das Rösterei-Feld zurück, wenn der Vendor-Wert nicht wie ein echter Rösterei-Name aussieht. Siehe [Features](Features-de) und [Analytics](Analytics-de).

Version 2.3.0 behebt einen Bug, bei dem **das Öffnen von GLP über Home Assistants Ingress dazu führen konnte, dass offene HA-Tabs sich von selbst neu laden** — GLPs einmalige Service-Worker-Bereinigung meldete jeden Service Worker ab, der sich den Seiten-Origin teilte; über Ingress ist das aber HAs eigener Origin, sodass auch HAs eigener Frontend-Service-Worker abgemeldet wurde (HA registriert ihn neu und lädt daraufhin jeden offenen Tab neu). Jetzt beschränkt sich die Bereinigung ausschließlich auf GLPs eigene `sw.js`-Registrierung. Außerdem behoben: die **P-Q-Kurve war bei druckprofilierten GaggiMate-Shots leer** (ein Fluss-Feld war vertauscht gemappt); der **„↩ Letzten"-Mahlgrad-Vorschlag** nutzt jetzt den tatsächlich zuletzt verwendeten Mahlgrad der Bohne statt der best-bewerteten historischen Kombination; die **aktive Maschinenauswahl wurde bei einem direkten (Nicht-Ingress-)Browser-Reload nicht wiederhergestellt**; **Datumsangaben in Bestellungen/Live** respektieren jetzt die gewählte App-Sprache (und Niederländisch bekam seinen fehlenden Locale-Map-Eintrag); und die **„Alle Maschinen"-Wartungsstatistik** zeigte nicht mehr länger stillschweigend die Zähler von Maschine 1. Auf der Feature-Seite: die **Wartungsansicht wurde als Dashboard neu gestaltet** (Summenkacheln, „Als Nächstes"-Banner, ein Maschinenfilter pro Ansicht, kompakte Kacheln mit Details hinter einem Ausklapper, und ein filterbares Protokoll), und **Analytics bekam vier neue Diagramme** — eine Wochentag × Uhrzeit-Heatmap, eine sortierbare Bohnen-Rangliste, einen Maschinenvergleich und einen Dial-In-Verlauf pro Bohne. Siehe [Analytics](Analytics-de) und [Features](Features-de).

Version 2.2.0 behebt fünf Multi-Machine-Kanten aus den v2.0.0/v2.1.0-Runden. **Der Shot-Sync läuft jetzt tatsächlich für jede registrierte Maschine**, nicht mehr nur für die Standardmaschine — frühere Versionen ließen sich eine zweite Maschine (z. B. GaggiMate) hinzufügen und testen, synchronisierten deren Shots aber nie wirklich, da die Sync-Pipeline zu 100 % Legacy war und nur mit der Standardmaschine sprach. Der **Bibliothek → Profile-Tab** zeigt jetzt die eigenen Gaggiuino-Profile der aktiven Maschine statt immer die der Standardmaschine. **Wartung** (Entkalken/Backflush/Gruppenkopf/Dichtungen) wird jetzt pro Maschine geführt, während Wasserfilter und Mühlenreinigung korrekt globale, geteilte Erinnerungen bleiben. Die Bohnen-/Mühlenlisten der **Kaffee-Bibliothek** werden wieder maschinenübergreifend global angezeigt — der v2.1.0-Filter, der ungenutzte Bohnen/Mühlen auf der aktuellen Maschine ausblendete, leerte die Bibliothek fast vollständig, sobald eine frische Maschine ohne Shots ausgewählt wurde, und wurde deshalb zurückgenommen. Und der Maschinen-Schalter-Dropdown in der Kopfzeile entspricht jetzt dem dunklen Theme der App, statt als schlichtes OS-natives `<select>` zu erscheinen. Die Live-Ansicht bleibt weiterhin auf die Standardmaschine beschränkt (dokumentierte Einschränkung, kein Rückschritt).

Version 2.1.0 brachte eine Shot-Anzahl pro Maschine in **Einstellungen → Maschinen** und lässt die **Kaffee-Bibliothek** jetzt den Maschinen-Schalter in der Kopfzeile respektieren — bei einer ausgewählten Maschine zeigen die Bohnen-/Mühlenlisten nur noch Einträge, die auf dieser Maschine tatsächlich verwendet wurden (eine Bohne/Mühle ohne jede Shot-Historie bleibt immer sichtbar, damit sie beim Filtern nicht einfach verschwindet). **Dieser Filter wurde in v2.2.0 zurückgenommen** — siehe oben.

Version 2.0.1 behob den animierten Shot-Zähler in der Sidebar, der direkt nach dem Update auf v2.0.0 bei "0000" hängen blieb (eine Startup-Race durch den neuen Maschinen-Schalter — der Text daneben zeigte immer die richtige Zahl, nur das Flap-Digit-Widget war betroffen).

Version 2.0.0 brachte **Multi-Machine-Unterstützung**: GLP kann jetzt mehr als eine Espressomaschine aus einer einzigen Add-on-Instanz verwalten, mit einer Maschinen-Registry unter Einstellungen → Maschinen, einem Maschinen-Schalter in der Kopfzeile und maschinenbezogenen Shots-/Analytics-/Bestellungen-Ansichten. Bestehende Einzelmaschinen-Installationen werden automatisch aktualisiert (vor der Migration wird einmalig ein Datenbank-Backup geschrieben). Neben der vollständigen Gaggiuino-Unterstützung gibt es jetzt einen **experimentellen** [GaggiMate](https://github.com/jniebuhr/gaggimate)-Adapter — ein sauber selbst geschriebener Client gegen GaggiMates eigene, öffentliche Protokollbeschreibung (Live-Status + Shot-Historie-Sync; Profile sind nur lesbar; Brühen kann aus GLP heraus nicht gestartet werden, da GaggiMates eigene API dafür keinen Befehl hat). Noch nicht gegen echte GaggiMate-Hardware verifiziert — vor dem produktiven Einsatz selbst gegen GaggiMates offiziellen Desktop-Simulator testen. Siehe [Kompatibilität](Compatibility-de) für den vollständigen Maschinen-Vergleich.

Version 1.121.1 behebt einen **kritischen Bug**: eine interne Hilfsfunktion, die von jeder Bestell-Aktion (Bestellen/Annehmen/Abschließen/Ablehnen) genutzt wurde, hat bei jeder dieser Aktionen die **komplette Bestellhistorie-Tabelle** in der Datenbank gelöscht und nur die letzten 7 Tage zurückgeschrieben — ältere erledigte Bestellungen gingen damit dauerhaft aus der Datenbank verloren, nicht nur aus einer Ansicht. Das ist jetzt behoben (nur noch Upsert, kein Voll-Löschen mehr); **verlorene Daten von vor diesem Fix lassen sich nicht wiederherstellen** — falls du einen älteren `/api/backup`-Export hast, könnte dieser sie noch enthalten. Außerdem behoben: das neue Mühle-Dropdown im Geführten Einwählen war nicht dunkel gestylt, und die „Decline Flow"-Phase im Profil-Vorschlag aus einer Bohne — deren Fix in 1.121.0 sich selbst als falsch herausstellte — entspricht jetzt wieder exakt Max' echtem, hardware-verifiziertem Referenzprofil (`target.start: 0`, kein numerisch fallender Fluss-Zielwert).

Version 1.121.0 behebt zwei Bugs im Bestellwesen: die Alterangabe in der Warteschlange zeigte für ältere Bestellungen dauerhaft rohe Minuten an (jetzt gestaffelt in Minuten/Stunden/Tagen), und die Kunden-Statistik war trotz Beschriftung als Gesamtzahl heimlich auf die letzten 7 Tage gedeckelt. Das Mühle-Feld im Geführten Einwählen ist jetzt ein Dropdown mit den in der Kaffeebibliothek angelegten Mühlen statt Freitext. Der Profil-Vorschlag aus einer Bohne erzeugte in der letzten Phase ("Decline Flow") einen ansteigenden statt abfallenden Fluss-Verlauf (fehlender Startwert) — behoben. Profil-aus-Bohne und der Geführte-Einwählen-Assistent sind in der Doku jetzt deutlich als **⚠ Experimentell / in Arbeit** gekennzeichnet — nutzbar, aber ihre Vorschläge sind ein Ausgangspunkt, keine Garantie.

Version 1.119.0 brachte den **Profil-Dial-In-Assistenten** — Geschwister-Assistent zum Geführten Einwählen (Mahlgrad), stimmt aber ein Maschinenprofil anhand echter Test-Shots ab. Einordnen wie ein Shot geschmeckt hat (ausgewogen/sauer/bitter/wässrig/Channeling) ergibt eine konkrete, fachlich fundierte Phasen-Anpassung pro Runde, die direkt an die Maschine gesendet wird. Live gegen echte Hardware verifiziert.

Version 1.118.2 hat das Aroma-Rad zurück auf "nur die eigenen Aromen der Bohne hervorheben, Rest dimmen" umgestellt — der Immer-volles-Poster-Look aus 1.118.0 war live gesehen doch nicht das Gewünschte. Die verbesserte radiale Beschriftung und der Glow-Rand blieben erhalten, gelten jetzt aber nur für die getroffenen Aromen. Außerdem: der falsche "Absturz" in der Profil-Editor-Vorschau bei einem Druck→Fluss-Phasenwechsel ist behoben (jetzt zwei getrennte Kurven mit Legende), die Bloom-Phase im Bohnen-Vorschlag ist jetzt wirklich adaptiv (stoppt bei Druckabfall, nicht nur nach Timer), und die Ramp-Phase hat jetzt eine Fluss-Obergrenze als Channeling-Schutz — beides anhand echter offizieller Gaggiuino-Community-Profile abgeleitet.

Version 1.118.0 hat das **Aroma-Rad** neu gestaltet, um dem echten SCA/WCR-Poster zu entsprechen: jedes Segment ist jetzt immer voll durchgefärbt und beschriftet (vorher waren nur die eigenen Aromen einer Bohne voll sichtbar, der Rest gedimmt und unbeschriftet), die Aromen der Bohne werden stattdessen per weißem Glow-Rand hervorgehoben. Die Beschriftung im äußeren Ring folgt jetzt radial dem jeweiligen Segment-Speichen (wie beim gedruckten Original), da ein gemeinsamer Ring nicht genug Platz für ~100 gleichzeitige Labels ohne Überlappung bot.

Version 1.117.0 brachte eine große Kaffee-Bibliothek-Runde: ein **Geführtes Einwählen** (Schritt-für-Schritt Mahlgrad → Shot → Auswertung → nächster Mahlgrad mit binäre-Suche-artigen Vorschlägen, über den Einwählen-Tab oder eine Bohnenkarte), einen vollen **Maschinenprofil-Editor** (visueller Phasen-Editor für die eigenen Brühprofile der Gaggiuino, direkt über deren WebSocket-API gesendet, mit Bohnen-basierten Vorschlägen auf Basis einer bewährten Phasen-Struktur), **Mühlen-Mahlscheiben-Verschleiß-Tracking** (Shots/Gramm seit letztem Mahlscheiben-Wechsel, getrennt vom kalenderbasierten Reinigungsplan), und einen Fix für Milchbestand, der beim Zuweisen eines Getränks zu einem Shot stillschweigend nie abgezogen wurde.

Version 1.111.0 hat dem **Aroma-Rad** die echten offiziellen SCA/WCR-Posterfarben verpasst — getroffene Segmente zeigen jetzt ihre echten, handverlesenen Hex-Farben statt prozedural generierter Pastelltöne, und die Labels des äußersten Rings sind passend zu ihrem Segment eingefärbt, ganz wie beim originalen Papp-Poster.

Version 1.110.0 brachte einen manuellen **Aktivieren/Deaktivieren-Toggle** für Bohnen in der Kaffee-Bibliothek (unabhängig vom Bestand — blendet eine Bohne aus der Bestellauswahl aus, ohne sie zu löschen), trennte das botanische **Spezies**-Feld (Arabica/Robusta/Liberica/Blend) vom Freitext-Varietät-Feld, sodass sich beide nicht mehr vermischen, und behob einen Bug, bei dem Länder, deren Umriss den Antimeridian kreuzt (Russlands arktische Inseln, Fidschi), eine störende horizontale Linie über die gesamte **Kaffee-Weltkarte** zogen.

Version 1.109.0 brachte eine **Vollbild-Lightbox** für Shot-Fotos (per Klick öffnen) und zeigt das Shot-Foto jetzt auch als kleinen Avatar auf der **Share-Karte**, verbesserte den generischen Bohnen-Import-Fallback (Rösterei/Preis aus OpenGraph-Tags, Volltext-Scan bei dünnen Produktseiten, Warnung bei möglichen Duplikaten beim Import), und behob einen Bug, bei dem das Maschine-nicht-erreichbar-Banner trotz vollständiger Shot-Historie hängen bleiben konnte.

Version 1.107.0 brachte ein **Chargennummer**-Feld pro Kaffeepackung (Röstereien vergeben eine pro Röstdurchgang, deshalb liegt sie auf der Packung statt auf der Bohne), behob das Problem, dass das Maschine-nicht-erreichbar-Banner bei erfahrenen Nutzern angezeigt wurde, nur weil die Espressomaschine ausgeschaltet war (jetzt zusätzlich an eine leere Shot-Historie geknüpft), und vereinfachte die Länderfärbung der **Kaffee-Weltkarte** von einem Farbverlauf nach Shot-Anzahl zu einer flächigen Präsenzfarbe, mit automatisch ausgeblendeten sich überlappenden Bohnen-Labels.

Version 1.106.0 brachte eine **Beste-Mühle-plus-Mahlgrad-Kombination**-Anzeige pro Bohne in der Kaffee-Bibliothek, ließ **Fotos an Shots anhängen** (Thumbnail in Sidebar und Notizen-Panel), gestaltete die **Kaffee-Weltkarte** neu mit der App-eigenen Amber-Akzentfarbe, automatisch gerahmter Startansicht und sichtbarer Shot-Anzahl-Legende, und gestaltete die **Share-Karte** neu im App-eigenen dunklen Amber-Theme mit eigener Achsenskalierung für Gewicht und Temperatur statt einer gemeinsamen 0–100-Achse.

Version 1.105.0 brachte Erststart-Onboarding mit Demo-Modus (Beispieldatensatz, mit dem sich Shots/Analytics/Aroma-Rad vor dem Anschluss echter Hardware ausprobieren lassen), machte den Bohnen-URL-Import zu einem Provider-Registry mit generischer Fallback-Kette — jeder Shopify-Shop, JSON-LD- oder OpenGraph-Seite lässt sich jetzt importieren, nicht nur die 3 eingebauten deutschen Röstereien — und schränkte `/api/token` so ein, dass der API-Token nicht mehr an jedes Gerät im LAN herausgegeben wird.

Version 1.104.0 hat das mehrrundige Aroma-Rad-Redesign abgeschlossen: nur die tatsächlichen Aromen einer Bohne plus ihre übergeordneten Kategorien werden groß und beschriftet gezeigt, der Rest bleibt ein gedämpfter, unbeschrifteter Streifen — deutlich lesbarer als frühere, komplett beschriftete Versionen. Das Rad-Modal scrollt auf Mobile nicht mehr und ein redundanter Schließen-Button wurde entfernt. 1.104.1/1.104.2 waren Backend-Sicherheitshärtung (keine UI-Änderungen).

Version 1.99.0–1.100.0 haben die Kaffee-Bibliothek abgerundet: Blend-Bohnen (mehrere Herkünfte mit Gewichtung), ein Preis-/Gewichts-Varianten-Picker beim Import, das Aroma-Rad in allen 6 UI-Sprachen sowie Klick-Zoom-Navigation mit Breadcrumb-Pfad. Die vollständige Liste aller Releases steht im [Changelog](https://github.com/mxkissnr/gaggiuino-local-profiler/releases).

## Links

- [GitHub — GLP Add-on](https://github.com/mxkissnr/gaggiuino-local-profiler)
- [GitHub — GLP HA-Integration](https://github.com/mxkissnr/glp-integration)
- [GitHub — GLP Lovelace-Karte](https://github.com/mxkissnr/glp-lovelace-card)
- [GitHub — GLP Order Card](https://github.com/mxkissnr/glp-order-card)
- [Releases & Changelog](https://github.com/mxkissnr/gaggiuino-local-profiler/releases)
- [Issues & Feedback](https://github.com/mxkissnr/gaggiuino-local-profiler/issues)
- [Gaggiuino Projekt](https://gaggiuino.github.io/)
