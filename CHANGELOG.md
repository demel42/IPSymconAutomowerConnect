# Versions-Historie

- 4.1.1 @ 26.12.2026 16:01
  - Änderung: Splitter (Anwendungs-Schlüssel): Hinweis, dass Benutzerkennung und Passwort nur ohne Application secret nötig sind
  - Änderung: Konfigurator: Schaltflächen _Modul-Informationen_ und _Ressourcenverbrauch_ im neuen Panel „Protokollierung und Debug“ statt im Experten-Bereich; Liste 5 bis 20 Zeilen hoch
  - Fix: Abbruch im Splitter („Return value must be of type string“), wenn eine Abfrage der Cloud scheiterte
  - Fix: Übersetzung „Problem mit dem Ladesystem“ doppelt mit verschiedenen Werten
  - interne Änderungen
    - `curl_close()` entfernt (ohne Wirkung seit PHP 8.0)
    - Übersetzungsdateien: eindeutige Gliederungs-Marker (gültiges JSON)
  - update submodule CommonStubs
    - Zuordnung des WebHooks prüfbar, Listen im Formular (Referenzen, Ressourcenverbrauch) 5 bis 20 Zeilen hoch

- 4.1 @ 21.12.2026 11:02
  - Änderung: Konfigurationsformular
    - Application secret und Passwort verdeckt, mit Schaltfläche _einblenden_/_ausblenden_ lesbar
    - Felder für Zugangsdaten einheitlich breit
    - „Modul-Informationen“ und „Ressourcenverbrauch“ jetzt im Panel „Protokollierung und Debug“ (Gerät, Splitter)
  - Änderung: „IP-Symcon Connect“ heißt jetzt „Symcon Connect“
  - update submodule CommonStubs
    - Formular: verdecktes Feld mit _einblenden_/_ausblenden_
    - Formular: Modul-Informationen und Ressourcenverbrauch im Panel „Protokollierung und Debug“
    - Formular: Beschriftung „Geheimnisse wieder ausblenden“

- 4.0 @ 20.12.2026 13:33
  - Änderung: Umstellung auf die Basisklasse `IPSModuleStrict`
    - die Statusvariablen sind schreibgeschützt, `SetValue()` aus eigenen Skripten ist nicht mehr möglich
    - OAuth werden direkt bei Symcon registriert; die bisherigen Einträge in der OAuth-Control werden automatisch entfernt
    - die übergeordnete Instanz wird beim Anlegen über die Konsole vorgeschlagen
  - Änderung: Mindestversion Symcon 8.2
  - interne Änderungen
  - update submodule CommonStubs
    - Unterstützung von `IPSModuleStrict`
    - Hilfsfunktionen für den Datenfluss (HEX-Kodierung bei `IPSModuleStrict`)

- 3.16.1 @ 18.12.2026 15:01
  - Fix: mit Darstellungen Warnung „unknown error-code“ und fehlender Klartext bei Fehlercodes des Mähers
  - Änderung: Mindestversion Symcon 8.0
  - Änderung: Voreinstellung „Darstellungen statt Variablenprofilen“ jetzt über `Migrate()`: bestehende Instanzen behalten beim Update verlässlich die Variablenprofile, neue Instanzen erhalten Darstellungen
  - update submodule CommonStubs
    - Prüfung von Werten gegen die Profil-Definition auch ohne angelegtes Variablenprofil
    - Darstellungen: bei abgeschalteter Aktion Wertanzeige statt Aufzählung (AdjustAction)
    - Darstellungen: negative Werte in roter Schrift, Wertanzeige mit Abstufung der Einheit
    - Darstellungen: Hilfsfunktion für eine Dauer mit Abstufung der Zeiteinheit
    - Darstellungen: bei Einheit dBm keine rote Schrift für negative Werte
    - Darstellungen: Hilfsfunktion für eine Datenrate mit Abstufung der Einheit
    - bestehende Instanzen behalten beim Update die Variablenprofile (über `Migrate()`)

