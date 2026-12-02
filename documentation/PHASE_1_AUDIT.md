# ORDER FLOW SNIPER GC — Phase 1 : Audit et préparation

Date de l'audit : 2026-12-02
Statut : **en attente de validation**
Périmètre : PAPER TRADING uniquement (Sim101). Aucun code écrit à ce stade.

---

## 1. Environnement réellement examiné

| Élément | Constat |
|---|---|
| Machine où tourne Claude Code | Conteneur cloud **Linux (Ubuntu 24.04)**, pas ton PC Windows 11 |
| Accès à ton PC Windows | **Aucun** : aucun ordinateur ni dossier partagé n'est connecté à cette session |
| Dépôt Git | `valak74/order-flow-sniper-gc`, vide (un `README.md`), branche `ccr-c1b7ff4e-v0xj6r` |
| Python | 3.13 disponible (dans le conteneur) |
| SQLite | Module `sqlite3` intégré à Python (aucune installation nécessaire) |
| .NET / Mono / compilateur C# | Absents du conteneur |
| NinjaTrader 8 | **Non vérifiable d'ici** (NinjaTrader ne fonctionne que sous Windows) |

### Conséquence directe

Je **ne peux pas** vérifier depuis cette session :
- si NinjaTrader 8 est installé et sa version exacte ;
- si le compte Sim101 existe et sa configuration ;
- ta connexion de données et ce qu'elle fournit (Bid/Ask, DOM, historique tick) ;
- ta licence NinjaTrader (Order Flow+ / Volumetric Bars inclus ou non) ;
- la présence de Python / Visual Studio / .NET sur ton PC.

Ces points ne sont **pas supposés réussis** : ils sont reportés au début de la phase 2.

### Solutions pour que je travaille directement sur ton PC

| Option | Description | Avis |
|---|---|---|
| **A (recommandée)** | Lancer Claude Code directement sur ton PC Windows (application Claude Desktop, onglet Claude Code), dans un dossier `OrderFlowSniperGC` | Je peux exécuter les commandes, compiler, lire les logs NinjaTrader. Le plus simple et le plus fiable. |
| B | Garder cette session cloud et connecter un dossier de ton PC via « Remote Control » (Claude Desktop → Settings → Claude Code → Remote Control) | Fonctionne aussi, mais ajoute une couche réseau. |
| C | Rester dans le cloud : j'écris le code, tu le copies dans NinjaTrader | **Déconseillée** : contraire à ta demande de ne rien faire manuellement. |

---

## 2. NinjaTrader 8 — état vérifié dans la documentation officielle

- Dernière version publiée trouvée : **8.1.8 (21/07/2026)**, correctif **8.1.8.1 (24/07/2026)**.
- **8.1.6** : support de **C# 13** dans l'éditeur NinjaScript. La plateforme reste basée sur **.NET Framework 4.8** (pas .NET moderne) → certaines bibliothèques récentes ne sont pas utilisables dans NinjaTrader.
- **8.1.7** : ajout d'une fenêtre **Calendar** avec événements économiques. *Non vérifié* : il n'est pas confirmé que ce calendrier soit lisible depuis le code NinjaScript. À tester en phase 3.
- **Sim101** : compte de simulation intégré, gratuit, sans limite de durée ; capital, commissions et marge configurables.
- **Sim101 ne peut pas trader sur données historiques** : uniquement en temps réel ou en **Playback (Market Replay)**.

### Contraintes de développement NinjaScript

1. Windows uniquement.
2. Compilation dans NinjaTrader (éditeur NinjaScript) : une erreur dans **n'importe quel** script personnel bloque la compilation de tous les scripts.
3. .NET Framework 4.8 : bibliothèques externes limitées, à ajouter via le dossier `bin\Custom`. J'éviterai toute DLL tierce dans NinjaTrader.
4. Gestion des ordres : NinjaTrader confirme les exécutions de manière asynchrone (`OnOrderUpdate`, `OnExecutionUpdate`, `OnPositionUpdate`). Toute la logique d'état reposera sur ces confirmations, jamais sur une supposition.
5. Les **Volumetric Bars** (Order Flow+) exigent une licence spécifique (voir §4).
6. Le DOM historique n'est **pas** inclus dans l'historique standard ; il n'existe que dans les fichiers **Market Replay** (≈ 90 derniers jours, téléchargement jour par jour).

---

## 3. Besoins en données pour GC

