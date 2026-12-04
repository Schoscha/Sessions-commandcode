# Sessions — Anleitung

Hier liegen die Gesprächs-Sessions von Command Code (und, je nach Repo, der
anderen Agenten) als Sicherung. Dieses README erklärt, wie man sie sichert,
wiederfindet und zurückholt.

**Kurzfassung:**

```bash
session-upload --agent commandcode
```

Das war's. Alles Weitere unten.

---

## 1. Was ist das hier?

Jede Unterhaltung mit einem Agenten wird auf dem VPS als Datei gespeichert. Diese
Dateien werden hier versioniert abgelegt — damit nichts verloren geht, auch wenn
ein Terminal-Fenster geschlossen wird oder eine Sitzung abstürzt.

- **Ein Repo pro Agent**, privat. Dieses hier: `Sessions-commandcode`.
- **Keine Automatik.** Kein Cronjob, kein Timer, kein Hook. Es wird nur
  gesichert, wenn jemand den Befehl aufruft. Das ist Absicht.
- **Nur Sessions.** Keine Projektdateien, keine Schlüssel, keine Caches.

## 2. Was liegt im Repo?

```
INDEX.md                     Übersicht: Projekte und alle Sessions mit Link
sessions/<projekt>/<datei>   Die Session-Dateien selbst
README.md                    Diese Anleitung
```

`INDEX.md` wird bei jedem Lauf neu erzeugt. Es listet oben die Projekte
(Arbeitsverzeichnisse) mit Anzahl und Datum, darunter jede einzelne Session mit
Größe, Zeitpunkt und relativem Link. **Nicht von Hand bearbeiten** — wird
überschrieben.

Die Namen der Projektordner sind aus dem Arbeitsverzeichnis abgeleitet, z. B.
`root` für `/root` oder `-home-sascha-central` für ein Projekt unter `/home`.

## 3. Sichern

### Der Befehl

```bash
session-upload --agent <agent>
```

Gültige Agenten:

| Agent | Wo die Sessions liegen (VPS) |
| --- | --- |
| `commandcode` | `/root/.commandcode/projects/` |
| `claude` | `/root/.claude/projects/` |
| `codex` | `/root/.codex/sessions/` |
| `gemini` | `/root/.gemini/antigravity/conversations/` |
| `opencode` | `/root/.local/share/opencode/` |
| `kimi` | `/root/.kimi-code/sessions/` |
| `cline` | `/root/.cline/data/sessions/` |
| `hermes` | `/root/.hermes/sessions/` |

Das Skript liegt auf dem VPS unter
`/opt/skills/session-upload/scripts/session-upload.sh`; der kurze Befehl
`session-upload` in `/usr/local/bin` zeigt darauf.

### Optionen

| Option | Wirkung |
| --- | --- |
| `--dry-run` | Zeigt nur, was gepusht würde. Ändert nichts. |
| `--repo <url>` | Anderes Ziel-Repo statt `Schoscha/Sessions-<agent>` |
| `--big` | Dateien über 20 MB zusätzlich ungepackt ablegen (Repo wächst stark) |
| `--force` | Pusht trotz Verdacht auf Zugangsdaten — nur mit ausdrücklichem Ok |

### Beispiele

```bash
# Command-Code-Sessions sichern
session-upload --agent commandcode

# erst schauen, ob sich etwas geändert hat
session-upload --agent claude --dry-run

# Claude sichern (Achtung: ~500 MB, wird gepackt)
session-upload --agent claude
```

### Was dabei passiert

1. Der Agent wird seinem Session-Ordner zugeordnet.
2. Es wird geprüft, ob das Ziel-Repo existiert. **Fehlt es, wird es nicht
   angelegt** — das Skript nennt Name, Sichtbarkeit und Anlege-Link und hört auf.
3. Eine Arbeitskopie unter `/root/sessions-repos/Sessions-<agent>/` wird auf den
   Stand von GitHub gebracht.
4. Die Session-Dateien werden kopiert. Ab 20 MB werden sie mit `gzip -9` gepackt
   (`.gz`), damit das Repo nicht überläuft.
5. SQLite-Datenbanken (opencode, Gemini) werden über `sqlite3 .backup` konsistent
   gesichert, nicht als halb geschriebene `-wal`/`-shm`-Reste.
6. `INDEX.md` wird neu gebaut.
7. **Zugangsdaten-Prüfung.** Findet das Skript echte Schlüssel, bricht es ab.
8. Commit und Push auf `main`.

## 4. Was das Skript meldet

| Meldung | Bedeutung | Was tun |
| --- | --- | --- |
| `OK: gepusht nach …` | fertig | nichts |
| `Keine Änderungen` | alles war schon gesichert | nichts |
| `KEINE SESSIONS: …` | dieser Agent hat hier keine Sessions | Agent oder Ordner prüfen |
| `KEIN REPO: …` | Repo fehlt oder kein Schreibrecht | Repo privat anlegen, Befehl wiederholen |
| `WARNUNG: Mögliche Zugangsdaten` | ein Schlüssel steckt in einer Session | prüfen, nicht ungefragt `--force` |
| `Abbruch ohne Push` | Wächter hat zugeschlagen | Ursache klären |