- 3.16 @ 16.12.2026 09:38
  - Neu: optional Darstellungen statt Variablenprofilen (ab Symcon 9.0; Voreinstellung bei neuen Instanzen); bei Darstellungen werden keine Variablenprofile mehr angelegt, nicht mehr benutzte lassen sich im Experten-Bereich löschen; die Gesamtzeiten der Statistik werden dabei in Stunden angezeigt
  - Änderung: Konfigurationsformular: Panel "Protokollierung und Debug" (Meldung bei inaktivem Gateway, API-Aufruf-Statistik, Geheimnisse im Debug), Modul-Informationen und Ressourcenverbrauch im Experten-Bereich, Version in der Kopfzeile
  - Änderung: Variablenprofile werden erst beim Übernehmen der Konfiguration angelegt; Schaltfläche "Variablenprofile erneut einrichten" nur noch in der Mäher-Instanz (nicht mehr im Splitter)
  - update submodule CommonStubs
    - Darstellungen statt Variablenprofilen
    - Formular: Panel "Protokollierung und Debug", Modul-Informationen auch im Debug

- 3.15 @ 07.12.2026 12:41
  - Änderung: Variablenprofil "Automower.State": Werte farblich gekennzeichnet, "fataler Fehler" heißt nun "Fehler"
  - Änderung: Variablenprofil "Automower.Activity": kürzere Bezeichnungen "Eingriff erforderlich" und "zurück zur Ladestation"
  - Änderung: Variablenprofil "Automower.Connection": Icons "cloud" bzw. "cloud-slash" statt "Alarm"
  - Hinweis: bestehende Profile werden nicht automatisch angepasst; ggfs. über "Variablenprofile neu installieren" übernehmen
  - Fix: fehlerhafter OAuth-Rückruf verwirft keine gültige Anmeldung mehr
  - Fix: Schreibfehler in den Beispiel-Scripten
  - interne Änderungen
    - GitHub-Action (Style-Check) entfernt

