# Just Replay skill for AI assistants

Author / auteur : vyrriox.

- [English](#english)
- [Français](#français)

---

## English

This folder is an Agent Skill: it teaches an AI assistant how to use the MCP server of Just Replay to make videos
and pictures from your replays (cameras, actors, lights, titles, music, photos on a transparent background,
exports). It follows the open Agent Skills format: `SKILL.md` (a short front matter with `name` and
`description`, then the instructions) and a `references/` folder the assistant reads when it needs it.

- `SKILL.md`: the workflow, the units, good practice and the safeguards.
- `references/connect.md`: switching the server on and connecting a client.
- `references/tools.md`: every MCP tool with its arguments, generated from the mod's code at each release.
- `references/recipes.md`: worked scenes (orbit with a title, dialogue, trailer to music, transparent thumbnail)
  and the video format for each place it is seen.
- `references/setup.md`: help to set the mod up, settings profiles and common problems.
- `references/settings.md`: every setting of the mod, generated from its code.

First switch the MCP server on in the game and connect your assistant to it: see
[references/connect.md](references/connect.md). Or ask your assistant "help me set up Just Replay".

### Install

- **Claude Code**: copy the `just-replay` folder into `~/.claude/skills/` (every project) or into the
  `.claude/skills/` folder of a project. It is picked up at the next start; ask for a video and it is used.
- **Claude.ai and Claude Desktop**: zip the `just-replay` folder (the zip holds the folder, with `SKILL.md`
  inside it), then upload it in **Settings > Capabilities > Skills**. Skills need code execution switched on.
- **Codex**: copy the folder into `~/.agents/skills/` (every repository) or into `.agents/skills/` of a
  repository. Restart Codex if it does not show up.
- **Another assistant**: if it reads the Agent Skills format, put the folder where it looks for skills.
  Otherwise give it `SKILL.md` to read at the start of the conversation ("read this file and follow it"), and the
  files of `references/` when it asks for them.

Copy the folder of the release that matches your mod version: the tool list follows the mod.

---

## Français

Ce dossier est un Agent Skill : il apprend à un assistant IA à se servir du serveur MCP de Just Replay pour faire
des vidéos et des images à partir de tes replays (caméras, acteurs, lumières, titres, musique, photos sur fond
transparent, exports). Il suit le format ouvert Agent Skills : `SKILL.md` (un court en-tête avec `name` et
`description`, puis les consignes) et un dossier `references/` que l'assistant lit quand il en a besoin.

- `SKILL.md` : la marche à suivre, les unités, les bonnes pratiques et les garde-fous.
- `references/connect.md` : allumer le serveur et y brancher un client.
- `references/tools.md` : chaque outil MCP avec ses arguments, généré depuis le code du mod à chaque version.
- `references/recipes.md` : des scènes toutes faites (orbite avec un titre, dialogue, bande-annonce en musique,
  miniature transparente) et le format vidéo selon l'endroit où elle sera vue.
- `references/setup.md` : l'aide pour régler le mod, des profils de réglages et les problèmes courants.
- `references/settings.md` : chaque réglage du mod, généré depuis son code.

Allume d'abord le serveur MCP dans le jeu et branche ton assistant dessus : voir
[references/connect.md](references/connect.md). Ou demande à ton assistant « aide-moi à régler Just Replay ».

### Installation

- **Claude Code** : copie le dossier `just-replay` dans `~/.claude/skills/` (tous les projets) ou dans le
  dossier `.claude/skills/` d'un projet. Il est pris au prochain démarrage ; demande une vidéo et il sert.
- **Claude.ai et Claude Desktop** : fais un zip du dossier `just-replay` (le zip contient le dossier, avec
  `SKILL.md` dedans), puis envoie-le dans **Paramètres > Fonctionnalités > Skills**. Les skills demandent
  l'exécution de code activée.
- **Codex** : copie le dossier dans `~/.agents/skills/` (tous les dépôts) ou dans `.agents/skills/` d'un dépôt.
  Relance Codex s'il n'apparaît pas.
- **Un autre assistant** : s'il lit le format Agent Skills, mets le dossier là où il cherche ses skills. Sinon,
  donne-lui `SKILL.md` à lire en début de conversation (« lis ce fichier et suis-le »), et les fichiers de
  `references/` quand il les demande.

Prends le dossier de la version qui correspond à ton mod : la liste des outils suit le mod.
