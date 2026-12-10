# Passerelle IoT Industrielle (Industrial IoT Gateway) — Conception Matérielle

Ce dépôt rassemble les fichiers de conception électronique d'une **passerelle IoT industrielle (IIoT Gateway)** réalisée sous **Altium Designer**. Conçue pour être intégrée au sein d’une armoire électrique sur rail DIN, elle sert d'alternative connectée et économique aux automates programmables (PLC) traditionnels pour la télégestion.

---

## 🔍 Genèse du Projet : Reverse Engineering & Analyse de l'Existant

Ce projet est né d'une démarche de **réingénierie (Reverse Engineering)** à partir d'une première carte électronique défectueuse présente au laboratoire. À l'origine, cette carte d'inspiration était un simple **nœud de collecte de données filaires** qui ne pouvait pas encore être qualifié de passerelle IoT (absence de connectivité sans fil) et souffrait de plusieurs défauts bloquants.

### 1. Démarche de Diagnostic & Défauts Identifiés
Avant même la mise sous tension globale, une inspection visuelle approfondie et des tests de continuité systématiques au multimètre ont révélé trois erreurs critiques de conception matérielle :
*   **Incompatibilité d'empreintes (Footprints) :** Le contrôleur Ethernet (`ENC28J60T`) et le régulateur principal 3,3V n'ont pas pu être soudés en raison d'un décalage physique entre les composants et les empreintes routées sur le PCB.
*   **Erreur de routage RS232 :** Les pistes reliant l'émetteur-récepteur `MAX3232ESE+` au microcontrôleur STM32 étaient croisées, rendant le port inutilisable en l'état.
*   **Absence de circuit de Reset :** Aucun bouton de réinitialisation matérielle n'était prévu, obligeant à couper manuellement l'alimentation générale à chaque blocage logiciel.

### 2. Tests Expérimentaux et Validation des Blocs Sains
En injectant manuellement du 3,3V via le port ST-Link pour contourner l'absence du régulateur, nous avons pu valider les blocs fonctionnels réutilisables :
*   **Étage de puissance (5V) :** Alimentée sous 24V DC, la régulation à découpage (`LM2576S-ADJ`) a été calibrée via son potentiomètre pour délivrer une tension stable de **5,02V** sur la sortie secondaire, confirmant l'absence de risque de surtension.
*   **Bus I2C et Adaptateur de niveau :** À l'aide d'un Arduino Uno configuré en esclave, l'envoi cyclique de trames depuis le STM32 (Maître) a validé la traduction bidirectionnelle **3,3V ↔ 5V** ainsi que l'intégrité des signaux.

### Carte de départ (Base de l'étude)

La photo suivante montre la carte existante assemblé, raccordé à l'alimentation et à l'ordinateur lors des essais fonctionnels :

<p align="center">
  <img width="500" alt="IMG_20260716_144538_109" src="https://github.com/user-attachments/assets/2585f58b-4016-4740-bfcf-59b1a6f277be" />
  <br />
  <sub><b>Carte existant (phase de test)</b></sub>
</p>

La seconde photo présente le circuit imprimé (PCB) nu de cette même carte, que nous avons inspecté en détail pour réaliser le *reverse engineering* et identifier les erreurs d'empreintes et de routage :

<p align="center">
  <img width="400" alt="Carte PCB existante" src="https://github.com/user-attachments/assets/2adf2b26-3ea6-46e0-b0f6-6448d2d67262" />
  <br />
  <sub><b>PCB vierge d'origine utilisé pour l'audit matériel</b></sub>
</p>

---

## 🚀 Reconception & Améliorations Apportées (Forward Engineering)

En s'appuyant sur ces conclusions, la carte a été entièrement reconçue autour d'un microcontrôleur **STM32G071**. Toutes les erreurs initiales ont été corrigées (empreintes, routage RS232, ajout d'un bouton Reset matériel) et trois briques majeures ont été intégrées pour en faire une véritable **Passerelle IoT** :

*   **Connectivité Cellulaire (Module GPRS SIM800L) :** Permet la télégestion sans fil sur sites isolés et l'envoi d'alertes SMS en temps réel vers le Cloud. *(Alimenté par un rail dédié calibré à 4,3V pour encaisser les pics de courant de 2A)*.
*   **Serveur Web Local (Module Ethernet W5500) :** Assure le transfert de données filaire haut débit et permet à un technicien de se connecter en local pour configurer l'armoire.
*   **Stockage Local / Data Logging (Lecteur Carte SD) :** Sauvegarde l'historique des mesures sur bus SPI (*stratégie Store and Forward*) en cas de coupure réseau, avec une alimentation 3,3V isolée pour éviter tout redémarrage du CPU lors des écritures.

### Bus de Terrain Conservés
*   **RS485 (MAX3485) :** Liaison multipoint différentielle immunisée contre les parasites industriels pour interroger les capteurs esclaves.
*   **RS232 (MAX3232) :** Double liaison série point à point (Full-Duplex) corrigée pour les périphériques de proximité.
*   **Bus I2C :** Communication locale avec les cartes d'extension 5V via un adaptateur de niveau à transistors.

---

## 📄 Dossier de Conception (Schématiques)

<p align="center">
  <img width="800" alt="Alimentation" src="https://github.com/user-attachments/assets/fddc7ea0-3016-4b5f-a5b4-9be455106732" />
  <br />
  <sub><b>Schéma de l'étage d'alimentation (24V → 5V / 4.3V / 3.3V & Level Shifter)</b></sub>
</p>

<p align="center">
  <img width="800" alt="Communication" src="https://github.com/user-attachments/assets/d957668d-6895-4f4c-a30f-676292e32c57" />
  <br />
  <sub><b>Schéma du microcontrôleur (STM32G071) et des bus de communication</b></sub>
</p>

---

## 📸 Aperçu 3D de la Nouvelle Carte

<p align="center">
  <img width="500" alt="3D View" src="https://github.com/user-attachments/assets/bdecdfc0-2aac-4b60-9f50-10bc90a95607" />
  <br />
  <sub><b>Rendu 3D du PCB reconçu (2 couches)</b></sub>
</p>

---

## 📂 Organisation du Dépôt

Le projet est structuré selon l'arborescence standard d'Altium Designer :

```text
├── 📂 Internship_2/                  # Dossier racine du projet CAO Altium
│   ├── 📄 Internship_2.PrjPcb        # Fichier de projet principal Altium
│   │
│   ├── 📂 Documents de Conception (Schématiques & Routage)
│   │   ├── 📄 alimentation.SchDoc    # Schématique de l'étage d'alimentation
│   │   ├── 📄 communication.SchDoc   # Schématique de l'étage de communication
│   │   └── 📄 PCB1.PcbDoc            # Fichier de routage de la carte électronique
│   │
│   ├── 📂 Librairies de Composants Dédiées
│   │   ├── 📄 CPUG071.SCHLIB         # Empreintes schématiques
│   │   ├── 📄 Internship_2.SCHLIB    # Librairie locale du projet
│   │   └── 📄 *.LibPkg               # Packages de composants spécifiques (SS34, ZST...)
│   │
│   └── 📂 Project Outputs for Internship_2/ # Génération automatique des livrables usine (Gerbers, BOM...)
│
├── 📄 .gitignore                     # Filtre pour exclure les fichiers de logs et historiques Altium
└── 📄 README.md                      # Documentation complète du projet
```