- 3.14 @ 03.12.2026 11:59
  - Fix: Fehlerstatus der Splitter-Instanz wurde nach einem fehlgeschlagenen API-Aufruf sofort wieder auf "aktiv" gesetzt
  - Fix: nach fehlgeschlagener Token-Erneuerung wurde ggfs. in sehr kurzen Abständen wiederholt; nun erneuter Versuch nach 5 Minuten
  - Fix: der eingestellte Timeout eines HTTP-Aufrufs wurde nicht bei allen Aufrufen verwendet
  - Fix: "Zugriff testen" zeigte nur den letzten Mäher an
  - Fix: Aktion "Intervall setzen" (AutomowerConnect_SetUpdateInterval) schlug fehl
  - Fix: Status "nicht angemeldet", wenn bei der Anmeldung über IP-Symcon Connect kein Token geliefert wurde
  - Fix: Warnung "Undefined variable" bei Push-Nachricht "planner-event-v2"; Grund "bis auf weiteres" wird nun auch dort erkannt
  - Fix: Scheinwerfer-Modus aus Push-Nachrichten ("headLights-event-v2") wurde ggfs. nicht übernommen
  - Fix: fehlerhafte/unvollständige Push-Nachrichten und API-Antworten werden abgefangen
  - Fix: beim Systemstart wurden Timer bzw. Token-Erneuerung auch bei deaktivierter oder fehlerhaft konfigurierter Instanz gestartet
  - Fix: README: Standardwerte und Aktionen korrigiert bzw. ergänzt, Mindestversion IP-Symcon 6.2 (wie library.json)
  - Fix: geht der WebSocket-IO auf Fehler (meist abgelaufener Token), reagiert der Splitter nun sofort (Token erneuern bzw. IO neu aufsetzen); bisher erst, wenn der IO wieder aktiv war
  - Neu: Splitter: Anzeige der Modul-Aktivitäten (Token-Erneuerung, jeder Statuswechsel des IO und die Reaktion darauf)
  - Fix: Statusmeldungen des IO ohne echten Wechsel (z. B. 102 => 102 nach Übernahme der Konfiguration) werden übergangen (Nachtrag v3.14#1)
  - Änderung: Zertifikat der WebSocket-Verbindung wird nun geprüft
  - Änderung: Zugangsdaten und Token werden in der Debug-Ausgabe maskiert; im Panel "Information" können sie befristet sichtbar gemacht werden
  - Änderung: beim Löschen der Splitter-Instanz wird die OAuth-Registrierung entfernt
  - Änderung: Versions-Historie aus dem README in CHANGELOG.md verschoben
  - interne Änderungen
  - update submodule CommonStubs
    - MaskSecrets() und unmaskierte Debug-Ausgabe, CleanupOAuth()/UnregisterOAuth(), Fix GetArrayElem()

- 3.13 @ 09.05.2026 11:36
  - Fix: Änderung von deprecated php code
  - update submodule CommonStubs

- 3.12 @ 21.03.2026 08:41
  - Fix: verbessertes Semaphore-Handling
  - Fix: Zeitstempel werden von der API nicht mehr (immer?) in Millisekunden sondern nun in Sekunden übertragen
  - Fix: es wurde auch bei deaktivierter Instanz der AccessToken versucht zu erneuern
  - Fix: Anpassung für IPS 9: Reihenfolge der Anlage von Parents hat sich geändert
  - interne Änderung
  - update submodule CommonStubs

- 3.11 @ 03.09.2025 16:57
  - Fix: verbessertes Semaphore-Handling

- 3.10 @ 12.04.2025 11:42
  - Verbesserung: ein aufgrund Nichterreichbarkeit des Servers fehlgeschlagener HTTP-Aufruf wird mehrfach wiederholt.
    Der Timeout des Abrufs und die Anzahl der Versuche und die Verzögerung zwischen den Versuchen kann nun eingestellt werden.
    Achtung: Hinweis zu diesen Einstellungen im README.md beachten

- 3.9.2 @ 06.04.2025 08:09
  - Fix: fehlende Umsetzung des Datenfelds "RestrictedReason"

- 3.9.1 @ 21.03.2025 16:53
  - Fix: es scheinen unter bestimmten Umständen Felder zu fehlen, wird nun abgefangen

- 3.9 @ 09.03.2025 11:47
  - Verbesserung: neue API-Version mit Änderung an der Event-Schnittstelle

- 3.8 @ 19.07.2024 17:40
  - Fix: Variablenprofil "Automower.CuttingHeight" korrigiert
  - Fix: Schreibfehler im README korrigiert
  - Verbesserung: Erkennung der Inaktivität des Parent (WebSocket-IO) verbessert
  - interne Änderung
  - update submodule CommonStubs

- 3.7 @ 15.04.2024 11:44
  - Ergänzung: "Grund für Inaktivität" ergänzt um EXTERNAL ("Fremdsteuerung")

- 3.6 @ 07.02.2024 17:31
  - Änderung: Medien-Objekte haben zur eindeutigen Identifizierung jetzt ebenfalls ein Ident
  - Fix: Absicherung von Zugriffen auf andere Instanzen in Konfiguratoren
  - update submodule CommonStubs

- 3.5 @ 27.01.2024 11:09
  - Neu: Schalter, um Daten zu API-Aufrufen zu sammeln
    Die API-Aufruf-Daten stehen nun in einem Medienobjekt zur Verfügung
  - update submodule CommonStubs

- 3.4 @ 09.12.2023 16:52
  - Neu: ab IPS-Version 7 ist im Konfigurator die Angabe einer Import-Kategorie integriert, daher entfällt die bisher vorhandene separate Einstellmöglichkeit

- 3.3 @ 13.11.2023 11:01
  - Fix: bei dem Empfang von Daten per Websocket wird nun die Geräte-ID ausgewertet und somit nur noch vom richtigen Gerät verarbeitet.

- 3.2 @ 03.11.2023 12:40
  - Fix: bei der Anlage einer Splitter-Instanz wurde u.U. eine bereits vorhandene Websocket-Instanze verwendet
  - update submodule CommonStubs

- 3.1 @ 15.10.2023 13:51
  - Neu: Ermittlung von Speicherbedarf und Laufzeit (aktuell und für 31 Tage) und Anzeige im Panel "Information"
  - Fix: die Statistik der ApiCalls wird nicht mehr nach uri sondern nur noch host+cmd differenziert
  - update submodule CommonStubs

- 3.0 @ 05.07.2023 17:02
  - Neu: unlimited Symcon-API-Key (bei Login via OAuth mittels SymconConnect)
  - Neu: Benutzung der WebSocket-Schnittstelle von Husqvarna. Hierüber werden alle Änderungsmeldung des Mähers umgehend empfangen ohne zyklischen Datenabruf!
    Ein aktiver Abruf ist nur noch unter bestimmten Umständen sinnvoll und kann daher auf ein langes Intervall gesetzt werden.
    Diese Änderung erfordert, das die AutomowerConnect-I/O-Instanz nun als Splitter-Instanz geführt wird; das erfolgt beim Modul-Update automatisch.

	Nach der Durchfühung des Modul-Updates dann in der AutomowerConnect-Splitter-Instanz (frühere I/O), einmalig "Zugriff testen" aufrufen;
	dadurch wird die Schnittstelle (WebSocket-Client) korrekt parametriert und geöffnet.

	Wichtiger Hinweis: die AutomowerConnect-Splitter-Instanz wird fehlerhafterweise noch im Ordner "I/O Instanzen" angezeigt, das ist ein reines
	Darstellungsproblem der Symcon-Console; einfach die Console neu öffnen. Die Automower-Splitter-Instanz kann in dem Zuge auch umbenannt werden.
  - Geändert: Variable "MowerStatus" vom Typ string wird ersetzt durch die Variable "MowerState" vom Typ int
    Eine eventuelle Nutzung der Variable in Scripten etc muss händisch nachgeführt werden.
  - Neu: Schalter, um die Meldung eines inaktiven Gateway zu steuern
  - Vorbereitung auf IPS 7 / PHP 8.2
  - update submodule CommonStubs
    - Absicherung bei Zugriff auf Objekte und Inhalte

- 2.9.2 @ 04.03.2023 17:00
  - Fix: Befehle an den Mäher wurden mit einem Fehler quittiert

- 2.9.1 @ 11.01.2023 15:44
  - Fix: Handling des Datencache abgesichert
  - update submodule CommonStubs

- 2.9 @ 21.12.2022 09:48
  - Verbesserung: Absicherung vor mehreren API-Calls/Sekunde (API lässt 1 Aufruf/Sekunde und 10000/Monat zu)
  - Neu: Führen einer Statistik der API-Calls im IO-Modul, Anzeige als Popup im Experten-Bereich
  - Neu: Verwendung der Option 'discoveryInterval' im Konfigurator (ab 6.3) zur Reduzierung der API-Calls: nur noch ein Discovery/Tag
  - Neu: Daten-Cache für Daten im Konfigurator zur Reduzierung der API-Aufrufe, wird automatisch 1/Tag oder manuell aktualisiert
  - update submodule CommonStubs

- 2.8 @ 11.11.2022 08:34
  - Neu: Option um die Einstellbarkeit der Scheinwerfer zu deaktivieren
  - Neu: Ausgabe von Language und Translation im Debug

- 2.7.4 @ 19.10.2022 09:16
  - Fix: README
  - update submodule CommonStubs

- 2.7.3 @ 12.10.2022 14:44
  - Konfigurator betrachtet nun nur noch Geräte, die entweder noch nicht angelegt wurden oder mit dem gleichen I/O verbunden sind
  - update submodule CommonStubs

- 2.7.2 @ 07.10.2022 13:59
  - update submodule CommonStubs
    Fix: Update-Prüfung wieder funktionsfähig

- 2.7.1 @ 16.08.2022 10:10
  - update submodule CommonStubs
    Fix: in den Konfiguratoren war es nicht möglich, eine Instanz direkt unter dem Wurzelverzeichnis "IP-Symcon" zu erzeugen

- 2.7 @ 28.07.2022 09:48
  - Neu: Login ist nun auch möglich unter Angabe von 'Application secret' anstelle von Benutzer und Passwort
  - update submodule CommonStubs

- 2.6.1 @ 26.07.2022 10:22
  - update submodule CommonStubs
    Fix: CheckModuleUpdate() nicht mehr aufrufen, wenn das erstmalig installiert wird

- 2.6 @ 07.07.2022 11:43
  - Verbesserung: IPS-Status wird nur noch gesetzt, wenn er sich ändert
  - Übersetzung vervollständigt (Variablenprofil "Automower.Error")
  - update submodule CommonStubs
    Fix: RegisterOAuth()

- 2.5.2 @ 22.06.2022 10:33
  - Fix: Angabe der Kompatibilität auf 6.2 korrigiert

- 2.5.1 @ 28.05.2022 11:37
  - update submodule CommonStubs
    Fix: Ausgabe des nächsten Timer-Zeitpunkts

- 2.5 @ 26.05.2022 11:56
  - update submodule CommonStubs
  - einige Funktionen (GetFormElements, GetFormActions) waren fehlerhafterweise "protected" und nicht "private"
  - interne Funktionen sind nun entweder private oder nur noch via IPS_RequestAction() erreichbar

- 2.4.6 @ 17.05.2022 15:38
  - update submodule CommonStubs
    Fix: Absicherung gegen fehlende Objekte

- 2.4.5 @ 10.05.2022 15:06
  - update submodule CommonStubs
  - SetLocation() -> GetConfiguratorLocation()
  - weitere Absicherung ungültiger ID's

- 2.4.4 @ 30.04.2022 18:40
  - Überlagerung von Translate und Aufteilung von locale.json in 3 translation.json (Modul, libs und CommonStubs)

- 2.4.3 @ 26.04.2022 12:27
  - Korrektur: self::$IS_DEACTIVATED wieder IS_INACTIVE

- 2.4.2 @ 24.04.2022 10:26
  - Übersetzung vervollständigt

- 2.4.1 @ 23.04.2022 09:35
  - Tippfehler
  - Bug in IO-Instanz (falsche GUID)

- 2.4 @ 21.04.2022 08:41
  - Schreibfehler ("FROTS" -> "FROST")
  - Implememtierung einer Update-Logik
  - diverse interne Änderungen

- 2.3.9 @ 16.04.2022 11:17
  - Aktualisierung von submodule CommonStubs

- 2.3.8 @ 15.04.2022 18:11
  - Variable "Position" um die Aktivität ergänzt

- 2.3.7 @ 14.04.2022 15:32
  - die Positionen wurden bei LEAVING nicht in die Variable "Positions" protokolliert
  - Nutzung von Attributes statt Buffer (damit reboot-fest)

- 2.3.6 @ 13.04.2022 17:17
  - Anpassung des Aktualisierungsintervalls: Korrektur von 2.3.3

- 2.3.5 @ 13.04.2022 14:28
  - Namenskonflikt (trait CommonStubs)

- 2.3.4 @ 13.04.2022 10:53
 - Beispiel-Script docs/Position2GoogelMaps.php ergänzt um 'restrict_points' und 'skip_points' (setzt akt. GoogleMaps voraus)

- 2.3.3 @ 12.04.2022 13:18
  - Korrektur zu 2.3: nach einer manuellen Auslösung blieb das Intervall auf 15s

- 2.3.2 @ 11.04.2022 11:28
  - Anpassung des Aktualisierungsintervalls (siehe AutomowerConnect_SetUpdateInterval())
  - Ausgabe der Instanz-Timer unter "Referenzen"

- 2.3.1 @ 09.04.2022 17:23
  - Konfigurator zeigt nun auch Instanzen an, die nicht mehr zu den vorhandenen Geräten passen
  - minimales Abrufintervall sind 5 Minuten
  - Korrekturen

- 2.3 @ 07.04.2022 17:50
  - alternativ zur Anmeldung via Symcon-Connect via Anwendungsschlüssel
  - Einstellung der Schnitthöhe ist nun optional

- 2.2 @ 01.04.2022 11:27
  - RestrictedReason ergänzt

- 2.1 @ 31.03.2022 15:37
  - AppKey korrigiert
  - Korrektur bei der Deaktivierung der Aktionen
  - Auswertung von planner.restrictedReason verbessert (geparkt bis auf weiteres)

- 2.0 @ 30.03.2022 14:49
  - Umstellung auf die offizielle Husqvarna-REST-API mit OAuth<br>
    Update-Hinweis:
	- vor dem Update
      - Löschen von Profil "Automower.Action", "Automower.Error" und Variable "MowerAction"
    - nach dem Update
      - I/O-Instanz einrichten
      - Konfigurator-Instanz  aufrufen, die Devises sollten alle erscheien, aber als "Prüfen" markiert sein; das durchführen
	  - in einer der Geräte-Instanzen im Expert-Bereich die "Variablenprofile erneut einrichten"
	  - Script korrigieren (Änderung der Variable _$activity_label_, siehe _docs_)
	  - Geräte-Instanz kontrollieren, Status aktualisieren ...
  - Anpassungen an IPS 6.2 (Prüfung auf ungültige ID's)
  - diverse interen Änderungen
  - Anzeige der Modul/Bibliotheks-Informationen
  - Möglichkeit der Anzeige der Instanz-Referenzen sowie referenzierte Statusvariablen

- 1.19 @ 13.07.2020 14:56
  - LICENSE.md hinzugefügt

- 1.18 @ 07.07.2020 11:41
  - Schreibfehler korrigiert

- 1.17 @ 30.04.2020 14:51
  - alle Errorcodes gemäß Tabelle von Husqvarna hinterlegt
    Hinweis: vor dem Update das Variablenprofil _Automower.Error_ löschen, damit es neu angelegt wird

- 1.16 @ 17.04.2020 17:19
  - Status PARKED_AUTOTIMER auswerten

- 1.15 @ 08.04.2020 16:29
  - define's durch statische Klassen-Variablen ersetzt
  - Einsatz des Konfigurators

- 1.14 @ 30.12.2019 10:56
  - Anpassungen an IPS 5.3
    - Formular-Elemente: 'label' in 'caption' geändert

- 1.13 @ 13.10.2019 13:18
  - Anpassungen an IPS 5.2
    - IPS_SetVariableProfileValues(), IPS_SetVariableProfileDigits() nur bei INTEGER, FLOAT
    - Dokumentation-URL in module.json
  - Umstellung auf strict_types=1
  - Umstellung von StyleCI auf php-cs-fixer

- 1.12 @ 25.04.2019 16:20
  - Konfigurator-Dialog abgesichert

- 1.11 @ 25.04.2019 10:32
  - Schreibfehler korrigiert

- 1.10 @ 23.04.2019 17:08
  - Konfigurator um Sicherheitsabfrage ergänzt

- 1.9 @ 29.03.2019 16:19
  - SetValue() abgesichert

- 1.8 @ 20.03.2019 14:56
  - Anpassungen IPS 5, Abspaltung von Branch _ips_4.4_
  - Schalter, um eine Instanz (temporär) zu deaktivieren

- 1.7 @ 23.01.2019 18:18
  - curl_errno() abfragen

- 1.6 @ 22.12.2018 11:19
  - Fehler in der http-Kommunikation nun nicht mehr mit _echo_ (also als **ERROR**) sondern mit _LogMessage_ als **NOTIFY**

- 1.5 @ 21.12.2018 13:10
  - Standard-Konstanten verwenden

- 1.4 @ 02.12.2018 11:07
  - Variablenprofil _Automower.Connection_ für _Connected_

- 1.3 @ 27.11.2018 16:40
  - OperatingMode _Home_ darstellen

- 1.2 @ 26.09.2018 18:54
  - Fix zu v1.1 (Fehlermeldung bei Aufruf von ApplyChanges())
  - (alle) Fehlercodes als Text hinterlegt<br>
    Hinweis: damit das Profil _Automower.Error_ ergänzt wird, das Profil vor dem Update löschen

- 1.1 @ 17.09.2018 17:54
  - Versionshistorie dazu
  - define's der Variablentypen
  - Schaltfläche mit Link zu README.md im Konfigurationsdialog

- 1.0 @ 25.06.2018 16:59
  - Initiale Version
