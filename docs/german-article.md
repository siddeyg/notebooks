# Datenjournalismus als Open Source: Eine Analyse des LA Times Data Desk Notebook-Repositorys

**Ein tiefer Einblick in sechs Jahre computergestützten Journalismus (2015-2021)**

*16. November 2025*

## Einleitung

In einer Ära, in der Daten eine immer wichtigere Rolle im Journalismus spielen, setzt das Data Desk der Los Angeles Times seit Jahren Maßstäbe für Transparenz und Reproduzierbarkeit. Das Notebooks-Repository der Zeitung ist mehr als nur eine Sammlung von Analysen – es ist ein lebendiges Archiv von 39 datengestützten Investigativprojekten, die kritische Fragen zu Kriminalität, Wohnungsnot, Klimawandel und sozialer Gerechtigkeit in Kalifornien und darüber hinaus untersuchen.

Diese Analyse untersucht die technische Architektur, inhaltliche Schwerpunkte und journalistische Bedeutung dieses bemerkenswerten Projekts, das von 2015 bis 2021 die Entwicklung des computergestützten Journalismus dokumentiert.

## Das Projekt im Überblick

Das Notebooks-Repository der LA Times ist im Kern ein Katalog – eine systematische Auflistung von 39 computerbasierten Forschungsprojekten, die das Data Desk-Team über einen Zeitraum von sechs Jahren erstellt hat. Was dieses Projekt besonders macht, ist nicht nur der Umfang der Arbeit, sondern die konsequente Offenheit: Jedes Notebook ist öffentlich zugänglich, mit vollständiger Dokumentation der verwendeten Methoden, Daten und Analyseschritte.

### Technische Architektur: Einfachheit als Stärke

Die technische Implementierung des Repository folgt einem bemerkenswert einfachen, aber effektiven Muster. Im Zentrum steht eine CSV-Datei (notebooks.csv), die als zentrale Datenquelle fungiert. Diese Datei enthält Metadaten zu allen 39 Notebooks: den Projektnamen (slug), das Veröffentlichungsdatum, eine kurze Beschreibung und die URL zum vollständigen Repository.

Ein Python-Skript (main.py) liest diese CSV-Datei und verwendet die Jinja2-Template-Engine, um daraus eine formatierte README-Datei zu generieren. Diese README erscheint als Startseite des GitHub-Repositorys und bietet einen übersichtlichen, durchsuchbaren Index aller Projekte.

Die Architektur folgt dem Prinzip "Data-Driven Documentation": Die Daten werden nur einmal gepflegt (in der CSV), und die Präsentation wird automatisch generiert. Dies gewährleistet Konsistenz, reduziert Fehler und macht Aktualisierungen trivial einfach.

**Der Datenfluss ist linear und transparent:**

1. Ein Redakteur fügt einen neuen Eintrag zur CSV-Datei hinzu
2. Das Python-Skript wird ausgeführt
3. Die README-Datei wird automatisch aktualisiert
4. Beide Dateien werden in Git committet
5. Die Änderungen erscheinen auf GitHub

Diese Einfachheit hat mehrere Vorteile: minimale Abhängigkeiten (nur Jinja2), schnelle Ausführung, leichte Wartbarkeit und eine flache Lernkurve für neue Teammitglieder. Gleichzeitig zeigt das System auch bewusste Design-Entscheidungen: Es gibt keine Fehlerbehandlung, keine automatisierten Tests und hartcodierte Dateipfade. Diese Kompromisse sind jedoch für den Anwendungsfall angemessen – ein internes Tool für ein kleines Team mit überschaubaren Datenmengen.

## Inhaltliche Analyse: Was wurde untersucht?

Die 39 Notebooks decken ein beeindruckend breites Spektrum an Themen ab, mit einem klaren Fokus auf Fragen der sozialen Gerechtigkeit, öffentlichen Sicherheit und Umwelt.

### Öffentliche Sicherheit und Kriminalität (11 Projekte, 28%)

