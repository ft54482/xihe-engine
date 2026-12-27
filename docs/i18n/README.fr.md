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
  <a href="https://v.nat6.net"><img src="https://img.shields.io/badge/Official%20Site-v.nat6.net-FF6B00?style=for-the-badge" alt="Site officiel de 9hao Orange / OrangePro (9号橙子) v.nat6.net" /></a>
  <a href="mailto:yuxiang.han@gmail.com"><img src="https://img.shields.io/badge/Business%20%26%20GPU%20Network-yuxiang.han%40gmail.com-10B981?style=for-the-badge" alt="Contact business et réseau GPU yuxiang.han@gmail.com" /></a>
  <a href="../BENCHMARKS.md"><img src="https://img.shields.io/badge/Cold%20Start-4.5%C3%97%20Faster%20(~20s)-2563EB?style=for-the-badge" alt="Démarrage à froid 4.5× plus rapide (~20 s)" /></a>
  <a href="../BENCHMARKS.md"><img src="https://img.shields.io/badge/Host%20RAM--95%25%20to%20-97%25-7C3AED?style=for-the-badge" alt="Mémoire hôte réduite de 95% à 97%" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Engine-Pure%20C%2B%2B20%20%2F%20CUDA-00599C?style=flat-square&logo=cplusplus" alt="C++20 / CUDA pur" />
  <img src="https://img.shields.io/badge/Runtime-Zero%20Python%20%7C%20Zero%20PyTorch%20%7C%20Zero%20JIT-111827?style=flat-square" alt="Zéro Python, zéro PyTorch, zéro JIT" />
  <img src="https://img.shields.io/badge/Codebase-265K%2B%20LOC%20%7C%20Test%20Ratio%201.06%3A1-4F46E5?style=flat-square" alt="265K+ lignes de code et ratio de tests 1.06:1" />
  <img src="https://img.shields.io/badge/Hardware-PRO%206000%20%7C%205090%20%E2%86%92%204090%2F4080%2F3090%2F4060%2F3060%20%2B%20Desktop-76B900?style=flat-square&logo=nvidia" alt="Feuille de route matériel et édition bureau" />
</p>

---

