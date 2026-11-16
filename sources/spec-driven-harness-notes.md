# Quelle (zu validieren, NICHT integriert): Erkenntnisse aus einem Spec-driven-Harness fuer Java/Spring-Backends

Status: Kandidat. Nichts davon ist in prompts/, agents/ oder extensions/ uebernommen.
Zweck: Thesen pruefen, danach einzeln entscheiden (uebernehmen / verwerfen). Alle Zahlen sind Angaben der Quelle, nicht von mir nachgemessen.

## These
Spec-driven (Story -> Plan -> Code) ist nicht der Unterschied. Der Unterschied: der Agent kann seine Arbeit selbst gegen harte, maschinelle Kriterien pruefen. Je weiter unten die Schicht, desto weniger haengt es vom Modell ab:
Prozess (Modell muss folgen) < Wissen (muss lesen) < Werkzeuge (Fakten statt Raten) < Maschine (bricht den Build) < CI (nicht verhandelbar).

## Kandidaten (je mit Pruefidee)

| # | Idee | Kern | Pruefidee |
|:--|:-----|:-----|:----------|
| 1 | Architektur als ausfuehrbare Grammatik | Hexagon + feste Suffixe (`*InPort`, `*UseCase`, `*OutPort`) als ArchUnit-Regeln; jede Meldung nennt Regel-ID, Regel und Ausweg | Eine Regel in einem Repo einfuehren, pruefen ob Agent sich per Meldung selbst korrigiert |
| 2 | Anti-Vakuum | Regel, die nichts zum Pruefen findet, ist ein Fehler, kein Gruen | Pruefen, ob eigene Checks leer gruen werden |
| 3 | Regeln werden selbst getestet | Je Regel eine Verstoss-Fixture, die sie rot machen muss, plus Positivkontrolle | Aufwand je Regel messen |
| 4 | Blackbox-Charakterisierung vor Umbau | REST rein, DB/Kafka raus; Verhalten fixieren, Verdrahtungstests duerfen sich aendern | Bei naechstem Refactoring ausprobieren |
| 5 | Golden Master + "Aufzeichnen, nicht korrigieren" | Auffaelliges festschreiben, in SUSPECTED-BUGS fuehren, erst nach Refactoring fixen | Passt zu Hotfix-Praeferenz (kleiner Diff) |
| 6 | Verhaltensinventar | Jedes sichtbare Verhalten -> Test als `Datei:Zeile`, Zaehlpruefung gegen Code | Nur bei groesseren Migrationen sinnvoll |
| 7 | Falsifier je Akzeptanzkriterium | Neue Tests gegen alten Code laufen lassen, muessen rot sein ("A check counts only after it has been red") | Kandidat fuer /test-Prompt |
| 8 | Coverage je Klasse | 85 % Line UND Branch pro Klasse statt Gesamtwert | Gegen Vorgabe 60 % abwaegen |
| 9 | Gate-Leiter | Inner Loop (scoped, nie Gate) / Wellen-Gate (ganzer Reactor, keine Skip-Flags) / PR-Gate (ohne Cache); "Gruen" nennt, was lief und was aus Cache kam | Kandidat fuer /build und /test |
| 10 | Build-Fallen im Skill | Alte jacoco.exec ohne clean = Scheinfehler; Daemon stirbt nach Testphase -> Exit 1 trotz gruen; `-am` baut keine Abhaengigen | Mit eigenen Erfahrungen abgleichen |
| 11 | Repo-AGENTS.md gewinnt gegen Skill | Guardrails + Pflicht-Greps (z.B. `@EventListener` -> AFTER_COMMIT pruefen) | Schon weitgehend Praxis |
| 12 | Reviewer = anderes Modell | Autor Claude, Pruefer GPT; Reviewer bekommt nur Diff + Kriterien, PR-Text nur als "Behauptung zum Widerlegen"; Auftrag "finde was falsch ist" | Kandidat fuer agents/reviewer |
| 13 | Schein-Gruen-Checkliste | Feld immer null, Fixture schon im Zielzustand, Mock ignoriert Input, ... | In /review aufnehmen |
| 14 | Fachlichkeit nur mit Quelle | Keine Geschaeftsregel aus Klassennamen; Widerspruch Skill/Code melden statt still aufloesen | Passt zu grounded-problem-solving |
| 15 | Eskalationsstufen | Fachliche Fragen an Mensch, technische entscheidet Orchestrator mit Nutzer; "Sieht gut aus" ist keine Freigabe | Gate-Formulierung pruefen |
| 16 | Lernen aus Pannen | Observer notiert Panne; ab 2 unabhaengigen Sichtungen Regelvorschlag, Uebernahme nur nach Freigabe (26 Beobachtungen, 12 uebernommen) | Entspricht Memory-Disziplin |
| 17 | Konfigurieren statt bauen | Nur bauen, was ein echter Vorfall belegt; lange Marktliste bewusst verworfen | Leitlinie fuer Harness-Ausbau |
| 18 | Kein RAG/Memory-DB | Kuratiertes Wissen ~4000 Tokens als Dateien im Repo; Aenderung = freigegebener Git-Diff (Schutz gegen vergiftetes Gedaechtnis) | Bestaetigt Datei-Memory |
| 19 | Kontext phasenweise laden | Pflichtlektuere (~49k Tokens) nicht komplett beim Start, sonst Regelverlust nach Kompaktierung | Skill-Ladestrategie pruefen |
| 20 | Wirkung messen ohne Eigenbau | Rote CI-Laeufe je PR (`gh run list`), Dauer je Story, 5 vs. 5 Stories vergleichen | Leichtgewichtig |

## Gemessene Angaben der Quelle (ungeprueft)
- Wellen-Gate ganzer Reactor: 4:50 min mit Build-Cache, 14:44 min seriell kalt. Lauf mit `-DskipTests` wird vom Cache nicht wiederverwendet.
- Teuerste Pannen kamen aus zu schmalem Gate, nicht aus schlechtem Code.
- Golden Master: 318 Szenarien, IT-Coverage 63 % -> 76 %.
- 31-35 ArchUnit-Regeln, je Regel Verstoss-Fixture.

## Architektur-Argument (Hexagon + DDD fuer Agents)
Ort ableitbar statt gesucht; kleiner abgeschlossener Aenderungsumfang (disjunkte Datei-Ownership je Welle); stabile Raender = stabile Blackbox-Tests; reiner Kern (kein Spring/Uhr) schnell pruefbar; eine Sprache von Story bis Report; maschinell pruefbar. Preis: mehr Dateien/Boilerplate (fuer Agents billig, Mehrdeutigkeit ist teuer).

## Bewusst verworfen laut Quelle (mit Wiedervorlage)
Error Prone/NullAway (erst bei NPE in Produktion), PIT (erst bei wiederholt schwachen Tests), eigene Gate-/Falsifikations-Tools, CODEOWNERS fuer Regeldateien, Spec Kit/Kiro/BMAD/OpenSpec, jqwik, Memory-Produkte (Mem0, Letta, Zep).

## Offene Validierungsfragen
- Gilt das ausserhalb Java/Maven-Monorepos?
- Ist ein zweites Modell als Reviewer hier verfuegbar/sinnvoll?
- Welche 2-3 Punkte haben den besten Nutzen/Aufwand (Vorschlag: 7, 9, 13)?