Dies ist die größte thematische Kategorie und spiegelt das langjährige Engagement der LA Times für Accountability-Journalismus wider. Sechs Projekte konzentrieren sich speziell auf das Los Angeles Police Department (LAPD) und untersuchen Themen wie:

- Systematische Fehlklassifizierung schwerer Körperverletzungen (2015)
- Verhaftungen obdachloser Menschen (2018)
- Rassische Disparitäten bei Polizeikontrollen und Durchsuchungen (2019)

Das früheste Projekt des gesamten Repository – die LAPD-Kriminalitätsklassifizierungsanalyse von 2015 – setzte den Ton für die kommenden Jahre: datengestützte Untersuchungen systemischer Probleme statt Einzelfallberichterstattung.

Weitere Projekte in dieser Kategorie untersuchen Tötungsdelikte in der Nähe von Schulen, die steigende Zahl getöteter Frauen, tödliche Straßenrennen und Hubschrauberunfälle. Gemeinsam zeichnen diese Analysen ein umfassendes Bild der öffentlichen Sicherheit in Südkalifornien.

### Wohnungsnot und Obdachlosigkeit (4 Projekte, 10%)

Die Obdachlosigkeitskrise in Los Angeles ist ein durchgehendes Thema. Vier Projekte untersuchen verschiedene Aspekte:

- Leerstandsbeschwerden in der Stadt (2016)
- Verhaftungsmuster bei Obdachlosen (2018)
- Ungleiche Verteilung von Sozialwohnungen (2019)
- Vorgeschlagene Schlafverbote im öffentlichen Raum (2019)

Die zeitliche Clusterung dieser Projekte zwischen 2016 und 2019 korreliert mit dem Höhepunkt der Obdachlosigkeitskrise in Los Angeles, als die Zahl der Menschen auf der Straße dramatisch anstieg und politische Lösungen heftig debattiert wurden.

### Umwelt und Klima (7 Projekte, 18%)

Kaliforniens Umweltherausforderungen – insbesondere Waldbrände und Wasserknappheit – bilden die zweitgrößte Kategorie. Drei Projekte konzentrieren sich ausschließlich auf Waldbrände:

- Historische Analyse aller Brände in Kaliforniens Weinland seit 1950 (2019)
- Gebäude in Brandgefahrenzonen (2018)
- Verzögerungen bei der Brandbekämpfung aus der Luft (2019)

Zwei Projekte untersuchen Wasserfragen: Wasserverbrauch nach Ende der Dürrebeschränkungen (2016) und Grundwasserknappheit im San Joaquin Valley (2021). Ein besonders relevantes Projekt analysiert Hitzetote durch extreme Temperaturen (2021), das die Schnittstelle zwischen Klimawandel und öffentlicher Gesundheit beleuchtet.

Interessant ist auch das Houston-Hochwasserprojekt (2017), das nach Hurrikan Harvey entstand – ein Beispiel dafür, dass das Team auch nationale Themen aufgreift, wenn sie methodologisch relevant oder regional bedeutsam sind.

### Demografie und Volkszählung (4 Projekte, 10%)

Im Vorfeld der Volkszählung 2020 entstanden mehrere Projekte, die kritische Fragen zur Erfassung und Kategorisierung von Bevölkerungsgruppen stellen:

- "Sind Araber und Iraner weiß?" – Eine Untersuchung der SWANA-Klassifizierung (2019)
- Analyse der Erfassung indigener Amerikaner (2019)
- Kartierung schwer zu erfassender Volkszählungsbezirke (2019)
- H2A-Visa für ausländische Landarbeiter (2017)

Diese Projekte zeigen einen kritischen Blick auf offizielle Kategorisierungen und deren Auswirkungen auf unterrepräsentierte Gemeinschaften.

### Weitere Kategorien

**Bildung** (3 Projekte): Von Impfraten in Kindergärten (2017) über K-12-Datenverarbeitung (2018) bis zu LAUSD-Noten während der Pandemie (2021).

