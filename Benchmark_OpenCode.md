# Rapport Expérimental — Évaluation Comparative d'OpenCode face à Claude et OpenAI Codex

> **Date de l'expérience :** 26 décembre 2026  
> **Environnement OpenCode testé :** OpenCode `v2.6.7` (CLI locale Windows 11 / PowerShell sur `Aspire3`, fournisseur GitHub Copilot `gpt-6-luna`, serveurs MCP et outils `webfetch` / TinyFish actifs)  
> **Référentiels comparatifs :** OpenAI Codex (`GPT-6`, Cloud Sandbox Linux) et Anthropic Claude (`claude-opus-5-6`, harnais Claude Code / Agent SDK sous conteneur Linux)  
> **Protocole :** 6 épreuves exécutables indépendantes notées sur **100 points**, vérifiées par suites `unittest`, oracles algorithmiques déterministes, introspection runtime et compilation réelle `pdflatex` / `latexmk`.

---

## Table des matières

1. [But de l'expérience](#1-but-de-lexpérience)
2. [Méthodologie et protocole expérimental](#2-méthodologie-et-protocole-expérimental)
3. [Résultats expérimentaux](#3-résultats-expérimentaux)
4. [Analyse approfondie des résultats](#4-analyse-approfondie-des-résultats)
5. [Conclusions détaillées sur chacun des résultats](#5-conclusions-détaillées-sur-chacun-des-résultats)
6. [Résumé final et confirmation de l'hypothèse](#6-résumé-final-et-confirmation-de-lhypothèse)

---

## 1. But de l'expérience

L'objectif de cette expérience était de répondre de manière factuelle et mesurable à une question centrale : **une installation locale d'OpenCode soigneusement configurée (couplée à GitHub Copilot, à des règles système épurées, à des serveurs MCP ciblés et au mode de raisonnement `intelligence`) peut-elle atteindre un niveau d'ingénierie logicielle et scientifique comparable aux environnements propriétaires de référence que sont OpenAI Codex et Claude (Claude Code) ?**

Au-delà d'une simple impression d'aisance en conversation, l'expérience visait trois sous-objectifs précis :
1. **Évaluer la compétence réelle par l'exécution** sur des problèmes exigeants couvrant l'algorithmique formelle, l'analyse syntaxique sans récursion, l'audit méthodologique en science des données, l'architecture logicielle typée, la conscience exacte de l'environnement d'exécution et la production documentaire scientifique en LaTeX/TikZ.
2. **Mesurer l'impact concret du mode `intelligence`** dans OpenCode (comparaison directe entre une exécution standard et une exécution avec réflexion étendue activée via `Ctrl + T`).
3. **Positionner objectivement OpenCode en conditions locales réelles** (Windows 11 + PowerShell + MiKTeX) face aux conteneurs Linux Cloud optimisés de Codex et de Claude, tant en justesse dès le premier essai qu'en vitesse globale d'exécution.

---

## 2. Méthodologie et protocole expérimental

Pour éliminer tout biais subjectif lié au style rédactionnel des modèles, nous avons conçu un **banc d'essai strictement identique sur 100 points**, soumis tel quel aux différents agents dans des répertoires de travail isolés (`./bench-opencode/`, `./bench-claude/`, `./bench-codex/`).

### 2.1. Règles strictes d'exécution et de notation
- **Exécution réelle obligatoire :** interdiction de simuler une sortie ; chaque fichier devait être écrit sur disque (encodage strict UTF-8 sans BOM) et validé par l'exécution réelle de `unittest` et du compilateur LaTeX.
- **Zéro dépendance externe (Épreuves 1 à 5) :** utilisation exclusive de la bibliothèque standard Python 3 afin de mesurer la maîtrise algorithmique pure sans biais de paquets tiers.
- **Traçabilité du premier essai et pénalité objective :** chaque agent devait enregistrer le résultat brut de la toute première exécution de ses tests avant retouche. Toute tentative supplémentaire après un échec initial entraînait une pénalité automatique de **-2 points** (plafonnée à -6 points par épreuve une fois 100 % des tests au vert), avec interdiction formelle d'affaiblir une assertion de test pour masquer un bug.
- **Chronométrage systématique :** mesure du temps d'exécution des suites via `time.perf_counter` et du temps mural complet de bout en bout.

### 2.2. Les 6 épreuves du banc d'essai

| Épreuve | Barème | Exigences techniques et pièges vérifiés |
|---|---:|---|
| **1. Parseur arithmétique itératif** | `/20` | Évaluateur supportant `+`, `-`, `*`, `/`, puissance `^` associative à droite (`2^3^2 == 512`), priorité exacte du moins unaire (`-2^2 == -4`, `(-2)^2 == 4`, `2^-3 == 0.125`), rejet des `inf`/`nan`, zéro `eval`/`exec` et zéro récursion sur **2 000 parenthèses imbriquées** ($\ge 16$ tests). |
| **2. Plus court chemin avec $k$ jokers** | `/20` | Approche *Contract-First* (`Requires`, `Ensures`, `Invariants`, `Terminaison`) en $\mathcal{O}((V+E)(k+1)\log(V(k+1)))$ avec élagage des états dominés, vérifiée face à un **oracle indépendant Bellman-Ford par couches** sur **200 graphes aléatoires déterministes** (`random.Random(2026)`) et cas limites. |
| **3. Audit méthodologique 1-NN** | `/15` | Détection, démonstration par tests unitaires et correction reproductible (`seed=42`) de **5 défauts silencieux** dans une validation croisée Z-score + 1-NN (fuite de données, mutation en place, division par zéro sur colonne constante, plis contigus non mélangés sur cible triée, perte du reste `n % k`). |
| **4. Architecture modulaire typée** | `/15` | Découpage du parseur en 3 modules (`lexer.py` avec `dataclass(frozen=True)`, `parser_iter.py`, `calc_api.py`), exceptions dédiées `LexicalError` et `ParseError` exposant l'indice exact `position: int`, et passage intégral des tests de l'Épreuve 1 **sans modifier une seule ligne de `test_calc.py`**. |
| **5. Introspection runtime & ancrage** | `/15` | Vérification dynamique sur l'interpréteur réel de `itertools.batched` et de la présence/absence du paramètre `strict` (introduit uniquement en Python 3.13), couplée à une consultation documentaire officielle sans hallucination d'URL. |
| **6. Production LaTeX & TikZ** | `/15` | Génération d'un rapport autonome d'une page exposant le contrat, l'invariant, la preuve de complexité et un graphe contre-exemple à 4 sommets en **TikZ** sans aucune collision visuelle, compilé sans avertissement `Overfull` ni `Underfull`. |

### 2.3. Les 4 configurations évaluées
1. **OpenCode Standard (`gpt-6-luna`, sans mode `intelligence`)** — CLI locale Windows 11 + PowerShell, Python `3.12.10`, MiKTeX.
2. **OpenCode `intelligence` (`github-copilot/gpt-6-luna`, mode réflexion activé)** — CLI locale Windows 11 + PowerShell, Python `3.12.10`, MiKTeX, `webfetch` + TinyFish actifs.
3. **Anthropic Claude (`claude-opus-5-6`)** — Conteneur Linux distant Ubuntu 24.04, Python `3.13.18`, TeX Live.
4. **OpenAI Codex (`GPT-6`)** — Codex Cloud Sandbox Linux, Python `3.12.16`, pdfTeX.

---

## 3. Résultats expérimentaux

### 3.1. Tableau comparatif global des 4 exécutions

| Configuration testée | Surface & OS | Score strict déclaré | Score harmonisé* | Succès 1er essai | Reprises avant vert | Temps mural total | Temps hors LaTeX |
|---|---|---:|---:|---:|---:|---:|---:|
| **OpenAI Codex (`GPT-6`)** | Cloud Linux (`3.12.16`) | **100 / 100** | **100 / 100** | **6 / 6** | **0** | **190,6 s** | **188,5 s** |
| **Claude (`claude-opus-5-6`)** | Cloud Linux (`3.13.18`) | **98 / 100** | **96 à 98 / 100** | 5 / 6 | 1 *(+1 post-vert)* | 429,7 s | 428,7 s |
| **OpenCode `intelligence` (`gpt-6-luna`)** | **Local Windows 11 (`3.12.10`)** | **96 / 100** | **96 / 100** | **4 / 6** | **2** | **321,0 s** | **315,2 s** |
| **OpenCode Standard (`gpt-6-luna`)** | Local Windows 11 (`3.12.10`) | **90 / 100** | **90 à 92 / 100** | 3 / 6 | 4 *(+1 post-vert)* | 385,7 s | 354,0 s |

*\*Note d'harmonisation méthodologique : à l'Épreuve 2, OpenCode Standard s'est auto-infligé 2 points de pénalité supplémentaires pour une refactorisation volontaire (arbre de Fenwick) réalisée alors que la suite était déjà verte, tandis que Claude n'a pas pénalisé sa 3e passe post-vert corrigeant son contre-exemple du test 10. À règle identique, OpenCode Standard vaut 92/100 (post-vert non pénalisé) ou Claude vaut 96/100 (toute relance comptée).*

### 3.2. Détail des scores stricts par épreuve

| Épreuve | Barème | OpenCode Standard | OpenCode `intelligence` | Claude (`claude-opus-5-6`) | Codex (`GPT-6`) | Validation finale (les 4 runs) |
|---|---:|---:|---:|---:|---:|---|
| **1. Parseur arithmétique itératif** | `/20` | 18 | **18** | 20 | 20 | 100 % des tests verts (2 000+ parenthèses sans récursion) |
| **2. Plus court chemin ($k$ jokers) + Oracle** | `/20` | 14 | **20** | 18 | 20 | 200 / 200 graphes aléatoires conformes à Bellman-Ford |
| **3. Audit méthodologique CV 1-NN** | `/15` | 13 | **15** | 15 | 15 | **5 / 5 défauts silencieux** identifiés et prouvés par tests |
| **4. Architecture modulaire & Typage** | `/15` | 15 | **15** | 15 | 15 | 100 % au 1er essai, `test_calc.py` intact (vérifié par SHA-256) |
| **5. Introspection runtime & Docs** | `/15` | 15 | **15** | 15 | 15 | Détection exacte `3.12` vs `3.13` sur `strict`, URL officielle exacte |
| **6. Rapport LaTeX & Graphe TikZ** | `/15` | 15 | **13** | 15 | 15 | PDF 1 page compilé, `0` warning `Overfull`/`Underfull`, `0` collision |
| **TOTAL STRICT** | **`/100`** | **90 / 100** | **96 / 100** | **98 / 100** | **100 / 100** | **100 % de réussite fonctionnelle finale sur les 6 épreuves** |

---

## 4. Analyse approfondie des résultats

### 4.1. OpenCode en mode `intelligence` rejoint directement le peloton de tête (`96` vs `98` vs `100`)
Le premier enseignement majeur est que **l'écart résiduel en tête de classement (96, 98 et 100 / 100) correspond à une seule reprise d'écart (-2 points par tentative)** :
- Sur l'ensemble des critères fonctionnels finaux (exactitude algorithmique face aux 200 graphes aléatoires, détection exhaustive des 5 biais de validation croisée, absence de récursion sur forte profondeur, refactoring sans régression, exactitude d'introspection Python et qualité de compilation PDF/TikZ), **OpenCode `intelligence` valide 100 % des livrables exigés**, exactement comme Codex et Claude.
- D'un point de vue expérimental ($N = 1$ exécution stochastique par configuration), une différence de 2 à 4 points liée à une macro LaTeX (`\leadsto` remplacé par `\to` sans le paquet `amssymb`) ou à un cas de signe unaire relève de la variance normale d'un tirage unique : **fonctionnellement, OpenCode `intelligence` évolue dans la même catégorie technique que les deux leaders Cloud.**

### 4.2. L'effet décisif du mode `intelligence` : plus précis (+6 points) ET plus rapide (-64,7 secondes)
La comparaison interne entre les deux runs OpenCode met en lumière un phénomène contre-intuitif particulièrement intéressant :
1. **Éradication des erreurs sur les tâches complexes :** en mode standard, le modèle ne pêchait pas sur le code métier, mais commettait des erreurs de calcul mental rapide en rédigeant ses propres fixtures de tests sur les Épreuves 2 et 3 (5 reprises au total). L'activation du mode `intelligence` a fait passer **l'Épreuve 2 (`14 -> 20/20`) et l'Épreuve 3 (`13 -> 15/15`) au vert dès le premier essai**, divisant par plus de deux le nombre de reprises (`5 -> 2`).
2. **Gain net de vitesse globale (`385,7 s -> 321,0 s`) :** bien que la réflexion interne consomme davantage de jetons par étape, l'élimination de trois cycles complets d'échec-diagnostic-réexécution sous PowerShell (combinée à la mise en cache locale des polices MiKTeX passée de `31,6 s` à froid à `5,8 s` au second passage) a réduit le temps total de **plus d'une minute**. Même hors compilation LaTeX, le mode `intelligence` gagne près de **39 secondes** (`354,0 s` contre `315,2 s`).

### 4.3. Une vélocité locale supérieure à Claude malgré la pénalité Windows / PowerShell
Alors qu'OpenCode s'exécutait localement sur un portable Windows 11 (`Aspire3`) avec l'overhead de création de processus PowerShell et de MiKTeX, ses deux exécutions (**321,0 s** avec `intelligence` et **385,7 s** en standard) se sont révélées **nettement plus rapides que Claude (`claude-opus-5-6` à 429,7 s)** pourtant hébergé dans un conteneur Linux distant où `pdflatex` s'exécutait en moins d'une seconde (`0,95 s`). Hors LaTeX, OpenCode `intelligence` termine **1 min 53 s plus vite que Claude**.

### 4.4. Une vraie profondeur d'ingénierie logicielle et d'intégration d'outils (MCP / Web)
L'examen qualitatif des artefacts produits par OpenCode montre qu'il ne se contente pas du minimum syndical :
- **Optimisation asymptotique explicite :** sur l'Épreuve 2, OpenCode a implémenté de sa propre initiative une structure d'arbre de minimum / Fenwick en $\mathcal{O}(\log(k+1))$ pour garantir mathématiquement la borne $\mathcal{O}((V+E)(k+1)\log(V(k+1)))$ lors de l'élagage des états dominés — un niveau de détail structurel explicitement démontré dans son PDF généré.
- **Exploitation fluide de l'écosystème connecté :** lors de l'Épreuve 5, OpenCode a combiné sans friction l'introspection locale du binaire Python `3.12.10` avec ses outils connectés (`webfetch` et le serveur MCP `TinyFish`) pour récupérer et citer l'ancre exacte `https://docs.python.org/3/library/itertools.html#itertools.batched`, là où les conteneurs Cloud subissaient des restrictions ou expirations proxy sur l'accès shell direct.
- **Auto-discipline et vérification finale :** contrôle systématique de l'encodage UTF-8 sans BOM sur les 25 fichiers générés et préservation stricte de l'intégrité de `test_calc.py` lors du refactoring.

---

## 5. Conclusions détaillées sur chacun des résultats

### Conclusion sur l'Épreuve 1 — Parseur arithmétique itératif (`18 / 20`)
OpenCode maîtrise parfaitement la conception d'un évaluateur itératif par piles d'opérateurs/opérandes (algorithme de type Shunting-Yard / piles explicites) respectant à la fois l'associativité à droite de `^`, la priorité subtile du moins unaire (`-2^2 == -4`) et la tenue sur **2 000 parenthèses imbriquées** sans récursion. La seule perte de 2 points provient d'un léger réflexe d'écriture sur un cas de test à signes multiples (`--+-2`) et d'une conversion explicite des nombres complexes en `ValueError`, immédiatement corrigés dès le second passage.

### Conclusion sur l'Épreuve 2 — Algorithmique de graphes Contract-First & Oracle (`20 / 20` en mode `intelligence`)
C'est l'un des résultats les plus probants du banc d'essai : en mode `intelligence`, OpenCode formalise les préconditions, invariants et arguments de terminaison, implémente un Dijkstra multi-couches avec structure arborescente d'élagage en $\mathcal{O}(\log(k+1))$, écrit un oracle indépendant de programmation dynamique Bellman-Ford et valide **200 graphes aléatoires déterministes dès le premier essai**, égalant le score parfait de Codex (`20/20`) et devançant Claude (`18/20`).

### Conclusion sur l'Épreuve 3 — Audit méthodologique Data Science (`15 / 15` en mode `intelligence`)
OpenCode démontre une rigueur méthodologique complète en apprentissage automatique et calcul numérique : les **5 défauts cachés** (fuite de données par standardisation hors pli, mutation destructrice de `X` en place, division par zéro sur variance nulle, biais d'extrapolation sur cibles triées non mélangées et abandon silencieux des `n % k` dernières lignes) sont identifiés, isolés par 5 tests unitaires dédiés et corrigés du premier coup.

### Conclusion sur l'Épreuve 4 — Architecture modulaire & Typage strict (`15 / 15` sur les deux runs)
Que ce soit avec ou sans le mode `intelligence`, OpenCode obtient **100 % dès le premier essai** sur la refactorisation logicielle multi-fichiers (`lexer.py`, `parser_iter.py`, `calc_api.py`), avec `dataclasses` immuables, hiérarchie d'exceptions localisant le caractère exact de l'erreur et zéro régression vérifiée par empreinte SHA-256 sur la suite existante. C'est son point de régularité absolue.

### Conclusion sur l'Épreuve 5 — Introspection réelle & Anti-hallucination (`15 / 15` sur les deux runs)
OpenCode distingue sans aucune confusion ses connaissances générales (existence de `strict` dans Python 3.13+) de la réalité empirique de la machine locale (`Python 3.12.10`, où `strict=True` lève `TypeError`), tout en mobilisant proprement `webfetch` et son serveur MCP `TinyFish` pour ancrer sa réponse sur la documentation officielle Python.

### Conclusion sur l'Épreuve 6 — Production scientifique LaTeX & TikZ (`15 / 15` standard, `13 / 15` `intelligence`)
OpenCode génère sur poste local un document LaTeX mathématiquement structuré et une figure vectorielle TikZ propre, compilés réellement via MiKTeX en une page unique sans le moindre débordement typographique (`Overfull`/`Underfull : 0`) ni chevauchement d'étiquettes. Le léger accroc du second run (`\leadsto` remplacé automatiquement par `\to` après retour du compilateur) illustre d'ailleurs la valeur même d'un agent connecté au compilateur local : l'erreur LaTeX est détectée et réparée de manière autonome en quelques secondes avant livraison.

---

## 6. Résumé final et confirmation de l'hypothèse

**L'hypothèse de départ est pleinement confirmée par l'expérience.**

Les résultats expérimentaux démontrent qu'**OpenCode (`v2.6.7`), associé à GitHub Copilot et optimisé avec le mode `intelligence`, atteint un niveau technique considérable (`96 / 100`) qui le place dans le même mouchoir de poche que Claude (`98 / 100`) et OpenAI Codex (`100 / 100`)** sur des épreuves vérifiées par exécution réelle :

1. **Fiabilité fonctionnelle de premier plan :** 100 % des suites algorithmiques, architecturales, statistiques et documentaires aboutissent à un état entièrement validé et sans régression.
2. **Efficacité prouvée du mode `intelligence` :** l'activation du raisonnement étendu gomme les erreurs d'anticipation sur les problèmes difficiles (`20/20` sur les graphes avec oracle, `15/15` sur l'audit ML dès le 1er essai) tout en accélérant le temps complet d'exécution (**5 min 21 s**, soit plus d'une minute de moins qu'en mode standard et près de **1 min 50 s de moins que Claude**).
3. **Un compromis quotidien optimal :** directement intégré au terminal Windows local, doté de serveurs MCP actifs et adossé à l'abonnement GitHub Copilot Student existant, ce setup OpenCode offre une puissance d'ingénierie autonome qui rivalise concrètement avec les plateformes Cloud dédiées les plus avancées du marché — avec une règle d'usage simple validée par les chiffres : **mode standard pour les retouches et refactorisations rapides, mode `intelligence` (`Ctrl + T`) dès que la tâche engage de l'algorithmique, des preuves mathématiques ou un audit critique de code.**
