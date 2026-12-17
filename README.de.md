# Jellyfin IPTV German

**Entwicklungsstand: V0.4 — Privater Alpha-Test**

Deutsch | [English](README.md)

**Veröffentlichungsstatus:** Dieses Repository enthält derzeit ausschließlich Projektinformationen. Der funktionsfähige Prototyp befindet sich im privaten Testbetrieb. Quellcode, Senderliste, Installationspaket und öffentliche Alpha-Version sind noch nicht verfügbar.

> Dies ist ein unabhängiger experimenteller Kompatibilitätsdienst für Jellyfin, kein offizielles Jellyfin-Plugin. Eine nutzbare öffentliche Alpha ist nach Prüfung der Installation, Stabilität, Sicherheit und Quellenberechtigungen geplant.

## Über das Projekt

Jellyfin IPTV German ist ein schlanker, selbst gehosteter Dienst zur Verbesserung der Live-TV-Wiedergabe ausgewählter deutscher Fernsehsender in Jellyfin. Das Projekt begann als M3U-Senderliste. Bei einigen HLS-Sendern traten auf Chromecast mit Google TV / Android TV schwarze Bildschirme oder fehlender Ton auf, obwohl die Wiedergabe im Browser funktionierte. Daraus entstand der Kompatibilitätsdienst.

Für betroffene Streams wählt der Dienst eine Video-Qualitätsstufe und die deutsche Standard-Tonspur aus und führt beide mit FFmpeg per Stream Copy zu MPEG-TS-HLS-Segmenten zusammen. Der Kompatibilitätsdienst benötigt dabei keine Neukodierung. Jellyfin selbst kann abhängig vom Client und dessen Einstellungen weiterhin transkodieren.

## Funktionen

- 14 ausgewählte deutschsprachige Fernsehsender in der Referenzkonfiguration.
- HD- und Full-HD-Quellen, abhängig von der Verfügbarkeit.
- Bedarfsgesteuertes FFmpeg-Remuxing bei getrennten Bild- und Tonspuren.
- Direkte Verarbeitung kompatibler Streams sowie dynamische Ermittlung sitzungsabhängiger Stream-Adressen.
- Ein Remux-Prozess je aktivem Remux-Sender; parallele Wiedergabe mehrerer Sender möglich.
- Automatischer Prozess-Stopp nach 90 Sekunden ohne HLS-Abrufe und anschließende Segmentbereinigung.
- Lokal generierte M3U-Liste mit Kanalnummern, stabilen EPG-Kennungen und externen Logo-Verweisen.
- Lokaler XMLTV-Programmführer mit 14 zugeordneten Sendern und täglichem Aktualisierungstimer.
- Dauerhafter Systemd-Dienst, eingerichteter Autostart und Neustart bei Dienstabsturz.
- Im getesteten Aufbau kein Docker, keine GPU-Beschleunigung und kein zusätzlicher extern erreichbarer Port erforderlich.

## Senderübersicht

Die Qualitätsangaben beschreiben die ausgewählten Quellvarianten und garantieren nicht die tatsächliche Wiedergabeauflösung am Endgerät. Verfügbarkeit und Stream-Formate können sich ändern.

| Nr. | Sender | Zielqualität der Quelle | Verarbeitung |
| ---: | --- | --- | --- |
| 1 | Das Erste HD | 1080p50 | Remux |
| 2 | ZDF HD | 720p50 | Remux |
| 3 | 3sat | 720p50 | Remux |
| 4 | ARTE HD | 720p25 | Direkt |
| 5 | ARD-alpha | 1080p50 | Remux |
| 6 | ZDFneo HD | 720p50 | Remux |
| 7 | ZDFinfo HD | 720p50 | Remux |
| 8 | Welt der Wunder | 1080p25 | Dynamische URL |
| 9 | Dokusat | 1080p25 | Dynamische URL |
| 10 | phoenix HD | 720p50 | Remux |
| 11 | tagesschau24 | 720p50 | Direkt |
| 12 | WELT | Automatisch | Originale Master-Playlist |
| 13 | rbb Berlin HD | 1080p50 | Remux |
| 14 | KiKA | 1080p25 | Remux |

## Funktionsweise

```text
Berechtigt zugängliche HLS-Quellen
    |-- Direkt ----------------------------+
    |-- Dynamische URL-Ermittlung ---------+--> Jellyfin Live-TV --> Endgeräte
    `-- FFmpeg bei Bedarf --> lokales HLS --+