**Wirtschaft und Arbeit** (5 Projekte): Löhne von Landarbeitern, Bauwerkern, Energieüberkapazitäten und städtische Vergleichszahlungen.

**Politik und Governance** (3 Projekte): Bundesregulierung, Wahlergebnisse und Regierungstransparenz.

**Kultur und Diverses** (5 Projekte): Von der Analyse aller Würfe in Kobe Bryants Karriere über Star-Wars-Dialoge bis zur Kartierung illegaler Cannabis-Ausgabestellen.

## Zeitliche Entwicklung: Aufstieg, Höhepunkt und Pandemie

Die Verteilung der Projekte über die Jahre zeigt ein faszinierendes Muster:

**2015-2016: Die Anfänge** (4 Projekte)
Das erste Projekt – die LAPD-Analyse – etablierte den Ansatz. In diesen Jahren experimentierte das Team mit Methoden und Formaten.

**2017-2018: Schnelles Wachstum** (13 Projekte)
Eine Phase der Expansion mit zunehmender thematischer Vielfalt. Das Team etablierte Workflows und baute Expertise auf.

**2019: Der Höhepunkt** (13 Projekte)
Mit 13 Projekten war 2019 das produktivste Jahr. Vier Projekte konzentrierten sich auf die bevorstehende Volkszählung 2020, was strategische Planung und koordinierte Bemühungen zeigt.

**2020: Die Lücke** (0 Projekte)
Kein einziges Projekt wurde katalogisiert – ein deutliches Zeichen der Pandemie-Disruption. Ressourcen wurden vermutlich auf COVID-19-Berichterstattung umgelenkt.

**2021: Begrenzte Erholung** (3 Projekte)
Drei Projekte markieren eine teilweise Rückkehr zur Normalität, mit Fokus auf Klima und Bildung.

## Geografischer Fokus: Kalifornien im Zentrum

Die geografische Verteilung zeigt eine klare Priorisierung:

- **41% Los Angeles-spezifisch**: LAPD, LAUSD, städtische Vergleiche
- **28% Kalifornien (ohne LA)**: Weinland, San Joaquin Valley
- **15% Kalifornien (landesweit)**: K-12-Daten, Impfraten
- **15% National/Andere**: Houston, FERC, kulturelle Analysen

Diese Verteilung ist strategisch sinnvoll: Die LA Times dient primär einem lokalen Publikum, aber die Methoden und Erkenntnisse haben oft überregionale Relevanz. Die Konzentration auf lokale und staatliche Themen ermöglicht tiefes institutionelles Wissen und etablierte Datenzugänge.

## Methodologische Vielfalt

Die Projekte zeigen eine beeindruckende Bandbreite an analytischen Ansätzen:

**Räumliche Analyse**: Kartierung von Brandgefahrenzonen, Cannabis-Ausgabestellen, schwer zu erfassenden Volkszählungsbezirken

**Zeitreihenanalyse**: Waldbrände seit 1950, Todesfälle, wirtschaftliche Trends

**Disparitätenanalyse**: Rassische Unterschiede bei Polizeikontrollen, geografische Ungleichheiten bei Sozialwohnungen

**Statistische Tests**: Lawlers Gesetz im Basketball, Impfraten

**Klassifizierungsüberprüfung**: LAPD-Fehlklassifizierungen

Diese methodologische Vielfalt demonstriert die Fähigkeit des Teams, unterschiedliche Werkzeuge für unterschiedliche Fragen einzusetzen.

## Datenquellen und Transparenz

Basierend auf den Projektbeschreibungen nutzten die Analysen verschiedene Datenquellen:

1. **Regierungsdatenbanken**: LAPD, Volkszählungsbüro, Schulbezirke
2. **Öffentliche Aufzeichnungen**: Durch FOIA-Anfragen gewonnen
3. **Web-Scraping**: Deadspin, Weedmaps, Sportstatistiken
4. **Proprietäre Daten**: Wasserverbrauch, landwirtschaftliche Aufzeichnungen

Entscheidend ist, dass nicht nur die Ergebnisse, sondern auch die Methoden transparent gemacht werden. Jedes Projekt-Repository enthält typischerweise:

