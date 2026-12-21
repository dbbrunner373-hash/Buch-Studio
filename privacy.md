# Datenschutzerklärung für Skription-Studio

Stand: 21. Dezember 2026

> Diese Datei ist die Markdown-Quellfassung der öffentlichen Datenschutzerklärung.
> Die veröffentlichte Fassung ist `index.html` im selben Ordner (statisch, ohne Tracker).
> Inhaltlich abgeleitet aus der mit der App ausgelieferten `datenschutz.md` (Stand 21. Dezember 2026), ergänzt um Abschnitt 12 (diese Website).
> Bei Änderungen am Datenschutzverhalten der App müssen alle Dokumente gemeinsam aktualisiert werden.

## 1. Verantwortlicher

Verantwortlich für die Verarbeitung personenbezogener Daten im Zusammenhang mit Skription-Studio ist:

Daniel Brunner  
Caspar-Neumann-Straße 4B  
98634 Wasungen  
Deutschland  
E-Mail: db.brunner373@gmail.com

## 2. Grundsatz: lokale Speicherung

Skription-Studio ist eine Offline-Schreibsoftware. Es gibt kein erforderliches Benutzerkonto, keine eigene Cloud, keine Werbung und keine Analyse-, Tracking- oder Telemetriefunktion. Die App funktioniert vollständig ohne Konto; eine freiwillige Verknüpfung mit der Webplattform skription-studio.de ist möglich, aber niemals Voraussetzung (siehe Abschnitt 3b).

Deine Manuskripte und Notizen werden nicht an den Anbieter übertragen. Die Rechtschreibprüfung arbeitet vollständig lokal mit einem mitgelieferten Offline-Wörterbuch; es werden keine Texte zur Rechtschreibprüfung übertragen und keine Wörterbuchdateien aus dem Internet nachgeladen (externe Wörterbuch-Downloads sind in der App technisch blockiert).

## 3. Daten auf deinem Rechner

Die folgenden Daten werden ausschließlich lokal auf deinem Rechner gespeichert:

- **Buchprojekte:** Texte, Kapitel, Szenen, Notizen, Schreibziele und Projekteinstellungen in dem Ordner, den du beim Anlegen oder Öffnen des Projekts auswählst.
- **Projektbezogene Zusatzdateien:** Projekt-Bibel (`project_bible.json`), Codex (`codex.json`), Cover-Zuordnung (`cover.json`), importierte Bild-/Coverdateien und Recherche-Dateien im Projektordner beziehungsweise dessen Unterordnern `assets` und `research`.
- **Lektoratsberichte:** Ergebnisse des Cheflektorats und die zugehörige Reinfassung als Markdown-Dateien im Unterordner `lektorat` des jeweiligen Projektordners.
- **Sicherungskopien und Textstände:** automatische und manuelle Backups im Unterordner `backups` des jeweiligen Projektordners sowie vom Nutzer ausgelöste Szenen-Schnappschüsse im Unterordner `snapshots`. Wenn eine Hauptdatei beschädigt ist, kann Skription-Studio sie aus einer gültigen Sicherungskopie wiederherstellen; die beschädigte Datei wird dabei zusätzlich als `.corrupt`-Datei aufbewahrt.
- **App-Einstellungen:** Hell-/Dunkelmodus sowie die Liste zuletzt geöffneter Projekte mit Titel, Dateipfad und Zeitpunkt des letzten Öffnens.
- **Diagnose-Protokolle:** technische Ereignisse und Fehlermeldungen, zum Beispiel zum Update- oder Speichervorgang. Die Protokolle liegen im lokalen Benutzerordner der App, unter Windows in der Regel unter `%APPDATA%\Skription-Studio\logs`. Sie werden nicht automatisch übertragen.
- **Feedback- und Absturzberichte:** siehe Abschnitt 6.

