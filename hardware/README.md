# Read me hardware

**29/09 :** on décide de partir sur 3 PCB distincts (puis merge dans la suite du projet car plus propre si on a le temps) : il en faut 2 (1 pour chaque moteur) pour gérer l'alim moteur et les drivers, et 1 PCB pour gérer l'accéléromètre.

## 1x Module Accéléromètre (Centrale inertielle / IMU)

- **Rôle :** Capteur de retour d'état. Ce PCB mesure l'inclinaison ou les mouvements de la monture et renvoie ces informations à la Raspberry Pi pour permettre au système d'ajuster sa position et de tracker précisément l'étoile ciblée.

## 1x à 2x Modules d'Alimentation (Convertisseurs DC-DC / Régulateurs)

- **Rôle :** Gestion et distribution de l'énergie. Pour supporter le couple nécessaire au déplacement d'un trépied et d'un appareil photo d'environ 4 kg, les moteurs pas à pas nécessiteront probablement une source de 24 V. Un PCB abaisseur de tension (Buck converter) sera requis pour transformer cette tension en un 5 V stable afin d'alimenter la Raspberry Pi et l'accéléromètre en toute sécurité.

## Chaîne de commande

- Accéléromètre → altitude, longitude → Pi
- Pi → commande moteur → driver

## Alimentation

Alimentation générale : 12 V

| Élément        | Tension   |
| :------------- | :-------- |
| Moteurs        | 24 V      |
| Raspberry Pi   | 5 V / 5 A |
| Accéléromètre  | 3,3 V     |
