# Verkehrsschule Oberbaselbiet · Projektbeschreibung für Claude

Diese Datei zuerst lesen, bevor am Projekt gearbeitet wird. Sie erklärt, was die Seite ist, wie sie entstanden ist, was entschieden wurde und warum.

## Wichtigste Regel

**Nichts verändern, ohne es vorher mit Dani (Daniel Muccio) oder Adi (Adrian von Arb) abzusprechen.** Das gilt für Texte, Design, Funktionen, Dateien und Einstellungen, auch für kleine Korrekturen. Zuerst vorschlagen und erklären, was du ändern willst und warum, dann auf ein Ja warten. Die Seite ist mit den Fahrlehrern abgestimmt, viele Details sind bewusst so, wie sie sind.

## Auftrag für Adis Claude: nur das Login (Dani, 8. Dezember 2026)

Die Seite ist fertig und mit den Fahrlehrer/innen abgestimmt. Adi richtet bei der Allware AG nur noch das Login der Verwaltung ein: `benutzer.php` und `konfig.php` auf dem Server, Schreibrecht auf `daten/`, Login testen, danach `passwort.php` löschen. Logins für Dominic Imhof, Roger Schreiber und Christian Wüthrich. Anmeldungen gehen an anmeldung@verkehrsschule-oberbaselbiet.ch, mit Weiterleitung an Dominic, Christian und Roger Schreiber.

- **Nur das Login anfassen.** Nichts verbessern, nichts aufräumen, nichts umbauen, keine Texte, kein Design, keine anderen Dateien. Auch keine kleinen Korrekturen.
- **Wenn dir etwas auffällt, das nicht stimmt:** nicht selbst ändern, sondern Adi melden. Adi gibt es an Dani weiter, Dani entscheidet.
- Muss für das Login doch etwas ausserhalb von `verwaltung/` geändert werden, zuerst Adi fragen und auf ein Ja von Dani warten.
- **Eingang zum Login ist entschieden** (Dani, 8. Dezember 2026, Variante 3): nicht mehr im Menü, nur noch dezent in der Fusszeile aller vier Seiten («Login für Fahrlehrer/innen»), und zusätzlich über `/login` (Ordner `login/` leitet auf `verwaltung/` weiter). Nichts daran ändern, den Ordner `verwaltung/` nicht umbenennen. Nach dem Einrichten testen, ob `/login` auf dem Server der Allware zur Verwaltung führt.
- Zugangsdaten der Allware (FTP, Kundenpanel) hat Adi von Dani. Passwörter nie ins Repository, das Repository ist öffentlich.

## Worum es geht

Gemeinsame Webseite von acht Fahrlehrerinnen und Fahrlehrern (auf der Seite «Fahrlehrer/innen») aus dem Oberbaselbiet. Sie bieten zusammen den Verkehrskundeunterricht (VKU), den Nothelferkurs und Theorie an, führen ihre Fahrschulen aber selbstständig. Auf der Seite wählt man ein Lokal, sucht sich einen Termin aus und meldet sich online an.

