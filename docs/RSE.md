# Analyse des problématiques RSE — Projet StarTracker

Ce document recense les enjeux de **Responsabilité Sociétale et Environnementale (RSE)** liés au projet **StarTracker** (monture motorisée de suivi sidéral à deux axes pour l'astrophotographie longue pose, ENSEA 2026–2027), sur l'ensemble de son cycle de vie : conception, fabrication, utilisation et fin de vie.

---

## 1. Phase de conception et développement (utilisation du PC et du numérique)

Le développement de la monture repose fortement sur des outils informatiques (PC portables de l'équipe, imports de PCB, outils de conception, imprimantes 3D).

### 1.1 Impact de l'utilisation des PC et de l'infrastructure numérique
- **Fabrication et usage des postes de travail (PC)** : l'essentiel de l'empreinte environnementale d'un ordinateur portable provient de sa phase de fabrication (extraction de métaux, semi-conducteurs) plutôt que de sa consommation électrique en usage. Le projet mobilise 4 postes pour :
  - le routage des cartes électroniques sous **KiCad** (`hardware/pcb_driver_alim_jack`, `hardware/pcb_accelerometre`) ;
  - le développement logiciel **Python / Django** et les tests en SSH sur la Raspberry Pi 5 ;
  - la préparation des modèles 3D (CAO / tranchage) et la rédaction documentaire.
- **Stockage et services en ligne** : l'hébergement du dépôt sur **GitHub**, l'utilisation de Google slides pour les présentations, ainsi que le téléchargement de bibliothèques Python (`Django`, `ephem`, `redis`, `rq`) génèrent du trafic réseau et mobilisent des centres de données.
- **Usage de l'IA** : les notes de séance encadrent le recours aux assistants d'IA (*« IA autorisées seulement si on comprend ce qu'elle fait »*). Au-delà de l'aspect pédagogique, les requêtes vers des modèles de grande taille ont un coût énergétique et hydrique (refroidissement des datacenters), il faut les limiter aux tâches pertinentes.

### 1.2 Sobriété de conception et réutilisation de l'existant
- **Approche Open Source (OpenAstroTracker)** : s'appuyer sur une architecture mécanique déjà éprouvée évite de multiplier les cycles d'essais-erreurs matériels.
- **Dimensionnement matériel** : la **Raspberry Pi 5** a été retenue (plutôt qu'une Pi Zero 2 W) pour sa capacité à exécuter Python et Django de manière fluide. De plus, la génération directe des signaux `STEP`/`DIR`/`EN` par les GPIO a permis de supprimer un microcontrôleur intermédiaire initialement envisagé, réduisant ainsi le nombre de composants électroniques embarqués.
- **Absence de dépendance cloud** : l'interface web Django est hébergée localement sur la Raspberry Pi, ce qui évite le recours à un serveur distant permanent.

---

## 2. Approvisionnement, matériaux et fabrication

Le système combine de l'électronique sur mesure, des actionneurs électromécaniques et une structure mécanique hybride (métal + impression 3D).

### 2.1 Électronique et métaux critiques
| Sous-système | Composants principaux | Enjeux environnementaux et sociaux |
| :--- | :--- | :--- |
| **Calculateur** | Raspberry Pi 5 | Circuit intégré complexe (silicium, or, cuivre, étain, tantale). Forte intensité énergétique et extraction minière à la fabrication. |
| **PCB sur mesure** | 2 cartes (`pcb_driver_alim_jack`, `pcb_accelerometre`) |procédés chimiques de gravure, brasure sans plomb. |
| **Régulation & protection** | `TPS566242` (buck 12 V → 5 V), `BU33SD5WG` (LDO 5 V → 3,3 V), `IRF4905`, `SMBJ15CA`, IMU `ASM330LHH` | Multiplication des références CMS ; le choix d'un convertisseur buck à découpage pour le 5 V améliore toutefois le rendement par rapport à une régulation linéaire. |
| **Moteurs & drivers** | 2× NEMA17 `17HM15-0904S`, 2× drivers `TMC2209` v1.2 | Les moteurs pas à pas contiennent du cuivre et des aimants permanents (terres rares), dont l'extraction et le raffinage sont très polluants. |

### 2.2 Structure mécanique et impression 3D
- **Profilés aluminium 2020 et visserie acier** (3× 300 mm, 1× 200 mm, vis M3/M4/M14, T-nuts, roulements `6001` et `6801`) : la production d'aluminium primaire est très énergivore, mais ces pièces standards sont robustes, démontables et réutilisables d'un projet à l'autre.
- **Courroies et poulies GT2** : les courroies s'usent mécaniquement et sont peu recyclables.
- **Impression 3D** (couronnes 400 dents, supports, boîtiers) :
  - génère des déchets plastiques (supports d'impression) et consomme de l'électricité ;
  - le choix du filament influe sur l'impact : le **PLA** est biosourcé mais nécessite un compostage industriel, tandis que le **PETG** ou l'**ABS** sont issus de la pétrochimie (l'ABS émettant par ailleurs des composés organiques volatils lors de l'impression). On favorise donc le PLA.

### 2.3 Réemploi et achats responsables
- Une partie de la visserie et des moteurs est recherchée directement dans le stock existant de l'école (tiroirs de la salle à l'ENSEA), ce qui limite les commandes neuves, les emballages et le transport de marchandises.

---

## 3. Phase d'utilisation (énergie, terrain et environnement)

### 3.1 Consommation électrique et autonomie
- **Alimentation 12 V et pertes de conversion** : le système fonctionne en 12 V (bloc secteur ou alimentation portable sur le terrain via booster USB 5–12 V / batterie). Un appareil photo + téléobjectif de 3 à 4 kg impose un couple constant sur les deux axes.
- **Maintien des moteurs pas à pas** : un moteur pas à pas consomme de l'énergie même à l'arrêt ou à très faible vitesse sidérale tant que le driver est actif. L'utilisation de drivers `TMC2209` et du signal `EN` (désactivation logicielle quand les moteurs ne sont pas requis, prévue dans `software/code/src/motor.py`) permet de limiter l'échauffement et le gaspillage énergétique.
- **Terminal de pilotage (PC ou smartphone)** : l'usage d'un smartphone plutôt que d'un PC portable sur le terrain réduit la consommation énergétique de la station d'observation.
- **Batteries en conditions nocturnes** : si le système est alimenté sur batterie Li-ion en extérieur la nuit, le froid réduit temporairement la capacité utile et accélère l'usage de la batterie.

### 3.2 Impact sur le milieu naturel
- L'astrophotographie s'exerce de préférence dans des zones préservées de la pollution lumineuse. L'utilisation nocturne sur site naturel implique de veiller à l'absence de nuisances (lumières parasites d'écrans ou de LED sur les PCB, dérangement de la faune nocturne, zéro déchet laissé sur place).

---

## 4. Fin de vie, réparabilité et recyclage

### 4.1 Éco-conception et réparabilité
Plusieurs choix techniques du projet favorisent l'allongement de la durée de vie :
- **Démontabilité** : assemblage par visserie standard et T-nuts sur profilés 2020 (aucun collage structurel définitif), permettant le démontage intégral en fin de projet.
- **Modularité électronique** : les drivers `TMC2209` sont des modules distincts, remplaçables individuellement en cas de panne sans jeter l'ensemble du PCB. La Raspberry Pi 5 reste totalement réutilisable pour d'autres projets étudiants.
- **Documentation ouverte** : les schémas KiCad, le code source et les notes techniques sont versionnés sur GitHub, ce qui permet la maintenance ou la reprise du projet par de futures promotions.

### 4.2 Filières de recyclage et de valorisation
En fin de vie, si le concept est abandonné et les composants doivent être recyclés, les éléments sont triés selon leur nature et leur filière de traitement adaptée. Le tableau ci-dessous résume les catégories de déchets et les recommandations de recyclage ou de réemploi.

| Catégorie | Éléments concernés dans StarTracker | Filière adaptée |
| :--- | :--- | :--- |
| **DEEE** (Déchets d'Équipements Électriques et Électroniques) | Raspberry Pi 5, PCB `pcb_driver_alim_jack` et `pcb_accelerometre`, drivers `TMC2209`, moteurs NEMA17, câbles, bloc secteur, PC de développement en fin de vie | Points de collecte DEEE (école, déchèterie, filière type Ecosystem) pour récupération des métaux et dépollution. |
| **Métaux ferreux et non ferreux** | Profilés aluminium 2020, visserie M3/M4/M14, T-nuts, roulements `6001`/`6801` | Réemploi en atelier ENSEA en priorité ; sinon benne métaux / ferraille en déchèterie (l'aluminium se recycle très bien). |
| **Plastiques d'impression 3D** | Couronnes 400 dents, supports, boîtiers inutilisés, chutes de filament | Tri par type de polymère (PLA / PETG) vers une filière de recyclage de filaments si disponible, ou déchèterie selon consignes locales. |
| **Caoutchouc / composites** | Courroies GT2 | Ordures ménagères ou filière dédiée selon le gisement local (faible masse mais non recyclable en filière plastique classique). |
| **Piles et batteries** (si alimentation nomade) | Batteries externes / accumulateurs Li-ion éventuels | Points de collecte spécialisés piles et accumulateurs (Corepile / Screlec) — risque d'incendie en cas d'endommagement. |

---

## 5. Enjeux sociétaux, éthiques, sécurité et organisation

### 5.1 Sécurité matérielle et électrique
- **Protection électrique** : le PCB driver/alimentation intègre une protection contre l'inversion de polarité (PMOS `IRF4905`) et contre les surtensions (diode TVS `SMBJ15CA`), limitant les risques de destruction de la carte, d'échauffement ou de départ de feu en cas de mauvais branchement.
- **Sécurité mécanique** : le support porte une charge de 3 à 4 kg (appareil photo + téléobjectif). Une rupture de pièce imprimée en 3D ou un desserrage de vis présente un risque de chute de matériel coûteux et de blessure (pincement au niveau des poulies/courroies).
- **Risque thermique** : les drivers `TMC2209` et moteurs pas à pas peuvent chauffer lors de longues poses ; une ventilation ou un réglage adapté du courant moteur (`Vref` / configuration) est nécessaire.

### 5.2 Accessibilité et éthique numérique
- **Respect de la vie privée** : le serveur web local sur la Raspberry Pi ne collecte ni ne transmet de données personnelles vers des serveurs tiers.
- **Vie d'équipe (volet social)** : la répartition des pôles (mécanique, électronique, logiciel, gestion) et le suivi transparent dans `docs/management/Journal_de_bord.md` permettent une charge de travail équilibrée et une transmission claire des compétences au sein du groupe.

---

## 6. Plan d'action concret pour réduire l'impact du projet

1. **Limiter le prototypage jetable** : valider systématiquement les cotes en CAO et l'alignement mécanique avant de lancer une impression 3D, et ne pas imprimer les pièces superflues.
2. **Privilégier le réemploi ENSEA** : récupérer visserie, câbles, alimentations et moteurs disponibles à l'atelier avant tout achat neuf, et restituer les sous-ensembles réutilisables (Raspberry Pi 5, profilés 2020, moteurs) en fin d'année.
3. **Optimiser la consommation en fonctionnement** : ajuster le courant des `TMC2209` au strict nécessaire pour le couple demandé, désactiver les moteurs via `EN` hors phase de pointage/suivi, et utiliser un smartphone plutôt qu'un PC portable pour piloter l'interface web sur le terrain.
4. **Allonger la durée de vie des PC de développement** : éviter le renouvellement prématuré, utiliser des environnements légers (connexion SSH sans interface graphique lourde sur la Raspberry Pi) et limiter les calculs ou requêtes IA inutiles.
5. **Documenter la fin de vie** : maintenir à jour la nomenclature (BOM) et les guides de montage/démontage afin que le prototype puisse être réparé, amélioré ou proprement démantelé par les promotions suivantes.
