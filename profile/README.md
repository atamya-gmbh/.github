# Willkommen bei ATAMYA Labs

Hier stellt die ATAMYA GmbH ihren Partnern Plugins, das Plugin Framework und Beispiele für die ATAMYA Product Cloud bereit. Ihr könnt den Code nutzen, in eigenen Kopien anpassen und in Kundenprojekten einsetzen.

## Was hier liegt

| Repo | Inhalt | Stand |
|---|---|---|
| `plugin-framework` | Plugin Framework für neue Plugins | folgt |
| `plugin-onboarding` | Datenimport in die Product Cloud | folgt |
| `plugin-portal` | Lieferanten- und Kundenportal | folgt |
| `beispiele-datenmodelle` | Beispiele für Datenmodelle | folgt |
| [`Workflows`](https://github.com/atamya-gmbh/Workflows) | Beispiele für Workflows | im Aufbau |

## Lizenz

> **Entwurf** – dieser Abschnitt ist noch nicht abgestimmt.

Alle Repos stehen unter der [Apache-Lizenz 2.0](LICENSE), sofern im Repo nichts anderes steht.

Ihr dürft:
- den Code nutzen, auch kommerziell und in Kundenprojekten
- ihn verändern und eure Fassung weitergeben

Dabei gilt:
- [`LICENSE`] und [`NOTICE`] bleiben in jeder Kopie und jeder Weitergabe enthalten.
- Geänderte Dateien kennzeichnet ihr als geändert.
- Name und Logo von ATAMYA sind Marken der ATAMYA GmbH. Die Lizenz erlaubt nicht, sie für eigene Produkte oder Plugins zu verwenden. Ein Hinweis wie „für die ATAMYA Product Cloud“ ist in Ordnung.
- Der Code kommt ohne Gewährleistung, so wie in der Lizenz beschrieben.

## Namensregeln

- Repo-Namen sind klein geschrieben und mit Bindestrich getrennt.
- Plugins heißen `plugin-<funktion>`, zum Beispiel `plugin-onboarding`. Gehört ein Plugin zu einem bestimmten System, kommt das System dazu: `plugin-shopware-export`.
- Beispiele heißen `beispiele-<thema>`.
- Im Text und in der Oberfläche heißt es immer „Plugin“, nicht „AddOn“ oder „Erweiterung“.

Für eure eigenen Repos empfehlen wir dasselbe Schema.

## Plugin Framework

Neue Plugins startet ihr mit dem Plugin Framework `plugin-framework` („Use this template“). Das neue Repo liegt dann in eurem eigenen Konto. Jedes Plugin-Repo enthält:

| Datei | Inhalt |
|---|---|
| [`README.md`] | Zweck, Servervoraussetzungen, Installation, Konfiguration, genutzte externe Dienste, Betrieb - (gerade geöffnet) |
| [`LICENSE`] | Apache-Lizenz 2.0, unverändert |
| [`NOTICE`] | Copyright und Hinweise auf Drittkomponenten |
| [`SECURITY.md`] | Wie man Sicherheitsprobleme meldet |
| `AGENTS.md` | Regeln für KI-Coding-Agents |
| `.gitignore` | Schließt Zugangsdaten, Daten und Builds aus |
| Secret-Scan | Prüft bei jedem Push, ob Zugangsdaten im Code stehen |

## Regeln

**Zugangsdaten**
- Zugangsdaten stehen nie im Klartext in einer Datei: nicht im Repo und nicht auf dem Server, auch nicht zum Testen. Sie kommen beim Start aus einem Secret-Manager. Im Repo steht nur, welche Zugangsdaten das Plugin braucht.
- Selbst erzeugte Passwörter und Schlüssel sind Zufallswerte mit mindestens 256 Bit, zum Beispiel aus `openssl rand -base64 32`.
- Zum Testen nutzt ihr eigene Test-Keys für ein Testsystem, nie Keys von Kunden.
- Ist doch ein Zugang bekannt geworden, macht ihr ihn sofort ungültig. Löschen allein reicht nicht.

**Daten**
- Keine Kundendaten in Repos: keine Kundennamen, echten Produktdaten, Lieferantendateien, Screenshots aus Kundensystemen oder Datenbank-Dumps. Testdaten sind erfunden.
- Keine persönlichen Daten: keine Namen, Mailadressen oder Telefonnummern von Kunden oder Mitarbeitenden, auch nicht in Beispielen oder Logs. Commits macht ihr mit eurer Firmenadresse oder der GitHub-noreply-Adresse, nicht mit einer privaten.
- Keine internen Adressen wie Hostnamen, IP-Adressen oder Links auf interne Tools.

**Technik**
- Die Product Cloud nur über die offizielle API ansprechen, nie direkt auf die Datenbank.
- Rate Limits einhalten: Bei HTTP 429 warten und mit wachsender Pause erneut versuchen. Die Grenzwerte stehen in der API-Doku.
- Mit großen Datenmengen rechnen. Was bei 1.000 Artikeln läuft, muss auch bei einer Million laufen.
- Drittkomponenten müssen mit der Apache-Lizenz 2.0 vereinbar sein. Komponenten unter GPL, AGPL, SSPL oder ähnlichen Lizenzen kommen nicht in Plugins.

**Zusammenarbeit**
- Die Repos hier pflegt ATAMYA. Partner können Schreibzugriff bekommen, Lesezugriff für viele Informationen ist public. Für einige spezielle Repos muß Lesezugriff angefordert werden.
- Fragen, Fehler und Wünsche schickt ihr als Ticket an den ATAMYA-Support (Jira). Nennt dabei das Repo und die Version. Verbesserungsvorschläge bauen wir selbst ein.
- Sicherheitsprobleme meldet ihr ebenfalls als Ticket, mit dem Vermerk „vertraulich“ (siehe `SECURITY.md`).

[`README.md`]: https://github.com/atamya-gmbh/.github/blob/main/profile/README.md
[`LICENSE`]: https://github.com/atamya-gmbh/.github/blob/main/profile/LICENSE
[`NOTICE`]: https://github.com/atamya-gmbh/.github/blob/main/profile/NOTICE
[`SECURITY.md`]: https://github.com/atamya-gmbh/.github/blob/main/SECURITY.md