> **Xihe (羲和)** est un **moteur d'inférence de diffusion multimodal natif audio-vidéo, en C++20 / CUDA pur**, développé depuis zéro par **[9hao Orange / OrangePro (9号橙子)](https://v.nat6.net)**.
>
> **Ce dépôt est une vitrine publique des capacités techniques et de la valeur commerciale (le code source du cœur n'est pas publié).** Notre objectif est de montrer clairement aux **plateformes de GPU élastiques, fournisseurs d'API d'IA commerciaux, équipes techniques d'entreprise et studios créatifs** du monde entier comment une percée générationnelle en ingénierie système de bas niveau refond entièrement le **modèle d'économie unitaire, le modèle commercial et la nouvelle courbe de rentabilité** de l'inférence vidéo par IA.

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
| **Sortie 5 s 768P / 2K haute résolution (pleine précision)** | OOM fréquent sur 32 GB | Toutes les résolutions dans `≤ 26.8 GB` | **`~86 s` (768P)** · **`~155 s` (2K)** | Livraison commerciale fiable et haute fidélité |
| **Débit mesuré de l'opérateur natif d'attention creuse** | `~233 TF/s` (BF16 classique) | **`~600 TOP/s`** | **`~609 TOP/s`** | **Zéro débordement de registres · zéro PTX JIT à l'exécution** |

---

## 4. Philosophie de conception et percées issues des premiers principes (vue d'ensemble de l'architecture)

> Pour protéger la propriété intellectuelle cœur et l'avantage concurrentiel de nos partenaires commerciaux, ce dépôt ne publie que des principes de conception de haut niveau et une méthodologie système, sans divulguer le code source d'opérateurs concrets, les recettes de quantification, les seuils d'ordonnancement ni les détails de disposition des poids.

1. **Pile d'exécution bare-metal entièrement sans framework**
   - L'interpréteur Python, les frameworks tensoriels génériques et la surcharge des graphes dynamiques sont écartés. En C++20 / CUDA pur, une boucle native mono-processus couvre l'encodage multimodal, la diffusion conjointe, le décodage causal 3D et le multiplexage audio-vidéo. Tous les opérateurs cœur sont précompilés en code machine natif de l'architecture cible, éliminant la gigue JIT au démarrage à froid et la fragmentation incontrôlable de la VRAM.
2. **Refonte des distributions pour les Tensor Cores bas bit et isolation de précision des voies sensibles**
   - En partant des premiers principes de la distribution des activations et de la plage dynamique numérique, les blocs de calcul très redondants sont reconstruits en bas bit de manière adaptée au matériel, tandis que les sous-systèmes très sensibles qui déterminent la fidélité auditive et la restitution des détails bénéficient d'une isolation et d'une protection strictes en haute précision. Le moteur maîtrise ainsi stablement une inférence multimodale longue séquence de classe 33B dans 32 GB de VRAM, sans sacrifier la qualité visuelle ou sonore à de beaux chiffres.
3. **Calcul creux spatio-temporel sensible à la structure et orchestration du cycle de vie de la VRAM entre étapes**
   - On exploite la corrélation locale spatio-temporelle propre aux longues séquences vidéo, combinée à la mémoire sur puce native et à l'orchestration des flux de données, pour réduire au minimum la pression d'accès mémoire de l'attention. Selon le niveau de VRAM, le moteur alterne automatiquement entre deux modes — « résidence complète en VRAM » et « pipelining zéro-copie par étapes » —, exploitant à fond le débit de la GPU phare de 96 GB tout en sécurisant l'extension vers 32 GB et le matériel à VRAM plus faible.
4. **Routage élastique bimodal par requête, conscient de la trajectoire**
   - Sans réentraînement forcé qui détruirait la distribution d'origine, un seul moteur et les mêmes poids permettent de séparer sans surcoût de commutation le canal pleine précision et le canal accéléré au niveau de la requête. Les commandes VIP à forte valeur restent toujours verrouillées sur la ligne de base exacte, tandis que le trafic courant à forte concurrence libère un **~30%** supplémentaire de débit.
5. **Chargement direct et allègement mémoire pour le stockage cloud et le calcul élastique**
   - On contourne le blocage par défaut de page mono-thread et la rétention de mémoire physique des mappages mémoire classiques sur les systèmes de fichiers réseau cloud. Grâce à un chargement direct parallèle à bande passante contrôlable et à la libération immédiate de la mémoire hôte après téléversement des poids sur la GPU, les deux maux endémiques du Serverless — « démarrage à froid lent » et « mémoire hôte saturée » — sont résolus simultanément.

---

## 5. Vérification massive, optimisation comparative couche par couche et contrôle commercial à quatre niveaux

Nous croyons fermement : **une vitesse qui ne résiste pas à l'inspection visuelle d'un client commercial n'a aucune valeur commerciale.** Derrière chaque bond de performance se trouve un système de vérification d'ingénierie extrêmement exigeant :

- **265,000+ lignes de code C++20 / CUDA développées en propre**, dont plus de **137,000 lignes** de tests automatisés et de vérification de régression (**ratio tests/source jusqu'à `1.06 : 1`**).
- **Comparaison numérique couche par couche + bibliothèque de plus de 70 réfutations empiriques sur silicium réel** : chaque remplacement d'opérateur est validé couche par couche face à des tenseurs de référence haute précision pour vérifier la borne d'erreur. L'équipe a systématiquement réfuté plus de **70** pistes apparemment séduisantes mais nuisibles à la qualité ou contre-productives, et les a archivées définitivement afin de ne jamais introduire de raccourcis médiocres en production.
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

> Écrivez-nous directement à **[yuxiang.han@gmail.com](mailto:yuxiang.han@gmail.com)**, visitez **[https://v.nat6.net](https://v.nat6.net)** ou ouvrez une **[GitHub Issue](../../issues)** dans ce dépôt avec vos besoins de coopération et vos informations GPU/plateforme ; notre équipe ingénierie et business vous répondra dans les plus brefs délais.

---

<p align="center">
  <strong>Xihe (羲和) — Drive the Sun. Weave Light &amp; Time.</strong><br/>
  Powered by <a href="https://v.nat6.net">9hao Orange / OrangePro (9号橙子) · v.nat6.net</a> · Contact: <a href="mailto:yuxiang.han@gmail.com">yuxiang.han@gmail.com</a>
</p>
