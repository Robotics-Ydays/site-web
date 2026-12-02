
### 1. Les capteurs et modules à afficher sur la page « Doc Capteurs »

Vous pouvez organiser votre catalogue de modules en deux catégories : les **modules principaux** (utilisés dans les TP de base) et les **modules bonus / actionneurs**.

  

| **Composant / Module**                               | **Provenance**      | **Rôle dans BrickBot & Niveau pédagogique**                                                                        |
| ---------------------------------------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Capteur Ultrason (HC-SR04)**                       | Déjà dans le kit    | Mesure de distance sans contact (alimenté en 5 V avec pont diviseur sur la broche Echo, branché sur le Port C)     |
| **Suiveur de ligne (TCRT5000)**                      | À acheter (~1 €)    | Détection de ligne / contraste par LED infrarouge et phototransistor (3,3 V)                                       |
| **Capteurs de vitesse à fourche (×2)**               | À acheter (~1 €/pc) | Odométrie et mesure de rotation des roues via fourche optique et comparateur LM393 (3,3 V)                         |
| **Capteur de couleur « fait maison »**               | Kit (LED RGB + LDR) | Éclaire successivement en rouge, vert et bleu avec la LED RGB et mesure la lumière renvoyée via la photorésistance |
| **Photorésistance (LDR)**                            | Déjà dans le kit    | Module de mesure de luminosité ambiante (entrée analogique ADC 3,3 V)                                              |
| **Température & Humidité (DHT11) / Thermistance**    | Déjà dans le kit    | Mesure environnementale (version numérique avec le DHT11 ou analogique avec la thermistance CTN)                   |
| **Boutons poussoirs & Potentiomètre**                | Déjà dans le kit    | Capteurs de contact (numérique) et entrée analogique variable pour les premiers TP                                 |
| **Accéléromètre & Gyroscope (MPU-6050)**             | Déjà dans le kit    | **Module bonus (Avancé)** : centrale inertielle 6 axes sur bus I2C (Ports A ou B)                                  |
| **Servomoteur (SG90), Écran LCD I2C, Buzzers & LED** | Déjà dans le kit    | **Modules de sortie / bonus** : pince motorisée, affichage I2C, signal sonore et lumineux                          |

### 2. Ce qu'il faut préciser sur l'architecture matérielle et logicielle (pour vos cours et la page Code)

Pour que vos cours et exemples de code soient 100 % alignés avec le matériel réel du robot, voici les contraintes techniques validées dans le PDF :

- **Microcontrôleur :** Carte **Freenove ESP32-S3-WROOM** (et non un Arduino classique).
    
- **Langage & Environnement :** Programmation en **C / C++ sous Arduino IDE (support ESP32 v3.x) ou PlatformIO**. _(Attention : le document mentionne explicitement les fonctions de l'API ESP32 3.x comme `ledcAttach()` plutôt que les anciennes fonctions 2.x)_.
    
- **Motorisation :** Châssis 2 roues motrices avec **2 moteurs TT (1:48)** pilotés par un double pont en H **TB6612FNG** (le L293D du kit sert uniquement aux premiers tests sur breadboard).
    
- **Règle importante pour les cours moteurs :** Le module batterie 5 V (puce IP5306) se coupe si la tension chute sous 4,4 V. Vos exemples de code pour les moteurs doivent impérativement inclure une **rampe d'accélération progressive (PWM sur ~300 ms)** et un démarrage décalé des deux moteurs pour éviter un pic de courant.
    
- **Brochage imposé (à documenter dans `docs/brochage.md`) :**
    
    - **Moteurs (TB6612FNG) :** `GPIO5` (PWMA), `GPIO6` (AIN1), `GPIO7` (AIN2), `GPIO15` (PWMB), `GPIO16` (BIN1), `GPIO17` (BIN2), `GPIO18` (STBY)
        
    - **Encodeurs / Capteurs de vitesse :** `GPIO10` et `GPIO11` (roue gauche), `GPIO12` et `GPIO13` (roue droite)
        
    - **Bus I2C (Ports A et B — MPU-6050, LCD) :** `GPIO8` (SDA), `GPIO9` (SCL)
        
    - **Ports capteurs modulaires :** Port C (`GPIO14`, `GPIO21` — ex. Ultrason), Port D analogique (`GPIO2`, `GPIO4`), Port E (`GPIO47`, `GPIO42`)
        
    - **Mesure batterie (`VBAT`) :** `GPIO1`
        

### Ce que vous pouvez faire dès maintenant sur le site

1. Mettre à jour les cartes de la page **Doc Capteurs** (`cours.html`) avec ces **9 modules exacts** (Ultrason HC-SR04, Suiveur TCRT5000, Fourche optique LM393, Capteur couleur LED RGB + LDR, Photorésistance, DHT11, Boutons/Potentiomètre, MPU-6050, Servo SG90/LCD).
    
2. Ajouter un bloc ou une page dédiée au **Brochage officiel de l'ESP32-S3** (en lien avec le fichier `docs/brochage.md` du dépôt) pour que les étudiants sachent sur quelles broches coder chaque port (A à E).