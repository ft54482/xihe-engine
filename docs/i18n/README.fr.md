<p align="center">
  <img src="../../assets/xihe-banner.jpg" alt="Xihe — Moteur d'inférence audio-vidéo natif C++20/CUDA en bare-metal | 9hao Orange / OrangePro" width="100%" />
</p>

<p align="center">
  <a href="../../README.md">简体中文</a> ·
  <a href="./README.en.md">English</a> ·
  <a href="./README.zh-TW.md">繁體中文</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.ko.md">한국어</a> ·
  <a href="./README.es.md">Español</a> ·
  <a href="./README.de.md">Deutsch</a> ·
  <strong>Français</strong>
</p>

<p align="center">
  <a href="https://v.nat6.net/?lang=fr#showcase"><img src="https://img.shields.io/badge/Live%203--Way%20Showcase-v.nat6.net-B87D23?style=for-the-badge" alt="Live Showcase v.nat6.net" /></a>
  <a href="https://v.nat6.net/studio"><img src="https://img.shields.io/badge/9Hao%20Online%20Workbench-Open%20Studio-161513?style=for-the-badge" alt="9Hao Online Studio" /></a>
  <a href="https://github.com/ft54482/xihe-engine/releases/tag/v1.9.16-showcase"><img src="https://img.shields.io/badge/1080p%20Audio%20MP4-Showcase%20Release-272522?style=for-the-badge" alt="Showcase Release MP4" /></a>
  <a href="mailto:yuxiang.han@gmail.com"><img src="https://img.shields.io/badge/Business%20%26%20GPU%20Network-yuxiang.han%40gmail.com-161513?style=for-the-badge" alt="Email yuxiang.han@gmail.com" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Pure%20C%2B%2B20%20%2F%20CUDA-302K%2B%20LOC-161513?style=flat-square" alt="Pure C++20 CUDA 302K+ LOC" />
  <img src="https://img.shields.io/badge/Runtime-Zero%20Python%20%7C%20Zero%20PyTorch%20%7C%20PTX%3D0-272522?style=flat-square" alt="Zero Python Zero PyTorch PTX=0" />
  <img src="https://img.shields.io/badge/2K%20Super--Res-5.47%C3%97%20(~10s)-B87D23?style=flat-square" alt="2K Super-Res 5.47x" />
  <img src="https://img.shields.io/badge/Single%20RTX%205090-1.54%C3%97%20vs%20TELA-B87D23?style=flat-square" alt="1.54x vs TELA" />
  <img src="https://img.shields.io/badge/Cloud%20Cold%20Start-4.5%C3%97%20(~20s)-272522?style=flat-square" alt="4.5x Cold Start" />
  <img src="https://img.shields.io/badge/Host%20RAM--95%25%20to%20-97%25%20(~1.2%20GB)-161513?style=flat-square" alt="Host RAM" />
  <img src="https://img.shields.io/badge/Test%20Ratio-1.04%20%3A%201%20%7C%2086%20Falsifications-272522?style=flat-square" alt="Test Ratio 1.04:1 | 86 Falsifications" />
</p>

---