Die Daten in den Projektordnern kannst du jederzeit selbst lesen, kopieren, verschieben oder löschen. Die App-Einstellungen und Protokolle kannst du durch Löschen des genannten Benutzerordners entfernen. Wenn du bereits eine frühere Version unter dem Namen „Buch-Studio“ oder „Buchsoftware“ verwendet hast, werden fehlende Einstellungen und Protokolle beim Start aus den früheren Ordnern `%APPDATA%\Buch-Studio` und `%APPDATA%\Buchsoftware` in den neuen Ordner `%APPDATA%\Skription-Studio` ergänzt; bereits vorhandene neue Dateien werden nicht überschrieben. In diesem Fall können zusätzliche Kopien in den früheren Ordnern verbleiben; du kannst sie nach einem erfolgreichen Start der neuen Version selbst löschen.

## 3a. KI-Funktionen (EMPEHO, Local-AI-Bridge, Cheflektorat, Spracherkennung, Sprachausgabe)

Die mitgelieferten KI-Funktionen arbeiten auf deinem Rechner. Skription-Studio selbst verwendet keine KI-Cloud-Schnittstelle und überträgt keine Sprach- oder Manuskriptinhalte an den Anbieter. Ein optional konfigurierbarer HTTP-Endpunkt der Local-AI-Bridge ist technisch auf Loopback-Adressen (`127.0.0.1`, `localhost` oder `::1`) beschränkt; ein optionaler CLI-Provider startet ein lokales Programm auf deinem Rechner. Wenn du selbst zusätzliche Software oder Modelle konfigurierst, gelten deren eigene Datenverarbeitung und Dokumentation.

