<a href="https://victorcesiva.github.io/CV-original/">
  <picture>
    <source media="(max-width: 600px)" srcset="./assets/lille-mobile.svg">
    <img src="./assets/lille.svg" width="100%" alt="Victor Noël · IA appliquée et automatisation · Ouvrir mon CV interactif">
  </picture>
</a>

<p align="center">
  <a href="https://victorcesiva.github.io/CV-original/"><b>CV interactif</b></a>
  &nbsp; ✦ &nbsp;
  <a href="https://victorcesiva.github.io/CV-original/cv.html">CV texte</a>
  &nbsp; ✦ &nbsp;
  <a href="https://www.linkedin.com/in/vic-noel">LinkedIn</a>
</p>

**Au troisième copier-coller, j’ouvre un terminal.**

Je suis **Victor Noël**, élève ingénieur en informatique à **CESI Lille**. Chez **NXTFood / ACCRO**, j’ai automatisé le tri de contenus avec des modèles de langage, de l’intégration des API au déploiement en production sous Docker.

## <img src="./assets/terminal.svg" width="28" alt=""> Développement multi-agents

**Modèles** · Je maîtrise toutes les grandes familles de LLM, de **GPT, Claude et Gemini** à **Mistral, DeepSeek, Qwen et Llama**. Je les compare sur les mêmes tâches pour arbitrer entre qualité, coût et latence.

**Agents de code** · Je pilote **Claude Code, Codex, OpenCode, Gemini CLI et Cursor**. Je définis le contexte de chaque agent, j’écris des *skills* réutilisables et je connecte mes outils via **MCP**.

**Orchestration** · Avec les ADE **[T3 Code](https://t3.codes/)** et **[Orca](https://orca.dev/)**, je fais travailler plusieurs agents en parallèle dans des *worktrees* Git isolés. Je relis le code et lance les tests ciblés avant de fusionner.

<details>
<summary><b>OpenCleaner · trois agents pour tester une suppression</b></summary>

> Un fichier change entre l’analyse du disque et le clic sur « Nettoyer ». Comment s’assurer que la nouvelle version reste intacte ?

Voilà comment je répartis le travail pour tester [cette règle d’OpenCleaner](https://github.com/VictorCESIVA/OpenCleaner#modèle-de-sécurité).

1. **Reproduction** — Un agent crée un fichier temporaire, lance l’analyse, puis modifie le contenu sans changer la taille du fichier.
2. **Code** — Un deuxième vérifie que le programme recalcule l’empreinte du fichier juste avant la suppression et la compare à celle de l’analyse.
3. **Relecture** — Le troisième cherche les cas oubliés. Que se passe-t-il si le fichier disparaît ou si un autre programme le verrouille ?

Je vérifie les deux résultats qui comptent. Le fichier modifié doit rester intact et le fichier témoin, inchangé, doit pouvoir être nettoyé.

</details>

## <img src="./assets/folder.svg" width="30" alt=""> Projets choisis

**[OpenCleaner](https://github.com/VictorCESIVA/OpenCleaner)** · `Rust` `Tauri 2` `React`\
Un nettoyeur Windows qui permet de revenir en arrière. Si la vérification d’une sauvegarde échoue, le fichier d’origine reste en place.

**Cotalyse** · `Python` `FastAPI` `PostgreSQL` · dépôt privé\
« Je l’avais dit » mérite une preuve. Cotalyse fige mes pronostics de foot à la publication et les évalue après le match. Le LLM m’aide à analyser les données. Le code tient le score.

**[RiftSwitch](https://github.com/VictorCESIVA/RiftSwitch)** · `C#` `.NET` `WPF`\
J’ai remplacé les allers-retours dans le client Riot par un raccourci. <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>R</kbd> ouvre un sélecteur de comptes pour League of Legends et VALORANT. [Voir l’interface](https://victorcesiva.github.io/RiftSwitch/).

<details>
<summary><b>Autres outils et langages</b></summary>

- **Automatisation** · n8n, API REST, Bash
- **Web et données** · TypeScript, Next.js, Node.js, Tailwind CSS, PHP, SQLAlchemy, MySQL
- **Infrastructure** · Linux, Docker, Nginx, Git, GitHub Actions
- **Embarqué** · C, C++, STM32, PlatformIO sur [Worldwide Weather Watcher](https://github.com/VictorCESIVA/Worldwide-Weather-Watcher)

</details>

<details>
<summary><b>Mes contributions en pixel art</b></summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/VictorCESIVA/VictorCESIVA/output/github-contribution-grid-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/VictorCESIVA/VictorCESIVA/output/github-contribution-grid-snake.svg" width="100%" alt="Un serpent parcourt mon calendrier de contributions GitHub">
</picture>

</details>

---

<p align="center">
  <a href="https://victorcesiva.github.io/CV-original/"><img src="./assets/chat.svg" width="42" alt="Ouvrir mon bureau rétro"></a><br>
  <samp>Ouvre le <a href="https://victorcesiva.github.io/CV-original/">terminal de mon CV</a> et tape <b>matrix</b>.</samp>
</p>