> **Xihe (羲和)** — nommé d'après l'aurige solaire du *Shan Hai Jing* (*Classique des monts et des mers*), qui gouverne la lumière et le temps (*Drive the Sun. Weave Light & Time.*) — est un **moteur d'inférence multimodal natif audio-vidéo en C++20 / CUDA bare-metal** réécrit depuis zéro avec une rigoureuse parité couche par couche par **[9hao Orange / OrangePro (9号橙子)](https://v.nat6.net)**.
>
> **Ce qui distingue immédiatement Xihe de tout habillage de framework** :
> - **302,000+ lignes de C++20 / CUDA développées en propre** — dont **154,000+ lignes de suites de tests automatisés et de parité couche par couche** (ratio tests/source `1.04 : 1`, bibliothèque de **86 falsifications empiriques sur silicium réel**) — avec **zéro Python, zéro PyTorch, zéro framework ML open source et zéro JIT à l'exécution** ;
> - **Dernière percée `v1.9.18` en super-résolution 2K (déjà en production intégrale)** : le pipeline natif de super-résolution de pixels 2K, accéléré par exécution implicite sur Tensor Cores, atteint **`5.47×` d'accélération (`~60.85 s → 9.5–11.3 s`, `~50 s` économisées par rendu 2K)** ; une seule RTX 5090 de 32 GB réalise un rendu complet 5s 2K de bout en bout en seulement **`~93 s`** (`64.04 dB / 100% ≤ 1 LSB`, zéro artefact de grille 2K, pic de VRAM seulement `23.75 GB` avec `6 GB` de marge) ;
> - **Percées à l'échelle système** : **démarrage à froid élastique 4.5× plus rapide (`~90 s → ~20 s`)**, **RAM hôte réduite de `95%–97%` (jusqu'à `~1.2 GB`)** et **seuils matériels drastiquement abaissés** (génération conjointe audio-vidéo 15s 768p sur une seule GPU grand public de 32 GB, avec extension vers RTX 4090 / 4080 / 3090 / 4060 / 3060) — débloquant l'**extinction élastique agressive** et la **rentabilité API multi-niveaux** ;
> - **Positionnement marché (To B à commercialisation profonde + API pour développeurs et utilisateurs finaux)** : conçu en priorité pour **les licences commerciales de moteur To B, l'intégration en plateformes élastiques et la personnalisation d'entreprise sur mesure**, tout en servant **développeurs et utilisateurs finaux** avec des API à forte valeur via **[9hao Orange (v.nat6.net)](https://v.nat6.net)** et notre futur écosystème bureau personnel en un clic (*vitrine publique de capacités uniquement — le code source cœur est propriétaire et n'est pas publié ici*).

---

## 🎬 Comparaisons vidéo synchronisées à 3 pistes (RTX 5090 unique)

> Tous les cas ont été exécutés de bout en bout sur le **même NVIDIA RTX 5090 (32 Go, `sm_120`)** avec les mêmes images de référence, `1344×768`, `seed=42` et prompts officiels. Gauche : MiniMax H3 Officiel (2K) · Centre : TELA CLI · Droite : **Moteur Xihe C++20 / CUDA**.
>
> 🔊 **[Comparer l'audio natif à l'aveugle et basculer vers Xihe-Max sur v.nat6.net](https://v.nat6.net/?lang=fr#showcase)** · 📥 **[Télécharger les MP4 1080p avec audio natif (`v1.9.16-showcase`)](https://github.com/ft54482/xihe-engine/releases/tag/v1.9.16-showcase)**

### Cas 01 · Menu UI Jeu & Course (`15,1s · Ref2VA · 1344×768`)

<p align="center">
  <a href="https://v.nat6.net/?lang=fr#showcase"><img src="../../assets/demos/case01_game_ui_3way.webp" alt="Case 01 Official vs TELA vs Xihe" width="100%" /></a>
</p>

- **Xihe `337,2s`** vs TELA `505,6s` (**`1,50×` plus rapide / `-33 %`, 168,4 s gagnées**), `CONFIRM CONFIG` et dissipation de particules préservés, audio `-14,7 LUFS` propre · [▶ MP4 1080p avec audio](https://github.com/ft54482/xihe-engine/releases/download/v1.9.16-showcase/case01_game_ui_3way_official_tela_xihe.mp4)

<details>
<summary>🔍 Voir la grille d'images clés 4 pistes (Officiel / TELA / Xihe-Max / Xihe)</summary>
<p align="center"><img src="../../assets/demos/case01_game_ui_4way_keyframes.jpg" alt="Case 01 4-Way Keyframes" width="100%" /></p>
</details>

### Cas 02 · Clip Trap Détectives (`10,1s · Ref2VA · 1344×768`)

<p align="center">
  <a href="https://v.nat6.net/?lang=fr#showcase"><img src="../../assets/demos/case02_trap_mv_3way.webp" alt="Case 02 Official vs TELA vs Xihe" width="100%" /></a>
</p>

- **Xihe `212,8s`** vs TELA `332,4s` (**`1,56×` plus rapide / `-36 %`**), typographie `BROTHERS` nette, audio broadcast **`-1,0 dBTP` sans écrêtage** (TELA écrête à `0,00 dBTP`) · [▶ MP4 1080p avec audio](https://github.com/ft54482/xihe-engine/releases/download/v1.9.16-showcase/case02_trap_mv_3way_official_tela_xihe.mp4)

<details>
<summary>🔍 Voir la grille d'images clés 4 pistes (Officiel / TELA / Xihe-Max / Xihe)</summary>
<p align="center"><img src="../../assets/demos/case02_trap_mv_4way_keyframes.jpg" alt="Case 02 4-Way Keyframes" width="100%" /></p>
</details>

### Cas 03 · Échange de Magiciens sur Scène (`6,6s · I2VA · 1344×768`)

<p align="center">
  <a href="https://v.nat6.net/?lang=fr#showcase"><img src="../../assets/demos/case03_magicians_3way.webp" alt="Case 03 Official vs TELA vs Xihe" width="100%" /></a>
</p>

- **Xihe `110,4s`** vs TELA `178,4s` (**`1,62×` plus rapide / `-38 %`**), baguettes continues dans la fumée et vainqueur à l'aveugle · [▶ MP4 1080p avec audio](https://github.com/ft54482/xihe-engine/releases/download/v1.9.16-showcase/case03_magicians_3way_official_tela_xihe.mp4)

<details>
<summary>🔍 Voir la grille d'images clés 4 pistes (Officiel / TELA / Xihe-Max / Xihe)</summary>
<p align="center"><img src="../../assets/demos/case03_magicians_4way_keyframes.jpg" alt="Case 03 4-Way Keyframes" width="100%" /></p>
</details>

---

## 📊 Graphiques de performances vérifiées (RTX 5090 & système)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/charts/xihe-speed-overview-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/charts/xihe-speed-overview-light.svg" />
    <img src="../../assets/charts/xihe-speed-overview-light.svg" alt="Xihe vs Xihe-Max vs TELA End-to-End Speed Benchmark" width="100%" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../../assets/charts/xihe-systems-impact-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="../../assets/charts/xihe-systems-impact-light.svg" />
    <img src="../../assets/charts/xihe-systems-impact-light.svg" alt="Xihe Bare-Metal Systems Economics" width="100%" />
  </picture>
</p>

---

## Différence fondamentale : reconstruction bare-metal full-stack de Xihe vs piles d'optimisation courantes

La plupart des solutions d'optimisation de vidéo par IA sur le marché restent **des correctifs de surface posés sur Python + PyTorch / des frameworks de nœuds open source** : scripts de quantification génériques, LoRAs d'échantillonnage rapide ou couches de post-traitement et d'effets. Comme elles ne touchent pas le substrat d'exécution, elles souffrent toujours de **démarrages à froid lents, d'une inflation massive de la RAM hôte, d'une dépendance aux GPU d'entreprise et d'une dégradation de qualité sous compression**.

**Xihe suit une voie système radicalement différente — réécrire toute la pile, des E/S de stockage et des arènes mémoire jusqu'aux bibliothèques de kernels GPU natifs, avec une vérification couche par couche face à des références haute précision :**

| Dimension | Optimisations de surface courantes (scripts de quantification / LoRAs rapides / wrappers de framework) | Reconstruction bare-metal full-stack de Xihe |
|---|---|---|
| **Profondeur architecturale** | Greffons de surface sur Python / PyTorch / frameworks de graphes open source (compression générique, accélérations LoRA, couches d'effets) | **302,000+ lignes de C++20/CUDA développées en propre** (avec bibliothèque native de kernels GPU entièrement réécrite et pipeline de super-résolution), éliminant totalement Python et les frameworks ML tiers |
| **Démarrage élastique et gaspillage au repos** | Démarrages à froid de 90s–180s+ avec arrêts de compilation JIT à l'exécution ; les plateformes n'osent pas éteindre en heures creuses | **Démarrage à froid de `~20 s` (`4.5×` plus rapide) + zéro JIT + démarrage à froid coordonné par cache de pages multi-GPU**, prise en charge en quelques secondes et **extinction élastique agressive** |
| **Matériel et plancher de RAM hôte** | Verrouillé sur des serveurs d'entreprise à grande mémoire (`25–32 GB` de RAM hôte/GPU) et de rares cartes datacenter de 80–96 GB | **RAM hôte réduite de `95%–97%` (`~1.2 GB`)** ; une seule GPU de 32 GB exécute la génération conjointe A/V de 15s et la sortie 2K haute résolution en `~93 s` avec stabilité, avec extension vers **4090/4080/3090/4060/3060** |
| **Fidélité et cohérence** | Les raccourcis LoRA et la compression brute déforment les distributions natives du modèle (aspect plastique, mouvement cassé, dérive audio-vidéo) | **Parité numérique couche par couche + 86 falsifications sur silicium réel + contrôle qualité à veto 4 niveaux** + compatibilité médias sans perte multi-formats (C2PA/MPF/WebP), déterminisme 100% entre nœuds |
| **Plafond du modèle commercial To B** | Des courbes de coûts identiques imposent des guerres des prix à faibles marges | Débloque la **personnalisation commerciale To B**, les **matrices tarifaires API multi-niveaux** et un **réseau mondial d'approvisionnement élastique en GPU oisives** |

---

## 1. Pourquoi le moteur d'inférence détermine la rentabilité du marché de la vidéo par IA

Depuis deux ans, la plupart des plateformes d'API vidéo par IA et des chaînes de génération internes aux entreprises tombent dans le même piège de rentabilité — **« des modèles puissants, mais des coûts de calcul qui ne bouclent pas »** :

1. **Des démarrages à froid lents qui obligent à « garder les GPU allumés »** : les piles d'inférence traditionnelles Python / PyTorch / graphes de nœuds mettent 90–180+ secondes à démarrer et subissent des pics de compilation JIT à l'exécution. Les plateformes n'osent pas éteindre les GPU pendant les creux de commandes, par peur de la latence.
2. **Le gonflement de la mémoire hôte alourdit le coût des serveurs** : le chargement classique des modèles consomme 25–32+ GB de RAM hôte résidente par GPU, imposant des serveurs d'entreprise à forte mémoire.
3. **Le mur de 80–96 GB de VRAM verrouille l'offre dans une seule gamme tarifaire élevée** : la génération conjointe audio-vidéo de longue durée et haute résolution est historiquement liée à des GPU de datacenter rares et coûteux, empêchant les fournisseurs d'API de créer des offres tarifaires à paliers pour les clients sensibles au prix.
4. **Le cercle vicieux « vitesse contre qualité »** : les raccourcis agressifs ou une distillation naïve gonflent les chiffres de vitesse au prix de textures floues, de mouvements cassés et d'un audio désynchronisé — ce qui fait fuir le trafic payant.

**Xihe brise ces quatre murs structurels par une ingénierie système de haut niveau, transformant l'inférence vidéo par IA d'un centre de coûts lourd et toujours allumé en un moteur commercial élastique, à forte marge et couvrant toute la pyramide matérielle.**

---

## 2. Percées commerciales et innovation du modèle d'affaires

```mermaid
flowchart LR
    subgraph OLD["Modèle économique traditionnel Python / PyTorch"]
        O1["Démarrage à froid 90s~180s+<br/>Pics de compilation JIT"] --> O2["Extinction impossible · Veille permanente<br/>Coût de calcul continu en heures creuses"]
        O3["Mémoire hôte élevée + GPU 80~96GB<br/>Seuil d'achat/location très élevé"] --> O4["Offre API unique et chère<br/>Ne couvre pas les clients sensibles au prix"]
    end

    subgraph XIHE["Nouveau modèle économique du moteur natif Xihe"]
        X1["Démarrage à froid ~20s (4.5×)<br/>Zéro JIT · Prise de commande en secondes"] --> X2["Extinction élastique agressive<br/>Arrêt sans frais en heures creuses"]
        X3["Mémoire hôte -95%~-97% (~1.2GB)<br/>Audio-vidéo 15s sur une seule GPU 32GB<br/>Feuille de route : 4090/3090/4080/4060"] --> X4["Matrice tarifaire API à plusieurs niveaux<br/>VIP pleine précision + paliers populaires à forte concurrence"]
    end

    O2 -.->|"Réduction drastique du coût de veille"| X2
    O4 -.->|"Ouverture de tout l'espace tarifaire et de rentabilité"| X4
```

### 1. Démarrage à froid ultra-rapide et ordonnancement élastique
- **Démarrage à froid élastique 4.5× plus rapide** : le temps d'amorçage du modèle multimodal complet sur stockage cloud distribué passe de **~90 s à ~20 s** ; sans compilation à l'exécution ni gigue d'initialisation du framework, le service prend les commandes à pleine vitesse dès le réveil.
- **Nativement adapté aux plateformes de calcul élastique et Serverless GPU** : pour les entreprises dont la base d'inférence repose sur des ressources élastiques, Xihe fait de la montée en charge à la demande et de l'ajout de GPU en quelques secondes sous forte concurrence une pratique courante de production, tout en réduisant fortement le coût des réserves de capacité inactives.

### 2. Extinction élastique agressive : rentable même avec peu de commandes
- **Pousser le coût des heures creuses vers zéro** : parce que le démarrage est rapide et le retour en service fiable, les **politiques d'extinction élastique peuvent être conçues de façon bien plus agressive que dans les architectures traditionnelles**. En période de faible densité de commandes, la nuit ou sur la longue traîne du week-end, le système peut se vider en sécurité puis s'éteindre complètement ; à l'arrivée d'une nouvelle commande, il redémarre en quelques secondes.
- **Donner des moyens aux équipes internes et aux studios de petite et moyenne taille** : les lignes métiers internes et les petites équipes publicité, audiovisuel ou e-commerce n'ont plus besoin d'entretenir des nœuds GPU coûteux allumés 7×24 heures pour obtenir un vrai **« démarrage en quelques secondes à l'usage, extinction sans frais à l'arrêt »**.

### 3. Effondrement des seuils matériels et déploiement progressif : nouveaux produits tarifaires API et modèles de rentabilité
- **Briser la dépendance au « serveur à grande mémoire »** : la mémoire hôte résidente par GPU passe de **25–32 GB à ~1.0–1.2 GB (baisse de 95%–97%)** ; sans hôtes à forte mémoire, les nœuds multi-GPU se déploient à haute densité, ce qui réduit nettement le BOM machine et le coût de location des serveurs cloud.
- **Matrice de déploiement complète avec des exigences VRAM toujours plus basses** :
  - **Schéma en production stable aujourd'hui** : nœud phare **RTX PRO 6000 (96 GB)** entièrement résident en VRAM + nœud principal élastique **RTX 5090 (32 GB)** exécutant de façon stable la génération conjointe audio-vidéo 15 secondes haute résolution sur une seule GPU.
  - **Feuille de route future** : nous lancerons progressivement des formats de déploiement dédiés au matériel à VRAM plus faible, du **RTX 4090 (24 GB)** jusqu'aux **RTX 3090 / RTX 4080 / RTX 4060 / RTX 3060**.
- **Débloquer de nouveaux produits API et modèles de rentabilité** : les fournisseurs d'API ne sont plus enfermés dans une seule ligne de coût élevée et peuvent bâtir des offres tarifaires en trois dimensions autour de **niveau matériel × canal qualité/vitesse** :
  - **Canal phare à ticket élevé** : inférence pleine précision en pas complets, sans compromis, pour les grands comptes exigeant une tolérance zéro sur la qualité, les détails et la cohérence ;
  - **Canal accéléré élastique à forte concurrence** : routage dynamique à la commande sur la même GPU et avec les mêmes poids, sans surcoût de VRAM, avec **~30% de temps en moins**, pour augmenter la marge unitaire du trafic courant ;
  - **Ligne populaire à faible VRAM** : pour la très longue traîne sensible au prix et les essais fréquents, elle ouvre de nouveaux marchés de croissance et des flux de trésorerie grâce à un seuil matériel très bas.

### 4. Réseau mondial de calcul élastique des GPU inutilisés et feuille de route de l'écosystème « Xihe Personal Desktop Edition »
- **Appel ouvert aux GPU inutilisés du monde entier (quelle que soit la taille de la VRAM)** : si vous disposez de capacités GPU inutilisées — nœuds excédentaires de datacenter, stations de travail de studio ou simple carte grand public à faible VRAM —, **vous pouvez demander à connecter vos GPU à notre futur réseau mondial de calcul élastique pour monétiser cette capacité oisive**.
  - Ces **GPU à faible VRAM peuvent également être intégrés dans le cadre de services global de MiniMax H3** pour fournir des services de génération en coopération. Même s'ils se distinguent clairement des cartes phares sur le **niveau tarifaire et la vitesse de génération**, ils permettent de **maximiser la valorisation des ressources GPU existantes dans le monde** et de bâtir un nouvel écosystème de partage de calcul et de bénéfices mutuels.
- **Prochain produit stratégique grand public · Xihe Personal Desktop Edition** :
  - Une application de bureau d'inférence **installable en un clic, sans configuration d'environnement**, destinée aux créateurs individuels, aux passionnés et aux petites équipes ;
  - Elle permet d'exploiter facilement le matériel domestique ou personnel (par exemple les cartes courantes **RTX 4060 / RTX 4080 / RTX 3060 / RTX 3090 / RTX 4090 / RTX 5090**), pour créer en local en toute confidentialité ou se connecter en un clic au réseau mondial de calcul élastique lorsqu'il est inutilisé, formant ainsi la boucle complète **plateforme élastique B2B → réseau mondial de GPU inutilisés → déploiement bureau grand public en un clic**.

---

## 3. Performances de référence vérifiées sur matériel réel

> Toutes les données ci-dessous sont mesurées de bout en bout sur du silicium réel NVIDIA Blackwell de production, avec vérification du déterminisme octet par octet entre nœuds et un contrôle qualité audiovisuel commercial à quatre niveaux. Aucune triche par élagage de laboratoire ni extrapolation synthétique. La méthodologie complète figure dans le [Rapport de benchmarks et système de vérification](../BENCHMARKS.md).

| Indicateur commercial / d'ingénierie | Base traditionnelle / pile PyTorch | Xihe · GPU grand public 32 GB (RTX 5090) | Xihe · GPU station de travail 96 GB (RTX PRO 6000) | Valeur nette de la percée |
|---|---:|---:|---:|---|
| **Démarrage à froid sur stockage cloud distribué** | `~90 s` | **`~20 s`** | Chargement carte unique accéléré **`2.05×`** | **Réveil ultra-rapide `4.5×`**, permet l'extinction élastique agressive |
| **Mémoire physique hôte résidente (`VmRSS`)** | `25–32 GB` | **`~1.2 GB`** (**`−95.2%`**) | **`~0.97 GB`** (**`−97.0%`**) | Fin de la dépendance aux serveurs à grande mémoire |
| **Génération conjointe audio-vidéo 15 s 768P multi-références (pleine précision)** | `~1,962 s` (version dense initiale) / `~670 s` (PyTorch) | **32 GB mono-GPU stable sans OOM** (`460 s` de génération cœur) | **`493.7 s`** de bout en bout complet (`8 min 13 s`) | **`4.26×`** par rapport à la base initiale · **`1.36×`** par rapport à PyTorch |
| **Génération conjointe audio-vidéo 5 s 480P (canal phare pleine précision)** | `~48 s` (initial) | **`37–41 s`** (pas complets, sans saut) | **`31.4 s`** (toutes étapes résidentes en VRAM) | **Reproduction déterministe à 100%** entre centres de données |
| **Génération conjointe audio-vidéo 5 s 480P (canal accéléré élastique à forte concurrence)** | `~39–42 s` (pas complets) | **`~28 s`** (**`27%–31%` plus rapide**) | Isolation en temps réel par commande (VIP toujours en pleine précision) | **Zéro VRAM supplémentaire · zéro poids supplémentaire** |
| **Étape de super-résolution de pixels 2K en 5 s (nouvelle percée `v1.9.18`)** | `~60.85 s` (expansion explicite traditionnelle) | **`9.5–11.3 s`** (rendu 2K 5s complet **`~93 s`**, pic **`23.75 GB`**) | Mise à niveau progressive selon feuille de route | **Accélération SR `5.47×`** (`~50 s` économisées par rendu · `64.04 dB` sans artefact de grille) |
| **Sortie 5 s 768P / 2K haute résolution (pleine précision)** | OOM fréquent sur 32 GB | Toutes les résolutions dans `≤ 26.8 GB` | **`~86 s` (768P)** · **`~155 s` (2K)** | Livraison commerciale fiable et haute fidélité |
| **Débit mesuré des opérateurs natifs Blackwell SM120** | `~233 TF/s` (BF16 classique) | Couche linéaire **`739.5 TOP/s` (`88.2%`)** · attention creuse **`533.8 TOP/s` (au TDP complet de `575 W`)** | **`~609 TOP/s`** | **Zéro débordement de registres · zéro PTX JIT à l'exécution · proche de la limite physique du silicium** |

---

## 4. Architecture profonde et six percées issues des premiers principes (à l'épreuve des secrets commerciaux)

> **Pour les architectes système et les responsables techniques** : afin de protéger la propriété intellectuelle cœur et l'avantage concurrentiel de nos partenaires commerciaux, cette section expose uniquement l'**analyse des goulots d'étranglement physiques, les principes mathématiques premiers et les choix d'architecture système** qui portent le saut générationnel de Xihe, sans divulguer les kernels CUDA internes, les recettes de quantification, les paramètres d'ordonnancement ni la disposition binaire.

```mermaid
flowchart TB
    subgraph CORE["Moteur natif Xihe · Six piliers de premiers principes (302K+ LOC C++20/CUDA pur)"]
        P1["1. Arena déterministe bare-metal<br/>Zéro framework · Zéro PTX JIT · Zéro fragmentation"]
        P2["2. Low-Bit à distribution remodelée + lignes rouges de précision<br/>Équilibrage orthogonal · Isolation des voies sensibles · Bande latérale découplée"]
        P3["3. Kernel creux spatio-temporel guidé par Roofline<br/>Pipeline sur puce · Zéro débordement de registres · ~600 TOP/s"]
        P4["4. Moteur bimodal conscient de la trajectoire<br/>Poids uniques sans surcoût VRAM · Isolation VIP par requête"]
        P5["5. Démarrage à froid direct adapté au stockage<br/>Chargement direct parallèle + récupération immédiate de la RAM hôte"]
        P6["6. Hiérarchie mémoire découplée multi-niveaux<br/>96GB résident → 32GB en pipeline → 24/16/12GB en feuille de route"]
    end

    subgraph BIZ["Trois volants commerciaux composés"]
        B1["Démarrage à froid 4.5× plus rapide (~20s) + extinction élastique agressive<br/>Consommation de GPU oisive quasi nulle"]
        B2["RAM hôte −95% à −97% (~1.2GB)<br/>Élimine les coûteux serveurs à grande mémoire"]
        B3["Tarification API multi-niveaux + réseau mondial de GPU oisifs<br/>VIP phare · Volume élastique à forte marge · Bureau en un clic"]
    end

    P1 & P5 --> B1
    P1 & P5 & P6 --> B2
    P2 & P3 & P4 & P6 --> B3
```

### 1. Exécution déterministe bare-metal : éliminer d'un seul coup les bulles du graphe dynamique, la gigue JIT et l'OOM de fragmentation
- **Le point de douleur caché du secteur** : dans une chaîne multimodale de classe 33B (encodage multimodal → backbone de diffusion conjointe → décodage vidéo causal 3D → décodage audio → suréchantillonnage), les graphes dynamiques Python/PyTorch classiques subissent trois impôts d'efficacité tenaces : des bulles de lancement sur l'hôte dues aux opérations fines, une fragmentation de l'allocateur générique entre les empreintes hétérogènes des étapes (« OOM alors qu'il reste 4–6 GB libres »), et des arrêts imprévisibles de compilation JIT à l'exécution sur les nœuds serverless fraîchement démarrés.
- **Solution issue des premiers principes** : Xihe s'affranchit totalement de Python et des frameworks d'apprentissage profond externes dès la première ligne, en construisant une boucle d'exécution bare-metal mono-processus en C++20 / CUDA pur :
  - **Bail de VRAM déterministe statiquement borné (Deterministic Arena Admission)** : avant l'entrée réelle de la requête en calcul, le pic de VRAM de toute la chaîne est calculé statiquement selon la résolution cible et la longueur en images, avec réutilisation par partitions qui éradique l'OOM de fragmentation au niveau de la structure de données ;
  - **Zéro PTX JIT à l'exécution et zéro débordement de pile** : tous les opérateurs cœur sont précompilés en code machine natif pour la microarchitecture GPU cible, éliminant les micro-à-coups de compilation immédiate lors des démarrages élastiques et le débordement incontrôlable de registres.
- **Résultat démontré** : sur une carte grand public de 32 GB, le pic de VRAM reste stable sous **`≤ 26.8 GB`** et couvre la génération audio-vidéo de 15 secondes en pleine résolution ; sur une carte workstation de 96 GB, la résidence complète des 5 étapes s'active automatiquement, réduisant le trafic PCIe hôte↔GPU par requête à quelques centaines de KB.

### 2. Remodelage de la distribution d'activations et « lignes rouges de précision hétérogène » : briser la malédiction du bas bit par la physique et les mathématiques
- **Le point de douleur caché du secteur** : une quantification bas bit brutale échoue facilement sur les modèles de diffusion multimodaux : surfaces « plastifiées », effondrement des textures haute fréquence, voire saturation et distorsions métalliques sur la piste audio native. Et dans le micro-ajustement de poids pour l'accélération en peu de pas, beaucoup d'équipes fusionnent statiquement l'adaptateur en bas bit dans le backbone bas bit, provoquant un effondrement inexpliqué des détails.
- **Causes physiques et mathématiques** :
  1. Les réseaux conjoints vision-texte-audio de haute dimension présentent des **canaux d'activation à queue lourde et kurtosis extrême (Heavy-Tailed Outlier Kurtosis)** ; une quantification directe laisse quelques amplitudes extrêmes étirer toute la grille de quantification et affamer en bits effectifs tous les autres canaux ;
  2. **Le facteur d'amplification d'erreur entre modalités varie de plusieurs ordres de grandeur** : les formes d'onde audio continues sont extrêmement sensibles au bruit de fond de quantification lors du décodage temporel et ne peuvent partager le même standard de précision que les couches linéaires visuelles très redondantes ;
  3. **Le piège du rapport signal-bruit en micro-ajustement à peu de pas** : lorsque la norme effective du delta d'adaptation est très inférieure au pas de quantification statique bas bit, la fusion statique hors ligne laisse le bruit de quantification noyer systématiquement la direction de mise à jour apprise.
- **Solution issue des premiers principes** : avant l'entrée dans les calculs Tensor Core bas bit, des **transformées orthogonales mathématiques remodelent la distribution d'énergie des activations** pour aplanir les valeurs extrêmes par canal et maximiser l'entropie d'information utile. En parallèle, des **lignes rouges de protection de précision hétérogène** infranchissables sont établies sur toute la chaîne (les sous-systèmes sensibles comme la reconstruction auditive restent strictement isolés en haute précision), et la feuille de route bas pas conserve **une bande latérale haute fidélité de faible rang, découplée du backbone bas bit et exécutée en parallèle**, bloquant à la source la contamination par le bruit de quantification.

### 3. Kernel creux spatio-temporel conçu à rebours du Roofline Blackwell : refuser l'« illusion des FLOPs sur papier »
- **Le point de douleur caché du secteur** : les séquences conjointes audio-vidéo haute résolution de 15 secondes atteignent des dizaines de milliers à des centaines de milliers de tokens, où l'attention dense quadratique bloque immédiatement le débit ; pourtant, beaucoup de méthodes creuses académiques ou open source ne réduisent que les FLOPs théoriques et deviennent *plus lentes* sur un vrai GPU à cause d'accès mémoire irréguliers, de barrières de synchronisation CTA supplémentaires et de débordements de registres locaux.
- **Cause physique** : le plafond réel du silicium moderne est fixé conjointement par la **bande passante de la SRAM sur puce, la résidence dans le fichier de registres et le recouvrement entre accès mémoire asynchrone et calcul Tensor Core**, et non par le nombre théorique de multiplications-accumulations.
- **Solution issue des premiers principes** : taillé à rebours depuis la limite physique du **Roofline NVIDIA Blackwell**, le kernel CUDA natif d'attention creuse de Xihe exploite la corrélation locale spatio-temporelle 3D de la vidéo pour construire une topologie creuse par blocs alignée sur le matériel, en recouvrant quantification, réutilisation statistique par blocs et préchargement asynchrone dans un même pipeline sur puce, avec **zéro débordement de pile en registres locaux (`0 local spill`)** exigé sur chaque kernel de production.
- **Résultat démontré** : le kernel natif d'attention creuse atteint durablement **`~600 TOP/s`** de débit effectif mesuré sur silicium réel (**`>2.5×`** face au BF16 standard), entraînant un gain de **`4.26×`** sur le cœur de génération des charges 15 secondes multi-références par rapport à la base initiale.

### 4. Moteur élastique bimodal par requête, conscient de la trajectoire : « VIP à haut ticket » et « volume à forte marge » sur une seule GPU et un seul jeu de poids
- **Le point de douleur caché du secteur** : les plateformes API sont prises en tenaille. Tout en pleine précision et pas complets laisse des marges trop minces sur le trafic courant ; tout en saut de pas agressif échoue fréquemment sur les mains complexes, les interactions physiques fines ou les clients VIP exigeants. Maintenir deux jeux de modèles ou deux flottes séparées double la VRAM et le stockage et fragmente l'ordonnancement.
- **Cause physique** : la courbure des trajectoires ODE de débruitage / flow matching n'est pas uniforme dans le temps : les débuts de composition sémantique et les transitions de mouvement à haute fréquence portent une courbure très raide qu'on ne peut omettre, tandis que les segments moyens et tardifs présentent une continuité dynamique hautement prévisible.
- **Solution issue des premiers principes** : sous **un même processus, une seule copie résidente des poids, zéro VRAM supplémentaire et zéro stockage supplémentaire**, Xihe construit un **ordonnancement bimodal à isolation stricte par requête** : la voie phare VIP est verrouillée inconditionnellement sur 100% du chemin exact en pas complets (zéro dérive octet par octet même avec des requêtes entrelacées), tandis que le trafic standard à forte concurrence active dynamiquement la réutilisation adaptative consciente de la trajectoire avec repli automatique par garde-fou sur les scènes complexes.
- **Résultat démontré** : **`27%–31%` plus rapide** sur les charges standard élastiques, sans réentraînement et sans VRAM ni stockage supplémentaires, permettant à la même GPU de servir simultanément des commandes commerciales de deux paliers tarifaires.

### 5. Démarrage à froid direct adapté à la topologie de stockage + récupération immédiate de la RAM hôte : percer le « dernier kilomètre » de l'extinction élastique agressive en Serverless
- **Le point de douleur caché du secteur** : charger des modèles de plusieurs dizaines de GB sur des nœuds élastiques cloud via les E/S mappées en mémoire classiques du système d'exploitation provoque des blocages de défauts de page mono-thread avec des démarrages à froid de 90 secondes et plus, tout en épinglant l'intégralité du fichier modèle en mémoire physique hôte (25–32 GB par GPU). L'« activation à la demande et extinction au repos » devient alors économiquement intenable.
- **Cause physique** : les systèmes de fichiers distribués cloud et les périphériques bloc locaux de conteneurs ont des profils de concurrence opposés : les premiers exigent des lectures directes séquentielles par grands blocs à concurrence contrôlée pour saturer la bande passante agrégée, tandis que les seconds s'étranglent sous des flux directs massivement concurrents. De plus, une fois les poids vérifiés et téléversés sur la GPU, les pages physiques conservées en cache hôte n'ont aucune valeur pour l'inférence GPU pure.
- **Solution issue des premiers principes** : **chargeur parallèle direct de poids adapté à la topologie de stockage** et **mécanisme de récupération immédiate de la mémoire hôte après téléversement**, développés en propre. Il choisit automatiquement la meilleure stratégie de lecture directe ou de coopération avec le cache chaud selon le support sous-jacent et la topologie mono/multi-GPU, maintient un plafond de tampon hôte bas et borné, et restitue la mémoire physique hôte dès que les poids sont arrivés en VRAM.
- **Résultat démontré** : le démarrage à froid complet depuis le stockage cloud distribué chute de **`~90 s` à `~20 s` (`4.5×` plus rapide)**, le stockage bloc conteneur mono-carte accélère de **`2.05×`** et la RAM résidente de l'hôte passe de **`25–32 GB` à `~1.0–1.2 GB` (`−95%` ~ `−97%`)** — permettant aux plateformes commerciales d'oser réellement l'extinction élastique agressive sans payer les serveurs à grande mémoire ni les GPU oisives.

### 6. Hiérarchie de VRAM découplée multi-niveaux : socle de « cartes grand public à faible VRAM + réseau mondial de GPU oisives + Xihe Personal Desktop Edition »
- **Le point de douleur caché du secteur** : la grande majorité des optimisations d'inférence hautes performances n'encodent une résidence statique que pour les cartes de datacenter de classe 80 GB ; passées sur des cartes grand public de 24 GB / 16 GB / 12 GB, elles deviennent totalement inopérantes, empêchant l'immense parc mondial de GPU existantes d'alimenter l'offre commerciale de vidéo.
- **Solution issue des premiers principes** : Xihe découple dès l'abstraction supérieure **l'ordonnancement des calculs, la politique de résidence des poids, la zone de travail des activations par requête et le transfert en streaming entre étapes** dans un moteur de hiérarchie de VRAM orchestré dynamiquement selon le palier matériel :
  - **Carte workstation 96 GB** : résidence VRAM de toutes les étapes, débit phare à latence extrêmement faible ;
  - **Carte grand public principale 32 GB (RTX 5090)** : copie zéro par étapes + double tampon asynchrone en streaming, exécutant de façon stable la génération conjointe audio-vidéo 15 secondes pleine résolution ;
  - **Feuille de route de descente graduelle (RTX 4090 → 4080 / 3090 / 4060 / 3060)** : sur le même moteur natif, la résidence hiérarchique et l'ordonnancement en streaming à faible VRAM sont perfectionnés en continu, ouvrant des gammes tarifaires populaires multi-niveaux pour les API et soutenant directement la future **réseau mondial de calcul élastique des GPU oisives** et le **Xihe Personal Desktop Edition en un clic**.

> **Pourquoi cette capacité est-elle difficile à copier ?**
> La véritable défense concurrentielle ne repose jamais sur une astuce open source isolée : elle naît du couplage étroit des six couches d'optimisation transversale (E/S de stockage × RAM hôte × allocation déterministe de VRAM × Low-Bit à distribution remodelée × kernel Roofline natif Blackwell × routage bimodal par trajectoire) sous **302,000+ lignes de code C++20/CUDA pur**, une densité de tests de **`1.04 : 1`** et **86 expérimentations de falsification sur silicium réel**, formant une boucle d'ingénierie fermée.

---

## 5. Vérification massive, optimisation comparative couche par couche et contrôle commercial à quatre niveaux

Nous croyons fermement : **une vitesse qui ne résiste pas à l'inspection visuelle d'un client commercial n'a aucune valeur commerciale.** Derrière chaque bond de performance se trouve un système de vérification d'ingénierie extrêmement exigeant :

- **302,000+ lignes de code C++20 / CUDA développées en propre**, dont plus de **154,000 lignes** de tests automatisés et de vérification de régression (**ratio tests/source jusqu'à `1.04 : 1`**).
- **Comparaison numérique couche par couche + bibliothèque de 86 réfutations empiriques sur silicium réel** : chaque remplacement d'opérateur est validé couche par couche face à des tenseurs de référence haute précision pour vérifier la borne d'erreur. L'équipe a systématiquement réfuté **86** pistes apparemment séduisantes mais nuisibles à la qualité ou contre-productives, et les a archivées définitivement afin de ne jamais introduire de raccourcis médiocres en production (y compris la cartographie sur matériel réel du mur de puissance SM120 à `575 W` et des limites de précision bas bit sans entraînement), tout en avançant la prochaine génération de **préchauffage spectral multi-échelle à grille grossière (pas unique `4.61×`, zéro VRAM supplémentaire, 790 images entièrement revues à l'aveugle)** et les frontières de distillation conjointe.
- **Contrôle qualité commercial à quatre niveaux avec droit de veto** :
  1. **Inspection objective multidimensionnelle** : bloque automatiquement les artefacts périodiques en fréquence, les sauts temporels, l'atténuation de la dernière image, les angles morts de bruit et les anomalies de sonie ou d'écrêtage audio ;
  2. **Revue aveugle multimodale audio-vidéo** : la vidéo originale complète et la piste audio native sont injectées simultanément, avec vérification auditive aveugle sans prompt + évaluation A/B aléatoire scellée, pour éviter strictement les déformations de suivi de prompt et les décalages son-image ;
  3. **Recadrage au pixel natif et visionnage à vitesse réelle** : comparaison des images d'action clés à 1:1 ou en agrandissement multiple, sans se rassurer avec des vignettes à faible cadence ;
  4. **Sécurité matérielle au niveau du silicium et audit à double porte** : zéro débordement mémoire, zéro condition de course de données, zéro débordement de registres, reproductibilité déterministe octet par octet entre nœuds + revue de code adversariale indépendante à double porte.

---

## 6. Licences commerciales, réseau de GPU inutilisés et contact

- **Site officiel (9hao Orange / OrangePro · 9号橙子)** : 👉 **[https://v.nat6.net](https://v.nat6.net)**
- **E-mail direct business et partenariats** : 👉 **[yuxiang.han@gmail.com](mailto:yuxiang.han@gmail.com)**
- **Guide détaillé de coopération commerciale** : 👉 **[Consulter le guide des licences commerciales, de l'intégration API et du réseau mondial de GPU inutilisés](../COMMERCIAL.md)**

Nous accueillons avec plaisir les demandes de partenaires internationaux suivants :
- **Agrégateurs d'API commerciaux / fournisseurs cloud de modèles** : intégration au niveau du moteur, raccordement de capacité de calcul à forte concurrence et co-création de produits API vidéo par IA à tarification multi-niveaux ;
- **Plateformes de calcul élastique / Serverless GPU** : adoption de la base d'inférence native à démarrage ultra-rapide + extinction élastique agressive pour augmenter l'utilisation des GPU et la marge unitaire ;
- **Détenteurs mondiaux de GPU inutilisés / datacenters et studios (quelle que soit la taille de la VRAM)** : demande de raccordement à notre futur **réseau mondial de calcul élastique (y compris participation à niveaux au cadre de services global de MiniMax H3)** pour monétiser la capacité oisive ;
- **Équipes de R&D d'entreprise et utilisateurs en accès anticipé de la future Xihe Personal Desktop Edition** : déploiement privé, conseil pour l'exploitation en un clic du matériel domestique ou de bureau 4060/4080/3060/3090/4090/5090.

> Écrivez-nous directement à **[yuxiang.han@gmail.com](mailto:yuxiang.han@gmail.com)**, visitez **[https://v.nat6.net](https://v.nat6.net)** ou ouvrez une **[GitHub Issue](https://github.com/ft54482/xihe-engine/issues/new/choose)** dans ce dépôt avec vos besoins de coopération et vos informations GPU/plateforme ; notre équipe ingénierie et business vous répondra dans les plus brefs délais.

---

<p align="center">
  <strong>Xihe (羲和) — Drive the Sun. Weave Light &amp; Time.</strong><br/>
  Powered by <a href="https://v.nat6.net">9hao Orange / OrangePro (9号橙子) · v.nat6.net</a> · Contact: <a href="mailto:yuxiang.han@gmail.com">yuxiang.han@gmail.com</a>
</p>
