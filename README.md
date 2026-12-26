# Truck-Appointment-Scheduling – Streamlit-Demo

**[→ Demo live ausprobieren](https://sebastianhanisch-truck-appointment-demo.streamlit.app/)**

Interaktive Demo zur Terminvergabe für LKW-Anlieferungen an einer Umschlaghalle. Fünfte Demo im
Portfolio für die Website "Sebastian Hanisch – Operations Research und Machine Learning", nach
Tourenplanung (VRP), 3D-Packungsoptimierung, Liniennetz-Design (ÖPNV) und Tor-Zuordnung (Dock
Door Assignment) - im Kernfeld Fracht-/Logistik, aber mit einer neuen Problemklasse.

## Das Problem: Parallel-Maschinen-Scheduling mit Freigabeterminen

Jedem LKW muss ein (Tor, Startzeit)-Paar zugewiesen werden - keine Überlappung mit anderen LKW
am selben Tor, kein Start vor der bevorzugten Ankunftszeit (dem "Freigabetermin"), mit dem Ziel,
die Gesamtwartezeit zu minimieren. Formal ein **Parallel-Maschinen-Scheduling-Problem mit
Freigabeterminen** (jedes Tor ist eine "Maschine", jeder LKW ein "Auftrag" mit Bearbeitungsdauer
und frühestem Starttermin). Die Vergabe solcher Zeitfenster an LKW heißt Truck Appointment
Scheduling.

## Einordnung: warum ein neues Projekt statt einer Erweiterung

Ursprünglich als Erweiterung der Tor-Zuordnungs-Demo (`dock-demo`) angedacht ("Cross-Dock-
Routing": Sendungen konsolidieren, dann Toren zuordnen) - beim genaueren Vergleich stellte sich
heraus, dass dieses Modell strukturell fast identisch mit einer bereits existierenden, deutlich
ausgereifteren Demo ist (`freight_demo`, Seefracht-Konsolidierung: Bin-Packing + Facility-Wahl).
Truck-Appointment-Scheduling dagegen bringt eine **echte Zeitdimension** ins Portfolio, die in
keiner der vier bestehenden Demos vorkommt (`dock-demo`: rein räumliche Zuordnung ohne
Zeitachse; `freight_demo`: Bin-Packing + Facility-Wahl, ebenfalls ohne Zeitachse;
`transit-demo`: Netzwerk-Design; `vrp_demo`: Routing) - deshalb ein eigenständiges neues
Projekt statt einer Erweiterung.

## Dateistruktur

Modular wie bei den anderen Demos:

| Datei | Inhalt |
|---|---|
| `app.py` | Streamlit-Hauptablauf (Primäransicht, Sidebar, Detail-Expander) |
| `tas_constants.py` | Konstanten |
| `tas_data.py` | LKW-Anmeldungen (Wunschzeit, Bearbeitungsdauer) erzeugen |
| `tas_heuristics.py` | FCFS-, ERD- und SPT-Konstruktion |
| `tas_evaluation.py` | Bewertung: Wartezeit, Pünktlichkeit, Makespan |
| `tas_visualization.py` | Gantt-Chart (Plotly) |
| `tas_pdf_export.py` | PDF-Terminplan-Erzeugung |
| `tas_ui_panel.py` | Wiederverwendbares UI-Panel je Heuristik |
| `tas_presets.py` | Beispielszenarien, Permalink-Logik (`SETTING_SPECS`) |

## Funktionsumfang

- **Wunschzeiten statt fixer Zeitfenster:** Jeder LKW hat eine bevorzugte Ankunftszeit
  (Minuten ab Betriebsbeginn) und eine Bearbeitungsdauer, konfigurierbar über eine
  "Konzentration auf Stoßzeiten" (0 = gleichverteilt über den Tag, 1 = die meisten LKW wollen
  zu einer von wenigen Stoßzeiten ankommen - z. B. Schichtwechsel).
- **Drei eigene Scheduling-Prioritätsregeln:**
  - *FCFS* (Baseline): LKW in Anmeldereihenfolge, jeweils frühestmögliches freies Tor -
    repräsentiert eine Terminvergabe ohne gezielte Planung.
  - *ERD* (Earliest Release Date first): LKW nach aufsteigender Wunschzeit sortiert, sonst
    derselbe Platzierungsmechanismus wie FCFS.
  - *SPT* (Shortest Processing Time first, ereignisgesteuert): sobald ein Tor frei wird,
    übernimmt unter den bereits verfügbaren LKW der mit der kürzesten Bearbeitungsdauer - siehe
    Korrektur unten.
- **Wartezeit statt Kosten als Kennzahl:** Bewusst keine €-Umrechnung: Dafür wären Annahmen
  über Standgeldsätze nötig, die die Demo nicht hat.
- **Primäransicht "Ihr optimierter Terminplan"** von Anfang an: zeigt die beste der drei
  Methoden direkt, kein Algorithmus-Name in der Überschrift.
- **Drei Ein-Klick-Beispielszenarien:** Ruhiger Tag, Schichtwechsel-Stoßzeit, Volle Auslastung.
- **Gantt-Chart-Visualisierung:** Tore auf der Y-Achse, Uhrzeit auf der X-Achse, Balkenfarbe
  nach Wartezeit, Wunschzeit als Strich markiert, Stoßzeiten als gepunktete Linien - visuell
  komplett anders als die räumlichen Grundrisse der bisherigen Demos.
- **Permalink, PDF-Export:** wie bei den anderen Demos, inklusive
  `SETTING_SPECS`-Muster und NaN/Infinity-Schutz von Anfang an.
- **Mathematische Formulierung als eigener Expander:** formale Definition als $P_m \mid r_i
  \mid \sum C_i$ (Parallel-Maschinen-Scheduling mit Freigabeterminen, disjunktive und
  binäre MILP-Form), NP-Schwere-Beleg (Lenstra und Shmoys, Satz 4.12), formale
  Herleitung aller drei Konstruktionsregeln sowie die Begründung, warum das Neuplatzieren oder
  Tauschen einzelner LKW hier nichts verbessert - mit direktem Bezug auf die entsprechenden
  Funktionen im Code.

## Ein Konstruktionsfehler gefunden: statische SPT-Sortierung ignoriert Freigabetermine

Die erste Version der SPT-Heuristik sortierte alle LKW einmalig global nach Bearbeitungsdauer
und plante sie in dieser Reihenfolge ein - unabhängig davon, wann sie tatsächlich verfügbar
sind. Das kann einen bereits verfügbaren langen Auftrag unnötig hinter einen erst später
verfügbaren kurzen Auftrag zurückstellen.

**Handkonstruierter Beleg:** Ein Tor, ein langer Auftrag L (Dauer 100, sofort verfügbar) und ein
kurzer Auftrag S (Dauer 1, erst ab Minute 50 verfügbar). Die naive Sortierung plant S zuerst ein
(kürzere Dauer, unabhängig von der Verfügbarkeit) - S bekommt Minute 50, L muss danach warten
und startet erst bei Minute 51 (Gesamtwartezeit 51). Die korrigierte, ereignisgesteuerte Version
lässt das Tor sofort mit L loslegen (L ist zu dem Zeitpunkt der einzige verfügbare Auftrag),
S wartet dann bis Minute 100 auf das freie Tor (Wartezeit 50, Gesamtwartezeit also 50
statt 51) - eine Minute besser. Allgemein gilt das nicht: Ist S schon ab Minute 30 verfügbar,
wartet er im ereignisgesteuerten Plan 70 Minuten, im statisch sortierten beträgt die
Gesamtwartezeit nur 31 Minuten (`test_static_spt_can_beat_event_driven_spt`).

**Fix:** `spt_schedule()` in `tas_heuristics.py` simuliert den Betrieb jetzt ereignisgesteuert:
sobald ein Tor frei wird, wird unter den zu diesem Zeitpunkt bereits verfügbaren, noch nicht
eingeplanten LKW der mit der kürzesten Bearbeitungsdauer gewählt. In 40 Zufallsinstanzen (24
LKW, 4 Tore) ist diese Version in allen 40 besser als die naive Sortierung, im Mittel um 14,1
Minuten Ø-Wartezeit (getestet in `test_spt_dominates_naive_static_spt_ordering`, das
handkonstruierte Beispiel oben in `test_spt_hand_constructed_case_where_naive_ordering_fails`).
Die naive Variante wurde aus der App entfernt, bleibt aber über `_construct()` in den Tests
referenzierbar, um den Fund reproduzierbar zu halten.

## Eine geplante Erweiterung geprüft und verworfen: Neuplatzieren und Tauschen bringen nichts

Ursprünglich als drittes Verfahren geplant (analog zu `dock-demo`s 2-opt): eine lokale
Verbesserungssuche auf der SPT-Konstruktion. Zwei Varianten wurden geprüft, beide können die
Gesamtwartezeit nicht senken:

1. **Einzel-LKW-Neuplatzierung** (Relocate): jeden LKW einzeln aus seinem Slot entfernen und auf
   den frühestmöglichen freien Slot über alle Tore neu setzen, falls das seine Wartezeit senkt.
2. **Paarweiser Tausch** (Swap): zwei LKW tauschen ihre (Tor, Startzeit)-Zuordnung, falls das
   die Summe ihrer beiden Wartezeiten senkt und an beiden neuen Positionen machbar ist.

**Beim Tausch** folgt das sofort: Die beiden Startzeiten werden nur vertauscht, die Summe der
Wartezeiten (Summe der Startzeiten minus Summe der Wunschzeiten) bleibt also gleich.

**Bei der Neuplatzierung** gilt: Bei einer ereignisgesteuerten Konstruktion wird
jeder LKW zum Zeitpunkt seiner Einplanung bereits gegen alle zu dem Zeitpunkt bekannten
Alternativen optimal platziert (frühestmöglicher Slot über alle Tore, gegeben die bis dahin
getroffenen Buchungen). Eine nachträgliche Neubetrachtung eines einzelnen LKW gegen die
*vollständige* Endkonfiguration prüft ihn gegen eine Buchungsmenge, die die ursprüngliche
(zum Einplanungszeitpunkt bekannte) Menge als Teilmenge enthält, plus alle später
hinzugekommenen Buchungen - niemals weniger. Mehr mögliche Hindernisse können den
frühestmöglichen Slot nur gleich lassen oder verschlechtern, nie verbessern. Deshalb kann eine
einzelne Neuplatzierung nie einen früheren Slot finden, als die Konstruktion bereits gefunden
hat (an 25 Zufallsinstanzen auch automatisch geprüft, `tests/test_oracle_tas.py`).

**Konsequenz:** Beide Varianten wurden nicht in die App übernommen. Die App bleibt bei
drei Konstruktionsheuristiken (FCFS, ERD, SPT) statt "Konstruktion + Verbesserung" wie bei
`dock-demo`. Über das Optimum sagt das nichts: Die drei Regeln garantieren es nicht.

## Qualität der drei Verfahren

Nachgemessen über je 120 Zufallsinstanzen (24-60 LKW, 2-4 Tore, 1-2 Stoßzeiten, Konzentration 0,5-1,0; je nach Instanzmischung und
Seed-Zuordnung schwanken die Werte um einige Minuten, die Größenordnung blieb in allen geprüften Mischungen gleich):

| Vergleich | Ergebnis |
|---|---|
| ERD vs. FCFS | ERD im Schnitt ~21-24 min kürzere Ø-Wartezeit, aber in ~11-15 von 120 Instanzen schlechter |
| SPT vs. ERD | SPT im Schnitt ~45-49 min kürzere Ø-Wartezeit, in keiner der 120 Instanzen schlechter (in einer unabhängigen Nachmessung über 1200 Instanzen derselben Mischung in 2 Fällen minimal schlechter: 3 bzw. 6 min Gesamtwartezeit) |
| SPT vs. FCFS | SPT im Schnitt ~69-71 min kürzere Ø-Wartezeit, in keiner der 120 Instanzen schlechter |

(Frühere Angaben von ~12 / ~15 / ~27 min stammten aus einer nicht reproduzierbaren Einzelmessung und wurden durch diese Nachmessung ersetzt.
Sie ist ein Mittel über Instanzen, kein Erwartungswert für ein bestimmtes Szenario.)

Keine der drei Heuristiken hat eine Optimalitätsgarantie bei unterschiedlichen
Freigabeterminen. Ohne Freigabetermine ist SPT optimal, auf einer Maschine (Smith 1956, zitiert
nach Lenstra und Shmoys) und in erweiterter Form auch auf mehreren identischen (Conway, Maxwell
und Miller 1967, zitiert nach Graham u. a.). In der Primäransicht gewinnt deshalb schlicht die
Methode mit der geringsten Ø-Wartezeit für das jeweilige Szenario, nicht immer dieselbe.

## Bewusst nicht enthalten (Scope-Entscheidung)

- Keine Pufferzeiten zwischen zwei LKW am selben Tor (direkt aneinander anschließende
  Bearbeitung ist erlaubt).
- Keine Torkompatibilität (nicht jedes Tor für jeden Fahrzeugtyp geeignet) als Nebenbedingung.
- Keine Verspätungen gegenüber einer harten Zusage (nur Wartezeit gegenüber dem Wunsch als
  Zielgröße) - eine Erweiterung um harte Deadlines wäre ein eigenständiges Teilproblem
  (Earliest-Due-Date-Familie statt Earliest-Release-Date-Familie).
- Keine mehrtägige Planung (ein einzelner Betriebstag).
- Kein Metaheuristik-Verfahren. Der Befund oben gilt nur für einzelnes Neuplatzieren und
  Tauschen; ob Verfahren helfen, die die Reihenfolge an einem Tor samt Startzeiten ändern oder
  Verschlechterungen zulassen, wurde nicht untersucht.

## Literatur

- J. K. Lenstra, D. B. Shmoys (Hrsg.): Elements of Scheduling,
  [arXiv:2001.06005](https://arxiv.org/abs/2001.06005) (Korollar 4.2, Satz 4.12; das Ergebnis
  von Satz 4.12 geht auf Lenstra, Rinnooy Kan und Brucker 1977 zurück)
- R. L. Graham, E. L. Lawler, J. K. Lenstra, A. H. G. Rinnooy Kan (1979): Optimization and
  approximation in deterministic sequencing and scheduling: a survey (gelesen in der
  Vorabfassung CWI BW 82/77, [ir.cwi.nl](https://ir.cwi.nl/pub/9688))

## 1. Lokal ausführen

```bash
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

pip install -r requirements.txt
streamlit run app.py
```

## 2. Tests ausführen

```bash
pip install -r requirements-dev.txt
pytest tests/ -v
```

66 Tests, laufen automatisch bei jedem Push/PR über GitHub Actions.

## 3. Kostenlos online stellen (Streamlit Community Cloud)

1. Diesen Ordner in ein GitHub-Repository hochladen.
2. Auf [share.streamlit.io](https://share.streamlit.io) anmelden.
3. "New app" → Repository und `app.py` als Hauptdatei → Deploy.

## 4. Anpassungsideen für später

- Pufferzeiten zwischen zwei LKW am selben Tor als Nebenbedingung.
- Harte Zusagen/Deadlines statt nur Wunschzeiten (Earliest-Due-Date-Familie zusätzlich zur
  Earliest-Release-Date-Familie).
- Torkompatibilität für bestimmte Fahrzeugtypen.
- Mehrtägige statt eintägige Planung, mit Übertrag nicht bedienter LKW auf den Folgetag.
- Test an einem echten Mobilgerät.
---

Diese Demo ist Teil des Portfolios von [Sebastian Hanisch](https://sebastianhanisch.net) – Operations Research und Machine Learning ([Über mich](https://sebastianhanisch.net/ueber-mich.html)). Mehr zum Thema: [Hof- und Yard-Management optimieren](https://sebastianhanisch.net/yard-management-optimierung.html).
