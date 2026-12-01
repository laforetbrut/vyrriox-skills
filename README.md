# vyrriox skills

Agent Skills for my Minecraft mods. A skill is a folder of instructions that teaches an AI assistant how to use a mod.

[Français](#skills-vyrriox-français)

## Skills

| Skill | What it does | Made for | Download |
|---|---|---|---|
| [just-replay](skills/just-replay) | Makes films and pictures from your replays: cameras, actors, lights, titles, music, photos and exports. Also helps set the mod up, and picks a video format that fits your screen | Just Replay 1.4.0 | [just-replay.zip](https://github.com/laforetbrut/vyrriox-skills/raw/main/downloads/just-replay.zip) |

The skill follows the version of the mod: with another version, some tools may be missing or work differently.

## Installation

1. Install the skill in your assistant:
   - **Claude Code**: unzip the file and put the `just-replay` folder in `~/.claude/skills/`, then restart Claude Code.
   - **Claude Desktop**: upload the zip in **Settings > Capabilities > Skills**. Code execution must be on.
   - **Codex**: unzip the file and put the `just-replay` folder in `~/.agents/skills/`, then restart Codex.
   - **Another assistant**: see the [README of the skill](skills/just-replay/README.md).
2. In Minecraft, open the settings of Just Replay and switch on **Start the MCP server**. An **MCP** badge appears in the
   top left corner.
3. Connect your assistant to the game on the same computer:
   [how to connect](skills/just-replay/references/connect.md).

Keep the game open, then ask for what you want: "Open my last replay and make a 5 second shot around my character, with
a title."

Never share the token found in `config/justreplay-client.json`.

## Help

A bug, a question or an idea? [Come and tell us on Discord](https://discord.gg/xjF8Rtzyd4).

## License

All rights reserved. You may copy the skills and use them, unchanged, with an assistant. See [LICENSE](LICENSE).

## Credits

Author: vyrriox

---

# Skills vyrriox (Français)

Des Agent Skills pour mes mods Minecraft. Une skill est un dossier de consignes qui apprend à un assistant IA à se servir
d'un mod.

## Skills disponibles

| Skill | Ce qu'elle fait | Prévue pour | Téléchargement |
|---|---|---|---|
| [just-replay](skills/just-replay) | Fait des films et des images à partir de tes replays : caméras, acteurs, lumières, titres, musique, photos et exports. Aide aussi à configurer le mod, et choisit un format vidéo adapté à ton écran | Just Replay 1.4.0 | [just-replay.zip](https://github.com/laforetbrut/vyrriox-skills/raw/main/downloads/just-replay.zip) |

La skill suit la version du mod : avec une autre version, certains outils peuvent manquer ou marcher autrement.

## Installation de la skill

1. Installe la skill dans ton assistant :
   - **Claude Code** : dézippe le fichier et mets le dossier `just-replay` dans `~/.claude/skills/`, puis redémarre
     Claude Code.
   - **Claude Desktop** : importe le zip dans **Settings > Capabilities > Skills**. L'exécution de code doit être
     activée.
   - **Codex** : dézippe le fichier et mets le dossier `just-replay` dans `~/.agents/skills/`, puis redémarre Codex.
   - **Un autre assistant** : voir le [README de la skill](skills/just-replay/README.md).
2. Dans Minecraft, ouvre les réglages de Just Replay et active **Démarrer le serveur MCP**. Un badge **MCP** s'affiche
   en haut à gauche.
3. Connecte ton assistant au jeu sur le même ordinateur :
   [comment le connecter](skills/just-replay/references/connect.md).

Laisse le jeu ouvert, puis demande ce que tu veux : « Ouvre mon dernier replay et fais un plan de 5 secondes autour de
mon personnage, avec un titre. »

Ne partage jamais le jeton qui se trouve dans `config/justreplay-client.json`.

## Aide

Un bug, une question ou une idée ? [Viens nous le dire sur Discord](https://discord.gg/xjF8Rtzyd4).

## Licence

Tous droits réservés. Tu peux copier les skills et les utiliser, sans modification, avec un assistant. Voir
[LICENSE](LICENSE).

## Crédits

Auteur : vyrriox