### Spécifications du contrat (CME / COMEX)
| | GC | MGC |
|---|---|---|
| Taille | 100 oz | 10 oz |
| Tick minimum | 0,10 $/oz | 0,10 $/oz |
| Valeur du tick | **10 $** | **1 $** |
| Horaires Globex | Dim.–Ven. 18h00 → 17h00 heure de New York, pause 17h00–18h00 | idem |

Exemple de sizing : capital simulé 50 000 $, risque 0,25 % = 125 $. Un stop de 2,0 $ (20 ticks) coûte 200 $ par GC → **trade GC refusé** ; en MGC : 20 $ par contrat → 6 MGC maximum (avant commissions et slippage, donc probablement 5).
→ Le GC sera souvent trop gros pour 0,25 % de risque. Le MGC sera probablement l'instrument réaliste.

### Données nécessaires par fonction
| Fonction | Donnée requise | Disponible via |
|---|---|---|
| Delta, footprint, imbalances, absorption | Chaque transaction (tick) + Bid/Ask au moment de la transaction | Flux temps réel Niveau 1 ; historique tick du fournisseur |
| DOM | Carnet d'ordres sur plusieurs niveaux | Flux temps réel **Niveau 2** ; Market Replay (historique court) |
| Volume Profile, VWAP | Ticks ou volume par prix | Idem Niveau 1 |
| Backtest ≥ 100 trades / stratégie | Plusieurs mois / années de ticks Bid/Ask | NinjaTrader : ~1 an de tick, 90 j de Replay → **probablement insuffisant** ; fournisseur externe (ex. Databento) |

Point important : dans NinjaTrader, le côté agresseur (acheteur ou vendeur) d'une transaction est **déduit** en comparant le prix au Bid/Ask courant. Ce n'est pas exact à 100 %. Les données CME brutes (ex. Databento) contiennent le côté agresseur officiel. Des différences de delta entre les deux sources sont donc attendues et seront mesurées.

---

## 4. Coûts potentiels (aucun achat effectué)

Tarifs relevés en décembre 2026 sur des sources publiques ; **à revérifier sur le site officiel avant toute décision**.

| Élément | Coût | Indispensable ? |
|---|---|---|
| NinjaTrader Desktop + Sim101 | Gratuit | Oui |
| Données temps réel : essai | **14 jours gratuits** | — |
| Données temps réel après l'essai | Compte NinjaTrader financé, **ou** Sim+ 35 $/mois (**réservé aux résidents US**), ou autre fournisseur (Rithmic, etc.) | **Oui** pour le paper trading en temps réel |
| Données CME non-professionnel via NinjaTrader | Niveau 2 COMEX seul : ~16 $/mois ; pack CME complet Niveau 2 : ~48 $/mois | Oui pour le DOM |
| Order Flow+ (Volumetric Bars) | Inclus licence à vie (~1 499 $) ou compte financé ; sources contradictoires pour les autres cas | **Non** dans l'architecture recommandée (§5) |
| Historique tick long (Databento) | Paiement à l'usage ; 125 $ de crédits gratuits annoncés (à confirmer) | Recommandé pour un backtest sérieux |
| Python, SQLite, dashboard | Gratuit | Oui |

Mode **delayed** (données différées gratuites) : inutilisable pour de l'Order Flow en temps réel.

---

## 5. Architecture technique recommandée

```
┌──────────────────────── PC Windows 11 ────────────────────────┐
│                                                               │
│  NinjaTrader 8 (moteur d'exécution, AUTORITÉ FINALE)          │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │ Stratégie OFS_GC (C# NinjaScript)                       │  │
│  │  • MarketDataGuard : données valides/fraîches, connexion │  │
│  │  • OrderFlowEngine : delta, footprint, imbalances,       │  │
│  │    profil de volume, VWAP, structure (calculs maison)    │  │
│  │  • StrategyA (Sweep+Absorption) / StrategyB (Imbalance+  │  │
│  │    Pullback), indépendantes, activables séparément       │  │
│  │  • SignalScorer (score explicable, barème configurable)  │  │
│  │  • RiskManager (prioritaire, peut tout bloquer)          │  │
│  │  • ExecutionGuard : Sim101 uniquement, instrument        │  │
│  │    autorisé, anti-double ordre, anti-orphelin            │  │
│  │  • Journal local JSONL (secours si Python est arrêté)    │  │
│  └───────────────┬─────────────────────────────────────────┘  │
│                  │ socket TCP local (127.0.0.1), JSON         │
│  ┌───────────────▼─────────────────────────────────────────┐  │
│  │ Service Python                                           │  │
│  │  • Réception des événements → SQLite                     │  │
│  │  • Dashboard web local (127.0.0.1 uniquement)            │  │
│  │  • Commandes STOP / PAUSE → renvoyées à NinjaTrader,     │  │
│  │    qui les applique lui-même                             │  │
│  │  • Statistiques, rapports                                │  │
│  │  • Backtester indépendant (données historiques)          │  │
│  └──────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────┘
```

