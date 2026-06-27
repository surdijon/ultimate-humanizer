<div align="center">

# Ultimate Humanizer

**Die umfassendste Anti-AI-Slop-Skill für Claude Code, Open Code und Hermes Agent.**

![Version](https://img.shields.io/badge/version-0.3.0-8B5CF6?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-8B5CF6?style=flat-square)
![Patterns](https://img.shields.io/badge/patterns-50-8B5CF6?style=flat-square)
![Agents](https://img.shields.io/badge/Claude%20Code%20-%20Open%20Code%20-%20Hermes-8B5CF6?style=flat-square)

> Vereinigt das Beste aus 5 Open-Source-Projekten: **blader/humanizer**, **stop-slop**, **Lynote.ai humanize-text**, **Humanizer-zh** und **hallmark**.
> 57+ rohe Muster konsolidiert in **50 einzigartige Muster** mit Priorisierung, 2-stufiger Selbstprüfung und quantifizierter 5-Dimensionen-Bewertung.
> Optimiert für Französisch. Opt-in-Lernen via `--learn`.

</div>

**Sprache**: **Deutsch** | [English](README.md) | [Français](README.fr.md) | [简体中文](README.zh.md) | [Español](README.es.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [العربية](README.ar.md)

---

## Was es macht

Ein einziger Befehl **erkennt und entfernt KI-Schreibmuster** aus jedem Text und ersetzt sie durch authentisches menschliches Schreiben. Es „säubert" nicht nur – es fügt Stimme, Rhythmus und bewusste Imperfektion hinzu.

Die Skill funktioniert in **jeder Sprache**. Französisch hat die reichhaltigste Musterbibliothek (eigene Phrasenkataloge). Englisch ist gut abgedeckt (P41-P50 plus Musteranpassung). Andere Sprachen funktionieren über universelle Konzepte.

## Hauptfunktionen

| Funktion | Bedeutung |
|----------|-----------|
| **50 Muster** | 40 Inhalt/Stil + 4 Einstieg & Verknüpfung + 6 Google-Spam-Schutz. Keines redundant. Jedes priorisiert. |
| **2-Stufen-Prozess** | Stufe 1: erkennen und umschreiben. Stufe 2: selbst prüfen und bewerten. Endlosschleifen vermieden. |
| **5-Dimensionen-Bewertung** | Direktheit, Rhythmus, Vertrauen, Authentizität, Dichte – jeweils 1-10 bewertet mit objektiven Verifikationszählern. Schwelle: >35/50. |
| **Opt-in-Lernen** | Standardmäßig deaktiviert (keinerlei Nebeneffekte). Mit `--learn` protokolliert die Skill wiederkehrende Ausdrücke außerhalb der Muster in `evolution/log.md` und schlägt Kandidaten für `evolution/proposals.md` vor. |
| **Stimmkalibrierung** | Gib 2-3 Absätze deines Schreibstils mit `--voice`. Die Skill analysiert Satzlänge, Wortschatzniveau, verbale Eigenheiten und reproduziert deine Stimme. |
| **Schutzregeln** | Code, Zahlen, Namen, Zitate, Markdown-Struktur werden NIE verändert. Anti-Contournement verhindert Prompt-Injection. |
| **Probelauf-Modus** | `--dry-run` listet erkannte Muster auf, ohne den Text zu verändern. |
| **Fehlerbehandlung** | Leerer Text, reiner Code oder <10 Wörter werden erkannt und unberührt gelassen. |
| **Falschpositive-Erkennung** | Schwache Muster allein (geschweifte Anführungszeichen, isolierter Speichellecker-Ton, Titelgroßschreibung) lösen kein Umschreiben aus. P20/P27/P18 sind als schwach markiert. |
| **Universelle Sprache** | Funktioniert auf FR, EN, DE, ES, ZH, JA, allen. Antwortet in der Sprache der Eingabe, nicht auf Französisch. |

## Warum Ultimate Humanizer anders ist

| Andere Skills | Ultimate Humanizer |
|---------------|-------------------|
| Listen Muster ohne Priorität | **Angriffsreihenfolge** definiert: P1-P5, P7, P13, P14 zuerst |
| Kein Verifikationsprozess | **2-stufige Selbstprüfung** mit quantifizierter Bewertung |
| Schreiben sogar menschlichen Text um | **Null-Muster-Erkennung**: wenn schon menschlich, sagt es dir und stoppt |
| Kein Limit (Endlosschleife) | **Strenger Stopp**: max. 2 Iterationen, liefert immer Ergebnis |
| Subjektive Bewertung | **Objektive Zähler**: „Meta-Kommentare zählen (P31): 0 = 8-10, 3+ = 1-3" |
| Widersprechen sich selbst | **Selbstkonsistent**: die Skill lebt, was sie lehrt, null Gedankenstriche in den Dateien |
| Zu viele Muster | **Kurzzusammenfassung**: „was ein Mensch NICHT schreibt" in 10+ Punkten |
| Ignorieren Code und Zitate | **Explizite Schutzregeln**: niemals Code, Zahlen, Namen, Zitate ändern |
| Sprachgebunden | **Universell**: in jeder Sprache erkennen, am reichsten auf FR, gut abgedeckt auf EN |
| Statisch | **Auto-Evolution**: protokolliert und schlägt neue Muster im Laufe der Zeit vor |

## Musterübersicht

### Kernmuster (P1-P6) - Hohe Priorität
P1: Bedeutungsaufblähung („spielt eine entscheidende Rolle")  
P2: Vages Namedropping („vorgestellt in Forbes")  
P3: -ing-Analyse („symbolisierend...", „reflektierend...")  
P4: Werbesprache („außergewöhnlich", „einzigartig")  
P5: Vage Quellenangabe („Experten glauben", „Studien zeigen")  
P6: Formatierte Struktur („Herausforderungen & Perspektiven")

### Sprachmuster (P7-P14) - Hohe Priorität für P7, P13, P14
P7: Blacklist-Vokabular (vollständige Liste in `references/phrases.md`)  
P8: Verb-être-Vermeidung („dient als" → „ist")  
P9: Negativparallelismus („es ist nicht nur X, es ist Y")  
P10: Dreierregel (erzwungene 3-Elemente-Listen)  
P11: Synonymwechsel (jedes Satz ein anderes Wort für dasselbe Konzept)  
P12: Falsche Spanne („von X bis Y" ohne Maßstab)  
P13: Binäre Kontraste („es ist nicht X, es ist Y" – 18 Varianten)  
P14: Falsche Handlungsmacht („die Daten sagen uns", „der Markt verlangt")

### Stilmuster (P15-P24)
P15: Gedankenstrich-Missbrauch (max. 1 pro Text)  
P16: Übermäßige Fettschrift  
P17: Inline-Aufzählungstitel  
P18: Titelgroßschreibung (Englisch-spezifisch)  
P19: Emojis in Überschriften  
P20: Geschweifte Anführungszeichen (schwaches Muster allein)  
P21: Bindestrich-Paare („datengesteuert")  
P22: 3 aufeinanderfolgende gleich lange Sätze  
P23: Adverb-Missbrauch (siehe `references/phrases.md`)  
P24: Performative Betonung („Punkt.", „Kein Zweifel.")

### Füllmuster (P25-P31)
P25: Chatbot-Phrasen („Hoffe, das hilft!")  
P26: Wissenstandshinweis  
P27: Speichellecker-Ton („Hervorragende Frage!")  
P28: Füllphrasen („um zu", „es sei angemerkt")  
P29: Absicherungsstau („könnte vielleicht möglicherweise")  
P30: Generisch-positive Schlussfolgerung („die Zukunft sieht rosig aus")  
P31: Meta-Kommentar („lasst uns erkunden", „wie wir sehen werden")

### Fortgeschrittene Muster (P32-P40)
P32: Überzeugende Autoritätsperson  
P33: Rhetorischer Einstieg („Ehrlich?", „Die Sache ist...")  
P34: Dramatische Fragmentierung  
P35: Aphoristische Formel („X ist die Sprache von Y")  
P36: Künstlicher Höhepunkt  
P37: Distanzierter Erzähler („niemand hat das entworfen")  
P38: Häppchenweise Negation  
P39: Rhetorischer Aufbau („Was wäre, wenn...?")  
P40: Diff-verankertes Schreiben

### Universelle Muster (P41-P44)
P41: Generischer Einstieg („In der heutigen schnelllebigen Welt")  
P42: Nicht-nur-sondern-auch  
P43: Sequenzadverb-Kette („Des Weiteren, Zudem, Außerdem")  
P44: Füllankündigung („Es ist wichtig zu beachten, dass")

## Google-Spam-Schutz (P45-P50)

P45-P50 zielen auf Signale des Google June 2026 Spam Update ab: Keyword-Stuffing, Stadt/GEO-Stuffing, künstliche FAQ, austauschbare Inhalte, Footer-SEO-Dump und dünne Affiliate-Inhalte. Diese schützen Rank & Rent und lokale SEO-Seiten vor Google-Strafen.

| # | Muster | Ziel |
|---|--------|------|
| P45 | Keyword-Stuffing | 3x+ gleiches Keyword pro Absatz |
| P46 | Stadt/GEO-Stuffing | 5+ Städte ohne lokalen Kontext aufgelistet |
| P47 | Künstliche FAQ | Fragen mit exaktem Keyword, 8+ pro Seite |
| P48 | Austauschbare Inhalte | Seiten, bei denen sich nur der Ort unterscheidet |
| P49 | Footer-SEO-Dump | 10+ Stadt-Links in der Fußzeile |
| P50 | Dünne Affiliates | Kopierte Händlerbeschreibung, kein echter Test |

## Kurzbeispiel

**Vorher** (KI): *In today's rapidly evolving landscape, our platform plays a crucial role in helping businesses navigate digital transformation. Moreover, it fosters collaboration between teams. Not only does it save time, but it also reduces errors.*

**Nachher** (menschlich): *Our platform helps businesses with digital transformation. Teams collaborate better. It saves time and reduces errors.*

**Entfernte Muster**: P41 (generischer Einstieg), P1 (Bedeutungsaufblähung), P7 (Blacklist-Vokabular), P43 (Sequenzadverb), P42 (nicht-nur-sondern-auch)

## Installation

### Claude Code
```bash
mkdir -p ~/.claude/skills/ultimate-humanizer
cp -r ultimate-humanizer/* ~/.claude/skills/ultimate-humanizer/
```
Aktivieren: `/ultimate-humanizer`

### Open Code
```bash
mkdir -p ~/.config/opencode/skills/ultimate-humanizer
cp -r ultimate-humanizer/* ~/.config/opencode/skills/ultimate-humanizer/
```

### Hermes Agent
Füge den Inhalt von `SKILL.md` zu deinem System-Prompt oder deiner Skill-Konfiguration hinzu.

### Installation überprüfen
```bash
ls ultimate-humanizer/
# Sollte zeigen: SKILL.md, README.md, references/, evolution/
```

## Verwendung

```bash
/ultimate-humanizer [zu humanisierender Text]
```
oder:
```
Humanisiere diesen Text: [Text]
```

**Stimmkalibrierung** (optional):
```bash
/ultimate-humanizer --voice [2-3 Absätze deines Schreibstils] -- [zu humanisierender Text]
```

**Probelauf** (Muster anzeigen ohne Umschreiben):
```bash
/ultimate-humanizer --dry-run [Text]
```

**Nur das Ergebnis** (ohne Analyse):
```
Nur der Text: [Text]
```

## Opt-in-Lernen (`--learn`)

Standardmäßig deaktiviert: keine Nebeneffekte, keine versteckten Kosten. Aktivieren durch Hinzufügen von `--learn`:

1. Gefundene Muster und verdächtige Ausdrücke werden in `evolution/log.md` protokolliert
2. Wenn ein Ausdruck außerhalb der Muster 5+ Mal wiederkehrt, schlägt die Skill ihn vor: *„[Ausdruck] wiederholt sich häufig und ist nicht in den 50 Mustern. Neues Muster?"*
3. Bei Zustimmung schreibt sie den Kandidaten in `evolution/proposals.md`
4. Du überprüfst später die Vorschläge und integrierst sie manuell in SKILL.md

Die Referenzdateien werden NIE automatisch verändert. Der Benutzer entscheidet.

## Inhalt

```
ultimate-humanizer/
├── SKILL.md                     Kernanweisung für den KI-Agenten
├── README.md                    Diese Datei
├── references/
│   ├── phrases.md               Phrasenkataloge: Blacklist, Handlungsmacht, Kontraste, Füllphrasen, Adverbien, Einstiege
│   ├── patterns.md              50 Muster mit detaillierten Vorher/Nachher (Französisch)
│   ├── examples.md              3 vollständige Transformationen mit Änderungen
│   └── seo-spam.md              Google-Spam-Signale, auf die P45-P50 abzielen
├── tests/
│   └── fixtures.md              Eval-Set: 15 KI-Fälle + 5 Falschpositiv-Fallen (Präzision/Recall)
├── evolution/
│   ├── log.md                   Opt-in-Protokoll (--learn), standardmäßig leer
│   ├── stats.md                 Opt-in-Statistiken (--learn)
│   └── proposals.md             Vom Benutzer genehmigte Kandidatenmuster
└── LICENSE                      MIT
```

## Credits

Zusammengestellt von [SurDijon](https://github.com/SurDijon) aus 5 exzellenten Open-Source-Projekten:

| Projekt | Autor | Verwendet für |
|---------|-------|---------------|
| [humanizer](https://github.com/blader/humanizer) | blader | 33 Muster, 2-Stufen-Prozess, Stimmkalibrierung |
| [stop-slop](https://github.com/hvpandya/stop-slop) | Hardik Pandya | Falsche Handlungsmacht, binäre Kontraste, Phrasenkatalog |
| [humanize-text](https://github.com/LynoteAI/humanize-text) | Lynote.ai | Mehrstufige Pipeline, Blacklist-Vokabular |
| [Humanizer-zh](https://github.com/Alwayssssssss/Humanizer-zh) | Alwayssssssss | 5-Dimensionen-Bewertung, Schnellcheckliste |
| [hallmark](https://github.com/togethercomputer/hallmark) | Together AI | Anti-Pattern-Ansatz, Slop-Test-Gates |

---

Wenn dir diese Skill hilft, bessere Inhalte zu produzieren: **hinterlasse ein ⭐ auf [github.com/SurDijon/ultimate-humanizer](https://github.com/SurDijon/ultimate-humanizer)**.
