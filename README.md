# MyClaudeSkills

Le mie skill personali per Claude Code, distribuite come **marketplace di plugin**: si installano da GitHub su qualsiasi PC con due comandi e si aggiornano con un push.

## Contenuto

| Plugin | Skill | Comando | A cosa serve |
|---|---|---|---|
| `second-brain` | `setup-brain` | `/second-brain:setup-brain` | Configura un progetto per lavorare in modo strutturato tra una sessione e l'altra: `CLAUDE.md` con le regole di lavoro, documentazione di progettazione in `docs/` (diagrammi C4 con Structurizr), `PIANO_DI_LAVORO.md` con il metodo feature → task → sottotask, `DIARIO_DI_LAVORO.md` |

## Installazione (su ogni PC, una volta sola)

Dentro Claude Code:

```
/plugin marketplace add TMaTTeO99/MyClaudeSkills
/plugin install second-brain@my-claude-skills
```

Il repository è privato: sul PC git deve già avere accesso al tuo account GitHub, con le stesse credenziali che usi per il push.

## Aggiornamento

Dopo aver pushato una modifica, sugli altri PC:

```
/plugin marketplace update my-claude-skills
```

## Struttura

```
MyClaudeSkills/
├── .claude-plugin/
│   └── marketplace.json          elenco dei plugin del repository
└── plugins/
    └── <plugin>/                 un plugin = un gruppo di skill affini
        ├── .claude-plugin/
        │   └── plugin.json       nome, descrizione, versione del plugin
        └── skills/
            └── <skill>/
                └── SKILL.md      la skill: intestazione (name, description) + istruzioni
```

## Aggiungere una skill

- **Affine a un plugin esistente**: crea `plugins/<plugin>/skills/<nuova-skill>/SKILL.md` e aumenta `version` in `plugin.json`.
- **Di un altro genere**: crea un nuovo plugin in `plugins/<nuovo-plugin>/` (con il suo `.claude-plugin/plugin.json` e la cartella `skills/`) e aggiungilo all'elenco `plugins` di `.claude-plugin/marketplace.json`.

Poi commit e push; sugli altri PC `/plugin marketplace update my-claude-skills` (e `/plugin install` per un plugin nuovo).

Ogni `SKILL.md` inizia con un'intestazione:

```markdown
---
name: nome-della-skill
description: cosa fa e quando usarla (è quello che Claude legge per decidere quando caricarla)
---
```