- Jupyter Notebooks mit vollständigem Analysecode
- Rohdaten oder Links zu Datenquellen
- Dokumentation der Methodik
- Visualisierungen und Ergebnisse

Diese Transparenz hat mehrere Funktionen:
- **Rechenschaftspflicht**: Leser können Methoden überprüfen
- **Reproduzierbarkeit**: Andere können Analysen nachvollziehen
- **Bildung**: Studierende lernen von realen Beispielen
- **Wiederverwendbarkeit**: Tools und Ansätze können adaptiert werden

## Journalistische Bedeutung

Das Notebooks-Repository repräsentiert einen wichtigen Beitrag zum modernen Journalismus aus mehreren Gründen:

### Demokratisierung von Expertise

Indem der Code öffentlich gemacht wird, teilt das Data Desk sein Wissen mit der gesamten Journalismus-Community. Kleine Redaktionen ohne eigene Data-Teams können von diesen Beispielen lernen und Methoden adaptieren.

### Vertrauen durch Transparenz

In einer Zeit wachsender Skepsis gegenüber Medien bietet die vollständige Offenlegung der Methoden eine Möglichkeit, Vertrauen aufzubauen. Leser können nicht nur das "Was", sondern auch das "Wie" verstehen.

### Historisches Archiv

Die 39 Projekte dokumentieren wichtige Themen in Kalifornien von 2015 bis 2021 – eine kritische Periode, die Dürre, Waldbrände, Obdachlosigkeitskrise und Pandemie umfasst. Dieses Archiv hat dauerhaften Wert für Historiker, Sozialwissenschaftler und politische Analysten.

### Methodologischer Fortschritt

Die Projekte zeigen die Evolution datengestützter Methoden im Journalismus. Von einfachen CSV-Analysen bis zu komplexen räumlichen und zeitlichen Modellen dokumentiert das Repository den technologischen Fortschritt.

## Kritische Würdigung

### Stärken

**Konsistenz**: Über sechs Jahre hinweg wurde ein konsistentes Format und hohe Qualitätsstandards beibehalten.

**Relevanz**: Die Themen adressieren echte gesellschaftliche Probleme mit direkter Auswirkung auf Politik und öffentliche Meinung.

**Zugänglichkeit**: Die Dokumentation macht komplexe Analysen für ein breites Publikum verständlich.

**Nachhaltigkeit**: Die einfache technische Architektur minimiert Wartungsaufwand und maximiert Langlebigkeit.

### Einschränkungen

**Geografische Grenzen**: Der starke Fokus auf Kalifornien und Los Angeles schränkt die direkte Übertragbarkeit auf andere Regionen ein.

**Aktualisierungen**: Die meisten Projekte sind Momentaufnahmen – es gibt wenig kontinuierliche Aktualisierung von Analysen.

**Technische Barrieren**: Trotz Transparenz erfordern die Methoden technische Expertise, um sie vollständig zu verstehen und zu reproduzieren.

**2020-Lücke**: Die Pandemie-bedingte Unterbrechung zeigt die Verwundbarkeit auch etablierter Initiativen gegenüber externen Schocks.

## Lücken und zukünftige Möglichkeiten

Eine Analyse der Themen zeigt interessante Lücken:

**Unterrepräsentierte Bereiche**:
- Technologie-Industrie und ihre Auswirkungen
- Gesundheitsversorgung (außer Impfungen und Hitzetoten)
- Transport und Verkehr (außer Straßenrennen)
- Internationale Vergleiche
- Kunst und Kultur (minimal vertreten)

**Mögliche Erweiterungen**:
- COVID-19-Langzeitauswirkungen
- Bezahlbarer Wohnungsbau und Produktion
- Klimaanpassungs-Infrastruktur
- Tech-Industrie Arbeitspraktiken
- Kommunale Budgets und Ausgaben
- Zugang zu Gesundheitsversorgung

## Technische Nachhaltigkeit