- **Mikrofonzugriff:** Das Mikrofon wird ausschließlich nach deiner ausdrücklichen Aktion (Start der Aufnahme im Diktat-/KI-Dialog) geöffnet und nach Ende der Aufnahme wieder geschlossen. Bei ausdrücklich aktiviertem Dauergespräch bleibt die Aufnahme nur so lange aktiv, bis du sie beendest; es gibt keine heimliche Hintergrundaufzeichnung.
- **Spracherkennung (faster-whisper):** Die aufgenommene Sprache wird lokal verarbeitet und unmittelbar nach der Umwandlung in Text verworfen. Es werden keine Audiodateien dauerhaft gespeichert und keine Audiodaten übertragen.
- **Sprachausgabe (TTS):** Die Umwandlung von Text in Sprache erfolgt vollständig lokal über die auf dem System installierten Windows-Systemstimmen (SAPI). Der vorgelesene Text verlässt den Rechner nicht.
- **Sprachsteuerung:** Gesprochene Befehle (z. B. „Speichern", „Vorschau", „Neue Seite Kapitel …") und Diktate werden nach der lokalen Umwandlung in Text ausschließlich auf dem Gerät ausgewertet (regelbasiert, ohne Cloud-Dienst). Es werden weder die Äußerungen noch die erkannten Befehle übertragen oder dauerhaft protokolliert.
- **Gelernte Buchbegriffe:** Begriffe, die du der Rechtschreibprüfung hinzufügst oder die aus der Manuskriptanalyse stammen (z. B. Figuren- und Ortsnamen), werden in einer lokalen SQLite-Datenbank im Benutzerdatenordner gespeichert und dienen ausschließlich der Verbesserung von Rechtschreibprüfung und Spracherkennung auf diesem Rechner.
- **Manuskriptanalyse (EMPEHO):** Wenn du die Analyse oder Buchfragen-Funktion aufrufst, wird der Manuskripttext lokal von der Python-Komponente verarbeitet. Es erfolgt keine Übertragung an externe Dienste; es werden keine KI-Cloud-Schnittstellen verwendet.
- **Local-AI-Bridge und KI-Kontextmenü:** Markierte Textpassagen werden nur auf deine Anfrage an den im Projekt konfigurierten Provider übergeben. Der Standard ist ein regelbasierter, offline arbeitender Mock-Provider. Ein HTTP-Provider darf nur Loopback-Adressen ansprechen; ein CLI-Provider wird als lokaler Prozess auf deinem Rechner gestartet. Die Konfiguration liegt in `ai_config.json` im Projektordner.
- **Cheflektorat & Verkaufsprüfung:** Beim Cheflektorat wird das gesamte Manuskript auf deine Anfrage an denselben lokalen Providermechanismus übergeben. Ohne konfiguriertes lokales Sprachmodell erzeugt Skription-Studio eine regelbasierte Vorprüfung. Berichte und Reinfassungen werden ausschließlich als Markdown-Dateien im Unterordner `lektorat` des Projektordners gespeichert.
- **Modelle und Pakete:** Die optionalen KI-Pakete (Sprachmodelle und Python-Bibliotheken) werden nur auf deinen ausdrücklichen Klick über das Menü „Hilfe → Pakete & Downloads" aus dem Internet heruntergeladen und danach lokal im Benutzer-Cache gehalten. Bei diesem Download werden Verbindungsdaten durch die jeweiligen Download-Dienste (z. B. Python Package Index/HuggingFace) verarbeitet; nach der Installation erfolgt die Nutzung vollständig offline.

## 3b. Freiwillige Konto-Verknüpfung (Skription-Webplattform)

Skription-Studio kann auf deinen ausdrücklichen Wunsch mit einem Konto auf der Webplattform skription-studio.de verknüpft werden. Die Verknüpfung ist freiwillig und jederzeit in den Einstellungen löschbar; die App funktioniert vollständig ohne sie.

- **Anmeldung über Microsoft oder Google (OAuth 2.0 mit PKCE):** Die Anmeldung erfolgt im Systembrowser direkt auf den Seiten des jeweiligen Anmeldedienstes. Skription-Studio sieht und speichert dein Passwort niemals. Für die Verarbeitung bei der Anmeldung gelten die Datenschutzhinweise von Microsoft beziehungsweise Google.
- **Übertragene und gespeicherte Daten:** Bei der Verknüpfung tauscht die App mit dem Server von skription-studio.de die technisch notwendigen Anmeldedaten aus (Autorisierungscode, einmalige Anmelde-Tokens). Auf deinem Rechner werden die Konto-Kennung, gegebenenfalls deine E-Mail-Adresse und ein Erneuerungs-Token ausschließlich verschlüsselt im Windows-Benutzerkontext (DPAPI/safeStorage) abgelegt — niemals im Klartext.
- **Eingebetteter Web-Bereich:** Wenn du den Web-Bereich öffnest, lädt die App Seiten von skription-studio.de und meldet dich über einen kurzlebigen Einmal-Token automatisch an. Der Einmal-Token wird nach erster Nutzung ungültig und nicht dauerhaft gespeichert. Für die Inhalte und Datenverarbeitung auf der Plattform gilt deren eigene Datenschutzerklärung.
- **Verbindungsdaten:** Beim Aufbau der Verbindung zu skription-studio.de werden die technisch notwendigen Verbindungsdaten (insbesondere IP-Adresse, Zeitpunkt) verarbeitet.
- **Manuskripte:** Es werden niemals Buchinhalte, Manuskripte oder Projektdateien an die Plattform übertragen.
- **Trennen der Verknüpfung:** Beim Trennen in den Einstellungen werden die lokalen Tokens verbindlich gelöscht. Die Löschung des Kontos auf der Plattform selbst erfolgt über die Plattform.
- **Rechtsgrundlage:** Art. 6 Abs. 1 lit. a DSGVO (Einwilligung durch deine ausdrückliche Verknüpfung) sowie Art. 6 Abs. 1 lit. b DSGVO, soweit die Verarbeitung zur Erbringung des gewünschten Verknüpfungsdienstes erforderlich ist. Widerruf beziehungsweise Ende der Verarbeitung jederzeit durch Trennen der Verknüpfung.

## 4. Programm-Updates der Direktversion

**Aktueller Stand:** Es ist kein Update-Server konfiguriert. Die App baut daher derzeit keine eigene Update-Verbindung auf; die Update-Prüfung deaktiviert sich selbst, solange die eingetragene Server-Adresse ein Platzhalter ist. Der folgende Absatz beschreibt das Verhalten für den Fall, dass künftig ein Update-Server betrieben wird.

Nur direkt verteilte, installierte Produktionsversionen können einen eigenen Update-Dienst verwenden. Entwicklungsversionen, portable Windows-Builds sowie Microsoft-Store- und Steam-Versionen verwenden keinen eigenen Update-Dienst von Skription-Studio. Der eigentliche Update-Installer wird nicht automatisch heruntergeladen; der Download beginnt erst nach ausdrücklichem Klick auf „Jetzt herunterladen", die Installation erst nach deiner Bestätigung.

Für die Verbindung mit einem künftigen Update-Server würden die technisch notwendigen Verbindungsdaten verarbeitet, insbesondere IP-Adresse, Datum und Uhrzeit des Abrufs sowie die angefragte Update-Datei. Buchinhalte, Projekte, Dateipfade deiner Manuskripte und lokale Diagnose-Protokolle werden nicht übertragen.

- **Update-Server:** nicht vorhanden. Die App betreibt keine eigene Update-Prüfung; Aktualisierungen werden ausschließlich über die jeweilige Vertriebsplattform (z. B. Microsoft Store, Steam) ausgeliefert.
- **Rechtsgrundlage bei künftigem Betrieb:** Art. 6 Abs. 1 lit. b DSGVO, soweit Updates zur Vertragserfüllung beziehungsweise zur Erfüllung der gesetzlichen Aktualisierungspflicht für digitale Produkte erforderlich sind, sowie Art. 6 Abs. 1 lit. f DSGVO für das berechtigte Interesse an einer sicheren und funktionsfähigen Software.

## 5. Microsoft Store und Steam

Wenn du Skription-Studio über den Microsoft Store oder Steam installierst, erfolgen Kaufabwicklung, Download und Programm-Updates über die jeweilige Plattform. Diese Versionen stellen keine eigene Verbindung zu einem Update-Server des Anbieters her.

Für die Verarbeitung durch die Plattformen gelten deren Datenschutzhinweise:

- Microsoft: [Microsoft-Datenschutzerklärung](https://privacy.microsoft.com/de-de/privacystatement)
- Steam/Valve: [Valve-Datenschutzerklärung](https://store.steampowered.com/privacy_agreement/german/)

## 6. Feedback- und Absturzberichte

Skription-Studio enthält eine Feedback-Funktion („Feedback" in der oberen Leiste, Dialog „Feedback & Versionen"), mit der du Fehler und Funktionswünsche melden kannst. Die Übertragung erfolgt verschlüsselt per HTTPS an den Server von skription-studio.de; dort wird der Bericht gespeichert und als E-Mail an den Anbieter weitergeleitet (Details in Abschnitt 6.4).

### 6.1 Von dir ausgelöste Feedback-Berichte

Ein Feedback-Bericht wird nur erzeugt, wenn du im Feedback-Dialog ausdrücklich auf „Bericht absenden" klickst. Er enthält ausschließlich:

- die von dir gewählte Kategorie (Fehler/Feedback oder Feature-Wunsch),
- den von dir eingetragenen Titel und die Beschreibung,
- freiwillig: deine Reproduktionsschritte und eine E-Mail-Adresse für Rückfragen,
- technische Systeminformationen: Programmversion, Betriebssystem und -version, Prozessorarchitektur, CPU-Modell, Arbeitsspeichergröße, Electron-Version und Zeitstempel.

**Buchinhalte, Manuskripttexte, Dateipfade deiner Projekte und Notizen werden niemals übermittelt.**

Jeder Bericht wird vor einem etwaigen Versand zuerst lokal im Ordner `crash_reports` im Benutzerordner der App gespeichert (unter Windows in der Regel `%APPDATA%\Skription-Studio\crash_reports`). Du kannst diese Dateien jederzeit selbst einsehen und löschen; sie sind reine Textdateien.

### 6.2 Nachsendung nicht übertragener Feedback-Berichte

Kann ein von dir abgesendeter Feedback-Bericht nicht übertragen werden (kein Endpunkt konfiguriert oder keine Verbindung), bleibt er lokal gespeichert und wird beim nächsten Programmstart automatisch erneut übertragen, sobald ein Endpunkt erreichbar ist. Da du den Bericht ausdrücklich abgesendet hast, liegt deine Einwilligung für diesen Bericht bereits vor. Du kannst die Nachsendung verhindern, indem du die betreffende Datei im Ordner `crash_reports` löschst.

### 6.3 Absturzberichte – niemals automatische Übertragung

Bei einem unbehandelten Programmfehler schreibt Skription-Studio automatisch einen lokalen Absturzbericht in den Ordner `crash_reports`. Er enthält die Fehlermeldung, den technischen Ablauf des Fehlers (Stacktrace), die Systeminformationen aus Abschnitt 6.1 sowie die letzten Zeilen des lokalen Diagnose-Protokolls, wobei Pfadangaben zum Benutzerordner maskiert werden.

**Absturzberichte werden niemals automatisch übertragen** – weder sofort noch beim Programmstart. Eine Übertragung erfolgt ausschließlich, wenn du im Feedback-Dialog ausdrücklich auf „Absturzberichte übermitteln" klickst. Beim Programmstart weist dich die App einmalig darauf hin, falls unübermittelte Absturzberichte vorliegen. Du kannst die Dateien stattdessen jederzeit selbst im Ordner `crash_reports` einsehen oder löschen.

### 6.4 Übertragungsweg und Empfänger

Berichte werden per HTTPS an den Endpunkt `https://skription-studio.de/api/feedback` übertragen:

- **Empfangsserver:** skription-studio.de, gehostet bei der Hetzner Online GmbH in Deutschland (EU). Der Bericht wird dort in einer Datenbank gespeichert, damit nichts verloren geht. Deine IP-Adresse wird zur Missbrauchsbegrenzung (Begrenzung der Sendehäufigkeit) ausschließlich als nicht rückrechenbarer Hashwert verarbeitet.
- **E-Mail-Weiterleitung:** Brevo (Sendinblue GmbH, Deutschland/EU) als SMTP-Zustelldienst. Auf dem E-Mail-Weg wird der Bericht zusätzlich an den Anbieter zugestellt.
- **Empfänger der Berichte:** der Verantwortliche (db.brunner373@gmail.com, E-Mail-Dienstleister: Google Ireland Limited bzw. Google LLC, USA)

Empfangsserver und E-Mail-Weiterleitung befinden sich in der EU. Lediglich beim Empfänger-Postfach (Gmail) kann eine Übertragung in die USA vorliegen; sie erfolgt auf Grundlage des EU-US Data Privacy Framework.

- **Zweck:** Fehleranalyse, Verbesserung der Software, Beantwortung von Rückfragen.
- **Rechtsgrundlage:** Art. 6 Abs. 1 lit. a DSGVO (Einwilligung durch ausdrückliches Absenden beziehungsweise ausdrücklichen Klick auf die Übermittlung). Die Einwilligung ist freiwillig; die App ist ohne Übermittlung voll nutzbar.
- **Speicherdauer:** Berichte werden nach Bearbeitung gelöscht, spätestens nach 12 Monaten, sofern keine gesetzlichen Aufbewahrungspflichten entgegenstehen. Lokale Berichtsdateien verbleiben auf deinem Rechner, bis du sie löschst.

## 6a. Freiwillige anonyme Verbesserungs-Statistik (wöchentliches Lernpaket)

In den Einstellungen kannst du freiwillig eine anonyme Verbesserungs-Statistik aktivieren („Anonyme Verbesserungsdaten einmal pro Woche senden"). **Sie ist standardmäßig ausgeschaltet** und wird nur mit deiner ausdrücklichen Einwilligung aktiv.

Wenn aktiviert, sendet die App höchstens einmal pro Woche – vollständig still im Hintergrund beim Programmstart und nur bei bestehender Internetverbindung – ein kleines Statistikpaket an denselben Server (skription-studio.de). Es enthält ausschließlich maschinelle Zähler:

- **Lektorat-Statistik:** wie oft Korrekturvorschläge bestimmter technischer Kategorien (z. B. Regelstufe) angenommen oder abgelehnt wurden,
- **Cover-Statistik:** wie oft bestimmte technische Gestaltungsstrategien gewählt oder verworfen wurden,
- die Programmversion und die Kalenderwoche.

**Das Paket enthält niemals:** Manuskripttexte, einzelne Wörter oder Sätze, Korrekturinhalte, Dateipfade, Projektnamen, Benutzernamen oder sonstige Kennungen deiner Person oder deines Rechners. Es werden ausschließlich technische Kennungen der Software-internen Regelkategorien übertragen (z. B. `tier:safe` oder `composition/strategy:ruhig`) – daraus lassen sich keine Inhalte rekonstruieren. Der Server lehnt jedes Paket technisch ab, das andere Schlüssel enthält.

- **Konto-Bezug:** Wenn du die freiwillige Konto-Verknüpfung (Abschnitt 3b) nutzt, wird das Paket technisch deinem Konto zugeordnet; nur so kannst du eine Löschung deiner Statistikdaten verlangen. Ohne Verknüpfung ist das Paket nicht zuordenbar.
- **Zweck:** Verbesserung der Werkseinstellungen von Korrekturregeln und Gestaltungsvorschlägen in künftigen Programmversionen.
- **Rechtsgrundlage:** Art. 6 Abs. 1 lit. a DSGVO (Einwilligung). Widerruf jederzeit durch Ausschalten des Schalters in den Einstellungen; es werden dann keine weiteren Pakete mehr gesendet. Bereits gesendete anonyme Pakete können ohne Konto-Bezug nicht mehr zugeordnet und daher nicht gelöscht werden.
- **Speicherdauer:** Statistikpakete werden nach Auswertung gelöscht, spätestens nach 12 Monaten.
- **Empfänger und Dienstleister:** wie in Abschnitt 6.4 (Hetzner-Server in der EU, Weiterleitung als E-Mail über Brevo).

## 7. Kontaktaufnahme per E-Mail

Wenn du den Anbieter per E-Mail kontaktierst, verarbeitet der Anbieter die von dir übermittelten Daten, insbesondere E-Mail-Adresse, Name und Inhalt deiner Nachricht.

- **Zweck:** Beantwortung deiner Anfrage, Fehleranalyse und technischer Support.
- **Rechtsgrundlage:** Art. 6 Abs. 1 lit. b DSGVO bei vertragsbezogenen Anfragen, im Übrigen Art. 6 Abs. 1 lit. f DSGVO mit dem berechtigten Interesse an der Beantwortung von Anfragen und Verbesserung der Software.
- **Speicherdauer:** bis die Anfrage erledigt ist, darüber hinaus nur bei gesetzlichen Aufbewahrungspflichten oder soweit die Daten zur Durchsetzung, Ausübung oder Verteidigung von Rechtsansprüchen benötigt werden.
- **E-Mail-Dienstleister:** Google Ireland Limited bzw. Google LLC (Gmail); dabei kann eine Übertragung in die USA stattfinden (EU-US Data Privacy Framework).

## 8. Kauf über Verkaufsplattformen

Beim Kauf über den Microsoft Store, Steam oder eine andere Verkaufsplattform verarbeitet die jeweilige Plattform Kauf-, Zahlungs- und gegebenenfalls Rechnungsdaten in eigener Verantwortung. Es gelten die Datenschutzhinweise und Vertragsbedingungen der Plattform. Der Anbieter erhält von der Plattform nur die Daten, die für Abrechnung, gesetzliche Pflichten und – soweit jeweils erforderlich – Supportzwecke bereitgestellt werden.

## 9. Empfänger und Drittlandübertragungen

Skription-Studio selbst überträgt keine Buchinhalte an Empfänger außerhalb deines Rechners. Personenbezogene Daten können dennoch entstehen und übertragen werden, wenn:

- du im Feedback-Dialog ausdrücklich einen Bericht absendest oder Absturzberichte übermittelst (Abschnitt 6),
- du die freiwillige Verbesserungs-Statistik aktivierst (Abschnitt 6a),
- du die freiwillige Konto-Verknüpfung mit skription-studio.de nutzt (Abschnitt 3b),
- du dich per E-Mail an den Support wendest,
- du die Software künftig über eine Verkaufsplattform kaufst,
- künftig ein Update-Server betrieben wird.

Die eingesetzten Dienstleister sind:

- **Feedback- und Statistik-Server:** skription-studio.de, gehostet bei Hetzner Online GmbH (Deutschland/EU), siehe Abschnitte 6 und 6a
- **E-Mail-Weiterleitung der Berichte:** Brevo / Sendinblue GmbH (Deutschland/EU)
- **Webplattform:** skription-studio.de, gehostet bei Hetzner Online GmbH (Deutschland/EU) — nur bei freiwilliger Verknüpfung, siehe Abschnitt 3b
- **Anmeldedienste der Verknüpfung:** Microsoft Corporation beziehungsweise Google Ireland Limited / Google LLC (jeweils nur bei deiner ausdrücklichen Anmeldung; EU-US Data Privacy Framework)
- **E-Mail:** Google Ireland Limited / Google LLC, USA (EU-US Data Privacy Framework)
- **Update-Hoster:** derzeit nicht vorhanden

## 10. Deine Rechte

Du hast nach Maßgabe der gesetzlichen Voraussetzungen insbesondere das Recht auf:

- Auskunft über deine personenbezogenen Daten (Art. 15 DSGVO),
- Berichtigung unrichtiger Daten (Art. 16 DSGVO),
- Löschung (Art. 17 DSGVO),
- Einschränkung der Verarbeitung (Art. 18 DSGVO),
- Datenübertragbarkeit (Art. 20 DSGVO),
- Widerspruch gegen Verarbeitungen auf Grundlage berechtigter Interessen (Art. 21 DSGVO),
- Widerruf einer erteilten Einwilligung mit Wirkung für die Zukunft (Art. 7 Abs. 3 DSGVO). Bereits lokal gespeicherte Berichtsdateien kannst du zusätzlich jederzeit selbst im Ordner `crash_reports` löschen.

Zur Ausübung deiner Rechte genügt eine formlose Nachricht an: db.brunner373@gmail.com

## 11. Beschwerderecht

Du hast das Recht, dich bei einer Datenschutz-Aufsichtsbehörde zu beschweren. Zuständig ist insbesondere die Aufsichtsbehörde deines gewöhnlichen Aufenthaltsorts, deines Arbeitsplatzes oder des Orts des mutmaßlichen Verstoßes.

## 12. Diese Website

Diese Datenschutzerklärung wird als statische Seite über GitHub Pages bereitgestellt, einem Dienst der GitHub, Inc. (USA, EU-US Data Privacy Framework). Die Seite selbst verwendet keine Cookies, kein Tracking, keine Analyse-Werkzeuge, keine externen Schriftarten und keine eingebetteten Inhalte von Drittanbietern.

Beim reinen Abruf dieser Seite verarbeitet GitHub als technischer Hoster die Verbindungsdaten (insbesondere deine IP-Adresse) in Server-Protokollen, um die Seite auszuliefern und Missbrauch abzuwehren. Details dazu stehen in der [Datenschutzerklärung von GitHub](https://docs.github.com/de/site-policy/privacy-policies/github-general-privacy-statement).

---

**Hinweis:** Diese Datenschutzerklärung wurde anhand des tatsächlich implementierten Programmverhaltens der aktuellen Programmversion erstellt. Sie ersetzt keine Rechtsberatung.