Die acht: Rahel Schaffner, Ken Klauser, Dominic Imhof, Georg Schweingruber, Christian Wüthrich, Roger Schreiber, Thomas Stuck, Cornelia Zumbrunn (Fahrschule Zumbrunn, https://www.fahrschule-zumbrunn.ch/, info@fahrschule-zumbrunn.ch). Thomas Egenter (Egis Fahrschuel) ist seit 24. November 2026 nicht mehr dabei und überall entfernt; seit 8. Dezember 2026 auch aus dem Logo.

- Name: **Verkehrsschule Oberbaselbiet.** Früher hiess der Entwurf „VKU Oberbaselbiet“. Geändert, weil die Fahrlehrer auch Theorie anbieten, nicht nur VKU. Überall so schreiben.
- Vorschau: https://avadam26.github.io/vku-entwurf/ (der Name des Repositorys bleibt vorerst „vku-entwurf“).
- Status: **Entwurf**, zu rund 95 % fertig. Für Suchmaschinen gesperrt (`robots.txt` und `noindex`), oben ein blauer Entwurfs-Hinweis. Beides erst beim echten Start entfernen.

## Wie die Seite entstanden ist

- Gebaut von Dani zusammen mit Claude, ab Oktober 2026. Konzept und Umsetzung AVADAM.
- Zuerst als klickbarer Entwurf direkt bei Claude, danach als eigenständige Version in reinem HTML auf GitHub (anfangs in Danis privatem Konto, dann in die Organisation AVADAM26 verschoben).
- Alle Inhalte kommen von Dani oder den Fahrlehrern. Kurzportraits wurden aus ihren eigenen Texten auf höchstens fünf Sätze gekürzt.

## Aufbau

```
index.html        Startseite: Kurse, Lokale, Fahrlehrer, Anmeldung, FAQ
neu-ab-2027.html  Unterseite «Der Weg zum Führerausweis» (bis 10.11.2026 «Neu ab 2027», bis 24.11.2026 «…Führerschein»; überall «Führerausweis», Dani), Reiter ganz links im Menü; Dateiname bleibt
impressum.html    Impressum
datenschutz.html  Datenschutzerklärung
app.js            Hell/Dunkel, Klappmenü, lädt daten/*.json und baut Lokale, Termine, Fahrlehrer, Preise; Formular, Auto nach oben
daten/            Inhalte, die oft ändern, als JSON (siehe «Datendateien und Verwaltung»)
  lokale.json       Lokale mit Adresse, Hinweis, Foto
  kurse.json        Kurse (VKU, Nothelfer) mit Preis
  termine.json      Kurstermine: Lokal, Kurs, Tage, Zeit, ausgebucht
  fahrlehrer.json   Fahrlehrer mit Fahrschule, Kurzportrait, Link, Foto, Bildausschnitt
verwaltung/       Mini-CMS für die Fahrlehrer (Login, bearbeitet termine, lokale, kurse) und Versand der Anmeldungen
  index.html        Oberfläche, gleiches Design wie die Seite
  verwaltung.js     Logik der Oberfläche
  api.php           Login und Speichern (PHP, läuft beim Hosting bei der Allware AG, nicht auf GitHub Pages)
  anmeldung.php     nimmt das Anmeldeformular entgegen und verschickt es per E-Mail
  passwort.php      Hilfsseite zum Erzeugen eines Passwort-Hashs, nach dem Einrichten löschen
  benutzer.beispiel.php, konfig.beispiel.php   Vorlagen; die echten Dateien liegen nur auf dem Server
schriften/        Hanken Grotesk (Text) und die Titelschriften Montserrat (700, 800) als WOFF2 plus schriften.css, lokal statt von Google
bilder/           Fotos der Fahrlehrer, Platzhalter, AVADAM Logo
LOGBUCH.md        Sitzungs-Log: was wann geändert wurde, mit Commits
robots.txt        sperrt im Entwurf alles
.gitignore        hält benutzer.php, konfig.php und daten/sicherung/ aus dem Repository
```

Reines HTML, CSS und JavaScript, kein Build-Schritt. Änderungen an Texten und Design direkt in den Dateien, Änderungen an Terminen, Lokalen und Preisen über die Verwaltung oder direkt in `daten/*.json`, Fahrlehrer-Portraits nur direkt in `daten/fahrlehrer.json`.

## Datendateien und Verwaltung

Entschieden am 2. November 2026 (Adi), gebaut mit Claude, vor dem Call mit den Fahrlehrern.

- **Warum:** Termine, Preise, Adressen und Portraits ändern oft. Vorher standen die Termine dreimal im HTML, jede Änderung war Handarbeit in drei Karten. Jetzt gibt es eine Stelle pro Inhalt, und die Fahrlehrer können sie selbst pflegen.
- **Wie die Seite rendert:** `app.js` lädt die vier JSON-Dateien und baut daraus die Lokal-Karten mit Terminen, die Fahrlehrer-Karten, die Zahlen oben («9 Fahrlehrer · 3 Lokale», «Neun Fahrlehrer») und die Preise. Die statischen Stücke im HTML (Hero, Kurskarten, FAQ, Formular) bleiben HTML.
- **Termine:** Ein Termin hat Lokal, Kurs, eine Liste von Kurstagen (ISO-Datum) und eine Zeit. Die Seite macht daraus die bekannte Zeile: vier Tage am Stück «Mo 26.10. – Do 29.10., 18:30–20:30», zwei Tage «Fr 06.11. + Sa 07.11.», Tage mit Lücken «Di 06.10. – Do 15.10., Di + Do 19:00–21:00». Vergangene Termine (letzter Tag vor heute) blendet die Seite von selbst aus, pro Lokal und Kurs erscheinen die nächsten drei. `ausgebucht: true` zeigt «Ausgebucht» statt «Anmelden». Die Beispieltermine haben Jahreszahlen bekommen (Oktober bis Dezember 2026, Januar 2027); die vom Oktober sind darum heute schon unsichtbar.
- **Verwaltung (`verwaltung/`):** Reiter Termine, Lokale, Preise. Die Fahrlehrer-Portraits (`daten/fahrlehrer.json`) sind bewusst nicht in der Verwaltung (Adi, 2. November 2026): Texte, Fotos und Reihenfolge pflegt AVADAM, damit die Karten einheitlich bleiben; der Server nimmt für diese Datei kein Speichern über `api.php` an. Jeder Fahrlehrer hat ein eigenes Login, alle dürfen alles bearbeiten (Entscheid der Fahrlehrer, siehe «Logins»). Speichern schreibt die JSON-Datei, legt vorher eine Sicherungskopie in `daten/sicherung/` an (die letzten 30 pro Datei) und schreibt ins Protokoll, wer wann gespeichert hat. Was gespeichert ist, steht sofort auf der Seite, ohne Deploy.
- **Ohne PHP, zum Beispiel auf GitHub Pages:** Die Seite selbst läuft vollständig (JSON wird statisch geladen). Die Verwaltung öffnet sich im **Vorschau-Modus** mit gelbem Hinweis: alles lässt sich anfassen, «Speichern» lädt die geänderte JSON-Datei herunter, statt sie zu schreiben. Damit lässt sich die Verwaltung auf der Vorschau zeigen. Das Formular zeigt dann wie bisher nur die Dankes-Meldung.
- **Beim Hosting (Allware AG) einrichten:** `verwaltung/benutzer.beispiel.php` nach `benutzer.php` kopieren und pro Fahrlehrer Benutzername und Passwort-Hash eintragen (Hash über `verwaltung/passwort.php` erzeugen, diese Seite danach löschen). `konfig.beispiel.php` nach `konfig.php` kopieren: Empfängeradresse für Anmeldungen, Absender, Text der Bestätigung. Der Webserver muss in `daten/` schreiben dürfen. Beide echten Dateien bleiben auf dem Server und kommen nie ins Repository.
- **Anmeldeformular:** prüft Pflichtfelder und die Datenschutz-Checkbox im Browser und meldet, was fehlt. Mit PHP schickt es die Anmeldung als E-Mail an die Fahrlehrer (Reply-To ist die Adresse der angemeldeten Person) und eine Bestätigung an die Person. Neu gibt es dafür ein Feld **E-Mail** (Entscheid Adi, 2. November 2026); die Datenschutzerklärung führt die E-Mail-Adresse auf.
- **Plätze und Belegung** (Adi, 2. November 2026): Pro Termin kann in der Verwaltung eine Maximalzahl «Plätze» stehen (leer = unbegrenzt) und ein Zähler «Belegt». Bei jeder Anmeldung über das Formular erhöht `anmeldung.php` den Zähler um eins, mit Dateisperre, damit zwei gleichzeitige Anmeldungen nicht beide durchkommen; ist der Termin voll, lehnt der Server ab (Antwort 409) und die Seite lädt die Termine neu. Schlägt der Mailversand fehl, wird der Platz wieder freigegeben. Die Seite zeigt «Noch X Plätze» immer, sobald ein Maximum gesetzt ist, damit auch zwei Leute, die zusammen kommen wollen, früh sehen, ob es für beide reicht (Adi, 2. November 2026). Davor ein kleiner Ampelpunkt: grün ab vier freien Plätzen, gelb (Seitengelb) bei zwei und drei, rot bei einem Platz mit roter Schrift. «Ausgebucht» bei null, grau statt Knopf. Variante B aus zwei gezeigten, A wäre grau ohne Punkt gewesen. Die Checkbox «Ausgebucht» bleibt als Handbremse. Nach einer Abmeldung senken die Fahrlehrer «Belegt» von Hand. Bewusst kein «Beliebt»-Icon und keine Warteliste: Knappheit nur zeigen, wenn sie echt ist, und keine Teilnehmerdaten auf dem Server.
- **Nicht erfinden gilt auch hier:** In `daten/` stehen nur Inhalte aus dem bisherigen HTML oder von den Fahrlehrer/innen. Preise seit dem Call vom 2. November 2026 gesetzt, die Adresse Liestal ist seit dem 7. November 2026 eingetragen (Dani). Ausnahme zu Demo-Zwecken (Adi, 2. November 2026): Einige Beispieltermine haben erfundene Werte für Plätze und Belegt, damit man im Call sieht, wie «Noch X Plätze» und «Ausgebucht» aussehen. Beim Einpflegen echter Termine zurücksetzen.

## Design und warum

- **Vorbilder:** Apple, Tesla, Gucci, National Geographic, Mailchimp. Daraus: viel Weissraum und grosse Schrift (Apple, Tesla), später grosse, starke Fotos (National Geographic). Nur als Stil angelehnt, nichts davon kopiert. Ursprünglich mit Serifenschrift für Titel und Gelb als Akzent, beides auf Wunsch der Fahrlehrer/innen am 2. November 2026 geändert (siehe unten).
- **Akzentfarbe Blau** `#0055A4` mit weisser Schrift (im Dunkelmodus `#2F6BC8`), angelehnt an das Blau der Plakette am Fahrschulauto. Wunsch der Fahrlehrer/innen im Call vom 2. November 2026, vorher Gelb `#F2B807`. Der genaue Farbton ist geschätzt, sobald ein Foto der Plakette da ist, abgleichen. Blau sind: Entwurfs-Hinweis, beim Kasten «Neu ab 1. Januar 2027» das Etikett oben (blau mit weisser Schrift; der Kasten selbst weiss mit blauem Rand, Dani, 2. November 2026), «Anmelden» bei den Terminen beim Darüberfahren und alle ausgefüllten Knöpfe auf der Seite und in der Verwaltung («Termine ansehen», «Mehr Informationen», «Zu den Terminen», «Verbindlich anmelden» usw.; einheitlich blau seit 7. November 2026, Adi, vorher teils schwarz). Umrandete Knöpfe («Unsere Fahrlehrer/innen», «Dunkel») bleiben ohne Füllung. Ausnahme: Der gelbe Ampelpunkt bei «Noch 2/3 Plätze» bleibt gelb (`--gelb`), weil die Ampel Grün, Gelb, Rot braucht.
- **Schriften:** Keine Serifen (Wunsch der Fahrlehrer/innen, 2. November 2026). Aus drei gezeigten Schriften (Montserrat, Archivo, Space Grotesk) haben die Fahrlehrer/innen am 18. November 2026 **Montserrat** gewählt (Dani, 24. November 2026). Alle Titel in Montserrat: Haupttitel 800 (`.t-haupt`), alle anderen 700 (`.serif`, `.t-kurs`, `.t-lokale`; die Klassennamen sind historisch). Archivo und Space Grotesk sind gelöscht. Text bleibt Hanken Grotesk.
- **Neutral, keine Kantonsfarben.** Das BL-Rot wirkt amtlich (man könnte die Seite für eine Seite vom Kanton oder Strassenverkehrsamt halten), und Rot steht im Verkehr für Stopp. Das Wappen und das Logo des Kantons sind als Marke geschützt und dürfen nicht verwendet werden. Den regionalen Bezug holen wir über Fotos und Sprache.
- **Hell/Dunkel-Modus** gehört bei allen AVADAM-Seiten dazu. Die Wahl wird gespeichert, ohne gespeicherte Wahl startet die Seite hell. Schalter als rundes Signet statt Text (Dani, 8. Dezember 2026): Mond im hellen Modus, Sonne im dunklen, auf allen vier Seiten und in der Verwaltung (`themeIcon()` in `app.js` und `verwaltung.js`). Die Skripte sind mit `?v=JJJJMMTT` eingebunden; nach jeder Änderung an `app.js` oder `verwaltung.js` die Nummer in allen HTML-Dateien hochzählen, sonst nehmen Browser die alte Datei aus dem Zwischenspeicher.
- **Back-to-Top-Auto** (unten rechts, erscheint beim Scrollen). Das ist Danis Markenzeichen, nicht ändern. Weiss mit rotem Streifen: erinnert an die Baselbieter Farben, ohne das geschützte Wappen. Beim Antippen drehen zuerst die Reifen mit Rauch durch, dann fährt es hoch. Das soll verspielt wirken und einen kleinen Bruch zur ruhigen Seite geben. Wer auf dem Gerät „Bewegung reduzieren“ eingeschaltet hat, bekommt bewusst keinen Rauch und kein Rütteln, das Auto fährt dann direkt.
- **Logo rechts vom Titel** (Wunsch der Fahrlehrer/innen, 10. November 2026, statt der Platzhalter-Illustration; oben links im Kopf wäre es zu klein): `bilder/logo-verkehrsschule.webp` aus dem PDF der Fahrlehrer/innen, auf einer weissen Karte (auch im Dunkelmodus, weil das Logo dunkle Schrift hat). Über jedem Fahrschul-Logo liegt ein unsichtbarer Knopf (`.spot`, Position in Prozent); beim Darüberfahren oder Antippen erscheint das runde Foto mit Namen. Seit 8. Dezember 2026 das neue Logo mit allen acht Fahrschulen (ohne Egis), 1600 × 1357 px, acht Knöpfe neu gesetzt. Kommt wieder ein neues Logo, Seitenverhältnis in `.logo-bild` und alle Knöpfe anpassen. Die alte Illustration `bilder/platzhalter-lokal.svg` bleibt im Ordner. Wohin das geplante Gruppenfoto kommt, ist offen.
- **«Der Weg zum Führerausweis» in 7 Schritten** (Wunsch der Fahrlehrer/innen, 24. November 2026: nur Text war zu schwer verständlich, Zielgruppe mehrsprachig): bildlicher Ablauf, angelehnt an verkehrsschule-schwyz.ch/vku-schwyz, aber im eigenen Stil (Blau statt Rot, eigene Symbole als Inline-SVG, Montserrat-Nummern). Pro Schritt Nummer, Karte mit Symbol und Text, rechts das Ergebnis in Hellblau; Schritt 7 hervorgehoben. Auf dem Handy rutscht das Ergebnis unter die Karte. Texte aus der FAQ «Wie läuft der Weg zum Führerausweis ab?». Nothelferkurs und VKU verlinken auf die Terminübersicht (`index.html#lokale`; Nothelfer gibt es im Lokal oder bei den Samaritern, darum kein Link nach aussen, Dani 24. November 2026), VKU mit Etikett «in einem unserer 3 Lokale», WAB-Kurs (öffnet in neuem Tab) mit Link auf VZV Art. 27a ff. (Fedlex). Darunter die sechs Karten als «Gut zu wissen zum VKU», ohne Nummern. Bewusst weggelassen: Link aufs Gesuchsformular BL und «per Brief oder SMS» (nicht bestätigt).
- **Blocksatz ab 768 px** (Wunsch Christian Wüthrich, Entscheid Dani 16. Dezember 2026): Fliesstext (`p`, `li`, `dd` ausserhalb von Kopf, Fuss, Menü und Formular) im Blocksatz mit Silbentrennung, auf allen vier Seiten. Auf dem Handy bleibt er linksbündig, weil die schmalen Zeilen sonst Löcher bekommen. Ob es so bleibt, entscheiden die Fahrlehrer/innen; zum Vergleichen gibt es `blocksatz-test.html` (nicht verlinkt, kommt nicht auf den Server).
- **Handy:** Menü als Klappmenü (Knopf „Menü“). Auf dem Desktop bleibt das Menü ausgeschrieben. Auf Wunsch der Fahrlehrer.
- **Lokal-Karten auf einer Ebene** (Adi, 2. November 2026): Die drei Karten teilen sich ein Zeilenraster (CSS Subgrid): Foto, Kopf mit Ort und Adresse, dann pro Kurs ein Block. Jede Zeile ist in allen Karten gleich hoch, darum stehen «VKU» und «Nothelfer» überall auf derselben Höhe, auch wenn eine Karte mehr Adresszeilen oder Termine hat. «Route planen» sitzt am unteren Rand des Kopf-Bereichs, darum liegen auch die drei Links auf einer Linie. Ohne Subgrid-Unterstützung fällt die Karte auf die alte Spaltenform zurück.

## Inhalte und Entscheide

- **Lose Gemeinschaft:** Jeder führt seine Fahrschule selbstständig, so steht es auch im Impressum. Keine gemeinsame Firma.
- **Reihenfolge der Fahrlehrer/innen:** zufällig, bei jedem Seitenaufruf neu gemischt (`mischen()` in `app.js`), damit nicht immer dieselben oben stehen. Wunsch der Fahrlehrer/innen, 2. November 2026. Ersetzt die frühere Regel «Rahel immer zuerst». In `daten/fahrlehrer.json` steht Rahel weiterhin zuerst, das hat keine Wirkung mehr auf die Seite.
- **Schreibweise:** «Fahrlehrer/innen» auf der Seite (Wunsch der Fahrlehrer/innen). Im Fliesstext von Impressum und Datenschutz bleibt «Fahrlehrerinnen und Fahrlehrer».
- **Kurzportraits:** höchstens fünf Sätze, per Du, im Ton der jeweiligen Person. Private Details wie Geburtsdatum oder Namen von Familienmitgliedern bewusst weggelassen. Alle sollen die gleichen vier Fragen beantworten, damit die Karten einheitlich wirken: Was ist dir beim Unterrichten wichtig? Mit welchem Auto, Schaltung oder Automat, welche Kategorien? In welcher Region? Etwas Persönliches.
- **Links:** Jede Karte verlinkt auf die eigene Webseite des Fahrlehrers. Rahel hat noch keine, darum vorläufig ihre Facebook-Seite. Ihre eigene Seite baut AVADAM.
- **Kontakt:** Keine eigene Kontaktadresse auf der Startseite. Wer Fragen hat, meldet sich direkt bei einem Fahrlehrer über dessen Webseite. Unter der FAQ führt „Noch Fragen?“ deshalb zu den Fahrlehrern.
- **Lokale:** Gelterkinden, Schulgasse 3, Nähe Dorfplatz, direkt neben Schaub-Wohndesign. Oberdorf, Hauptstrasse 72, 4436 Oberdorf. Liestal, Sichternstrasse 7, 4410 Liestal (von Dani, 7. November 2026). Pro Lokal „Route planen“ mit Google Maps zur Adresse; ohne Adresse führt der Link auf die Kartensuche nach dem Ort, damit alle Karten gleich aussehen (Adi, 2. November 2026).
- **Kurskarten** (Dokument «Änderungen Homepage» der Fahrlehrer/innen, eingebaut 7. November 2026, Dani): VKU und Nothelfer mit den Texten aus dem Dokument. Beim Nothelfer zwei Zeilen zum Aufklappen, «Die Kerninhalte» und «Wichtigste Fakten» (mit Blended Learning), und darunter der Knopf «Anmeldung bei den Samaritern Basel» auf https://www.samariter-basel.ch/de/nothilfekurs-blended-learning. Bewusst angepasst: «Nothelferkurs» statt «Nothilfekurs» wie überall auf der Seite, Blended-Learning-Text per Du statt per Sie. Der Preis in «Wichtigste Fakten» kommt wie oben aus `daten/kurse.json`.
- **Termine:** pro Lokal und Kurs die nächsten drei Termine, aus `daten/termine.json`, vergangene fallen automatisch weg. Klick auf „Anmelden“ übernimmt den Termin ins Formular. Im Formular „Zu den Terminen“, solange nichts gewählt ist, danach „Ändern“.
- **Anmeldeformular:** Vorname, Name, Adresse, FABER-PIN mit Hinweis „Die PIN, die du vom Strassenverkehrsamt bekommen hast“ und daneben **Geburtsdatum** (halbe Breite nebeneinander, Wunsch der Fahrlehrer/innen, 2. November 2026; Datumsfeld, in der E-Mail als TT.MM.JJJJ, auch in `anmeldung.php` und in der Datenschutzerklärung), E-Mail (seit 2. November 2026, für die Bestätigung), Telefon, Einverständnis zum Datenschutz. Unsichtbares Spamschutz-Feld. Pflichtfelder werden geprüft.
- **Logins:** Neu (Call vom 2. November 2026): **Zwei Fahrlehrer/innen bekommen Zugriff und übernehmen die Verwaltung.** Wie genau, klärt Dani mit Adi; bis dahin technisch unverändert. Früher geplant: Jeder Fahrlehrer bekommt ein eigenes Login, alle dürfen alle Kurstermine bearbeiten. Umgesetzt in `verwaltung/` (siehe «Datendateien und Verwaltung»). Seit 8. Dezember 2026 (Dani) nur noch über den Link «Login für Fahrlehrer/innen» in der Fusszeile aller vier Seiten und über die Adresse `/login` (Weiterleitung in `login/index.html`). Der Menüpunkt im Kopf und im Klappmenü ist weg; er war nur für den Call vom 2. November 2026 da.
- **Footer** (Dani, 8. Dezember 2026): links das Logo der Verkehrsschule ohne Effekt (`bilder/logo-verkehrsschule-fuss.webp`, weisse Flächen transparent; im Dunkelmodus auf weissem Grund), linke Kante bündig mit dem Schriftzug im Kopf. Rechts rechtsbündig: oben Impressum, Datenschutz, Login, darunter © und dezent „Webseite erstellt von“ mit AVADAM Logo, verlinkt auf https://avadam26.github.io/avadam/. Im Impressum „Konzept und Umsetzung: AVADAM, Human + Technology. Together.“ Die Firma heisst AVADAM, in Texten ohne Bindestrich.

## Texte aus Sicht 2027

Die Seite geht im Januar 2027 live. Darum stehen alle Texte so, als wären wir schon im Jahr 2027: keine Regeln «bis Ende 2026», kein «ab 2027 neu», keine alten Zahlen wie «von 50 auf 55 Fragen» (Dani, 10. November 2026). Copyright im Footer «© 2027». Bei neuen Texten genauso schreiben.

## Datenschutz

- Nach Schweizer Datenschutzgesetz (DSG), in einfacher Sprache und per Du.
- Anmeldedaten werden bis zum Kurs und danach 30 Tage aufbewahrt, dann automatisch gelöscht.
- Keine Besucherstatistik, keine Werbe- oder Analyse-Cookies.
- Server-Logdaten nur so lange wie nötig. Konkrete Dauer beim Hosting klären und möglichst kurz einstellen.
- Die Schriften liegen seit dem 2. November 2026 lokal in `schriften/` (alle SIL Open Font License, Hanken als variable Schrift für 400 bis 700). Kein Aufruf mehr an Google, auf keiner der vier Seiten. Die Pfade in `schriften.css` sind relativ zur CSS-Datei (`url(datei.woff2)`), nicht `url(schriften/…)`, sonst lädt der Browser die Schriften nicht.
- **Wer sieht die Daten** (Dani, 11. November 2026): Anmeldungen kommen per E-Mail bei den Fahrlehrer/innen an, welche die Kurse verwalten, und werden an die anderen weitergegeben, soweit nötig. Bewusst ohne Namen und ohne Kanal (die Fahrlehrer/innen tauschen sich in einem Gruppenchat aus). Darum heisst es auch «Die Webseite und das Anmeldeformular laufen auf Servern in der Schweiz», nicht «Alle Daten liegen in der Schweiz». Verantwortlich im Sinn des DSG sind die Fahrlehrer/innen, die Allware AG speichert in ihrem Auftrag.
- Kontakt im Impressum und Datenschutz (Dani, 16. Dezember 2026): «Verkehrsschule Oberbaselbiet, vertreten durch Dominic Imhof, Schulgasse 3, 4460 Gelterkinden». E-Mail und Telefon noch Platzhalter.

## Noch offen

- Kopf (Dani, 16. November und 8. Dezember 2026): kein Logo-Platzhalter. Der Schriftzug «Verkehrsschule Oberbaselbiet» (`#kopf-name`, Montserrat 800) erscheint links im Kopf erst, wenn der grosse Titel (erstes h1) beim Scrollen aus dem Bild ist, damit man immer weiss, wo man ist. Auf allen vier Seiten, Steuerung in `app.js`. Das Logo steht rechts vom Titel (siehe «Logo rechts vom Titel»). Weitere Punkte besprechen die Fahrlehrer/innen am 18. November 2026.
- Gruppenfoto aller acht statt der Platzhalter-Illustration. Vorschlag: gemeinsamer Fototermin mit Adi.
- Kurzportraits der Fahrlehrer (teils „[Kurzportrait folgt]“). Fehlend: Georg Schweingruber, Thomas Stuck. Eingebaut wird, was bis 2. Januar 2027 kommt; am 3. Januar 2027 gibt Dani das Projekt ab (Dani, 16. Dezember 2026). Ob AVADAM die ersten echten Termine einträgt oder die Fahrlehrer/innen selbst, klärt Dani ab.
- Fotos von Rahel Schaffner und Cornelia Zumbrunn: Bis jetzt gibt es von beiden nur ein Bild ihres Fahrschulautos, das steht vorläufig auf ihrer Karte.
- Kontaktangaben im Impressum (Platzhalter in eckigen Klammern).
- Echte Kursdaten statt Beispielterminen.
- **Preise:** VKU CHF 190.00 ohne Zusatz (seit 24. November 2026, vorher 200.00 inklusive Lernmaterial), Nothelfer CHF 150.00 inklusive Ausweis. Preis in `daten/kurse.json`, der Zusatz «inklusive Ausweis» steht fest im HTML unter dem Preis.
- Die Fahrlehrer/innen liefern noch: Logo, Texte für die Kurzportraits.
- Farbton der Plakette abgleichen (siehe «Akzentfarbe Blau»).
- Ob Theorie als eigener Kurs mit Terminen auf die Seite kommt.
- Hinweis „Neu ab 1. Januar 2027“ (VKU vor der Theorieprüfung) steht über den Kurskarten, verlinkt aufs ASTRA. Zweite Quelle seit 15. Dezember 2026 die Seite der MFK Basel-Landschaft «Gesetzesänderungen ab 1. Januar 2027» statt Kanton St. Gallen (Dani). Die FAQ sind auf die neue Regel angepasst (bis Ende 2026 alt, ab 2027 neu), offene Punkte als Platzhalter. VKU ab 2027 frühestens sechs Monate vor dem Mindestalter für den Lernfahrausweis (Quellen: L-drive, Berner Fahrschule). VKU-Bescheinigung seit 1. Januar 2021 unbeschränkt gültig (ASTRA-Weisungen vom 24.09.2020, Ziffer 3.3). Die MFK BL schreibt auf ihrer Seite noch von 2 Jahren, das ist veraltet. Nothelfer-Bescheinigung 6 Jahre gültig. Die MFP beider Basel bestätigt in ihren Unterlagen ebenfalls: VKU ab 01.01.2021 unbeschränkt gültig. FABER-PIN gibt es mit dem Lernfahrgesuch; ab 2027 werden Nothelfer und Sehtest damit digital erfasst (Quelle: Verkehrsamt Schwyz).
- Anmeldeformular verschickt erst auf einem Server mit PHP (`verwaltung/anmeldung.php` plus `konfig.php`). Auf GitHub Pages bleibt es bei der Dankes-Meldung.
- Verwaltung auf dem Hosting einrichten: `benutzer.php` mit den Logins der Fahrlehrer, `konfig.php` mit Empfängeradresse, Schreibrecht auf `daten/`. Danach `passwort.php` löschen.
- Wenn Suchmaschinen die Termine lesen sollen: Lokale und Fahrlehrer werden erst im Browser aus JSON gebaut. Google rendert JavaScript, für Bing und KI-Suchen beim Start prüfen, ob eine serverseitige Ausgabe nötig ist.
- **Hosting und Domain: Allware AG** (Entscheid, Dani 2. November 2026, statt Hostpoint). Die Allware AG hostet die Seite, verwaltet die Domain und schickt einmal pro Jahr eine Rechnung für Domain und Hosting. Alle Server der Allware AG stehen in Trimbach SO, damit stimmt «Alle Daten liegen auf Servern in der Schweiz» in der Datenschutzerklärung. Antwort Allware (Roger, 1. Dezember 2026): Paket Business, PHP 8.5, Mailversand aus PHP ja, Schreibrecht aus PHP ja, SSL/HTTPS ja, tägliche Sicherung ja, 25 E-Mail-Postfächer, 5 MySQL-Datenbanken, 5 FTP-Konten, 5 GB Speicher, Server-Logs 10 Tage. Laut Preisliste CHF 8.90 pro Monat und einmalig SFR 96.-- für die Aufschaltung (beides mit Dani klären, weil im Angebot CHF 124.60 pro Jahr steht). PHP-Sessions fürs Login nicht ausdrücklich gefragt, nach dem Einrichten testen. **Antwort Dominic Imhof (3. Dezember 2026):** Rechnungsadresse der Allware AG, Domain-Inhaber und Adresse für AVADAMs Rechnung sind alle «Verkehrsschule Oberbaselbiet, Schulgasse 3, 4460 Gelterkinden». Okay zum Start gegeben: Seite zur Allware AG umziehen, Logins für Dominic Imhof, Roger Schreiber und Christian Wüthrich einrichten. AVADAM verrechnet 50 % jetzt, 50 % nach den Fotos (20.12.2026) und sauberem Livebetrieb, dann Übergabe aller Rechte und Zugänge. Aufteilung (Dani, 3. Dezember 2026): Roger (Allware) bereitet Hosting und Domain vor, Adi richtet das Login ein, Dani schickt die AVADAM-Rechnung (50 %), die Allware AG schickt ihre Rechnung. **Kein Supportvertrag:** Die Fahrlehrer/innen unterhalten die Seite selbst. Kosten: Hosting Dezember 2026 Fr. 8.90, 2027 Fr. 106.80, Domain Fr. 14.00 pro Jahr, November übernimmt Dani.
- Domain-Name: Vorschlag der Fahrlehrer/innen verkehrsschule-oberbaselbiet.ch (Rückmeldung im Aufgaben-Dokument), noch nicht von allen bestätigt. „vku-…“ fällt weg, weil sie mehr als VKU anbieten.
- Antworten aus dem Aufgaben-Dokument (Dani, 10. November 2026): Bezahlen bar oder TWINT, Bestätigung per E-Mail, Abmeldung bis 72 Stunden vor dem Kurs kostenlos, danach voller Betrag (noch in Abklärung, steht aber schon in der FAQ). Pro Kurs mindestens 3, höchstens 12 Teilnehmende, voll mit Ampel (beim Einpflegen echter Termine «Plätze» auf 12 setzen). Anmeldungen gehen an die Personen mit Login, sie geben sie im Gruppenchat frei. Drei Termine pro Lokal und Kurs reichen. Fotos der Lokale ja, sobald sie beschriftet sind. Namen von Verantwortlichen (Kontakt Impressum, Betreuung, Logins) erst auf die Seite, wenn alle acht zugestimmt haben.
- Idee für später (Dani, 24. November 2026): Fragezeichen beim Feld FABER-PIN mit einem gezeichneten Muster, wo die Nummer steht (wie bei verkehrsschule-schwyz.ch). Zurückgestellt, weil es das Schreiben des Strassenverkehrsamts nach neuem Ablauf 2027 noch nicht gibt. Sobald es da ist: geschwärztes Foto und Format der Nummer holen, schlichtes Muster zeichnen (kein Nachbau eines amtlichen Dokuments, keine echten Personendaten).
- Beim Start: Entwurfs-Hinweis, `noindex` und Sperre in `robots.txt` entfernen, Sitemap und Meta-Daten ergänzen, Seite mit Google PageSpeed Insights prüfen und auf Tempo optimieren.

## Regeln

- **Nichts ohne Absprache verändern** (siehe ganz oben).
- **Nichts erfinden.** Keine Termine, Preise, Namen oder Angaben, die nicht von Dani, Adi oder den Fahrlehrern kommen. Fehlendes als Platzhalter in eckigen Klammern markieren.
- **Schreibstil:** Schweizer Schreibweise, immer „ss“, nie „ß“. Per Du, freundlich, direkt, einfache Sätze, kein Werbe-Deutsch.
- Jede Änderung auf dem Handy und am Computer, hell und dunkel prüfen. Nichts darf seitlich überstehen.
- Vor dem Arbeiten `git pull`, kleine Commits mit deutscher Beschreibung.
- Nach Änderungen an `app.js` oder `verwaltung/verwaltung.js` die Seite lokal prüfen: `php -S 127.0.0.1:8081` im Projektordner, dann `/` und `/verwaltung/` im Browser (mit `benutzer.php` zum Testen), oder `python3 -m http.server` für den Vorschau-Modus ohne PHP.
- **Commits immer im Namen der Person, die gerade arbeitet**, nie nur als „claude“. Nur so erscheint sie auf GitHub bei den Contributors. Vor dem ersten Commit `git config user.name` und `git config user.email` im Repo entsprechend setzen. Ist unklar, wer arbeitet, kurz fragen.
  - Dani: `scotlandbydan` mit der Noreply-Adresse `317312833+dmuccios24-oss@users.noreply.github.com`, nie mit seiner Gmail-Adresse. Sonst blockt GitHub den Push.
  - Adi: `f5yct67kcv-source` mit der Noreply-Adresse `284693819+f5yct67kcv-source@users.noreply.github.com`, nicht mit seiner Apple-Relay-Adresse.
  - Gilt in allen Projekten.
- **Arbeit am Ende jeder Sitzung in `main` zurückführen.** Cloud-Sitzungen (claude.ai/code, Handy, Desktop „Cloud“) arbeiten auf einem eigenen Zweig `claude/…`. Bevor die Sitzung endet: `git pull origin main`, Konflikte lösen, dann in `main` übernehmen und hochladen. Sonst bleibt die Arbeit liegen und kommt nie auf die Seite. Nur wenn Adi oder Dani ausdrücklich zuerst prüfen wollen, stattdessen einen Pull Request machen und Bescheid geben. Gilt in allen Projekten.