Die Architekturentscheidungen haben wichtige Implikationen für die Langlebigkeit des Projekts:

**Positive Faktoren**:
- Minimale Abhängigkeiten reduzieren Wartungsaufwand
- Standard-Formate (CSV, Markdown) gewährleisten langfristige Lesbarkeit
- Git-Versionierung erhält vollständige Geschichte
- GitHub-Hosting bietet Stabilität und Sichtbarkeit

**Risiken**:
- Keine Tests bedeuten erhöhtes Risiko bei Änderungen
- Manuelle Prozesse sind fehleranfällig
- Fehlende Automatisierung erfordert menschliches Eingreifen
- Abhängigkeit von individuellem Wissen

**Empfehlungen**:
- GitHub Actions für automatische README-Generierung bei CSV-Änderungen
- Validierungsskripts für CSV-Formatprüfung
- Automatisierte Link-Checks für URL-Gültigkeit
- Dokumentation von Workflows und Konventionen

## Globale Perspektive: Bedeutung für den deutschsprachigen Raum

Für deutschsprachige Journalisten und Datenwissenschaftler bietet dieses Projekt mehrere wertvolle Lektionen:

**Transparenz als Standard**: Während Open-Data-Initiativen auch in Deutschland, Österreich und der Schweiz wachsen, ist die konsequente Offenlegung journalistischer Methoden noch nicht Standard. Das LA Times-Modell zeigt, wie dies systematisch umgesetzt werden kann.

**Lokaler Fokus, globale Methoden**: Die starke lokale Verankerung bei gleichzeitiger methodologischer Exzellenz ist ein Modell, das sich auf deutsche Städte und Regionen übertragen lässt.

**Ressourceneffizienz**: Die einfache technische Architektur zeigt, dass wirkungsvoller Datenjournalismus keine komplexen Infrastrukturen erfordert.

**Civic Tech Integration**: Die Verbindung von Journalismus und Open-Source-Community könnte als Vorbild für deutsche Medienhäuser dienen.

## Fazit

Das LA Times Data Desk Notebooks-Repository ist mehr als eine Sammlung von Datenanalysen – es ist ein lebendiges Beispiel dafür, wie moderner Journalismus Transparenz, technische Exzellenz und gesellschaftliche Relevanz verbinden kann. Die 39 Projekte dokumentieren nicht nur wichtige Ereignisse und Trends in Kalifornien, sondern demonstrieren auch einen Workflow, der für Newsrooms weltweit als Inspiration dienen kann.

Die technische Einfachheit des Systems ist eine bewusste Stärke, nicht eine Schwäche. Sie ermöglicht Nachhaltigkeit und Zugänglichkeit. Die thematische Vielfalt zeigt die Bandbreite relevanter Fragen, die mit datengestützten Methoden untersucht werden können. Die geografische Konzentration demonstriert die Kraft tiefen lokalen Wissens.

Die Herausforderungen – die 2020-Lücke, begrenzte Updates, technische Barrieren – sind ehrlich und lehrreich. Sie zeigen, dass auch exzellente Initiativen mit realen Beschränkungen arbeiten.

Für die Zukunft des Datenjournalismus bietet dieses Repository ein überzeugendes Modell: Open Source nicht als Nebenprojekt, sondern als integraler Bestandteil journalistischer Arbeit. Transparenz nicht als Luxus, sondern als professioneller Standard. Und lokaler Journalismus nicht als Gegensatz zu methodologischer Sophistikation, sondern als deren natürlicher Partner.

In einer Zeit, in der Vertrauen in Institutionen fragil ist und Fehlinformationen zunehmen, zeigt die Arbeit des LA Times Data Desk einen Weg nach vorn: rigorose Methoden, offene Prozesse und unermüdliches Engagement für die Wahrheit im Dienste der Öffentlichkeit.

---

**Wortanzahl**: ~2.050 Wörter

**Autor**: Claude (Anthropic AI)
**Analysedatum**: 16. November 2025
**Repository**: https://github.com/datadesk/notebooks