FreeEPG --> lokaler XMLTV-Filter --> epg.xml --> Jellyfin Refresh Guide
```

Der HTTP-Dienst lauscht auf `127.0.0.1:18769`. Jellyfin und der Dienst müssen sich in der Standardkonfiguration im selben Netzwerk-Namespace befinden. Diesen experimentellen HTTP-Dienst ohne eigene Authentifizierung nicht im Internet freigeben.

## Kompatibilität und Messergebnisse

Die Entwicklungstests fanden am 16. Dezember 2026 in einem Proxmox-LXC mit Ubuntu 22.04, Jellyfin 12.4 und dem zugehörigen Jellyfin-FFmpeg statt.

| Client / Funktion | Beobachtetes Ergebnis |
| --- | --- |
| Jellyfin für Android TV 0.20.2 / Chromecast | 14/14 Sender im Wiedergabetest unter V0.2; sechs repräsentative Sender erneut erfolgreich in der dauerhaften V0.3-Installation getestet |
| PC / Webclient | Das Erste und ZDF mit Remuxing erfolgreich; Programmübersicht und sichtbare Senderlogos bestätigt |
| iPhone | ARTE erfolgreich; weitere Sender und Remux-Wiedergabe noch nicht geprüft |
| Parallelbetrieb | Das Erste und ZDF liefen auf zwei Geräten mindestens 60 Sekunden gleichzeitig |
| Leerlaufbereinigung | Alle neun Remux-Prozesse beendet; temporärer Segmentspeicher nach V0.2-Test wieder bei null |

Beispielmessungen ausschließlich des Kompatibilitätsdienstes (nicht des gesamten Jellyfin-Servers):

| Test | Beobachteter RAM-Verbrauch |
| --- | ---: |
| Dauerhafter V0.3-Dienst im Leerlauf | ca. 10,5 MiB |
| Ein aktiver Remux-Stream, V0.1 | ca. 69,1 MiB |
| Zwei aktive Remux-Streams, V0.1 | ca. 113,2 MiB |

Eine frühe Messung des ARD-Workers ergab durchschnittlich 4,1 % eines CPU-Kerns. Die Werte sind Einzelmessungen und keine Leistungsgarantien oder Langzeitbenchmarks.

## Voraussetzungen und Veröffentlichungsplanung

Die private Referenzinstallation verwendet Linux mit systemd, Python 3 (nur Standardbibliothek), Jellyfin und dessen FFmpeg, ausgehenden Internetzugriff und ein vorhandenes Jellyfin-Systemkonto. Andere Distributionen, Docker-Installationen und getrennte Container sind noch nicht validiert.

Der EPG-Timer läuft täglich um 04:00 Uhr (Europe/Berlin). Jellyfins Programmaktualisierung ist auf 05:00 Uhr im Aufgabenplaner eingestellt. Die Zeitzonenauswertung und der erste vollständig zeitgesteuerte Durchlauf stehen noch zur Überprüfung aus.

Die erste öffentliche Alpha mit der vorläufigen Versionsnummer `v0.4.0-alpha.1` ist als nutzbares Paket mit Konfiguration und Installationsanleitung geplant. Momentan steht nichts zur Installation oder zum Download bereit.

## Bekannte Einschränkungen und Roadmap

- Langzeitstabilität, Wiederherstellung hängender Streams und der Autostart nach einem tatsächlichen Neustart sind noch nicht validiert.
- Ressourcenlimits, parallele Anfragen und Sicherheitsmaßnahmen müssen weiter geprüft werden. Insbesondere die Validierung externer URLs und Weiterleitungen, die Wiederherstellung hängender Prozesse und die EPG-Dateiverarbeitung mit minimalen Rechten müssen vor einem empfohlenen lauffähigen Release verbessert werden. Der EPG-Updater läuft in der Referenzinstallation derzeit als eingeschränkter, kurzzeitig aktiver Root-Dienst. Den Dienst ausschließlich lokal und mit vertrauenswürdigen Quellen betreiben.
- Vollständige iOS-Kompatibilität, Aufnahmen und weitere Clients sind ungetestet; die regionale Genauigkeit des rbb-Berlin-EPG ist noch offen.
- Quellverfügbarkeit, Session-Adressen, Tonspuren und Programmdaten können sich ändern. Einige Streams können regional beschränkt sein; das Projekt umgeht keine Zugangsbeschränkungen.
- Installations-, Update- und Deinstallationsskripte, automatisierte Tests und eine geprüfte Lizenz sind für spätere Versionen vorgesehen.

## Feedback und Fehlermeldungen

Anregungen und Fragen zum Projekt sind über [GitHub Issues](https://github.com/JD2K11/jellyfin-iptv-german/issues) willkommen. Öffentliche Kompatibilitätstests beginnen, sobald eine nutzbare Alpha verfügbar ist. Bitte keine Zugangsdaten, Tokens oder privaten Informationen veröffentlichen.

## Danksagung, Datenquellen und Lizenz

- [Jellyfin](https://jellyfin.org/) und [FFmpeg](https://ffmpeg.org/) — Medienserver und Stream-Verarbeitung.
- [german-tv-m3u](https://github.com/josxha/german-tv-m3u) und [Kodinerds IPTV](https://github.com/jnk22/kodinerds-iptv) — Referenzquellen während der Entwicklung; Letzteres liefert auch Logo-Verweise in der privaten Testkonfiguration.
- [FreeEPG](https://www.free-epg.de/) — externer XMLTV-Datenanbieter.
- Die jeweiligen Fernsehsender und Rechteinhaber — Livestreams, Sendernamen und Logos.

Das Projekt betreibt keinen öffentlichen Streamingdienst und enthält keine Fernsehinhalte, heruntergeladenen EPG-Daten oder Logo-Bilddateien. Nutzer müssen zum Zugriff auf die konfigurierten Quellen berechtigt sein. Die öffentliche Abrufbarkeit einer URL begründet kein Recht zur Weiterverbreitung von Inhalten oder Metadaten. Fremde Stream- und Logo-URLs sowie der Quellcode sind im aktuellen reinen Dokumentations-Repository nicht enthalten. Die Quellenberechtigungen werden noch geprüft. Eine Lizenz für den eigenen Projektcode wurde noch nicht gewählt; die Vorschau impliziert keine Open-Source-Lizenz. Das Projekt steht in keiner offiziellen Verbindung zu Jellyfin oder den Fernsehsendern.

## Maintainer

[JD2K11](https://github.com/JD2K11)