### Décisions et justifications

1. **Toute la décision et les protections vivent dans NinjaTrader.** Le dashboard ne fait que demander ; NinjaTrader applique. Si Python plante, les protections restent actives et les nouvelles entrées sont bloquées (paramétrable).
2. **Calculs Order Flow faits par notre propre code** à partir des ticks, plutôt que de dépendre uniquement des Volumetric Bars.
   - Raisons : pas de licence Order Flow+ obligatoire ; calculs explicites et reproductibles ; mêmes formules dans le backtester Python.
   - Si tu as la licence, les Volumetric Bars serviront de **contrôle croisé**.
   - *Différence par rapport à ton architecture envisagée → nécessite ta validation.*
3. **Backtester principal en Python**, avec données externes longues, plus **tests de parité** : les mêmes fichiers de ticks de référence passent dans le code C# et le code Python, qui doivent produire les mêmes signaux. Cela limite le risque d'écart entre les deux implémentations. Le Strategy Analyzer / Playback de NinjaTrader servira de vérification finale sur les jours disponibles.
4. **Pas de SQLite directement dans NinjaTrader** (cela exigerait une DLL tierce dans la plateforme). NinjaTrader envoie les événements via un socket local et les écrit aussi dans un fichier de secours ; Python écrit dans SQLite.
5. **Sécurité du compte en plusieurs couches** : nom du compte = `Sim101`, vérification que le compte est de type simulation (propriété exacte de l'API à confirmer en phase 9), constante « PAPER_ONLY » compilée, refus de démarrer sinon.
6. **Fuseaux horaires** : toutes les heures en heure de New York (ID Windows `Eastern Standard Time`, qui gère l'heure d'été/hiver), stockées en UTC dans la base.
7. **Calendrier économique** : aucune source n'est connectée aujourd'hui. Options à étudier : calendrier intégré NinjaTrader 8.1.7 si accessible au code ; fichier des dates officielles (Fed, BLS…) mis à jour manuellement ; API payante. Le système affichera clairement « calendrier non à jour » si la source n'est pas fraîche.
8. **Dépendances Python minimales** (envisagées, à confirmer en phase 2) : `fastapi` + `uvicorn` (dashboard), `pandas` + `numpy` (statistiques). SQLite est déjà inclus dans Python.

### Structure du projet (créée progressivement, pas maintenant)

```
OrderFlowSniperGC/
├── NinjaTrader/        Strategies/, Indicators/, RiskManagement/, Execution/
├── Python/             analytics/, backtesting/, dashboard/, reporting/, bridge/
├── config/             strategies.json, risk.json, sessions.json
├── database/           (SQLite, non versionnée)
├── logs/               (non versionnés)
├── tests/              csharp/, python/, golden_data/ (fichiers de parité)
├── documentation/
└── README.md
```

---

## 6. Problèmes et risques identifiés

1. **Accès au PC Windows** : bloquant pour la phase 2.
2. **Données temps réel** : l'essai gratuit dure 14 jours ; ensuite il faudra une solution payante ou un compte financé. Sim+ n'est pas accessible hors des États-Unis.
3. **Historique** : l'historique gratuit de NinjaTrader est probablement trop court pour obtenir 100 trades par stratégie en intraday 5 minutes avec 3 trades maximum par session.
4. **DOM non backtestable sur longue période** : les critères DOM seront d'abord observés en temps réel et ne seront intégrés au score qu'après validation.
5. **Classification agresseur approximative** dans NinjaTrader (voir §3).
6. **Taille du GC** : 0,25 % de risque rendra la plupart des trades GC impossibles sur un petit capital simulé → MGC probable.
7. **Disponibilité** : le PC doit rester allumé, sans mise en veille, avec NinjaTrader connecté pendant les sessions.
8. **Notions subjectives** (absorption, exhaustion…) : elles devront être traduites en règles mesurables et testées une par une. Aucune garantie de rentabilité.

---

## 7. Actions nécessaires pour la phase 2

1. Choisir comment je travaille sur ton PC (option A recommandée).
2. Ensuite, je vérifierai moi-même : Windows, NinjaTrader et sa version, Sim101, connexion de données, licence, Python.
3. Je t'expliquerai avant toute installation ce que j'installe et pourquoi.
