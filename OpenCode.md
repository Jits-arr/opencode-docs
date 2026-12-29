# OpenCode.md — Documentation complète de mon installation IA en terminal

> **Date de référence de l'audit & optimisation :** 29 décembre 2026
> **Machine :** PC Windows (`Aspire3` — Acer Aspire 3 `A315-44P`, Ryzen 7 5700U, 16 Go RAM, profil `C:\Users\jean` + WSL2 Ubuntu `/home/jean/Documents_WSL`)
> **Version documentée :** OpenCode `v2.7.0` + Ollama `v0.40.26`
> **Sécurité :** ce document ne contient **aucune clé API, aucun token et aucun secret** — uniquement les noms des variables d'environnement.

---

## Table des matières

1. [Comprendre les bases (de zéro)](#1-comprendre-les-bases-de-zéro)
2. [Vue d'ensemble de mon installation optimisée](#2-vue-densemble-de-mon-installation-optimisée)
3. [Installation et reproductibilité (clé en main)](#3-installation-et-reproductibilité-clé-en-main)
4. [Choix et optimisation des modèles (Cloud vs Local)](#4-choix-et-optimisation-des-modèles-cloud-vs-local)
5. [Serveurs MCP, Subagents, Skills personnalisés et pont WSL2](#5-serveurs-mcp-subagents-skills-personnalisés-et-pont-wsl2)
6. [Mode d'emploi au quotidien (En ligne, Hors-ligne & WSL)](#6-mode-demploi-au-quotidien-en-ligne-hors-ligne--wsl)
7. [Sécurité, garde-fous `shell`, maintenance et dépannage rapide](#7-sécurité-garde-fous-shell-maintenance-et-dépannage-rapide)

---

## 1. Comprendre les bases (de zéro)

### Tableau comparatif des concepts fondamentaux

| Concept | Analogie simple | Réalité technique exacte | Exemple dans mon setup |
|---|---|---|---|
| **LLM** *(Large Language Model)* | Le **cerveau** qui lit et rédige | Modèle neuronal qui prédit le prochain token à partir d'un texte. Seul, il ne peut ni lire un dossier ni lancer une commande. | `ministral-3:3b`, `qwen3.5:4b`, modèles derrière Copilot |
| **Agent IA** | Le **pilote** dans le cockpit | Programme qui place un LLM dans une boucle d'action : *raisonner → appeler un outil → lire le résultat → corriger → répondre*. | **OpenCode** (`v2.7.0`, `build` / `plan` via `Shift + Tab`, `/agents` ou `Ctrl + X` puis `A`) |
| **Subagent** *(Sous-agent)* | Le **spécialiste** dans un bureau séparé | Agent enfant doté de son propre contexte isolé et de permissions dédiées, qui exécute une tâche ciblée sans alourdir la session principale. | **`@gh`** (`agents/gh.md`), **`@reviewer`** (`agents/reviewer.md`) |
| **Provider** *(Fournisseur)* | La **station-service / serveur** qui héberge le cerveau | Service (cloud ou local) qui expose une API permettant d'interroger un ou plusieurs LLM. | **GitHub Copilot** (cloud), **Ollama** (local) |
| **MCP** *(Model Context Protocol)* | Les **prises USB universelles** | Protocole standard qui branche des outils externes (web, docs, GitHub, raisonnement) sur un agent sans coder d'intégration sur-mesure. | `tinyfish`, `context7`, `gh_grep`, `github`, `sequential-thinking` |
| **Rules / Instructions** | Le **manuel de consignes** permanent | Fichier texte court injecté automatiquement dans chaque session pour fixer mes habitudes universelles (français, UTF-8 sans BOM, rigueur, routage WSL). | `C:\Users\jean\.config\opencode\global_rules.md` (< 20 lignes) |
| **Skills & Commands** | Des **fiches réflexes** métier & raccourcis | Modes d'emploi spécialisés chargés uniquement à la demande (0 token au repos) et commandes slash réutilisables. | `@contract-first` (`/contract`), `@wsl-projects` (`/sync-wsl`), `/handoff`, skills TinyFish |
| **Ignore / Permissions** | Les **zones interdites & garde-fous** | Règles qui excluent les fichiers de build de la surveillance (`watcher.ignore`) et contrôlent les accès fichiers, dossiers externes, secrets, MCP et commandes `shell` destructives (`permissions`). | 21 motifs `watcher.ignore` + permissions fichiers/MCP + garde-fous `shell` (`ask`/`deny`) |

### Schéma d'architecture de mon installation optimisée

```text
opencode (en ligne — installation unique côté Windows)
  OpenCode v2 + GitHub Copilot (`Ctrl + T` : variante intelligence | `Shift + Tab` : build <-> plan; `/agents` ou `Ctrl + X` puis `A` pour choisir un agent)
  MCP web/docs/code en ligne ; github_* refusé sur build
  ├── @gh (agents/gh.md)               -> seul sous-agent autorisé pour GitHub MCP (edit: deny)
  ├── @reviewer (agents/reviewer.md)   -> sous-agent d'audit critique en lecture seule (edit: deny)
  ├── @contract-first + /contract      -> contrats formels (requires/ensures/invariants + oracle)
  ├── @wsl-projects + /sync-wsl        -> pont propre vers WSL2 (/home/jean/Documents_WSL)
  └── /handoff (commands/handoff.md)   -> relais propre vers une session neuve sans plugin mémoire lourd

opencode-local (léger par défaut, hors-ligne — zéro doublon Ollama dans WSL)
  OpenCode --standalone -> Ollama Windows 127.0.0.1:11434
  qwen3.5:4b par défaut | variante turbo | no-thinking
  qwen3.5:9b à la demande | variante think | contexte et budgets indépendants
  KV q8_0 | Flash Attention | 14 threads, priorité BelowNormal
  MCP désactivés | OLLAMA_KEEP_ALIVE=45m | ollama-off libère la RAM

Garde-fous globaux : watcher.ignore (21 motifs) + permissions (secrets, external_directory: ask, shell ask/deny)
```

### Rôle exact de chaque brique

- **OpenCode (`v2.7.0`)** : mon **agent terminal unique côté Windows**. Il tourne en local avec un service d'arrière-plan (`http://127.0.0.1:28894`), lit mes fichiers Windows, pilote mes projets Linux dans WSL2 à la demande via `wsl -d Ubuntu bash -lc "..."` (sans nécessiter de seconde installation d'OpenCode dans WSL), applique mes règles globales et gère mes serveurs MCP, skills, commandes et sous-agents.
- **GitHub Copilot** : mon **fournisseur cloud** en mode `opencode` ; le modèle est sélectionné dans OpenCode (avec bascule `Ctrl + T` pour la variante `intelligence`, validée à **96/100** dans [Benchmark_OpenCode.md](./Benchmark_OpenCode.md)) et aucune valeur `model` n'est épinglée globalement.
- **Ollama (`v0.40.26`)** : mon **unique moteur d'inférence local** (`http://127.0.0.1:11434`, installé uniquement sous Windows pour éviter toute duplication de poids sur le SSD). Les profils locaux utilisent `qwen3.5:4b` comme modèle léger par défaut (variante `turbo`) et réservent `qwen3.5:9b` à la demande (variante `think`), avec des contextes et budgets configurés séparément. L'accès cloud est désactivé en mode local.

---

## 2. Vue d'ensemble de mon installation optimisée

### Inventaire vérifié (mis à jour le 29/12/2026)

| Élément | Valeur / Emplacement exact | État |
|---|---|---|
| **Version CLI OpenCode** | `opencode v2.7.0` | OK |
| **Service OpenCode local** | `http://127.0.0.1:28894` | Actif |
| **Dossier de config global** | `C:\Users\jean\.config\opencode` | OK |
| **Fichier de config global** | `C:\Users\jean\.config\opencode\opencode.json` | OK (UTF-8 sans BOM, zéro secret en clair) |
| **Configuration TUI globale** | `C:\Users\jean\.config\opencode\cli.json` | Notifications/sons, pliage de compaction et raccourcis personnalisés |
| **Clés principales de `opencode.json`** | `$schema`, `mcp`, `watcher`, `permissions`, `instructions` | Configurées et validées (`opencode debug config`) |
| **Fichier de règles globales** | `C:\Users\jean\.config\opencode\global_rules.md` | Allégé (< 20 lignes) + routage auto vers `wsl-projects` |
| **Subagent GitHub isolé** | `C:\Users\jean\.config\opencode\agents\gh.md` | Actif (`@gh`, outils `github_*` disponibles uniquement dans son contexte isolé) |
| **Subagent Reviewer (lecture seule)** | `C:\Users\jean\.config\opencode\agents\reviewer.md` | Actif (`@reviewer`, `mode: subagent`, `edit: deny` pour audit critique avant rendu/commit) |
| **Skill & commande Contract-First** | `skills\contract-first\SKILL.md` + `commands\contract.md` | Actifs (`@contract-first` / `/contract`) |
| **Skill & commande Projets WSL** | `skills\wsl-projects\SKILL.md` (`scripts\sync_projects.py`) + `commands\sync-wsl.md` | Actifs (`@wsl-projects` auto-détecté / `/sync-wsl`) |
| **Commande Handoff inter-sessions** | `C:\Users\jean\.config\opencode\commands\handoff.md` | Active (`/handoff`, résumé compact prêt à coller dans une session fraîche) |
| **Racine projets WSL2 (Ubuntu)** | `/home/jean/Documents_WSL` (`\\wsl.localhost\Ubuntu\home\jean\Documents_WSL`) | Pilotée depuis OpenCode Windows (LF préservé) |
| **Profil PowerShell (`$PROFILE`)** | `C:\Users\jean\OneDrive\Documenten\WindowsPowerShell\Microsoft.PowerShell_profile.ps1` | `opencode-local`, `ask-local`, `ask-think`, `ollama-off`; profils `qwen3.5:4b` léger (`turbo`) et `qwen3.5:9b` à la demande (`think`), contextes/budgets séparés |
| **API Ollama locale** | `http://127.0.0.1:11434/api/tags` | `v0.40.26`, profils Qwen locaux `qwen3.5:4b` (défaut) et `qwen3.5:9b` (à la demande); autres modèles installés en option |
| **Sauvegardes locales (`.bak`)** | `opencode.json.bak`, `global_rules.md.bak`, `$PROFILE.bak` | Présentes |

### Configuration TUI globale : `cli.json`

Le fichier `C:\Users\jean\.config\opencode\cli.json` règle les notifications, l'affichage des compactions et les raccourcis TUI. Configuration documentée :

```json
{
  "attention": {
    "notifications": true,
    "sound": true,
    "volume": 0.4,
    "sound_pack": "opencode.default"
  },
  "experimental": {
    "compaction_fold": true
  },
  "keybinds": {
    "session.toggle.thinking": "<leader>h",
    "diff.open": "<leader>d",
    "variant.list": "<leader>v"
  }
}
```

Le leader utilise la touche définie par OpenCode (par défaut `Ctrl + X`). `compaction_fold` affiche une compaction terminée sous forme repliable.

Dans `opencode.json`, le formateur `latexindent` est désactivé explicitement avec `formatter.latexindent.disabled: true`.

`build` et `plan` se basculent avec `Shift + Tab`; la sélection des agents reste accessible via `/agents` ou `Ctrl + X` puis `A`.
### Rôle de chaque fichier et optimisations appliquées

1. **`C:\Users\jean\.config\opencode\opencode.json` (UTF-8 sans BOM)**
   Fichier central au format OpenCode v2. Contient les 5 serveurs MCP, la surveillance de fichiers et les permissions ordonnées (fichiers, secrets, dossiers externes, isolation MCP et garde-fous `shell`).
2. **`C:\Users\jean\.config\opencode\global_rules.md` (< 20 lignes)**
   Référencé par `instructions: ["~/.config/opencode/global_rules.md"]`. Volontairement très concis pour minimiser la consommation de tokens à chaque message : français direct et structuré, UTF-8 sans BOM, chemins relatifs `/`, type hints Python, utilisation de `context7` en cas de doute d'API, rappel matériel propre à `Aspire3` (**compiler LaTeX via `latexmk -pdf` et Java via `javac`/`java` côté Windows uniquement, jamais dans WSL**), et règle d'une ligne demandant de charger `wsl-projects` dès qu'une tâche touche WSL, Ubuntu, `Documents_WSL` ou un projet absent du dossier Windows courant.
3. **Sous-agents isolés (`agents\gh.md` et `agents\reviewer.md`)** :
   - **`@gh` (`agents\gh.md`)** : isole le serveur MCP `github` (`github_*: deny` à la racine, réautorisé uniquement dans `gh` en lecture seule locale `edit: deny`).
   - **`@reviewer` (`agents\reviewer.md`)** : sous-agent d'audit critique en lecture seule stricte (`mode: subagent`, `edit: deny`, `subagent: deny`, commandes `git diff/status/log` et `pytest`/`unittest` autorisées), inspiré du rôle *Oracle* d'`oh-my-opencode-slim` sans la surcharge multi-agents. Idéal avant un rendu de TP, un hackathon ou une PR pour traquer bugs, cas limites, fuites train/test ML et erreurs LaTeX avec un regard neuf non biaisé par l'historique de codage.
4. **Skills personnalisés (`skills/`) & commandes slash (`commands/`)** :
   - **`contract-first` (`@contract-first` / `/contract`)** : méthodologie formelle inspirée de Rattle (préconditions `requires`, postconditions `ensures`, invariants de boucle et vérification différentielle par oracle aléatoire déterministe).
   - **`wsl-projects` (`@wsl-projects` / `/sync-wsl`)** : carte légère des projets stockés dans `/home/jean/Documents_WSL` + protocole strict Windows → WSL (`wsl -d Ubuntu bash -lc "..."`, préservation des fins de ligne `LF` et permissions `chmod +x`). Inclut `scripts/sync_projects.py` pour mettre à jour automatiquement la liste des projets dans le champ `description:` du frontmatter YAML sans réveiller la VM WSL à l'ouverture de PowerShell.
   - **`/handoff` (`commands/handoff.md`)** : alternative ultra-légère aux plugins de mémoire vectorielle lourds (`opencode-mem`) — synthétise en fin de longue session l'objectif, les décisions prises, les fichiers modifiés, les pièges découverts et les prochaines étapes dans un bloc prêt à coller dans une session neuve.
5. **Surveillance `watcher.ignore` (21 motifs) vs `permissions` (règles ordonnées)** :
   - **`watcher.ignore`** exclut de l'observation temps réel les dossiers lourds et tous les artefacts de compilation Web, Python, Java et **LaTeX** :
     `**/node_modules/**`, `**/.venv/**`, `**/__pycache__/**`, `**/.pytest_cache/**`, `**/.ipynb_checkpoints/**`, `**/dist/**`, `**/build/**`, `**/.git/**`, `**/*.log`, `**/*.aux`, `**/*.fdb_latexmk`, `**/*.fls`, `**/*.synctex.gz`, `**/*.bbl`, `**/*.blg`, `**/*.out`, `**/*.toc`, `**/*.class`, `**/.env`, `**/.env.*`, `**/Thumbs.db`.
   - **`permissions`** (où la dernière règle correspondante l'emporte) :
     1. **Protection hors-projet (`external_directory: ask`)** : oblige OpenCode v2 à demander confirmation avant d'accéder à un dossier situé en dehors du projet ouvert.
     2. **Débogage LaTeX préservé** : bloque les gros dossiers (`node_modules`, `.venv`, `__pycache__`, `dist`, `build`, `.git`, `Thumbs.db`) et uniquement les journaux JS parasites (`*npm-debug.log*`, `*yarn-error.log*`), **sans bloquer `*.log` globalement**, afin qu'OpenCode puisse lire `main.log` quand `pdflatex` ou `latexmk` rencontre une erreur de compilation.
     3. **Protection des secrets en lecture et en modification** : refuse `read` et `edit` sur `*.env`, `*.env.*`, `*.pem`, `*.key`, `*id_rsa*`, `*id_ed25519*`; autorise explicitement `read` et `edit` sur `*.env.example`. À la racine, la règle GitHub `github_*: deny` reste en place.
     4. **Isolation GitHub MCP** : `{ "action": "github_*", "resource": "*", "effect": "deny" }` à la racine.
     5. **Garde-fous `shell` sur les commandes destructives** *(voir bloc JSON complet au §7)* : blocage dur (`deny`, non contournable par `Allow always`) des opérations catastrophiques (`git push --force *`, `git push -f *`, `wsl --unregister *`, `Format-Volume *`, `diskpart *`) et confirmation explicite (`ask`) sur toute suppression récursive ou réinitialisation Git destructive (`rm -rf *`, `Remove-Item *-Recurse*` (alias PowerShell `rm`/`ri`), `del /s *`, `rmdir /s *` / `rd /s *`, `git push --force-with-lease *`, `git reset --hard *`, `git clean -f*`, `git checkout -- *`, `git restore *`, `git branch -D *`).

### Variables d'environnement détectées (noms uniquement, zéro valeur)

| Portée | Variables présentes | Rôle |
|---|---|---|
| **Utilisateur Windows** | `OPENCODE_GITHUB_CLIENT_ID`, `OPENCODE_GITHUB_CLIENT_SECRET`, `TINYFISH_API_KEY` | Identifiants OAuth de l'app GitHub MCP et clé API TinyFish |
| **Utilisateur Windows** | `OLLAMA_KEEP_ALIVE` | Valeur vérifiée : `45m`; conserve le modèle chargé entre les relances rapprochées |
| **Variables de `opencode-local`** | `OPENCODE_CONFIG_CONTENT`, `OPENCODE_DISABLE_MODELS_FETCH`, `OPENCODE_DISABLE_AUTOUPDATE`, `OLLAMA_NO_CLOUD`, `OLLAMA_FLASH_ATTENTION`, `OLLAMA_KV_CACHE_TYPE`, `OLLAMA_NUM_PARALLEL`, `OLLAMA_MAX_LOADED_MODELS`, `OLLAMA_CONTEXT_LENGTH` | Le bloc `finally` supprime seulement les quatre premières; les variables `OLLAMA_*` de réglage restent dans le terminal. `OLLAMA_KEEP_ALIVE` reste une variable utilisateur persistante. |

---

## 3. Installation et reproductibilité (clé en main)

Pour remonter cet environnement à l'identique sur un nouveau PC Windows (avec Node.js/npm, Git et WSL2 Ubuntu installés) :

1. **Installer OpenCode (v2) uniquement côté Windows** :
   ```powershell
   npm install -g @opencode/cli
   opencode --version
   ```
   Puis connecter GitHub Copilot dans OpenCode via `/connect`.

2. **Installer Ollama uniquement côté Windows (sans démarrage automatique)** :
   - Installer Ollama (`winget install --id Ollama.Ollama --exact`, version `0.40.26`). Ne pas installer de second Ollama dans WSL.
   - Ouvrir **Gestionnaire des tâches (`Ctrl + Maj + Échap`) → Applications de démarrage → Ollama → Désactiver** (et quitter l'icône lama dans la barre des tâches) pour consommer **0 Mo de RAM au repos**.

3. **Télécharger les modèles locaux** :
   ```powershell
   ollama pull qwen3.5:4b
   ollama pull qwen3.5:9b
   ollama pull qwen2.5-coder:3b
   ollama pull ministral-3:3b
   ollama list
   ```
   `qwen3.5:9b` est utilisé à la demande par `ask-think`; il n'est pas le modèle par défaut. Si l'espace disque est limité, ne télécharger que les modèles nécessaires.

4. **Configurer les variables d'environnement utilisateur Windows** *(jamais en clair dans Git)* :
   - `TINYFISH_API_KEY`
   - `OPENCODE_GITHUB_CLIENT_ID` et `OPENCODE_GITHUB_CLIENT_SECRET` (OAuth App GitHub avec callback `http://127.0.0.1:19876/callback`)
   - `OLLAMA_KEEP_ALIVE=45m`

5. **Configurer les 5 serveurs MCP dans `C:\Users\jean\.config\opencode\opencode.json` (`mcp.servers`, UTF-8 sans BOM)** :
   - `tinyfish` : `https://agent.tinyfish.ai/mcp`, `oauth: false`; si l'instance requiert la clé API, l'en-tête doit référencer `X-API-Key: "{env:TINYFISH_API_KEY}"` (aucune valeur de clé dans le fichier)
   - `context7` : `https://mcp.context7.com/mcp`
   - `gh_grep` : `https://mcp.grep.app`
   - `github` : `https://api.githubcopilot.com/mcp/` avec `oauth` lié aux variables d'environnement (puis `opencode mcp auth github`)
   - `sequential-thinking` : serveur local `npx -y @modelcontextprotocol/server-sequential-thinking` avec `"cwd": "~"`, `"pool": true`, `"protocol": "auto"` et `"disabled": true` (une seule instance Node mutualisée, mais non connectée)

6. **Créer `global_rules.md`, les sous-agents (`agents\gh.md`, `agents\reviewer.md`), les skills (`contract-first`, `wsl-projects`), les commandes (`contract.md`, `sync-wsl.md`, `handoff.md`), `watcher.ignore` et `permissions`** (voir §2 et §7), puis valider :
   ```powershell
   opencode debug config
   opencode reload
   opencode mcp list
   ```

7. **Configurer la fonction `opencode-local` dans `$PROFILE`** :
   - Emplacement exact sur `Aspire3` :
     `C:\Users\jean\OneDrive\Documenten\WindowsPowerShell\Microsoft.PowerShell_profile.ps1`
   - Le code source faisant foi est le profil PowerShell au chemin ci-dessus. En mode `opencode-local`, `execute` est refusé, tandis que `automations` et `websearch` sont désactivés (`false`). Les paramètres essentiels de la fonction sont :
      - modèle léger par défaut `qwen3.5:4b`, lancé via `ollama/$m` et `opencode --standalone`; variante `turbo` disponible pour le profil léger;
      - thinking désactivé pour le palier léger via `settings.reasoningEffort = "none"` et le corps de requête `reasoning_effort = "none"`;
      - profil léger `qwen3.5:4b`: contexte Ollama/OpenCode `32768`, budgets OpenCode `input=28000`, `output=4096`, compaction avec `keep.tokens=6000`, `buffer="25%"` et `background=false`;
      - profil à la demande `qwen3.5:9b` avec variante `think`: ses limites `context`, `input` et `output` sont définies séparément; elles ne reprennent pas automatiquement les valeurs du profil 4b.
      - Flash Attention, cache KV `q8_0`, un modèle chargé et une seule requête parallèle;
      - priorité `BelowNormal` et affinité processeur `0x3FFF` appliquées aux processus Ollama;
      - tous les serveurs MCP désactivés dans ce mode et fonctions Web/subagents/skills interdites à l'agent `build`;
      - le bloc `finally` supprime uniquement `OPENCODE_CONFIG_CONTENT`, `OPENCODE_DISABLE_MODELS_FETCH`, `OPENCODE_DISABLE_AUTOUPDATE` et `OLLAMA_NO_CLOUD`; les variables `OLLAMA_*` permanentes du terminal sont préservées. Ollama n'est pas arrêté automatiquement; utiliser `ollama-off` pour libérer la RAM.
    - `OLLAMA_KEEP_ALIVE="45m"` est une variable d'environnement utilisateur Windows persistante, et n'est donc pas effacée par le `finally`.

---

## 4. Choix et optimisation des modèles (Cloud vs Local)

### Tableau comparatif des modèles configurés

| Modèle / Provider | Type | Paramètres | Quantification | Fenêtre effective | Taille disque | RAM estimée (avec KV `q8_0`) | Vitesse sur CPU | Meilleur usage |
|---|---|---:|---|---:|---:|---:|---|---|
| **Cloud (GitHub Copilot)** | En ligne | Modèle disponible/sélectionné dans OpenCode (`Ctrl + T` pour `intelligence`) | — | Selon le modèle cloud | 0 Go local | 0 Go local | Dépend du réseau | Mode standard `opencode` : code complexe, refactoring multi-fichiers, debug, WSL, MCP, `@gh` et `@reviewer` |
| **`qwen3.5:4b`** | Local (Ollama) | 4,2 B | Quantification fournie par Ollama | 32 768 *(profil léger)* | **3,3 Go** | Dépend de la session, du contexte et du cache KV | CPU limité à 14 threads, priorité basse | **Défaut léger** : code mono-fichier, rédaction et tâches locales rapides sans thinking; variante `turbo` disponible |
| **`qwen3.5:9b`** | Local (Ollama, à la demande) | 9 B | Quantification fournie par Ollama | Profil distinct, défini séparément | Selon la quantification installée | Dépend de son budget de contexte et de son cache KV | CPU limité par le profil | Tâches nécessitant davantage de raisonnement; variante `think`, lancée explicitement avec `ask-think` |
| **`qwen2.5-coder:3b`**, **`ministral-3:3b`** | Local (Ollama, optionnels) | — | Quantification fournie par Ollama | Selon le modèle lancé | 1,9 / 3,0 Go | Dépend du contexte | CPU limité par le profil | Modèles installés pouvant être sélectionnés explicitement en argument |

> **Espace disque :** dépend des modèles effectivement téléchargés, notamment de la quantification de `qwen3.5:9b`. **Consommation RAM au repos :** viser `0 Mo` lorsque Ollama est arrêté avec `ollama-off`.

### Profils locaux à deux paliers : léger par défaut, raisonnement à la demande

- **Palier léger (`qwen3.5:4b`)** : profil par défaut, sans thinking; variante `turbo`. Ollama reçoit `OLLAMA_CONTEXT_LENGTH=32768`, `OLLAMA_FLASH_ATTENTION=1`, `OLLAMA_KV_CACHE_TYPE=q8_0`, `OLLAMA_NUM_PARALLEL=1` et `OLLAMA_MAX_LOADED_MODELS=1`. OpenCode déclare `limit.context=32768`, `input=28000` et `output=4096`; la compaction garde `6000` tokens et `buffer="25%"` avec `background=false`.
- **Palier raisonnement (`qwen3.5:9b`)** : démarré uniquement sur demande avec la variante `think`. Ses limites de contexte et budgets `input`/`output` sont configurés dans un profil distinct; elles ne partagent pas les valeurs du palier 4b. Les valeurs sont maintenues dans le profil PowerShell afin d'éviter d'appliquer par erreur le budget 32k du modèle léger au 9b.
- Le processus Ollama est placé en priorité `BelowNormal` et son affinité CPU devient `0x3FFF` (14 des 16 threads logiques autorisés sur le Ryzen 7 5700U), afin de préserver les ressources système et d'éviter que la charge Ollama ne fasse décrocher le Wi-Fi.
- `OLLAMA_KEEP_ALIVE=45m` est défini dans l'environnement utilisateur Windows. La commande `ollama-off` arrête Ollama lorsque la RAM doit être libérée.

---

## 5. Serveurs MCP, Subagents, Skills personnalisés et pont WSL2

### Les 5 serveurs MCP (`opencode.json`)

| Serveur MCP | Type | Mode d'exposition | Ce qu'il fait | Gratuit vs Crédits | Impact sur le contexte principal |
|---|---|---|---|---|---|
| **`tinyfish`** | Distant (`https://agent.tinyfish.ai/mcp`, `oauth: false`) | Configuré en ligne (coupé dans `opencode-local`) | Recherche web (`TinySearch`), lecture de pages JS (`TinyFetch`), navigateur cloud autonome (`TinyAgent`) | `TinySearch` / `TinyFetch` gratuits dans les limites ; `TinyAgent` sur crédits | Moyen |
| **`context7`** | Distant | Actif en ligne (coupé dans `opencode-local`) | Récupère la documentation officielle à jour et versionnée des librairies | Gratuit | Très faible (~2 outils) |
| **`gh_grep`** | Distant | Actif en ligne (coupé dans `opencode-local`) | Recherche de vrais extraits de code dans les dépôts GitHub publics | 100 % gratuit, sans compte | Très faible |
| **`github`** | Distant | **Isolé dans `@gh`** (coupé dans `opencode-local`) | Lit et gère mes dépôts GitHub, branches, Issues, Pull Requests et workflows CI | Gratuit avec mon compte GitHub | **Nul (0 token)** sur `build` grâce à `github_*: deny` ; chargé uniquement dans `@gh` |
| **`sequential-thinking`** | Local (`npx`, `protocol: auto`, `pool: true`) | Enregistré mais `disabled: true` dans la configuration globale | Non connecté, même en mode en ligne | Local | Absent du mode Turbo hors-ligne |

### Sous-agents isolés (`@gh` et `@reviewer`)

- **`@gh` (`~/.config/opencode/agents/gh.md`)** : garde les ~46 outils GitHub hors du prompt principal (`github_*: deny` sur `build`) et les active uniquement dans sa propre session enfant lorsqu'on préfixe par `@gh` ou qu'on demande une action GitHub.
- **`@reviewer` (`~/.config/opencode/agents/reviewer.md`)** : sous-agent d'audit critique en lecture seule (`mode: subagent`, `edit: deny`), lancé dans une session fraîche pour relire froidement un diff Git, un notebook/script ML ou un document LaTeX et lister les problèmes par ordre de gravité (`Critique` → `Majeur` → `Mineur`) avec fichier et ligne exacts, sans jamais modifier le code lui-même.

### Skills personnalisés, commandes & pont Windows → WSL2 (`@wsl-projects`, `@contract-first`, `/handoff`)

1. **`wsl-projects` (`~/.config/opencode/skills/wsl-projects/SKILL.md` + `/sync-wsl`)** :
   - **Zéro double installation** : OpenCode tourne sur Windows et pilote tous les projets Linux situés dans `/home/jean/Documents_WSL` (`\\wsl.localhost\Ubuntu\home\jean\Documents_WSL`) via `wsl -d Ubuntu bash -lc "cd '/home/jean/Documents_WSL/<projet>' && ..."`.
   - **Auto-activation intelligente** : le champ `description:` du frontmatter liste les noms exacts des dossiers présents dans `Documents_WSL`, complété par 1 ligne de secours dans `global_rules.md`. Mentionner simplement le nom d'un projet WSL suffit pour qu'OpenCode charge le skill tout seul.
   - **Auto-cicatrisation sans ralentir PowerShell** : aucun appel `wsl` n'est placé dans `$PROFILE` (la VM WSL ne démarre jamais inutilement à l'ouverture d'un terminal). Dès qu'OpenCode accède à `Documents_WSL` et repère un dossier ajouté ou supprimé, `scripts/sync_projects.py` (ou la commande `/sync-wsl`) met à jour automatiquement `SKILL.md` en UTF-8 sans BOM (`LF`).
2. **`contract-first` (`~/.config/opencode/skills/contract-first/SKILL.md` + `/contract`)** :
   - Applique une conception par contrats formels (`requires`, `ensures`, invariants de boucle et terminaison) couplée à des tests de cas limites et un oracle aléatoire déterministe avant de livrer un algorithme critique.
3. **`/handoff` (`~/.config/opencode/commands/handoff.md`)** :
   - Génère un résumé structuré et auto-portant d'une longue session (contexte, choix techniques, fichiers modifiés, bugs résolus et prochaine action immédiate) prêt à copier-coller pour repartir dans une session neuve au contexte propre, sans aucune base vectorielle lourde en arrière-plan.

---

## 6. Mode d'emploi au quotidien (En ligne, Hors-ligne & WSL)

### Bonnes habitudes de lancement

- Toujours ouvrir un **PowerShell utilisateur normal** (pas en Administrateur dans `C:\WINDOWS\system32`) et se placer à la **racine du dossier de cours ou du dépôt Git** (`cd C:\chemin\vers\projet`) avant de lancer `opencode` ou `opencode-local`.

### Aide-mémoire des commandes essentielles

#### Dans le chat OpenCode
| Commande / Raccourci | Effet |
|---|---|
| `Shift + Tab` | Basculer entre l'agent d'édition **`build`** et l'agent d'exploration en lecture seule **`plan`** (`edit: deny`); `/agents` ou `Ctrl + X` puis `A` ouvre la sélection des agents |
| `Ctrl + T` *(ou `Ctrl + P` → `variant`)* | Basculer la variante du modèle actif : `intelligence` côté cloud; en local, choisir `turbo` pour le palier léger `qwen3.5:4b` ou `think` pour le palier `qwen3.5:9b`. Cette touche ne change pas le modèle sélectionné. |
| `@gh <demande>` | Déléguer une action GitHub (repos, branches, Issues, PR, CI) au sous-agent isolé `gh` |
| `@reviewer <cible>` *(ou demander d'utiliser `reviewer`)* | Lancer un audit critique en lecture seule (`edit: deny`) dans un contexte neuf (bugs, cas limites, fuite ML, LaTeX) |
| `/contract <tâche>` *(ou `@contract-first`)* | Concevoir/auditer du code avec contrats formels (`requires`/`ensures`/invariants) + oracle aléatoire |
| `@wsl-projects` *(ou auto par nom de projet)* | Explorer, compiler ou exécuter proprement un projet dans `/home/jean/Documents_WSL` |
| `/sync-wsl` | Forcer la synchronisation de la liste et de la carte des projets WSL dans `wsl-projects` |
| `/handoff [focus]` | Générer un bloc de passation compact prêt à coller pour continuer proprement dans une nouvelle session |
| `/undo` / `/redo` | Annuler (ou rétablir) le dernier tour **et** ses modifications de fichiers grâce aux snapshots Git automatiques d'OpenCode v2 |
| `/models` | Changer de modèle à la volée |
| `/mcp` | Vérifier les serveurs MCP actifs dans la session courante (aucun serveur MCP en mode `opencode-local`) |
| `/compact` | Résumer manuellement une longue conversation pour libérer du contexte |

#### Dans PowerShell
| Commande | Effet |
|---|---|
| `opencode` | Lancer OpenCode en mode normal (cloud GitHub Copilot et MCP en ligne; le modèle cloud n'est pas épinglé par `opencode.json`) |
| `opencode-local` | Lancer OpenCode hors-ligne sur `qwen3.5:4b` (modèle léger par défaut, sans thinking; variante `turbo`, contexte 32k et budgets du palier léger, KV `q8_0`, Flash Attention, aucun MCP actif) |
| `ask-local` | Interroger le palier léger `qwen3.5:4b` avec thinking désactivé |
| `ask-think` | Interroger à la demande `qwen3.5:9b` avec la variante `think` et ses propres limites de contexte/budgets |
| `ollama-off` | Arrêter Ollama et libérer la RAM immédiatement |
| `opencode debug config` | Vérifier que la configuration fusionnée d'OpenCode v2 est valide |
| `opencode mcp list` | Vérifier l'état de connexion des 5 serveurs MCP |
| `opencode reload` | Recharger `opencode.json`, `global_rules.md`, `skills/`, `commands/` et `agents/` à chaud |
| `ollama ps` | Vérifier les modèles Ollama chargés |

---

## 7. Sécurité, garde-fous `shell`, maintenance et dépannage rapide

### Permissions de l'agent `plan`

L'agent `plan` applique une règle générale `shell: ask`. Seules les commandes Git strictement consultatives sont explicitement autorisées sans confirmation : `git status`, `git diff`, `git log`, `git show` et `git branch` (lecture des branches uniquement). Toute autre commande shell reste soumise à confirmation. Ce réglage est propre à l'agent `plan` et ne remplace pas les garde-fous racine ci-dessous.

```json
{
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "git status *", "effect": "allow" },
    { "action": "shell", "resource": "git diff *", "effect": "allow" },
    { "action": "shell", "resource": "git log *", "effect": "allow" },
    { "action": "shell", "resource": "git show *", "effect": "allow" },
    { "action": "shell", "resource": "git branch", "effect": "allow" },
    { "action": "shell", "resource": "git branch --list*", "effect": "allow" },
    { "action": "shell", "resource": "git branch -a*", "effect": "allow" },
    { "action": "shell", "resource": "git branch -r*", "effect": "allow" },
    { "action": "shell", "resource": "git branch -v*", "effect": "allow" }
  ]
}
```
### Permissions racine `edit` et `github_*`

Les règles racine bloquent `edit` pour `*.env`, `*.env.*`, `*.pem`, `*.key`, `*id_rsa*` et `*id_ed25519*`, puis autorisent explicitement `edit` pour `*.env.example`. Garder également `github_*: deny` à la racine : les outils GitHub restent réservés au sous-agent `@gh`. Exemple :

```json
{ "action": "edit", "resource": "*.env", "effect": "deny" },
{ "action": "edit", "resource": "*.env.*", "effect": "deny" },
{ "action": "edit", "resource": "*.pem", "effect": "deny" },
{ "action": "edit", "resource": "*.key", "effect": "deny" },
{ "action": "edit", "resource": "*id_rsa*", "effect": "deny" },
{ "action": "edit", "resource": "*id_ed25519*", "effect": "deny" },
{ "action": "edit", "resource": "*.env.example", "effect": "allow" },
{ "action": "github_*", "resource": "*", "effect": "deny" }
```

### Garde-fous `shell` dans `opencode.json` (OpenCode v2)

Le shell local n'étant pas exécuté dans un conteneur isolé, les règles suivantes sont ajoutées **à la fin** du tableau `permissions` de `C:\Users\jean\.config\opencode\opencode.json` (en v2, la dernière règle correspondante l'emporte et un `deny` configuré ne peut jamais être contourné par un ancien `Allow always`) :

```json
{ "action": "shell", "resource": "git push --force *", "effect": "deny" },
{ "action": "shell", "resource": "git push -f *", "effect": "deny" },
{ "action": "shell", "resource": "wsl --unregister *", "effect": "deny" },
{ "action": "shell", "resource": "Format-Volume *", "effect": "deny" },
{ "action": "shell", "resource": "diskpart *", "effect": "deny" },
{ "action": "shell", "resource": "git push --force-with-lease *", "effect": "ask" },
{ "action": "shell", "resource": "rm -rf *", "effect": "ask" },
{ "action": "shell", "resource": "rm -fr *", "effect": "ask" },
{ "action": "shell", "resource": "Remove-Item *-Recurse*", "effect": "ask" },
{ "action": "shell", "resource": "Remove-Item *-Force*", "effect": "ask" },
{ "action": "shell", "resource": "ri *-Recurse*", "effect": "ask" },
{ "action": "shell", "resource": "del /s *", "effect": "ask" },
{ "action": "shell", "resource": "rmdir /s *", "effect": "ask" },
{ "action": "shell", "resource": "rd /s *", "effect": "ask" },
{ "action": "shell", "resource": "git reset --hard *", "effect": "ask" },
{ "action": "shell", "resource": "git clean -f*", "effect": "ask" },
{ "action": "shell", "resource": "git checkout -- *", "effect": "ask" },
{ "action": "shell", "resource": "git restore *", "effect": "ask" },
{ "action": "shell", "resource": "git branch -D *", "effect": "ask" }
```

### Règles de sécurité permanentes

- **Zéro secret en clair dans `opencode.json`, dans Git ou dans un chat** : conserver toutes les clés dans les *Variables d'environnement utilisateur Windows* (`TINYFISH_API_KEY`, `OPENCODE_GITHUB_CLIENT_ID`, `OPENCODE_GITHUB_CLIENT_SECRET`) et les référencer via `{env:NOM_VARIABLE}`. *(Éviter de relancer `tinyfish connect --all` sans raison, car le CLI TinyFish réécrit la clé en dur.)*
- **Encodage UTF-8 sans BOM obligatoire** sur `opencode.json`, `global_rules.md`, `skills/**/SKILL.md`, `commands/*.md` et `agents/*.md` (en PowerShell 5.1, `Set-Content -Encoding UTF8` ajoute un BOM qui perturbe le CLI OpenCode ; privilégier l'édition via OpenCode, Python `encoding="utf-8"` ou `System.Text.UTF8Encoding($false)`).
- **Validation hors-projet (`Allow once`)** : grâce à `external_directory: ask`, OpenCode demande confirmation avant de toucher à un dossier externe (comme `~/.config/opencode`) — toujours préférer **`Allow once`** plutôt que `Always allow` sur les dossiers sensibles.
- **Ne jamais exposer Ollama sur le réseau** : garder `127.0.0.1:11434` (jamais `OLLAMA_HOST=0.0.0.0` sur un Wi-Fi public ou universitaire).

### Dépannage rapide

| Symptôme | Cause fréquente | Solution |
|---|---|---|
| **Ollama reste chargé après `opencode-local`** | Le profil démarre Ollama au besoin mais ne l'arrête pas automatiquement en sortie | Lancer `ollama-off` pour fermer les processus Ollama et libérer la RAM; `OLLAMA_KEEP_ALIVE=45m` règle la conservation du modèle chargé entre requêtes. |
| **`No MCP servers configured` ou comportement étrange du CLI** | Terminal lancé en Administrateur (`C:\WINDOWS\system32`) ou BOM UTF-8 ajouté dans `opencode.json` | Ouvrir un PowerShell utilisateur normal dans un dossier de projet et vérifier avec `opencode debug config`. |
| **Erreur `bad interpreter: /usr/bin/env^M` sur un script WSL** | Fichier édité côté Windows avec des fins de ligne `CRLF` (`\r\n`) | Convertir en `LF` via `wsl -d Ubuntu bash -lc "sed -i 's/\r$//' chemin/du/script"` et passer par le skill `wsl-projects`. |
| **Variable d'environnement Windows non reconnue** | Le terminal ou le service d'arrière-plan tournait déjà avant l'ajout de la variable | Fermer les terminaux/VS Code, ouvrir un PowerShell neuf et relancer `opencode service restart`. |
| **Un serveur MCP apparaît déconnecté** | Perte de Wi-Fi ou session OAuth expirée | Lancer `opencode reload` ; pour GitHub : `opencode mcp auth github` ; pour TinyFish : `npx -y @tiny-fish/cli@latest doctor --pretty`. |
| **Mettre à jour les outils** | Nouvelles versions disponibles | OpenCode : `opencode upgrade` (ou `npm install -g @opencode/cli@latest`). Modèles Ollama : `ollama pull <modele>`. |
