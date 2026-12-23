# claude-plugins – Hinweise für Claude Code

Dieses Repository ist nur der Marketplace `ohmtools`. Jedes Plugin liegt in
seinem eigenen Repository, `.claude-plugin/marketplace.json` verweist mit einer
Quelle `git-subdir` ohne `ref` darauf, also immer auf den Hauptzweig.
Änderungen an einem Plugin gehören in sein Repository.

| Plugin | Repository | Ordner |
|---|---|---|
| lernhelfer | ohmtools/lernhelfer | `lernhelfer/` |
| zeiteisen | ohmtools/zeiteisen | `skill/zeiteisen-generator/` |

- Ein neues Plugin bekommt einen Eintrag in `marketplace.json`, eine Zeile in
  der Tabelle im README und eine hier. Banner und Vorschaubild (`assets/`)
  nennen bewusst keine einzelnen Plugins.
- Doppelt und gleich zu halten: die Beschreibung jedes Plugins in
  `marketplace.json` und in seinem `plugin.json`, sein Ordner in
  `marketplace.json` und in seinem Repository, die Lizenz (`LICENSE`, README).
- Auf das README als Installationsanleitung verweisen im Lernhelfer
  `projektanweisung.md`, `helfen/SKILL.md` und `README.md`.
- Ein Plugin braucht ein eigenes Manifest `.claude-plugin/plugin.json` mit
  Skills, ohne lehnte Claude.ai Zeiteisen ab. Entscheidung des Nutzers:
  `git-subdir` statt Submodule, Manifest statt `"strict": false`.
- Prüf nach jeder Änderung mit `claude plugin validate .` und installier die
  Plugins zur Probe (`CLAUDE_CONFIG_DIR` auf einen leeren Ordner,
  `claude plugin marketplace add {ordner}`, `claude plugin install
  lernhelfer@ohmtools`). In Claude Code ging das am 2026-12-18 mit beiden. In
  Claude.ai ging die Installation des Lernhelfers.
- Abgleich in Claude.ai (Stand 2026-12-23, Test läuft): Vermutlich löst ihn nur
  ein Push in dieses Repository aus, nicht einer im Repository eines Plugins. Der
  installierte Lernhelfer war vom 2026-12-18, 23:47 Uhr, eine Minute nach dem
  letzten Commit hier, und spätere Commits in ohmtools/lernhelfer fehlten.
- Halte `README.md` kurz, und committe nicht ohne Freigabe des Nutzers.
- Das Repository eines Plugins muss SHA-1 nutzen. Mit SHA-256 findet Claude.ai
  den Commit nicht und bricht die Installation ab (2026-12-18).
- Bis zum 2026-12-18 lag der Lernhelfer hier (letzter Stand `802dd0a`). Sein
  Verlauf steht auch in ohmtools/lernhelfer.