Ausstiegscodes: `0` ok · `1` keine Sessions · `2` falscher Agent ·
`3` Zugangsdaten-Verdacht · `4` kein Repo.

## 5. Ein neues Repo für einen Agenten anlegen

Das Skript legt **nichts von allein** an. Wenn `KEIN REPO` kommt:

1. https://github.com/new öffnen
2. Name: `Sessions-<agent>` (z. B. `Sessions-claude`)
3. **Private** wählen — Sessions enthalten interne Arbeit
4. Anlegen, dann `session-upload --agent <agent>` erneut ausführen

Der SSH-Key auf dem VPS (`/root/.ssh/github_sk`) ist als `Schoscha`
authentifiziert und braucht Schreibrecht auf das Repo.

## 6. Eine Session wiederfinden

`INDEX.md` öffnen und in der Spalte **Datei** auf den Namen klicken. Es öffnet
sich die rohe JSONL-Datei (eine JSON-Zeile pro Ereignis im Gespräch).

Alternativ direkt im Repo:

```bash
git log --oneline                # Verlauf der Sicherungen
git show HEAD:INDEX.md           # Übersicht vom letzten Stand
```

## 7. Eine Session zurückholen

Das hängt vom Agenten ab. Grundsätzlich gilt: die Datei an ihren
Original-Ort zurücklegen, dann im Agenten die Session wieder öffnen.

### Command Code

```bash
# Sicherung aus dem Repo an den Original-Ort kopieren
cp /root/sessions-repos/Sessions-commandcode/sessions/root/<id>.jsonl \
   /root/.commandcode/projects/root/

# im passenden Verzeichnis starten und fortsetzen
cd /root && cmd -c        # letzte Session
cd /root && cmd -r        # Auswahl-Liste
cd /root && cmd --session <id-anfang>
```

Wichtig: Command Code findet Sessions **nur im Arbeitsverzeichnis, in dem es
gestartet wurde**. Also aus demselben Ordner starten wie damals, sonst bleibt
die Session unsichtbar. In einer laufenden Sitzung: `/resume`.

Die `.meta.json` daneben liefert Titel und Modell — am besten mitkopieren.

### Claude

```bash
cp <id>.jsonl /root/.claude/projects/<projekt-slug>/
claude --resume
```

### Andere Agenten

Sinngemäß gleich: Datei an den in Abschnitt 3 genannten Quellordner
zurücklegen, dann im Agenten die Session-Liste öffnen. Bei SQLite-Agenten
(opencode, Gemini) die `.db`-Sicherung an ihren Platz zurücklegen, solange der
Agent nicht läuft.

## 8. Große Sessions

Claude-Transkripte werden einzeln bis zu 80 MB groß; gepackt sind es ~46 MB.
Deshalb packt das Skript automatisch ab 20 MB. Die Rohfassungen bleiben auf dem
VPS liegen, im Repo steht dann `<datei>.gz`.

Entpacken zum Lesen:

```bash
gzip -dk <datei>.gz          # behält das Original
gzip -dc <datei>.gz | less   # nur ansehen
```

Mit `--big` liegen beide Fassungen im Repo — das bläht den Klon auf hunderte MB
auf. Vorher überlegen, ob es nötig ist.

## 9. Zugangsdaten

Sessions enthalten mitunter Befehle, Protokolle und Konfigurationen. Das Skript
prüft deshalb vor jedem Push auf echte Schlüssel (`sk-ant-api03-`, `sk-proj-`,
`sk-or-v1-`, `ghp_`, `github_pat_`, `xoxb-`, `AKIA`, Private-Key-Blöcke …) und
bricht bei einem Treffer ab.

Projektnamen wie `sk-film-vollstaendige100s` werden bewusst **nicht** als
Schlüssel gewertet — die Prüfung schaut auf Präfix und Form (Groß-, Kleinbuchstaben
und Ziffern gemischt), nicht nur auf `sk-`.

Trotzdem: Diese Repos sind privat, aber nicht verschlüsselt. Wer Zugriff auf den
GitHub-Account hat, kann die Sessions lesen.

## 10. Grenzen

- **Nur auf Zuruf.** Wer eine Automatik will, muss sie ausdrücklich beauftragen.
- **Kein Force-Push, kein Umschreiben der Historie.** Jede Sicherung ist ein
  eigener Commit; nichts wird überschrieben.
- **Kein Löschen.** Sessions, die auf dem VPS verschwinden, bleiben im Repo
  stehen. Das Skript entfernt keine Dateien.
- **Arbeitskopie, kein zweiter Speicherort.** `/root/sessions-repos/` ist nur
  Zwischenstation; maßgeblich ist das Repo und der Original-Ort auf dem VPS.
