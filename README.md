# IPSymconAutomowerConnect

[![Version](https://img.shields.io/badge/Symcon_Version-8.2+-red.svg)](https://www.symcon.de/service/dokumentation/entwicklerbereich/sdk-tools/sdk-php/)
![Version](https://img.shields.io/badge/Code-PHP-blue.svg)
[![License](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-green.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## Dokumentation

**Inhaltsverzeichnis**

1. [Funktionsumfang](#1-funktionsumfang)
2. [Voraussetzungen](#2-voraussetzungen)
3. [Installation](#3-installation)
4. [Funktionsreferenz](#4-funktionsreferenz)
5. [Konfiguration](#5-konfiguration)
6. [Anhang](#6-anhang)

## 1. Funktionsumfang

 - Übernahme von eineigen Status-Informationen zu einem Husqvarna Automower mit Connect-Modul.
 - Senden von Befehlen zum Starten, Stoppen und Parken des Mährobotors.

## 2. Voraussetzungen

 - Symcon ab Version 8.2
 - Husqvarna Automower mit Connect-Modul
 - aktives Symcon Connect oder eigenen Anwendungs-Schlüssel

Hinweis: Die Statusvariablen werden ausschließlich vom Modul beschrieben; ein `SetValue()` aus eigenen Skripten auf diese Variablen ist nicht möglich (ab Version 4.0).

## 3. Installation

### a. Installation des Moduls

Im [Module Store](https://www.symcon.de/service/dokumentation/komponenten/verwaltungskonsole/module-store/) ist das Modul unter dem Suchbegriff *Husqvarna AutomowerConnect* zu finden.<br>
Alternativ kann das Modul über [Module Control](https://www.symcon.de/service/dokumentation/modulreferenz/module-control/) unter Angabe der URL `https://github.com/demel42/IPSymconAutomowerConnect` installiert werden.

### b. Einrichtung in IPS

In IP-Symcon nun unterhalb von _Splitter Instanzen_ die Funktion _Instanz hinzufügen_ auswählen und als Hersteller _Husqvarna_ angeben und _Automower Splitter_ auswählen.

Nun muss man im Splitter-Modul den Verbindungstyp auswählen

#### über Symcon Connect
_Anmelden bei Husqvarna_ auswählen und auf der Husqvarna Login-Seite Benutzernamen und Passwort eingeben.

#### mit Husqvarna Anwendungs-Schlüssel
Dazu muss man sich bei Husqvarna [hier](https://developer.husqvarnagroup.cloud/apps) anmelden, dazu die Anmeldedaten in der Husqvarna-App verwenden…
Dann _My Applications_ anwählen, _Create Application_ auswählen. Als _Connected APIs_ sowohl _Authentication API_ also auch _Automower Connect API_ hinzufügen.
Siehe auch [hier](https://developer.husqvarnagroup.cloud/docs/getting-started).<br>
Den erzeugten _API-Key_ dann mit den Anmeldedaten in der Splitter-Instanz eintragen.

Es wird automatisch eine I/O-Instanz vom Typ _WebSocket-Client_ angelegt; über diese Instanz werden die Informationen, die der Mäher an die Husqvarna-Cloud meldet, weiter geleitet.

Nun in IP-Symcon in _Konfigurator Instanzen_ den Konfigurator _AutomowerConnect Konfigurator_ hinzufügen; dann kann man über den Konfigurator eine Instanz anlegen.

Die so erzeugte Geräte-Instanz enthält neben der Serienummer die interne Geräte-ID.

## 4. Funktionsreferenz

### zentrale Funktion

`string AutomowerConnect_GetRawData(integer $InstanceID, string $Name)`<br>
Liefert interne Datenstrukturen. Beispiel-Script siehe [docs/GetRawData2GoogelMaps.php](docs/GetRawData2GoogelMaps.php).

| Name          | Beschreibung |
| :------------ | :----------- |
| LastLocations | mit dem Status werden die letzten 50 GPS-Positionen geliefert |

`AutomowerConnect_SetUpdateInterval(integer $InstanceID, int $Minutes)`<br>
ändert das Aktualisierumgsintervall; eine Angabe von **null** setzt auf den in der Konfiguration vorgegebene Wert zurück.
Es gibt hierzu auch zwei Aktionen (Setzen und Zurücksetzen).

Der Zugriff auf die Steuerung erfolgt per [RequestAction](https://www.symcon.de/service/dokumentation/befehlsreferenz/variablenzugriff/requestaction/),
dabei sind die Variablen mit den folgenden Idents besonders wichtig

#### MowerActionStart
Starten eines manuellen Mähvorgangs. _Value_ bedeutet
| Wert | Bedeutung |
| :--- | :-------- |
| 0    | nächster Zeitplan |
| 1..  | Dauer in Stunden, vorgegeben im Variablenprofil sind 3h (=3), 12h (=12), 1d (=24) ... |

#### MowerActionPark
Parken des Mähers in der Ladestation. _Value_ bedeutet
| Wert | Bedeutung |
| :--- | :-------- |
| -1   | bis auf weiteres |
| 0    | mit Zeitplan starten |
| 1..  | Dauer in Stunden, vorgegeben im Variablenprofil sind 3h (=3), 12h (=12), 1d (=24) ... |

#### MowerActionPause
Unterbrechen der Aktivität der Mähers, _Value_ ist irrelevant

#### CuttingHeight
Einstellen der Schnitthöhe. _Value_ kann den Wert von 0 .. 9 annehmen

#### HeadlightMode
Einstellen der Scheinwerfer. _Value_ bedeutet
| Wert | Bedeutung |
| :--- | :-------- |
| 0    | Immer an |
| 1    | Immer aus |
| 2    | Nur abends |
| 3    | Abends und nachts |

## 5. Konfiguration:

## AutomowerConnectSplitter

### Einstellungen

| Eigenschaft                    | Typ     | Standardwert | Beschreibung |
| :----------------------------- | :-----  | :----------- | :----------- |
| Instanz ist deaktiviert        | boolean | false        | Instanz temporär deaktivieren |
|                                |         |              | |
| Verbindungstyp                 | integer |              | Symcon Connect oder Anwendungsschlüssel |
|                                |         |              | |
| Application key                | string  |              | aus dem Husqvarna-Konto |
| Application secret             | string  |              | aus dem Husqvarna-Konto; verdeckt, mit _einblenden_ lesbar |
| Benutzerkennung                | string  |              | Mail-Adresse; nur nötig, wenn kein Application secret angegeben ist |
| Passwort                       | string  |              | verdeckt, mit _einblenden_ lesbar; nur nötig, wenn kein Application secret angegeben ist |
|                                |         |              | |
|                                |         |              | Behandlung von Kommunikationsfehlern _[1]_ |
| Timeout eines Abrufs           | integer | 15           | - Timeout eines HTTP-Aufrufs in Sekunden |
| Anzahl der Versuche            | integer | 3            | - Anzahl der Versuche nach Kommunikationsfehler |
| Verzögerung zwischen Versuchen | float   | 1            | - Verzögerung zwischen den Versuchen in Sekunden |
|                                |         |              | |
| Daten von API-Aufrufen sammeln | boolean | true         | API-Aufrufe in einem Medienobjekt protokollieren _[2]_ |

_[1]_: als Kommunikationsfehler werden die Abrufe definiert, bei der es keine qualifizierte Reaktion der Gegenseite gibt (also einen HTTP-Code).<br>
Achtung: die maximale Wartezeit in Sekunden berechnet sich wie folgt: ((*Timeout* + *Verzögerung*) * *Anzahl*) + 1 => solange ist der Thread der Instanz maximal blockiert!<br>
Ein Hinweis: diese Angabe betreffen nur die Kommunikation durch das Splitter-Modul. Der als IO verwendete WebSocket-Client ist Bestandteil von Symcon und kann nicht geändert werden. 
Der Splitter versucht, eventuelle problematische Situationen in der IO-Instanz zu "reparieren": geht der WebSocket-Client auf Fehler, wird ein abgelaufener (bzw. bald ablaufender) Token sofort erneuert; ist der Token noch gültig, bekommt der IO zunächst 5 Minuten Zeit, sich selbst neu zu verbinden, danach wird er mit neuem Token neu aufgesetzt (bei weiterem Fehler mit wachsendem Abstand bis zu 60 Minuten).

_[2]_: Panel _Protokollierung und Debug_: hier stehen auch die Schaltflächen zum Anzeigen bzw. Löschen der API-Aufruf-Statistik (sofern aktiviert) sowie zum befristeten unmaskierten Anzeigen von Zugangsdaten/Token im Debug (Fehlersuche); außerdem die Schaltflächen „Modul-Informationen“ und „Ressourcenverbrauch“.

### Aktionen

| Bezeichnung              | Beschreibung |
| :----------------------- | :----------- |
| Anmelden bei Husqvarna   | nur bei Verbindung über Symcon Connect: Anmeldung bei Husqvarna |
| Zugriff testen           | Testet die Zugangsdaten und gibt ggfs. die Mäher des Kontos aus |
| Experten-Bereich         | Token löschen |
| Modul-Aktivitäten        | die letzten Ereignisse (Token-Erneuerung, Status des WebSocket-IO, Reaktion darauf) |

## AutomowerConnectDevice

### Einstellungen

| Eigenschaft                  | Typ     | Standardwert | Beschreibung |
| :--------------------------- | :-----  | :----------- | :----------- |
| Instanz ist deaktiviert      | boolean | false        | Instanz temporär deaktivieren |
|                              |         |              | |
| Seriennummer                 | string  |              | Seriennummer |
| Modell                       | string  |              | Modell |
| Geräte-ID                    | string  |              | interne Geräte-ID |
|                              |         |              | |
| mit GPS-Daten                | boolean | true         | Gerät schickt GPS-Daten |
| Position speichern           | boolean | false        | Position in der geloggten Variablen 'Position' speichern |
|                              |         |              | |
| mit Schnitthöhen-Verstellung | boolean | true         | Möglichkeit, die Schnitthöhe zu sehen und anzupassen |
| mit Scheinwerfer-Einstellung | boolean | true         | Möglichkeit, das Verhalten der Scheinwerfer zu sehen und anzupassen |
|                              |         |              | |
| Statistik-Daten speichern    | boolean | true         | diverse Nutzungs-Informationen in geloggten Variablen speichern |
|                              |         |              | |
| Aktualisierungs-Intervall    | integer | 60           | Aktualisierungsintervall, Angabe in Minuten _[1]_ |
| Darstellungen statt Variablenprofilen verwenden | boolean | _[2]_ | ab Symcon 9.0 _[2]_ |
|                              |         |              | |
| Meldung erzeugen wenn der Gateway inaktiv ist | boolean | true | Warnung im Log, wenn der Splitter nicht aktiv ist (Panel _Protokollierung und Debug_) |

_[1]_: das Abruf-Intervall sollte so lang, wie möglich sein, da die Anzahl der API-Abrufe strikt limitiert ist. Über die WebSocket werde alle Werte von der Husqvarna-Cloud übertragen, sobald der Mäher Werte an die Cloud übertragen hat. Insofern ist ein zyklischer Abruf nur erforderlich/sinnvoll, um die Statistikdaten abzurufen oder wenn die WebSocket-Verbindung mal nicht zur Verfügung gestanden hat.

_[2]_: Darstellungen statt Variablenprofilen<br>
Variablen erhalten statt der Variablenprofile eine Darstellung: mit Aktion (Start, Pause, Parken, Schnitthöhe, Scheinwerfer) _Aufzählung_, sonst _Wertanzeige_ (die Gesamtzeiten der Statistik – Laden, Mähen, Fahren, Suchen, Messer – in ganzen Stunden wie in der Husqvarna-App); ebenso die Variablen mit Standardprofilen (`~UnixTimestamp` als _Datum/Uhrzeit_).
Bei Darstellungen legt das Modul keine Variablenprofile an; vorhandene bleiben erhalten und lassen sich im Experten-Bereich mit „Nicht mehr benutzte Variablenprofile löschen“ entfernen (nur Profile, die keine Variable mehr verwendet; Verwendung z. B. in Skripten wird nicht geprüft).
Voreinstellung: bei einer neu angelegten Instanz Darstellungen, bei bestehenden Instanzen weiterhin Variablenprofile. Eine eigene Darstellung bzw. ein eigenes Profil an einer Variable hat Vorrang.

### Aktionen

| Bezeichnung              | Beschreibung |
| :----------------------- | :----------- |
| Aktualisiere Status      | Status des Rasenmähers abrufen |
| Experten-Bereich         | Variablenprofile erneut einrichten bzw. nicht mehr benutzte löschen |

### Statusvariablen

folgende Variable werden angelegt, zum Teil optional

| Name          | Typ            | Beschreibung |
| :------------ | :------------- | :----------- |
| Connected     | boolean        | Verbindungsstatus des Mähers mit Husqvarna |
| Battery       | integer        | Ladekapazität der Batterie |
| OperationMode | string         | Betriebsart |
| MowerStatus   | string         | Status des Mähers |
| MowerActivity | integer        | aktuelle Aktivität des Mähers |
| MowerAction   | integer        | Start einer Aktivität |
| NextStart     | UNIX-Timestamp | nächster geplanter Start |
| LastLongitude | integer        | letzter Längengrad |
| LastLatitude  | integer        | letzter Breitengrad |
| LastStatus    | UNIX-Timestamp | letzte Status-Abfrage |
| Position      | string         | letzte Position (longitude, latitude, activity) |
| Schnitthöhe   | integer        | Schnitthöhe in mm |
| Scheinwerfer  | integer        | Verhalten der Scheinwerfer |

In _MowerActivity_ werden die diversen _MowerStatus_ in die Haupt-Aktivitäten gruppiert und als Integer abgelegt:

| Wert | Beschreibung |
| :--- | :----------- |
| 0    | unbekannter Status |
| 1    | nicht zutreffend |
| 2    | Fehler |
| 3    | ausser Betrieb |
| 4    | geparkt |
| 5    | lädt |
| 6    | pausiert |
| 7    | verlässt Ladestation |
| 8    | fährt zur Ladestation |
| 9    | mäht |
| 10   | gestoppt |

Es ist damit z.B. egal, ob der Mähvorgang vom Timer ausgelöst wurde oder manuell.
Das kann man dann leicht in einem Diagramm darstellen bzw. als Basis für Berechnungen verwenden.

in _Position_ wird die akuelle Positon gespeichert; es werden Longitude und Latitude sowie der Wert die aktielle Aktivität als json-encodeded String abgelegt. Wenn die Variable protokolliert wird, können damit längerfristig die Weg des Mähers dargestellt werden.
Beispiel-Script siehe [docs/Position2GoogelMaps.php](docs/Position2GoogelMaps.php).

### Variablenprofile

Es werden folgende Variableprofile angelegt (nur ohne Darstellungen, s. _[2]_):
* Boolean<br>
Automower.Connection

* Integer<br>
Automower.Error (enthält die Umsetzung der Fehlercodes vom Automower)<br>
Automower.ActionPark,
Automower.ActionPause,
Automower.ActionStart,
Automower.Activity,
Automower.Battery,
Automower.CuttingHeight,
Automower.Duration,
Automower.HeadlightMode,
Automower.State,
Automower.Time

* Float<br>
Automower.Location

## 6. Anhang

GUIDs
- Modul: `{5D3A5F03-B872-4C4F-802C-65A654A7772C}`
- Instanzen:
  - AutomowerConnectSplitter: `{AEEFAA3E-8802-086D-6620-E971C03CBEFC}`
  - AutomowerConnectConfig: `{664A5A69-6171-481A-BCB7-1CACDE4BF50D}`
  - AutomowerConnectDevice: `{B64D5F1C-6F12-474B-8DBC-3B263E67954E}`
- Nachrichten
  - `{4C746488-C0FD-A850-3532-8DEBC042C970}`: an AutomowerConnectSplitter
  - `{277691A0-EF84-1883-2094-45C56419748A}`: an AutomowerConnectConfig, AutomowerConnectDevice
  - `{D62B246F-6BE0-9D6C-C415-FD12560D70C9}`: an AutomowerConnectDevice

Quellen:
  - https://developer.husqvarnagroup.cloud/apis/Automower+Connect+API
