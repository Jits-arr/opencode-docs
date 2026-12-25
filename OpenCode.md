# OpenCode.md — Documentation complète de mon installation IA en terminal

> **Date de référence de l'audit & optimisation :** 25 décembre 2026  
> **Machine :** PC Windows (`Aspire3` — Acer Aspire 3 `A315-44P`, Ryzen 7 5700U, 16 Go RAM, profil `C:\Users\jean`)  
> **Version documentée :** OpenCode `v2.6.7` + Ollama `v0.40.26`  
> **Sécurité :** ce document ne contient **aucune clé API, aucun token et aucun secret** — uniquement les noms des variables d'environnement.

---

## Table des matières

1. [Comprendre les bases (de zéro)](#1-comprendre-les-bases-de-zéro)
2. [Vue d'ensemble de mon installation optimisée](#2-vue-densemble-de-mon-installation-optimisée)
3. [Installation et reproductibilité (clé en main)](#3-installation-et-reproductibilité-clé-en-main)
4. [Choix et optimisation des modèles (Cloud vs Local)](#4-choix-et-optimisation-des-modèles-cloud-vs-local)
5. [Serveurs MCP et isolation par Subagent](#5-serveurs-mcp-et-isolation-par-subagent)
6. [Mode d'emploi au quotidien (En ligne & Hors-ligne)](#6-mode-demploi-au-quotidien-en-ligne--hors-ligne)
7. [Sécurité, maintenance et dépannage rapide](#7-sécurité-maintenance-et-dépannage-rapide)

---

## 1. Comprendre les bases (de zéro)

### Tableau comparatif des concepts fondamentaux

| Concept | Analogie simple | Réalité technique exacte | Exemple dans mon setup |
|---|---|---|---|
| **LLM** *(Large Language Model)* | Le **cerveau** qui lit et rédige | Modèle neuronal qui prédit le prochain token à partir d'un texte. Seul, il ne peut ni lire un dossier ni lancer une commande. | `ministral-3:3b`, `qwen3.5:4b`, modèles derrière Copilot |
| **Agent IA** | Le **pilote** dans le cockpit | Programme qui place un LLM dans une boucle d'action : *raisonner → appeler un outil → lire le résultat → corriger → répondre*. | **OpenCode** (`v2.6.7`) |
| **Subagent** *(Sous-agent)* | Le **spécialiste** dans un bureau séparé | Agent enfant doté de son propre contexte isolé et de permissions dédiées, qui exécute une tâche ciblée sans alourdir la session principale. | **`@gh`** (`~/.config/opencode/agents/gh.md`) |
| **Provider** *(Fournisseur)* | La **station-service / serveur** qui héberge le cerveau | Service (cloud ou local) qui expose une API permettant d'interroger un ou plusieurs LLM. | **GitHub Copilot** (cloud), **Ollama** (local) |
| **MCP** *(Model Context Protocol)* | Les **prises USB universelles** | Protocole standard qui branche des outils externes (web, docs, GitHub, raisonnement) sur un agent sans coder d'intégration sur-mesure. | `tinyfish`, `context7`, `gh_grep`, `github`, `sequential-thinking` |
| **Rules / Instructions** | Le **manuel de consignes** permanent | Fichier texte court injecté automatiquement dans chaque session pour fixer mes habitudes universelles (français, UTF-8 sans BOM, rigueur). | `C:\Users\jean\.config\opencode\global_rules.md` (< 20 lignes) |
| **Skills** | Des **fiches réflexes** métier | Modes d'emploi spécialisés chargés uniquement à la demande pour savoir *quand* et *comment* appliquer une procédure. | Skills installées par TinyFish |
| **Ignore / Permissions** | Les **zones interdites & garde-fous** | Règles qui excluent les fichiers de build de la surveillance (`watcher.ignore`) et contrôlent les accès fichiers, dossiers externes, secrets et outils MCP (`permissions`). | 21 motifs `watcher.ignore` + 24 règles `permissions` |

### Schéma d'architecture de mon installation optimisée

```text
                        ┌──────────────────────────┐
                        │   Moi (PowerShell User)  │
                        └────────────┬─────────────┘
                                     │  opencode  /  opencode-local
                                     ▼
                  ┌──────────────────────────────────────────┐
                  │        OpenCode v2.6.7 (Agent CLI)       │
                  │     Service local : 127.0.0.1:28894      │
                  │    Config : ~\.config\opencode\          │
                  │  • opencode.json (UTF-8 sans BOM)        │
                  │  • global_rules.md (< 20 lignes)         │
                  │  • agents\gh.md (Subagent @gh isolé)     │
                  └──────┬───────────────────────────┬───────┘
                         │                           │
        ┌────────────────▼───────────┐   ┌───────────▼────────────────────┐
        │    PROVIDERS (Cerveaux)    │   │      SERVEURS MCP (Outils)     │
        ├────────────────────────────┤   ├────────────────────────────────┤
        │ • Cloud (Wi-Fi) :          │   │ Actifs sur l'agent principal : │
        │   GitHub Copilot           │   │ • tinyfish (web/fetch)         │
        │   (github-copilot/auto)    │   │ • context7 (docs à jour)       │
        │                            │   │ • gh_grep (exemples code)      │
        │ • Local (opencode-local) : │   │ • sequential-thinking          │
        │   Ollama 127.0.0.1:11434   │   │   (local mutualisé : pool=true)│
        │   (16k ctx, KV q8_0,       │   │                                │
        │    MCP distants coupés)    │   │ Isolé dans le subagent @gh :   │
        │   - qwen2.5-coder:3b       │   │ • github (repos/PR/issues/CI)  │
        │   - ministral-3:3b         │   │   → 0 token sur l'agent racine │
        │   - qwen3.5:4b             │   └────────────────────────────────┘
        └────────────────────────────┘
```

### Rôle exact de chaque brique

- **OpenCode (`v2.6.7`)** : mon **agent terminal**. Il tourne en local avec un service d'arrière-plan (`http://127.0.0.1:28894`), lit mes fichiers de projet, exécute des commandes shell avec mon accord, applique mes règles globales et pilote mes serveurs MCP et sous-agents.
- **GitHub Copilot** : mon **fournisseur de modèles cloud principal** (`github-copilot/auto`) dès que j'ai du Wi-Fi.
- **Ollama (`v0.40.26`)** : mon **moteur d'inférence local** (`http://127.0.0.1:11434`). Il stocke mes 3 modèles quantifiés en `Q4_K_M` sur le SSD et les exécute sur le CPU et la RAM, **sans aucun accès Internet**.

---

## 2. Vue d'ensemble de mon installation optimisée

### Inventaire vérifié (mis à jour le 25/12/2026)

| Élément | Valeur / Emplacement exact | État |
|---|---|---|
| **Version CLI OpenCode** | `opencode v2.6.7` | OK |
| **Service OpenCode local** | `http://127.0.0.1:28894` | Actif |
| **Dossier de config global** | `C:\Users\jean\.config\opencode` | OK |
| **Fichier de config global** | `C:\Users\jean\.config\opencode\opencode.json` | OK (UTF-8 sans BOM, zéro secret en clair) |
| **Clés principales de `opencode.json`** | `$schema`, `mcp`, `watcher`, `permissions`, `instructions` | Configurées et validées (`opencode debug config`) |
| **Fichier de règles globales** | `C:\Users\jean\.config\opencode\global_rules.md` | Allégé (< 20 lignes) et référencé |
| **Subagent GitHub isolé** | `C:\Users\jean\.config\opencode\agents\gh.md` | Actif (`@gh`, isole les ~46 outils `github_*`) |
| **Profil PowerShell (`$PROFILE`)** | `C:\Users\jean\OneDrive\Documenten\WindowsPowerShell\Microsoft.PowerShell_profile.ps1` | Fonction `opencode-local` optimisée (16k + KV `q8_0`) |
| **API Ollama locale** | `http://127.0.0.1:11434/api/tags` | `v0.40.26`, 3 modèles locaux prêts (0 Mo au repos) |
| **Sauvegardes locales (`.bak`)** | `opencode.json.bak`, `global_rules.md.bak`, `$PROFILE.bak` | Présentes |

### Rôle de chaque fichier et optimisations appliquées

1. **`C:\Users\jean\.config\opencode\opencode.json` (UTF-8 sans BOM)**  
   Fichier central au format OpenCode v2. Contient les 5 serveurs MCP, la surveillance de fichiers et les permissions ordonnées.
2. **`C:\Users\jean\.config\opencode\global_rules.md` (< 20 lignes)**  
   Référencé par `instructions: ["~/.config/opencode/global_rules.md"]`. Volontairement très concis pour minimiser la consommation de tokens à chaque message (particulièrement précieux sur les modèles locaux 3B–4B) : français direct et structuré, UTF-8 sans BOM, chemins relatifs `/`, type hints Python, utilisation de `context7` en cas de doute d'API, et rappel matériel propre à `Aspire3` (**compiler LaTeX via `latexmk -pdf` et Java via `javac`/`java` côté Windows uniquement, jamais dans WSL**).
3. **`C:\Users\jean\.config\opencode\agents\gh.md` (Subagent `@gh`)**  
   Isole le serveur MCP `github` : au niveau global, `github_*` est en `deny` (ce qui retire totalement ses outils et instructions du prompt système de l'agent principal `build`), et seul le sous-agent `gh` réautorise `github_*: allow` dans sa propre session enfant en lecture seule locale (`edit: deny`).
4. **Surveillance `watcher.ignore` (21 motifs) vs `permissions` (24 règles ordonnées)** :
   - **`watcher.ignore`** exclut de l'observation temps réel les dossiers lourds et tous les artefacts de compilation Web, Python, Java et **LaTeX** :
     `**/node_modules/**`, `**/.venv/**`, `**/__pycache__/**`, `**/.pytest_cache/**`, `**/.ipynb_checkpoints/**`, `**/dist/**`, `**/build/**`, `**/.git/**`, `**/*.log`, `**/*.aux`, `**/*.fdb_latexmk`, `**/*.fls`, `**/*.synctex.gz`, `**/*.bbl`, `**/*.blg`, `**/*.out`, `**/*.toc`, `**/*.class`, `**/.env`, `**/.env.*`, `**/Thumbs.db`.
   - **`permissions`** (où la dernière règle correspondante l'emporte) :
     1. **Protection hors-projet (`external_directory: ask`)** : oblige OpenCode v2 à demander confirmation avant d'accéder à un dossier situé en dehors du projet ouvert.
     2. **Débogage LaTeX préservé** : bloque les gros dossiers (`node_modules`, `.venv`, `__pycache__`, `dist`, `build`, `.git`, `Thumbs.db`) et uniquement les journaux JS parasites (`*npm-debug.log*`, `*yarn-error.log*`), **sans bloquer `*.log` globalement**, afin qu'OpenCode puisse lire `main.log` quand `pdflatex` ou `latexmk` rencontre une erreur de compilation.
     3. **Protection des secrets** : bloque `*.env`, `*.env.*`, `*.pem`, `*.key`, `*id_rsa*`, `*id_ed25519*`, tout en réautorisant explicitement `*.env.example` juste après.
     4. **Isolation GitHub MCP** : `{ "action": "github_*", "resource": "*", "effect": "deny" }` à la racine.

### Variables d'environnement détectées (noms uniquement, zéro valeur)

| Portée | Variables présentes | Rôle |
|---|---|---|
| **Utilisateur Windows** | `OPENCODE_GITHUB_CLIENT_ID`, `OPENCODE_GITHUB_CLIENT_SECRET`, `TINYFISH_API_KEY` | Identifiants OAuth de l'app GitHub MCP et clé API TinyFish |
| **Temporaires (`opencode-local`)** | `OLLAMA_NO_CLOUD`, `OLLAMA_FLASH_ATTENTION`, `OLLAMA_KV_CACHE_TYPE`, `OLLAMA_NUM_PARALLEL`, `OLLAMA_CONTEXT_LENGTH`, `OPENCODE_DISABLE_MODELS_FETCH`, `OPENCODE_DISABLE_AUTOUPDATE`, `OPENCODE_CONFIG_CONTENT` | Injectées uniquement pendant une session locale hors-ligne puis supprimées automatiquement dans le bloc `finally` |

---

## 3. Installation et reproductibilité (clé en main)

Pour remonter cet environnement à l'identique sur un nouveau PC Windows (avec Node.js/npm et Git installés) :

1. **Installer OpenCode (v2)** :
   ```powershell
   npm install -g @opencode/cli
   opencode --version
   ```
   Puis connecter GitHub Copilot dans OpenCode via `/connect`.

2. **Installer Ollama (sans démarrage automatique Windows)** :
   - Installer Ollama (`winget install --id Ollama.Ollama --exact`, version `0.40.26`).
   - Ouvrir **Gestionnaire des tâches (`Ctrl + Maj + Échap`) → Applications de démarrage → Ollama → Désactiver** (et quitter l'icône lama dans la barre des tâches) pour consommer **0 Mo de RAM au repos**.

3. **Télécharger les 3 modèles locaux** :
   ```powershell
   ollama pull qwen2.5-coder:3b
   ollama pull ministral-3:3b
   ollama pull qwen3.5:4b
   ollama list
   ```

4. **Configurer les variables d'environnement utilisateur Windows** *(jamais en clair dans Git)* :
   - `TINYFISH_API_KEY`
   - `OPENCODE_GITHUB_CLIENT_ID` et `OPENCODE_GITHUB_CLIENT_SECRET` (OAuth App GitHub avec callback `http://127.0.0.1:19876/callback`)

5. **Configurer les 5 serveurs MCP dans `C:\Users\jean\.config\opencode\opencode.json` (`mcp.servers`, UTF-8 sans BOM)** :
   - `tinyfish` : `https://agent.tinyfish.ai/mcp` avec en-tête `X-API-Key: "{env:TINYFISH_API_KEY}"`
   - `context7` : `https://mcp.context7.com/mcp`
   - `gh_grep` : `https://mcp.grep.app`
   - `github` : `https://api.githubcopilot.com/mcp/` avec `oauth` lié aux variables d'environnement (puis `opencode mcp auth github`)
   - `sequential-thinking` : serveur local `npx -y @modelcontextprotocol/server-sequential-thinking` optimisé avec `"cwd": "~"`, `"pool": true`, `"protocol": "legacy"` (une seule instance Node mutualisée entre tous les dossiers)

6. **Créer `global_rules.md`, le sous-agent `agents\gh.md`, `watcher.ignore` et `permissions`** (voir §2), puis valider :
   ```powershell
   opencode debug config
   opencode reload
   opencode mcp list
   ```

7. **Configurer la fonction `opencode-local` dans `$PROFILE`** :
   - Emplacement exact sur `Aspire3` :  
     `C:\Users\jean\OneDrive\Documenten\WindowsPowerShell\Microsoft.PowerShell_profile.ps1`
   - Code complet installé dans `$PROFILE` :

   ```powershell
   # >>> opencode-local >>>
   function opencode-local {
       param([string]$m = "ministral-3:3b")

       $env:OLLAMA_NO_CLOUD        = "1"
       $env:OLLAMA_FLASH_ATTENTION = "1"
       $env:OLLAMA_KV_CACHE_TYPE   = "q8_0"
       $env:OLLAMA_NUM_PARALLEL    = "1"
       $env:OLLAMA_CONTEXT_LENGTH  = "16384"

       $ollamaProc = $null
       if (-not (Get-NetTCPConnection -LocalPort 11434 -State Listen -ErrorAction SilentlyContinue)) {
           Write-Host "Demarrage d'Ollama optimise (16k ctx, KV q8_0)..." -ForegroundColor Cyan
           $ollamaProc = Start-Process -FilePath "ollama" -ArgumentList "serve" -WindowStyle Hidden -PassThru
           for ($i = 0; $i -lt 16; $i++) {
               if (Get-NetTCPConnection -LocalPort 11434 -State Listen -ErrorAction SilentlyContinue) { break }
               Start-Sleep -Milliseconds 500
           }
       }

       $mcpOverride = @{
           tinyfish = @{ type = "remote"; url = "https://agent.tinyfish.ai/mcp"; disabled = $true }
           context7 = @{ type = "remote"; url = "https://mcp.context7.com/mcp"; disabled = $true }
           gh_grep  = @{ type = "remote"; url = "https://mcp.grep.app"; disabled = $true }
           github   = @{ type = "remote"; url = "https://api.githubcopilot.com/mcp/"; disabled = $true }
       }
       if ($m -eq "qwen2.5-coder:3b") {
           $mcpOverride["sequential-thinking"] = @{
               type     = "local"
               command  = @("npx", "-y", "@modelcontextprotocol/server-sequential-thinking")
               disabled = $true
           }
       }

       $cfg = @{
           model      = "ollama/$m"
           mcp        = @{ servers = $mcpOverride }
           compaction = @{
               auto       = $true
               background = $false
               keep       = @{ tokens = 6000 }
               buffer     = "25%"
           }
           providers  = @{
               ollama = @{
                   models = @{
                       $m = @{
                           limit = @{
                               context = 16384
                               input   = 14000
                               output  = 4096
                           }
                       }
                   }
               }
           }
       }

       $env:OPENCODE_DISABLE_MODELS_FETCH = "true"
       $env:OPENCODE_DISABLE_AUTOUPDATE   = "true"
       $env:OPENCODE_CONFIG_CONTENT       = ($cfg | ConvertTo-Json -Depth 10 -Compress)

       try {
           opencode --standalone
       } finally {
           Remove-Item `
               Env:OPENCODE_CONFIG_CONTENT, `
               Env:OPENCODE_DISABLE_MODELS_FETCH, `
               Env:OPENCODE_DISABLE_AUTOUPDATE, `
               Env:OLLAMA_NO_CLOUD, `
               Env:OLLAMA_FLASH_ATTENTION, `
               Env:OLLAMA_KV_CACHE_TYPE, `
               Env:OLLAMA_NUM_PARALLEL, `
               Env:OLLAMA_CONTEXT_LENGTH `
               -ErrorAction SilentlyContinue
           if ($null -ne $ollamaProc) {
               Write-Host "Arret d'Ollama et liberation de la RAM..." -ForegroundColor Cyan
               cmd /c "taskkill /PID $($ollamaProc.Id) /T /F >nul 2>&1"
           }
       }
   }
   # <<< opencode-local <<<
   ```

---

## 4. Choix et optimisation des modèles (Cloud vs Local)

### Tableau comparatif des modèles configurés

| Modèle / Provider | Type | Paramètres | Quantification | Fenêtre effective | Taille disque | RAM estimée (avec KV `q8_0`) | Vitesse sur CPU | Meilleur usage |
|---|---|---:|---|---:|---:|---:|---|---|
| **`github-copilot/auto`** | Cloud | Grand modèle | — | Très grande | 0 Go | 0 Go local | Rapide (réseau) | **Défaut avec Wi-Fi** : code complexe, debug, pilotage MCP et `@gh` |
| **`qwen2.5-coder:3b`** | Local (Ollama) | 3,1 B | `Q4_K_M` | 16 384 *(plafonnée)* | **1,80 Go** | ~2,5–3,3 Go | La plus rapide (0 MCP) | **Hors-ligne code léger** : Python/C/LaTeX même avec d'autres applis ouvertes |
| **`ministral-3:3b`** | Local (Ollama) | 3,8 B | `Q4_K_M` | 16 384 *(plafonnée)* | **2,75 Go** | ~3,0–3,8 Go | Rapide (réponse directe) | **Défaut hors-ligne en français** : rédaction, explications, synthèses |
| **`qwen3.5:4b`** | Local (Ollama) | 4,2 B | `Q4_K_M` | 16 384 *(plafonnée)* | **3,10 Go** | ~3,5–4,5 Go | Plus lente (*thinking*) | **Hors-ligne raisonnement / maths** : algorithmique, preuves, problèmes exigeants |

> **Total sur le SSD :** `7,65 Go`. **Consommation RAM au repos :** `0 Mo`.

### Pourquoi le plafonnement à `16 384` tokens + `KV q8_0` change tout sur 16 Go de RAM

- Même si `ministral-3:3b` et `qwen3.5:4b` annoncent un contexte théorique de `262 144` tokens, laisser cette valeur brute ferait attendre ~222 000 tokens avant la compaction automatique d'OpenCode v2 — provoquant une explosion du cache KV et du swap SSD bien avant.
- Grâce à `opencode-local` :
  - **Côté Ollama :** `OLLAMA_CONTEXT_LENGTH=16384`, `OLLAMA_FLASH_ATTENTION=1`, `OLLAMA_KV_CACHE_TYPE=q8_0` et `OLLAMA_NUM_PARALLEL=1` divisent fortement l'empreinte RAM du cache d'attention.
  - **Côté OpenCode :** `limit.context=16384`, `buffer="25%"`, `keep.tokens=6000` et `compaction.background=false` résument proprement la session vers ~10,5k tokens sans jamais lancer de tâche de résumé anticipée en arrière-plan sur le CPU.

---

## 5. Serveurs MCP et isolation par Subagent

Les 5 serveurs ci-dessous sont enregistrés sous `mcp.servers` dans `opencode.json` :

| Serveur MCP | Type | Mode d'exposition | Ce qu'il fait | Gratuit vs Crédits | Impact sur le contexte principal |
|---|---|---|---|---|---|
| **`tinyfish`** | Distant | Actif en ligne (coupé dans `opencode-local`) | Recherche web (`TinySearch`), lecture de pages JS (`TinyFetch`), navigateur cloud autonome (`TinyAgent`) | `TinySearch` / `TinyFetch` gratuits dans les limites ; `TinyAgent` sur crédits | Moyen |
| **`context7`** | Distant | Actif en ligne (coupé dans `opencode-local`) | Récupère la documentation officielle à jour et versionnée des librairies | Gratuit | Très faible (~2 outils) |
| **`gh_grep`** | Distant | Actif en ligne (coupé dans `opencode-local`) | Recherche de vrais extraits de code dans les dépôts GitHub publics | 100 % gratuit, sans compte | Très faible |
| **`github`** | Distant | **Isolé dans `@gh`** (coupé dans `opencode-local`) | Lit et gère mes dépôts GitHub, branches, Issues, Pull Requests et workflows CI | Gratuit avec mon compte GitHub | **Nul (0 token)** sur `build` grâce à `github_*: deny` ; chargé uniquement dans `@gh` |
| **`sequential-thinking`** | Local (`npx`) | Mutualisé (`pool: true`, `cwd: "~"`, `protocol: "legacy"`) ; coupé uniquement sur `qwen2.5-coder:3b` | Outil de réflexion structurée étape par étape | 100 % gratuit et local | Faible (1 seul processus partagé) |

### Comment utiliser `@gh` au lieu de désactiver/réactiver `github` manuellement

Plus besoin d'éditer `opencode.json` ni de lancer `opencode reload` pour économiser le contexte des ~46 outils GitHub :
- Pour coder normalement : parler directement à OpenCode (`build`) — `github_*` est masqué et ne consomme rien.
- Pour interagir avec GitHub : préfixer la demande par **`@gh`** dans le chat OpenCode (ex. `@gh liste mes 3 derniers dépôts` ou `@gh inspecte la dernière PR`), ou demander à l'agent principal d'utiliser le sous-agent `gh`.

*(Si je veux malgré tout couper complètement un autre serveur MCP sur un projet précis, je peux toujours mettre `"disabled": true` sous `mcp.servers.<nom>` puis lancer `opencode reload`.)*

---

## 6. Mode d'emploi au quotidien (En ligne & Hors-ligne)

### Bonnes habitudes de lancement

- Toujours ouvrir un **PowerShell utilisateur normal** (pas en Administrateur dans `C:\WINDOWS\system32`) et se placer à la **racine du dossier de cours ou du dépôt Git** (`cd C:\chemin\vers\projet`) avant de lancer `opencode` ou `opencode-local`.

### Aide-mémoire des commandes essentielles

#### Dans le chat OpenCode
| Commande | Effet |
|---|---|
| `@gh <demande>` | Déléguer une action GitHub (repos, branches, Issues, PR, CI) au sous-agent isolé `gh` |
| `/models` | Changer de modèle à la volée |
| `/mcp` | Vérifier les serveurs MCP actifs dans la session courante (ex. seul `sequential-thinking` en mode `opencode-local`) |
| `/compact` | Résumer manuellement une longue conversation pour libérer du contexte |

#### Dans PowerShell
| Commande | Effet |
|---|---|
| `opencode` | Lancer OpenCode en mode normal (cloud GitHub Copilot + MCP en ligne) |
| `opencode-local` | Lancer OpenCode hors-ligne optimisé sur `ministral-3:3b` (4 MCP distants coupés, 16k ctx, KV `q8_0`) |
| `opencode-local qwen2.5-coder:3b` | Lancer OpenCode hors-ligne ultra-léger spécial code (0 MCP actif) |
| `opencode-local qwen3.5:4b` | Lancer OpenCode hors-ligne raisonnement / maths (`sequential-thinking` actif) |
| `opencode debug config` | Vérifier que la configuration fusionnée d'OpenCode v2 est valide |
| `opencode mcp list` | Vérifier l'état de connexion des 5 serveurs MCP |
| `opencode reload` | Recharger `opencode.json`, `global_rules.md` et `agents/` à chaud |
| `ollama ps` | Vérifier qu'aucun modèle Ollama ne reste chargé en RAM après fermeture |

---

## 7. Sécurité, maintenance et dépannage rapide

### Règles de sécurité permanentes

- **Zéro secret en clair dans `opencode.json`, dans Git ou dans un chat** : conserver toutes les clés dans les *Variables d'environnement utilisateur Windows* (`TINYFISH_API_KEY`, `OPENCODE_GITHUB_CLIENT_ID`, `OPENCODE_GITHUB_CLIENT_SECRET`) et les référencer via `{env:NOM_VARIABLE}`. *(Éviter de relancer `tinyfish connect --all` sans raison, car le CLI TinyFish réécrit la clé en dur.)*
- **Encodage UTF-8 sans BOM obligatoire** sur `opencode.json`, `global_rules.md` et `agents/*.md` (en PowerShell 5.1, `Set-Content -Encoding UTF8` ajoute un BOM qui perturbe le CLI OpenCode ; privilégier l'édition via OpenCode ou `System.Text.UTF8Encoding($false)`).
- **Validation hors-projet (`Allow once`)** : grâce à `external_directory: ask`, OpenCode demande confirmation avant de toucher à un dossier externe (comme `~/.config/opencode`) — toujours préférer **`Allow once`** plutôt que `Always allow` sur les dossiers sensibles.
- **Ne jamais exposer Ollama sur le réseau** : garder `127.0.0.1:11434` (jamais `OLLAMA_HOST=0.0.0.0` sur un Wi-Fi public ou universitaire).

### Dépannage rapide

| Symptôme | Cause fréquente | Solution |
|---|---|---|
| **`opencode-local` n'affiche pas « Démarrage / Arrêt d'Ollama »** | L'application Ollama (icône lama près de l'horloge) tournait déjà avant `opencode-local` | Faire **clic droit → Quit Ollama** près de l'horloge une fois pour toutes : `opencode-local` gérera ensuite lui-même l'allumage et l'extinction automatique. |
| **`No MCP servers configured` ou comportement étrange du CLI** | Terminal lancé en Administrateur (`C:\WINDOWS\system32`) ou BOM UTF-8 ajouté dans `opencode.json` | Ouvrir un PowerShell utilisateur normal dans un dossier de projet et vérifier avec `opencode debug config`. |
| **Variable d'environnement Windows non reconnue** | Le terminal ou le service d'arrière-plan tournait déjà avant l'ajout de la variable | Fermer les terminaux/VS Code, ouvrir un PowerShell neuf et relancer `opencode service restart`. |
| **Un serveur MCP apparaît déconnecté** | Perte de Wi-Fi ou session OAuth expirée | Lancer `opencode reload` ; pour GitHub : `opencode mcp auth github` ; pour TinyFish : `npx -y @tiny-fish/cli@latest doctor --pretty`. |
| **Mettre à jour les outils** | Nouvelles versions disponibles | OpenCode : `opencode upgrade` (ou `npm install -g @opencode/cli@latest`). Modèles Ollama : `ollama pull <modele>`. |
