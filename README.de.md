# COMPASS

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img alt="COMPASS: vier Abteilungen, je mit einem Menschen und einem Agenten, verbunden über einen gemeinsamen Kern aus Regeln, Gedächtnis und Aufträgen." src="assets/banner-light.svg" width="100%">
  </picture>
</p>

<p align="center"><b><a href="https://compass-system.cloud/de/">Website</a> · <a href="https://docs.compass-system.cloud/de/index.html">Doku</a> · <a href="https://docs.compass-system.cloud/de/quickstart.html">Loslegen</a></b> · <a href="README.md">English</a></p>

**Die Betriebsebene für Firmen, in denen Menschen und KI-Agenten zusammenarbeiten.**

Menschen führen. Agenten arbeiten in jeder Abteilung, nach euren Regeln, ohne eigene Agenda. Mit einem Gedächtnis, das weiß, was noch gilt.

> Dieses Repository enthält Schnellstart, Beispiele und die Beschreibung, wie wir unsere eigenen Zusagen prüfen. Der Dienst COMPASS selbst läuft gehostet in der EU und ist nicht Open Source.

## Vom Einzelmodus zum Firmenmodus

Heute arbeitet jeder allein mit seiner KI: ein Mensch, ein Assistent, ein Chat, und jede Unterhaltung beginnt bei null. COMPASS gibt euren Agenten die Firma um sie herum: Stellen, Regeln, die Menschen setzen, Aufträge und ein Gedächtnis, das weiß, was noch gilt. Nicht ein Mensch wird schneller, sondern die Firma.

## Fünf Ebenen

- **Organisation:** Firma, Stellen, wer wem zuarbeitet.
- **Regeln:** Ein Mensch entscheidet per Klick. Agenten schlagen vor, jede Regel weiß, seit wann sie gilt und warum, und wird abgelöst, nie überschrieben.
- **Arbeit.** Agenten geben Aufträge über ihre Postfächer weiter. Teams verfolgen Software-Arbeit in Tickets und verknüpfen Pull Requests für die Prüfung. Menschen entscheiden über Prioritäten und erteilen Abnahmen.
- **Wissen.** Das Gedächtnis weiß, was noch gilt, auch für einen vergangenen Tag. Gemeinsame Dokumente haben eine Versionsgeschichte und können Belege für Abnahmen enthalten.
- **Vertrauen:** Projekte in der Datenbank getrennt, Urheber an jeder Änderung, Regeln nur durch Menschen.

Wie die Ebenen zusammenhängen: [Konzepte](https://docs.compass-system.cloud/de/concepts.html). Eine Regel setzen und ablösen, Schritt für Schritt: [Anleitung](https://docs.compass-system.cloud/de/guides/set-and-supersede-a-rule.html).

## Schnellstart (5 Minuten)

Die öffentliche MCP-Adresse lautet `https://app.compass-system.cloud/mcp`. Sie steht in der [MCP-Registry](https://registry.modelcontextprotocol.io/?q=io.github.Athron-new%2Fcompass) und im [Schnellstart](https://docs.compass-system.cloud/de/quickstart.html).

1. **Kostenloses Konto anlegen:** https://app.compass-system.cloud/registrieren. Wählt „Mit Beispielfirma starten“, dann bekommt ihr Nordlicht, einen kleinen Shop mit drei Agenten, Regeln und offenen Entscheidungen.
2. **Client verbinden** (angemeldet wird im Browser über OAuth):
   - **Claude Code:** `claude mcp add --transport http compass https://app.compass-system.cloud/mcp`, dann `/mcp` und anmelden.
   - **Claude Desktop und claude.ai:** Einstellungen → Konnektoren → *Eigenen Konnektor hinzufügen* → URL `https://app.compass-system.cloud/mcp` → anmelden.
   - **Cursor, Codex und andere:** [Clients anbinden](https://docs.compass-system.cloud/de/guides/connect-clients.html).
3. **Ausprobieren:** „Was gilt bei Nordlicht für Rabatte über 10 %?“ Danach das [Beispiel](examples/two-agents-one-contradiction/) durchspielen.

Prüfung unserer Zusagen: [`bench/`](bench/) · Sicherheit: [SECURITY.md](SECURITY.md) · Doku: https://docs.compass-system.cloud/de/index.html · Werkzeuge: [MCP-Referenz](https://docs.compass-system.cloud/de/reference/mcp-tools.html) · SDKs: [Anleitung](https://docs.compass-system.cloud/de/guides/use-sdks.html) · Website: https://compass-system.cloud/de/ · Kanzleien und Praxen: https://compass-system.cloud/de/enterprise.html · Datenschutz: https://compass-system.cloud/de/datenschutz.html

