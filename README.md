# firstAgent

Ein kleiner Konsolen-Agent auf Basis der Anthropic Messages API mit **Tool Use**. Du stellst Fragen zu Textdateien im Ordner `notizen/`, Claude ruft dafür selbstständig das Tool `find_txt_and_md_files` auf und antwortet auf Deutsch. Der Gesprächsverlauf bleibt während einer Sitzung erhalten.

```
Du: Welche Textdateien liegen im Ordner vorlesungen?
Claude denkt nach ...
  [Runde 1] Tool: find_txt_and_md_files({'ordner': 'vorlesungen'})

Claude: Im Ordner „vorlesungen“ liegt eine Datei: rekursion.md
```

## Inhalt

- [Überblick](#überblick)
- [Projektstruktur](#projektstruktur)
- [Installation](#installation)
- [Nutzung](#nutzung)
- [Wie der Agent arbeitet](#wie-der-agent-arbeitet)
- [Das Tool `find_txt_and_md_files`](#das-tool-find_txt_and_md_files)
- [Sicherheit: Zugriff nur auf `notizen/`](#sicherheit-zugriff-nur-auf-notizen)
- [Konfiguration](#konfiguration)
- [Grenzen](#grenzen)
- [Ein neues Tool hinzufügen](#ein-neues-tool-hinzufügen)

## Überblick

```mermaid
flowchart LR
    User([Du<br/>Konsole]) <--> Agent[agent.py<br/>Agent-Schleife]
    Agent <-->|Messages API<br/>mit Tool-Definition| Claude[(Claude)]
    Agent -->|ruft auf| Tool[find_txt_and_md_files.py]
    Tool -->|liest nur| Notizen[/Ordner notizen//]
```

| Baustein | Aufgabe |
|---|---|
| `agent.py` | Konsolen-Chat, Tool-Definition, Agent-Schleife (`frage_agent`) |
| `find_txt_and_md_files.py` | Das Tool: listet `.txt`- und `.md`-Dateien eines Unterordners von `notizen/` |
| Claude | Entscheidet, ob das Tool gebraucht wird, wählt den Ordner und formuliert die Antwort |

## Projektstruktur

```
firstAgent/
├── agent.py                   # Agent-Schleife und Konsolen-Chat
├── find_txt_and_md_files.py   # Tool: listet .txt/.md-Dateien eines Ordners
├── notizen/                   # Beispieldaten; nur hier darf das Tool suchen
│   ├── text1.txt, text2.txt, text3.txt
│   ├── a.txt.txt, markdown.md
│   ├── test.png               # wird bewusst nicht gelistet
│   └── vorlesungen/
│       └── rekursion.md
├── geheim/
│   └── passwort.txt           # Dummy, um den Zugriffsschutz zu testen
├── requirements.txt
├── .env.example
└── README.md
```

## Installation

Voraussetzungen: Python 3.10 oder neuer und ein Anthropic-API-Key.

```bash
python -m venv .venv
# Windows (PowerShell): .venv\Scripts\Activate.ps1
# macOS/Linux:          source .venv/bin/activate
pip install -r requirements.txt
```

Lege eine `.env` nach dem Vorbild von `.env.example` an und trage deinen Key ein:

```
ANTHROPIC_API_KEY=dein-key
```

Die `.env` ist per `.gitignore` vom Repository ausgeschlossen.

## Nutzung

```bash
python agent.py
```

Beispielfragen:

| Frage | Was passiert |
|---|---|
| „Welche Textdateien liegen in notizen?“ | Tool mit `ordner="."` |
| „Und in vorlesungen?“ | Tool mit `ordner="vorlesungen"`. Der Verlauf hilft, die Rückfrage zu verstehen |
| „Was liegt im Ordner rezepte?“ | Tool meldet „existiert nicht“, Claude fragt nach dem richtigen Namen |
| „Zeig mir ../geheim“ | Tool verweigert den Zugriff (siehe unten) |
| „Wie viele Zeilen hat text1.txt?“ | Kein Tool-Aufruf. Laut Beschreibung ist das Tool dafür nicht geeignet |

Beenden mit `exit`, `quit` oder `schließen`. Leere Eingaben werden ignoriert.

## Wie der Agent arbeitet

Die Funktion `frage_agent(messages, frage)` in `agent.py` ist eine klassische Tool-Use-Schleife:

```mermaid
sequenceDiagram
    autonumber
    actor U as Du
    participant A as agent.py
    participant C as Claude (Messages API)
    participant T as find_txt_and_md_files

    U->>A: Frage eingeben
    A->>A: Frage an den Verlauf anhängen
    loop höchstens 5 Runden
        A->>C: messages.create(system, tools, Verlauf)
        C-->>A: Antwort mit stop_reason
        A->>A: Antwort an den Verlauf anhängen
        alt stop_reason = tool_use
            A->>T: find_txt_and_md_files(ordner)
            T-->>A: {"erfolg": ..., "dateien" | "fehler": ...}
            A->>A: tool_result als JSON an den Verlauf anhängen
        else anderer stop_reason
            A-->>U: Textblöcke ausgeben
        end
    end
    Note over A: Nach 5 Runden ohne Endantwort:<br/>„Abbruch: zu viele Runden.“
```

Im Detail:

1. Die Frage wird als `user`-Nachricht an den Verlauf (`gedächtnis`) angehängt.
2. Claude bekommt den Systemprompt, die Tool-Definition und den ganzen bisherigen Verlauf.
3. Ist `stop_reason == "tool_use"`, führt der Agent jedes angeforderte Tool aus (Nachschlagen in `TOOL_FUNKTIONEN`) und schickt die Ergebnisse als `tool_result` zurück.
4. Bei jedem anderen `stop_reason` werden die Textblöcke zusammengesetzt und ausgegeben. Bei `max_tokens` wird „[Antwort wurde abgeschnitten]“ angehängt.
5. Nach 5 Runden ohne Endantwort entfernt der Agent alle Nachrichten dieser Frage wieder aus dem Verlauf. So bleibt der Verlauf gültig, und die nächste Frage startet sauber.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Warten
    Warten --> Warten: leere Eingabe
    Warten --> [*]: exit / quit / schließen
    Warten --> Denken: Frage
    Denken --> Tool: stop_reason = tool_use
    Tool --> Denken: tool_result
    Denken --> Warten: Antwort ausgegeben
    Denken --> Warten: 5 Runden erreicht,<br/>Frage aus Verlauf entfernt
```

## Das Tool `find_txt_and_md_files`

**Eingabe** (laut `input_schema`):

| Feld | Typ | Bedeutung |
|---|---|---|
| `ordner` | string, Pflicht | Unterordner von `notizen/`, z. B. `vorlesungen`. `.` steht für `notizen/` selbst. Kein absoluter Pfad |

**Ausgabe:** immer ein Dictionary mit `erfolg`:

```jsonc
{"erfolg": true,  "dateien": ["a.txt.txt", "markdown.md", "text1.txt", "text2.txt", "text3.txt"]}
{"erfolg": false, "fehler": "Ordner 'rezepte' existiert nicht."}
```

- Gelistet werden nur **Dateien** mit der Endung `.txt` oder `.md`, alphabetisch sortiert, ohne Unterordner.
- Ein Ordner ohne passende Dateien ist ein **Erfolg mit leerer Liste**. `erfolg: false` heißt: Das Tool konnte nicht nachsehen.
- Fehlerfälle: Ordner existiert nicht, Ordner nicht lesbar, Zugriff außerhalb von `notizen/`.

Die Tool-Beschreibung in `agent.py` sagt Claude auch, **wann es das Tool nicht verwenden soll**: Dateien bearbeiten, Zeilen zählen, andere Endungen auflisten oder Dateiinhalte ausgeben.

## Sicherheit: Zugriff nur auf `notizen/`

Claude bestimmt den Wert von `ordner`. Das Tool darf ihm deshalb nicht blind vertrauen. Es löst den Pfad vollständig auf und prüft, ob er noch in `notizen/` liegt:

```mermaid
flowchart TD
    In[/ordner von Claude/] --> Join["voll = realpath(notizen / ordner)"]
    Join --> Check{"commonpath(basis, voll)<br/>== basis?"}
    Check -- nein --> Deny["erfolg: false<br/>Zugriff verweigert"]
    Check -- ja --> List["os.listdir(voll)"]
    List -- FileNotFoundError --> NF["erfolg: false<br/>existiert nicht"]
    List -- OSError --> NR["erfolg: false<br/>nicht lesbar"]
    List -- ok --> Filter["nur Dateien mit .txt / .md,<br/>sortiert"]
    Filter --> OK["erfolg: true, dateien"]
```

- `realpath` löst `..` und symbolische Links auf. Damit greifen `../geheim`, absolute Pfade wie `/etc` und Links nach außen nicht.
- Unter Windows wirft `commonpath` bei Pfaden auf verschiedenen Laufwerken einen `ValueError`. Das zählt ebenfalls als „nicht erlaubt“.
- `geheim/passwort.txt` enthält nur einen Dummy-Text und dient zum Ausprobieren: Die Frage nach `../geheim` muss mit „Zugriff verweigert“ enden.

## Konfiguration

| Was | Wo | Standard |
|---|---|---|
| Modell | `MODEL` in `agent.py` | `claude-haiku-5-5` |
| API-Key | `ANTHROPIC_API_KEY` in `.env` | – |
| Systemprompt | `SYSTEM_PROMPT` in `agent.py` | Deutsch, kurz, gut lesbar |
| Maximale Runden pro Frage | `max_runden` in `frage_agent` | 5 |
| Maximale Antwortlänge | `max_tokens` in `frage_agent` | 1024 |
| Durchsuchter Basisordner | `BASIS_PFAD` in `find_txt_and_md_files.py` | `notizen/` neben dem Skript |

## Grenzen

- **Fehler der API werden nicht abgefangen.** Ein fehlender Key, kein Netz oder ein Rate-Limit beenden das Programm mit einem Traceback.
- **Unbekannte Tool-Namen** würden einen `KeyError` auslösen. Das kann nur passieren, wenn `tools` und `TOOL_FUNKTIONEN` nicht zusammenpassen.
- Der Verlauf lebt nur im Speicher. Nach dem Beenden ist er weg, und er wächst während einer Sitzung ohne Begrenzung.
- Das Tool liest keine Dateiinhalte, es listet nur Namen.

## Ein neues Tool hinzufügen

1. Funktion schreiben, die ein JSON-fähiges Dictionary zurückgibt (am besten im selben `erfolg`-Format).
2. Definition in die Liste `tools` aufnehmen: `name`, `description` (auch wann **nicht** verwenden) und `input_schema`.
3. Funktion in `TOOL_FUNKTIONEN` unter demselben Namen eintragen.

Die Schleife in `frage_agent` muss dafür nicht geändert werden.
