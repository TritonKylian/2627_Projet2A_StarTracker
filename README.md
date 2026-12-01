<div align="center">

# StarTracker

**Monture motorisée de suivi d'étoiles pour l'astrophotographie longue pose**

Projet de 2ᵉ année · ENSEA · 2026–2027

![Status](https://img.shields.io/badge/status-en%20développement-orange)
![Raspberry Pi 5](https://img.shields.io/badge/Raspberry%20Pi-5-C51A4A?logo=raspberrypi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)
![KiCad](https://img.shields.io/badge/KiCad-PCB-314CB0?logo=kicad&logoColor=white)

</div>

---

## Le projet

La Terre tourne : en pose longue, les étoiles laissent des traînées. **StarTracker** compense cette rotation en entraînant l'appareil photo à la vitesse sidérale (une rotation en 23 h 56 min 4 s), pour obtenir des étoiles nettes même après plusieurs minutes d'exposition.

- 🎯 **Alignement et GoTo** : on centre un astre connu, puis la monture pointe automatiquement la cible choisie.
- 🌌 **Suivi sidéral** : deux axes (ascension droite / déclinaison) pilotés par des moteurs pas à pas NEMA17 en micro‑pas.
- 🧭 **Retour d'état** : une centrale inertielle mesure l'orientation de la monture.
- 📱 **Interface web** : pilotage depuis un téléphone ou un PC grâce à un serveur Django embarqué sur la Raspberry Pi.

## Architecture

<details>
<summary>Ancien schéma global</summary>

<img width="1299" height="452" alt="Schéma global du système" src="https://github.com/user-attachments/assets/c0a08c1a-c247-4129-955b-413970d35b3d" />

</details>

```mermaid
flowchart LR
    USER["Téléphone / PC<br/>navigateur"]
    JACK["Bloc secteur 12 V<br/>jack 5,5 mm"]

    subgraph PCB1["PCB Driver + Alimentation"]
        PROT["Protection entrée<br/>PMOS anti-inversion + TVS"]
        BUCK["Buck TPS566242<br/>12 V → 5 V"]
        LDO["LDO BU33SD5WG<br/>5 V → 3,3 V"]
        DRA["Driver TMC2209<br/>axe RA"]
        DDEC["Driver TMC2209<br/>axe DEC"]
    end

    PI["Raspberry Pi 5<br/>Django · éphémérides · génération des pas"]

    subgraph PCB2["PCB Accéléromètre"]
        IMU["IMU ASM330LHH<br/>accéléro + gyro"]
    end

    MRA(["Moteur NEMA17<br/>RA"])
    MDEC(["Moteur NEMA17<br/>DEC"])

    %% Alimentation
    JACK ==>|12 V| PROT
    PROT ==>|12 V| BUCK
    PROT ==>|12 V · VMOT| DRA
    PROT ==>|12 V · VMOT| DDEC
    BUCK ==>|5 V · header 40 broches| PI
    BUCK ==>|5 V| LDO
    LDO ==>|3,3 V · VIO| DRA
    LDO ==>|3,3 V · VIO| DDEC
    LDO ==>|3,3 V| IMU

    %% Protocoles
    USER <-.->|Wi-Fi · HTTP| PI
    PI <-.->|I²C · SDA / SCL| IMU

    %% Signaux logiques (GPIO)
    IMU -->|INT1 · interruption| PI
    PI -->|STEP · DIR · EN · MS1/MS2| DRA
    PI -->|STEP · DIR · EN · MS1/MS2| DDEC

    %% Puissance moteur
    DRA ==>|bobines A± / B±| MRA
    DDEC ==>|bobines A± / B±| MDEC

    linkStyle 0,1,2,3,4,5,6,7,8 stroke:#d62728,stroke-width:3px
    linkStyle 9,10 stroke:#9467bd,stroke-width:2px
    linkStyle 11,12,13 stroke:#1f77b4,stroke-width:2px
    linkStyle 14,15 stroke:#ff7f0e,stroke-width:3px
```

| Liaison | Type | Détail |
| :-- | :-- | :-- |
| 🟥 Trait épais rouge | Alimentation | 12 V (moteurs), 5 V (Pi), 3,3 V (logique drivers + IMU) |
| 🟪 Pointillés violets | Protocole | I²C entre la Pi et l'IMU, Wi‑Fi/HTTP vers l'interface web |
| 🟦 Trait bleu | Signal logique (GPIO 3,3 V) | STEP/DIR/EN/MS1/MS2 vers les drivers, INT1 depuis l'IMU |
| 🟧 Trait épais orange | Puissance moteur | Phases des moteurs pas à pas bipolaires |

## Matériel

| Composant | Référence | Rôle |
| :-- | :-- | :-- |
| Calculateur | Raspberry Pi 5 | Calcul des éphémérides, génération des pas, serveur web |
| Moteurs | 2× NEMA17 [17HM15‑0904S](docs/datasheets/17HM15-0904S_datasheet.pdf) (0,9°/pas) | Axes RA et DEC |
| Drivers | 2× BigTreeTech [TMC2209](docs/datasheets/TMC2209_datasheet.pdf) v1.2 | Commande silencieuse en micro‑pas |
| Capteur | ASM330LHH (IMU, I²C) | Mesure de l'orientation |
| Alimentation | Jack 12 V, buck TPS566242 (5 V), LDO BU33SD5WG (3,3 V) | Alimentation des moteurs, de la Pi et de la logique |
| Transmission | Poulies GT2 16T + courroies GT2, couronne 400 dents | Réduction 25:1 |
| Structure | Profilés 2020, roulements 6001 / 6801, pièces imprimées en 3D | Monture |

Liste détaillée : [`mechanic/Monture.md`](mechanic/Monture.md)

## Organisation du dépôt

```
.
├── docs/
│   ├── datasheets/      Fiches techniques des composants
│   ├── management/      Journal de bord, notes de séance
│   └── research/        Recherches et liens utiles
├── hardware/            PCB KiCad (driver + alimentation, accéléromètre)
├── mechanic/            Monture, fichiers d'impression 3D
└── software/
    ├── code/            Code Python de la monture
    └── docs/            Documentation logicielle (Django, SSH, Linux…)
```

## Démarrage rapide

Sur la Raspberry Pi 5 :

```bash
git clone git@github.com:TritonKylian/2627_Projet2A_StarTracker.git
cd 2627_Projet2A_StarTracker/software/code

sudo apt install python3-rpi-lgpio      # accès GPIO sur Pi 5
python3 -m venv .venv --system-site-packages
source .venv/bin/activate
pip install -r requirements.txt

python3 src/main.py
```

> [!NOTE]
> Le programme libère les moteurs : centrez à la main un astre connu, entrez son nom, puis indiquez la cible. La monture la pointe et démarre le suivi sidéral.

Pour la connexion SSH à la Pi, voir [`software/docs/Tuto_SSH.md`](software/docs/Tuto_SSH.md).

## Avancement

- [x] Choix des composants et architecture globale
- [x] Configuration de la Raspberry Pi et accès SSH
- [x] Calcul des éphémérides et logique GoTo / suivi sidéral
- [x] Routage du PCB accéléromètre
- [ ] Routage final du PCB driver + alimentation
- [ ] Fabrication et assemblage de la monture
- [ ] Interface web Django
- [ ] Tests de suivi en conditions réelles

Le suivi séance par séance est tenu dans le [journal de bord](docs/management/Journal_de_bord.md).

## Équipe

| | | | |
|:---:|:---:|:---:|:---:|
| <img src="https://github.com/TritonKylian.png" width="90" /> | <img src="https://github.com/emiliebch.png" width="90" /> | <img src="https://github.com/MateoLensea.png" width="90" /> | <img src="https://github.com/athenais-ensea.png" width="90" /> |
| **Kylian Triton**<br/>[@TritonKylian](https://github.com/TritonKylian) | **Émilie Bouche**<br/>[@emiliebch](https://github.com/emiliebch) | **Matéo Liotta**<br/>[@MateoLensea](https://github.com/MateoLensea) | **Athénaïs Ballard**<br/>[@athenais-ensea](https://github.com/athenais-ensea) |
