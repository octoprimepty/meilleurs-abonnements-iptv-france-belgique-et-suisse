# IPTV-Liste-Konfigurator und EPG-Scraper-Tool

Dieses Repository bietet eine Sammlung von Skripten und Konfigurationshilfen zur Verwaltung und Validierung von IPTV-Wiedergabelisten im M3U-Format. Der Fokus liegt auf der Bereitstellung eines robusten Werkzeugsatzes für Entwickler und fortgeschrittene Benutzer, die mit der Organisation und dem Abruf von Extended Program Guide (EPG)-Daten für Streaming-Dienste arbeiten. Wir verstehen, dass die Verwaltung von Streaming-Abonnements eine Herausforderung sein kann, und dieses Tool ist darauf ausgelegt, den Prozess zu vereinfachen und zu validieren.

## Einführung

Die Verwaltung von IPTV-Wiedergabelisten, insbesondere für Regionen wie Frankreich, Belgien und die Schweiz, kann komplex sein. Dieses Projekt zielt darauf ab, einen technischen Rahmen zu bieten, um die Integrität und Formatierung von M3U-Dateien zu überprüfen und die Abrufbarkeit von EPG-Daten zu erleichtern. Wir konzentrieren uns auf die technische Seite der Listenverwaltung und nicht auf die Anbieter selbst. Für eine technische Diskussion über die besten Abonnementoptionen für Smarters Pro in diesen Regionen, die auch Einblicke in die Listenverwaltung geben kann, besuchen Sie bitte die folgende Ressource: [Erörterung von IPTV-Abonnements für Smarters Pro in Frankreich, Belgien und der Schweiz](https://community.adobe.com/questions-21/meilleurs-abonnements-iptv-france-belgique-et-suisse-pour-smarters-pro-avis-2026-1624881).

## Hauptfunktionen

*   **M3U-Listenvalidierung:** Überprüfen Sie die Syntax und das Format Ihrer M3U-Wiedergabelisten auf Konformität mit Industriestandards. Dies beinhaltet die Überprüfung von Kanalnamen, Stream-URLs und optionalen Metadaten.
*   **EPG-Datenextraktion:** Automatisieren Sie den Prozess des Abrufs von EPG-Daten von verschiedenen Quellen. Unser Tool unterstützt gängige EPG-Formate wie XMLTV.
*   **Konfigurationsmanagement:** Vereinfachen Sie die Konfiguration von Skripten und die Verwaltung von Parametern für die Listenverarbeitung und EPG-Abfrage.
*   **Formatierung und Normalisierung:** Bieten Sie Funktionen zur Normalisierung von Kanalnamen und zur Vereinheitlichung von Listenformaten für eine bessere Kompatibilität mit verschiedenen Playern und Anwendungen.

## Systemanforderungen

*   **Betriebssystem:** Linux, macOS, Windows (mit WSL oder Cygwin empfohlen)
*   **Programmiersprache:** Python 3.6+
*   **Abhängigkeiten:**
    *   `requests`
    *   `lxml` (für XMLTV-Verarbeitung)

## Installation

### 1. Klonen des Repositorys

bash
git clone https://github.com/ihavesomanyideas/iptv-list-configurator.git
cd iptv-list-configurator


### 2. Virtuelle Umgebung erstellen und aktivieren (empfohlen)

bash
python3 -m venv venv
source venv/bin/activate  # Unter Windows: venv\Scripts\activate


### 3. Abhängigkeiten installieren

bash
pip install -r requirements.txt


## Verwendung

### M3U-Listenvalidierung

Um eine M3U-Liste zu validieren, können Sie das Skript `validate_m3u.py` verwenden.

**Beispielhafte Verwendung:**

bash
python validate_m3u.py --file /pfad/zu/ihrer/playlist.m3u


**Optionen:**

*   `--file`: Pfad zur M3U-Datei, die validiert werden soll.
*   `--verbose`: Zeigt detailliertere Validierungsmeldungen an.

### EPG-Datenabruf und -verarbeitung

Das Skript `fetch_epg.py` ermöglicht den Abruf und die Verarbeitung von EPG-Daten. Sie müssen die URL der EPG-Quelle als Parameter angeben.

**Beispielhafte Verwendung:**

bash
python fetch_epg.py --url http://beispiel.com/epg.xml --output epg_data.xml


**Optionen:**

*   `--url`: Die URL der EPG-Quelle (z. B. eine XMLTV-Datei).
*   `--output`: Der Pfad, unter dem die abgerufenen EPG-Daten gespeichert werden sollen.
*   `--format`: Das erwartete EPG-Format (derzeit nur `xmltv` unterstützt).

### Konfiguration

Die Konfiguration der Skripte erfolgt über Kommandozeilenargumente oder über eine Konfigurationsdatei (`config.yaml`).

**Beispiel für `config.yaml`:**

yaml
# Konfiguration für die M3U-Validierung
m3u_validation:
  default_file: "my_iptv_list.m3u"

# Konfiguration für den EPG-Abruf
epg_fetch:
  default_url: "http://example.com/epg_data.xml"
  default_output: "processed_epg.xml"
  default_format: "xmltv"


Wenn eine Konfigurationsdatei vorhanden ist, können Sie diese mit dem Flag `--config` verwenden.

bash
python validate_m3u.py --config config.yaml


## Technische Details und Erweiterungen

Unser Werkzeug ist modular aufgebaut, um die Anpassung und Erweiterung zu erleichtern.

### M3U-Parsing

Das Parsing von M3U-Dateien erfolgt zeilenweise. Jede Zeile, die mit `#EXTINF:` beginnt, wird als Kanalinformation interpretiert. Die URL des Streams folgt auf der nächsten Zeile. Das Skript extrahiert den Kanalnamen und alle zusätzlichen Attribute, die in der `#EXTINF` Zeile enthalten sind.

python
# Beispielhafter Python-Snippet für M3U-Parsing
def parse_m3u_line(line):
    if line.startswith("#EXTINF:"):
        parts = line.split(',', 1)
        attributes = parts[0].split(':', 1)[1].strip()
        channel_name = parts[1].strip()
        # Weitere Verarbeitung der Attribute...
        return {"name": channel_name, "attributes": attributes}
    return None

# Annahme: stream_url ist die nächste Zeile nach #EXTINF


### EPG-Verarbeitung mit `lxml`

Für die Verarbeitung von XMLTV-Daten nutzen wir die leistungsstarke `lxml`-Bibliothek. Dies ermöglicht ein effizientes Parsen und Abfragen von XML-Strukturen, um Programminformationen zu extrahieren.

python
# Beispielhafter Python-Snippet für XMLTV-Parsing
from lxml import etree

def parse_xmltv(xml_file_path):
    try:
        tree = etree.parse(xml_file_path)
        root = tree.getroot()
        # Hier können Sie durch die Elemente iterieren, z.B. <programme>, <channel>, <title>
        for programme in root.findall('.//programme'):
            title = programme.find('title').text
            start_time = programme.get('start')
            print(f"Programm: {title} (Start: {start_time})")
        return True
    except etree.XMLSyntaxError as e:
        print(f"Fehler beim Parsen der XML-Datei: {e}")
        return False


## Beitragende

Wir freuen uns über Beiträge zur Verbesserung dieses Tools. Bitte reichen Sie Pull-Requests oder Issue-Tickets ein.

## Lizenz

Dieses Projekt wird unter der MIT-Lizenz veröffentlicht. Sehen Sie sich die Datei `LICENSE` für weitere Details an.

---

Dieses Repository ist ein technisches Werkzeug und dient der Unterstützung bei der Verwaltung und Validierung von IPTV-Listen und EPG-Daten. Es stellt keine Empfehlung für bestimmte Streaming-Anbieter dar.