# OpenCode.md — Documentation complète de mon installation IA en terminal

> **Date de référence de l'audit :** 25 décembre 2026  
> **Machine :** PC Windows (`Aspire3` — profil utilisateur `C:\Users\jean`)  
> **Version documentée :** OpenCode `v2.6.7`  
> **Sécurité :** ce document ne contient **aucune clé API, aucun token et aucun secret** — uniquement les noms des variables d'environnement.

---

## Table des matières

1. [Comprendre les bases (de zéro)](#1-comprendre-les-bases-de-zéro)
2. [Vue d'ensemble de mon installation actuelle](#2-vue-densemble-de-mon-installation-actuelle)
3. [Installation et reproductibilité](#3-installation-et-reproductibilité)
4. [Choix des modèles (Cloud vs Local)](#4-choix-des-modèles-cloud-vs-local)
5. [Choix et rôle de chaque serveur MCP installé](#5-choix-et-rôle-de-chaque-serveur-mcp-installé)
6. [Mode d'emploi au quotidien (En ligne & Hors-ligne)](#6-mode-demploi-au-quotidien-en-ligne--hors-ligne)
7. [Sécurité, maintenance et dépannage rapide](#7-sécurité-maintenance-et-dépannage-rapide)

---

## 1. Comprendre les bases (de zéro)

### Tableau comparatif des concepts fondamentaux

| Concept | Analogie simple | Réalité technique exacte | Exemple dans mon setup |
|---|---|---|---|
| **LLM** *(Large Language Model)* | Le **cerveau** qui lit et rédige | Modèle neuronal qui prédit le prochain token à partir d'un texte. Seul, il ne peut ni lire un dossier ni lancer une commande. | `ministral-3:3b`, `qwen3.5:4b`, modèles derrière Copilot |
| **Agent IA** | Le **pilote** dans le cockpit | Programme qui place un LLM dans une boucle d'action : *raisonner → appeler un outil → lire le résultat → corriger → répondre*. | **OpenCode** (`v2.6.7`) |
| **Provider** *(Fournisseur)* | La **station-service / serveur** qui héberge le cerveau | Service (cloud ou local) qui expose une API permettant d'interroger un ou plusieurs LLM. | **GitHub Copilot** (cloud), **Ollama** (local) |
| **MCP** *(Model Context Protocol)* | Les **prises USB universelles** | Protocole standard qui branche des outils externes (web, docs, GitHub, raisonnement) sur un agent sans coder d'intégration sur-mesure. | `tinyfish`, `context7`, `gh_grep`, `github`, `sequential-thinking` |
| **Rules / Instructions** | Le **manuel de consignes** permanent | Fichier texte injecté automatiquement dans le contexte de l'agent pour fixer ses habitudes (langue, style de code, rigueur). | `C:\Users\jean\.config\opencode\global_rules.md` |
| **Skills** | Des **fiches réflexes** métier | Modes d'emploi spécialisés appris à l'agent pour savoir *quand* et *comment* utiliser un outil ou une procédure. | Skills installées par TinyFish |
| **Ignore / Permissions** | Les **zones interdites** | Règles qui empêchent l'agent de surveiller ou lire des dossiers lourds (`node_modules`, `.venv`) ou sensibles (`.env`). | `watcher.ignore` + 8 règles `permissions` (`deny`) |

### Schéma d'architecture de mon installation

```text
                        ┌──────────────────────────┐
                        │     Moi (PowerShell)     │
                        └────────────┬─────────────┘
                                     │  opencode  /  opencode-local
                                     ▼
                  ┌──────────────────────────────────────┐
                  │      OpenCode v2.6.7 (Agent CLI)     │
                  │   Service local : 127.0.0.1:28894    │
                  │  Config : ~\.config\opencode\        │
                  │  (opencode.json + global_rules.md)   │
                  └──────┬───────────────────────┬───────┘
                         │                       │
        ┌────────────────▼─────────┐   ┌─────────▼──────────────────┐
        │   PROVIDERS (Cerveaux)   │   │   SERVEURS MCP (Outils)    │
        ├──────────────────────────┤   ├────────────────────────────┤
        │ • Cloud (Wi-Fi) :        │   │ • tinyfish (web/fetch)     │
        │   GitHub Copilot         │   │ • context7 (docs à jour)   │
        │   (github-copilot/auto)  │   │ • gh_grep (exemples code)  │
        │                          │   │ • github (repos/PR/issues) │
        │ • Local (Hors-ligne) :   │   │ • sequential-thinking      │
        │   Ollama                 │   │   (raisonnement local npx) │
        │   127.0.0.1:11434        │   └────────────────────────────┘
        │   - qwen2.5-coder:3b     │
        │   - ministral-3:3b       │
        │   - qwen3.5:4b           │
        └──────────────────────────┘
```

### Rôle exact de chaque brique

- **OpenCode (`v2.6.7`)** : c'est mon **agent terminal**. Il tourne en local avec un service d'arrière-plan (`http://127.0.0.1:28894`), lit mes fichiers de projet, exécute des commandes shell avec mon accord, applique mes règles globales et appelle mes serveurs MCP. OpenCode n'est **pas** un modèle IA : il a besoin d'un *provider*.
- **GitHub Copilot** : c'est mon **fournisseur de modèles cloud principal** (`github-copilot/auto`). Quand j'ai du Wi-Fi, OpenCode lui envoie les requêtes pour profiter de grands modèles très fiables en code et en pilotage d'outils MCP.
- **Ollama** : c'est mon **moteur d'inférence local** (`http://127.0.0.1:11434`). Il stocke des LLM compressés (quantifiés en `Q4_K_M`) sur mon SSD et les exécute directement sur mon processeur et ma RAM, **sans aucun accès Internet**.

---

## 2. Vue d'ensemble de mon installation actuelle

### Inventaire vérifié (audit du 25/12/2026)

| Élément | Valeur / Emplacement exact | État |
|---|---|---|
| **Version CLI OpenCode** | `opencode v2.6.7` | OK |
| **Service OpenCode local** | `http://127.0.0.1:28894` | Actif |
| **Dossier de config global** | `C:\Users\jean\.config\opencode` | OK |
| **Fichier de config global** | `C:\Users\jean\.config\opencode\opencode.json` | OK *(alerte clé TinyFish, voir §7)* |
| **Clés principales de `opencode.json`** | `mcp`, `watcher`, `permissions`, `instructions` | Configurées |
| **Variables de redirection** | `OPENCODE_CONFIG_DIR`, `XDG_CONFIG_HOME` | Non définies (chemins par défaut) |
| **Fichier de règles globales** | `C:\Users\jean\.config\opencode\global_rules.md` | Présent et référencé |
| **API Ollama locale** | `http://127.0.0.1:11434/api/tags` | Joignable, 3 modèles détectés |
| **Fichier `.opencodeignore` global** | Non utilisé (`ignoreFile` absent) | Remplacé par `watcher.ignore` + `permissions` |

### Rôle de chaque fichier et pourquoi tout est en global

1. **`C:\Users\jean\.config\opencode\opencode.json`**  
   Fichier central au format OpenCode v2. Le placer en **global** évite d'avoir à reconfigurer les 5 serveurs MCP, les règles et les exclusions dans chaque nouveau projet ou dossier de TP. Un projet peut toujours ajouter son propre `opencode.json` local si besoin (il se fusionne par-dessus la config globale).
2. **`C:\Users\jean\.config\opencode\global_rules.md`**  
   Référencé par `instructions: ["~/.config/opencode/global_rules.md"]`. Il impose automatiquement mes préférences générales (langue, style de code, rigueur) à toutes mes sessions, quel que soit le dossier ouvert.
3. **Exclusions via `watcher.ignore` + 8 règles `permissions` (`deny`)**  
   Plutôt qu'un `.opencodeignore` à recopier partout, 8 motifs sont exclus globalement de la surveillance et interdits en lecture :
   - `**/node_modules/**` (dépendances JS très lourdes)
   - `**/.venv/**` (environnements virtuels Python)
   - `**/dist/**` et `**/build/**` (fichiers compilés)
   - `**/.git/**` (historique Git interne)
   - `**/*.log` (journaux verbeux)
   - `**/.env` (fichiers de secrets)
   - `**/Thumbs.db` (miniatures Windows)

### Variables d'environnement détectées (noms uniquement, zéro valeur)

| Portée | Variables présentes | Rôle |
|---|---|---|
| **Utilisateur Windows** | `OPENCODE_GITHUB_CLIENT_ID`, `OPENCODE_GITHUB_CLIENT_SECRET`, `TINYFISH_API_KEY` | Identifiants OAuth de l'app GitHub MCP et clé API TinyFish |
| **Machine Windows** | Aucune variable OpenCode/Ollama/MCP détectée | — |
| **Processus courant** | Variables utilisateur héritées + `OPENCODE`, `OPENCODE_SESSION_ID`, `OPENCODE_TERMINAL`, `NO_PROXY` | Variables internes injectées par la session OpenCode active |

---

## 3. Installation et reproductibilité

Pour remonter cet environnement proprement sur un nouveau PC Windows (avec Node.js/npm et Git déjà installés) :

1. **Installer OpenCode (v2)** :
   ```powershell
   npm install -g @opencode/cli
   opencode --version
   ```
   Puis connecter GitHub Copilot dans OpenCode via `/connect`.

2. **Installer Ollama (sans démarrage automatique Windows)** :
   - Installer Ollama pour Windows (`winget install --id Ollama.Ollama --exact` ou via l'installeur officiel `OllamaSetup.exe` — version installée : `[À COMPLÉTER]`).
   - Ouvrir **Gestionnaire des tâches (`Ctrl + Maj + Échap`) → Applications de démarrage → Ollama → Désactiver** afin que 0 Mo de RAM ne soit consommé au repos.

3. **Télécharger les 3 modèles locaux** :
   ```powershell
   ollama pull qwen2.5-coder:3b
   ollama pull ministral-3:3b
   ollama pull qwen3.5:4b
   ollama list
   ```

4. **Configurer les variables d'environnement utilisateur Windows** *(jamais en clair dans Git)* :
   - `TINYFISH_API_KEY` (clé générée sur le tableau de bord TinyFish)
   - `OPENCODE_GITHUB_CLIENT_ID` et `OPENCODE_GITHUB_CLIENT_SECRET` (OAuth App GitHub dédiée avec callback local)

5. **Connecter les 5 serveurs MCP dans `C:\Users\jean\.config\opencode\opencode.json` (sous `mcp.servers`)** :
   - `tinyfish` : `https://agent.tinyfish.ai` (via `npx -y @tiny-fish/cli@latest connect --all`)
   - `context7` : `https://mcp.context7.com`
   - `gh_grep` : `https://mcp.grep.app`
   - `github` : `https://api.githubcopilot.com` (puis `opencode mcp auth github` dans un nouveau terminal)
   - `sequential-thinking` : serveur local démarré via `npx` (`@modelcontextprotocol/server-sequential-thinking`)

6. **Créer les règles globales et exclusions** :
   - Créer `C:\Users\jean\.config\opencode\global_rules.md` et le référencer dans `instructions`.
   - Ajouter les 8 motifs dans `watcher.ignore` et les règles `deny` correspondantes dans `permissions`.

7. **Créer le raccourci PowerShell `opencode-local`** dans `$PROFILE` :
   - Emplacement du profil PowerShell : `[À COMPLÉTER — exécuter echo $PROFILE pour le noter ici]`
   - Code exact de la fonction `opencode-local` : `[À COMPLÉTER — coller le contenu de $PROFILE si souhaité]`

---

## 4. Choix des modèles (Cloud vs Local)

### Tableau comparatif des modèles détectés

| Modèle / Provider | Type | Paramètres | Quantification | Contexte déclaré | Taille disque | RAM estimée | Vitesse sur CPU | Tool-calling | Meilleur usage |
|---|---|---:|---|---:|---:|---:|---|---|---|
| **`github-copilot/auto`** | Cloud | Grand modèle | — | Très grand | 0 Go | 0 Go local | Rapide (réseau) | Excellent | **Défaut avec Wi-Fi** : code complexe, debug, pilotage des 5 MCP |
| **`qwen2.5-coder:3b`** | Local (Ollama) | 3,1 B | `Q4_K_M` | 32 768 | **1,80 Go** | ~3–4 Go | La plus rapide | Supporté | **Hors-ligne code léger** : scripts Python/C/LaTeX même avec d'autres applis ouvertes |
| **`ministral-3:3b`** | Local (Ollama) | 3,8 B | `Q4_K_M` | 262 144 | **2,75 Go** | ~3,5–4,5 Go | Rapide (réponse directe) | Supporté | **Hors-ligne polyvalent en français** : rédaction, explications, synthèses sans délai de réflexion |
| **`qwen3.5:4b`** | Local (Ollama) | 4,2 B | `Q4_K_M` | 262 144 | **3,10 Go** | ~4–5,5 Go | Plus lente (*thinking*) | Supporté | **Hors-ligne raisonnement / maths** : problèmes plus exigeants (fermer les onglets lourds avant) |

> **Total sur le SSD pour les 3 modèles locaux :** `1,80 + 2,75 + 3,10 = 7,65 Go`. Tant qu'ils ne sont pas chargés, ils occupent **0 Mo de RAM**.

*Note de l'audit :* `opencode models` liste aussi des identifiants des catalogues **`google`** (`gemini-*`, `gemma-4-*`) et **`opencode`** (`*-free`). Leur simple apparition dans le catalogue ne garantit pas qu'une clé ou authentification soit configurée pour les utiliser.

### Pourquoi ce choix sur un portable 16 Go RAM (inférence CPU) ?

- **Contrainte matérielle :** sans GPU dédié à grande VRAM, Ollama calcule sur le CPU et charge les poids du modèle dans la RAM système (16 Go au total, partagés avec Windows, le navigateur et VS Code).
- **Pourquoi des modèles 3B–4B en `Q4_K_M` :** la quantification 4 bits (`Q4_K_M`) divise la taille par ~4 avec une perte de qualité minime. Des modèles 7B/8B+ satureraient la RAM et déclencheraient du swap SSD (très lent), tandis que 3B–4B restent exploitables en déplacement.
- **Attention à la longueur de contexte :** même si `ministral-3:3b` et `qwen3.5:4b` déclarent `262 144` tokens, en pratique on garde un contexte court (via `/compact`) sur 16 Go de RAM, car le cache KV grandit vite avec le contexte.

### Règle simple de choix au quotidien

1. **Wi-Fi disponible** → `opencode` (**GitHub Copilot**) : toujours le plus fiable, surtout avec les MCP.
2. **Sans Wi-Fi, besoin rapide en français** → `opencode-local` (**`ministral-3:3b`**).
3. **Sans Wi-Fi, code pur + PC chargé** → `opencode-local qwen2.5-coder:3b`.
4. **Sans Wi-Fi, maths / logique difficile** → `opencode-local qwen3.5:4b`.

---

## 5. Choix et rôle de chaque serveur MCP installé

Les 5 serveurs ci-dessous sont enregistrés sous `mcp.servers` dans `opencode.json` et tous rapportés **Connectés** :

| Serveur MCP | Type | Endpoint / Lancement | Ce qu'il fait | Pourquoi il a été choisi | Gratuit vs Quota/Crédits | Impact sur le contexte |
|---|---|---|---|---|---|---|
| **`tinyfish`** | Distant | `https://agent.tinyfish.ai` | Recherche web, lecture propre de pages JS, navigateur cloud autonome | Donner un accès web fiable à OpenCode | Recherche (`TinySearch`) et lecture (`TinyFetch`) gratuits dans les limites ; navigateur autonome (`TinyAgent`) sur crédits | Moyen |
| **`context7`** | Distant | `https://mcp.context7.com` | Récupère la documentation officielle à jour et versionnée des librairies | Éviter que l'IA écrive du code obsolète (Python, JS, etc.) | Gratuit (palier gratuit sans compte ou clé gratuite pour plus de quota) | Très faible (~2 outils) |
| **`gh_grep`** | Distant | `https://mcp.grep.app` | Recherche de vrais extraits de code dans les dépôts GitHub publics | Complète Context7 avec des exemples concrets de production | 100 % gratuit, sans authentification | Très faible |
| **`github`** | Distant | `https://api.githubcopilot.com` | Lit/gère mes dépôts GitHub, Issues, Pull Requests et workflows CI | Piloter GitHub sans quitter le terminal | Gratuit avec mon compte GitHub | **Élevé** (nombreux outils) |
| **`sequential-thinking`** | Local | Lancé via `npx` | Fournit un outil de réflexion structurée étape par étape | Rend l'agent plus rigoureux sur les bugs, algorithmes et problèmes complexes | 100 % gratuit et local | Faible |

### Comment activer ou désactiver un serveur MCP temporairement

Chaque serveur MCP actif injecte la définition de ses outils dans le contexte à chaque message. Si je n'ai pas besoin d'un serveur lourd (notamment `github`) sur un projet donné, je peux le couper sans le supprimer :

1. Ouvrir `C:\Users\jean\.config\opencode\opencode.json`.
2. Dans `mcp.servers.<nom_du_serveur>`, ajouter `"disabled": true` (ou remettre `"disabled": false` pour le réactiver).
3. Appliquer le changement avec :
   ```powershell
   opencode reload
   ```

---

## 6. Mode d'emploi au quotidien (En ligne & Hors-ligne)

### `opencode` vs `opencode-local`

- **`opencode` (Mode En ligne)** : utilise le service OpenCode standard avec **GitHub Copilot** dans le cloud et les 5 serveurs MCP. À utiliser dès que j'ai du Wi-Fi.
- **`opencode-local` (Mode Hors-ligne / Privé)** : fonction PowerShell qui :
  1. démarre `ollama serve` en arrière-plan uniquement s'il ne tourne pas déjà sur `127.0.0.1:11434`,
  2. désactive les requêtes réseau non essentielles d'OpenCode (`OPENCODE_DISABLE_MODELS_FETCH`, `OPENCODE_DISABLE_AUTOUPDATE`, `OLLAMA_NO_CLOUD`),
  3. lance `opencode --standalone` sur le modèle Ollama choisi (`ministral-3:3b` par défaut),
  4. **coupe automatiquement Ollama** et nettoie les variables temporaires dès que je quitte OpenCode (`Ctrl + C`), rendant toute la RAM au système.

### Aide-mémoire des commandes essentielles

#### Dans le chat OpenCode
| Commande | Effet |
|---|---|
| `/models` | Changer de modèle à la volée (ex. passer de Copilot à un modèle Ollama ou entre les 3 modèles locaux) |
| `/mcp` | Voir l'état en direct des 5 serveurs MCP |
| `/compact` | Résumer une longue conversation pour libérer du contexte et retrouver de la réactivité |

#### Dans PowerShell
| Commande | Effet |
|---|---|
| `opencode` | Lancer OpenCode en mode normal (cloud Copilot) |
| `opencode-local` | Lancer OpenCode hors-ligne sur `ministral-3:3b` (ou passer `qwen2.5-coder:3b` / `qwen3.5:4b`) |
| `opencode mcp list` | Vérifier l'état de connexion des serveurs MCP |
| `opencode reload` | Recharger `opencode.json` et `global_rules.md` après une édition |
| `ollama list` | Lister les modèles téléchargés sur le SSD |
| `ollama ps` | Vérifier si un modèle Ollama est actuellement chargé en RAM |
| `ollama run <modele>` | Ouvrir un chat local minimaliste direct sans OpenCode (`/bye` pour quitter) |

---

## 7. Sécurité, maintenance et dépannage rapide

### Action sécurité prioritaire identifiée par l'audit

> ⚠️ **Point à corriger dès que possible :** l'audit du 25/12/2026 a détecté une **clé API TinyFish écrite littéralement** dans l'en-tête `X-API-Key` de `C:\Users\jean\.config\opencode\opencode.json`, alors que la variable d'environnement utilisateur `TINYFISH_API_KEY` existe déjà.
>
> **Correction recommandée :**
> 1. Régénérer la clé TinyFish sur le tableau de bord TinyFish si nécessaire et mettre à jour la variable utilisateur `TINYFISH_API_KEY`.
> 2. Remplacer la valeur littérale dans `opencode.json` par une référence à la variable d'environnement (`{env:TINYFISH_API_KEY}`), puis lancer `opencode reload` et `opencode mcp list`.

### Règles de sécurité permanentes

- **Jamais de secret en clair dans un fichier versionné ou dans un chat** : toujours stocker les clés/tokens dans les *Variables d'environnement utilisateur Windows* (`OPENCODE_GITHUB_CLIENT_ID`, `OPENCODE_GITHUB_CLIENT_SECRET`, `TINYFISH_API_KEY`).
- **Ne jamais exposer Ollama sur le réseau** : garder Ollama sur `127.0.0.1:11434` (ne jamais définir `OLLAMA_HOST=0.0.0.0` sur un PC portable utilisé en Wi-Fi public/fac).
- **Toujours relire les commandes destructives** avant d'autoriser OpenCode à les exécuter dans le terminal.

### Dépannage rapide

| Symptôme | Cause fréquente | Solution |
|---|---|---|
| **Variable d'environnement non reconnue** après ajout dans Windows | Le terminal (ou le service OpenCode) tournait déjà avant la modification | Fermer **toutes** les fenêtres de terminal/VS Code, ouvrir un PowerShell neuf, puis redémarrer le service (`opencode service restart` ou `stop`/`start`). |
| **Un serveur MCP apparaît déconnecté** dans `opencode mcp list` | Perte de Wi-Fi, token expiré ou config non rechargée | Vérifier le Wi-Fi, lancer `opencode reload` ; pour GitHub : `opencode mcp auth github` ; pour TinyFish : `npx -y @tiny-fish/cli@latest doctor --pretty`. |
| **Le PC rame ou swap en mode local** | Modèle trop lourd (`qwen3.5:4b`) avec trop d'applis ouvertes, ou contexte trop long | Taper `/compact`, fermer les onglets Chrome inutiles, ou basculer sur `qwen2.5-coder:3b`. Vérifier `ollama ps` si un modèle est resté chargé. |
| **Mettre à jour les outils** | Nouvelles versions disponibles | OpenCode : `opencode upgrade` (ou `npm install -g @opencode/cli@latest`). Modèles Ollama : `ollama pull <modele>`. |
