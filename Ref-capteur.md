# Références capteurs et composants — RoboLab

Cette fiche sépare le matériel déjà présent dans le kit Freenove, le matériel à prévoir pour le robot et les documentations disponibles.

## 1. Matériel déjà présent dans le kit

Les chemins ci-dessous sont relatifs au dossier `site-web/`. `Frennove_dosier/` est le raccourci utilisé ici pour le dossier du kit. Les exemples Freenove montrent comment utiliser le composant ; ils ne remplacent pas la documentation du robot.

| Composant | Utilisation prévue | Documents et exemples locaux |
|---|---|---|
| Carte Freenove ESP32-S3-WROOM | Microcontrôleur du robot | `Frennove_dosier/Datasheet/ESP32-S3 Pinout.pdf`<br>`Frennove_dosier/Datasheet/ESP32_S3/esp32-s3_datasheet_en.pdf` |
| Capteur ultrason HC-SR04 | Mesure de distance sans contact | `Frennove_dosier/C/Sketches/Sketch_21.1_Ultrasonic_Ranging/Sketch_21.1_Ultrasonic_Ranging.ino`<br>`Frennove_dosier/C/Sketches/Sketch_21.2_Ultrasonic_Ranging/Sketch_21.2_Ultrasonic_Ranging.ino` |
| LED RGB et photorésistance (LDR) | Expériences de couleurs et mesure de lumière réfléchie | `Frennove_dosier/C/Sketches/Sketch_05.1_RandomColorLight/Sketch_05.1_RandomColorLight.ino`<br>`Frennove_dosier/C/Sketches/Sketch_05.2_GradientColorLight/Sketch_05.2_GradientColorLight.ino` |
| Photorésistance (LDR) | Mesure de luminosité ambiante par entrée analogique | `Frennove_dosier/C/Sketches/Sketch_09.1_ADC/Sketch_09.1_ADC.ino` |
| DHT11 et/ou thermistance CTN | Mesure de température et d’humidité (DHT11) ou de température (CTN), selon le composant disponible | `Frennove_dosier/C/Sketches/Sketch_24.1_Temperature_and_Humidity_Sensor/Sketch_24.1_Temperature_and_Humidity_Sensor.ino`<br>`Frennove_dosier/C/Sketches/Sketch_13.1_Thermometer/Sketch_13.1_Thermometer.ino` |
| Boutons poussoirs et potentiomètre | Entrées numériques et analogiques | `Frennove_dosier/C/Sketches/Sketch_02.1_ButtonAndLed/Sketch_02.1_ButtonAndLed.ino`<br>`Frennove_dosier/C/Sketches/Sketch_18.2_Control_Servo_by_Potentiometer/Sketch_18.2_Control_Servo_by_Potentiometer.ino` |
| MPU-6050 | Accéléromètre et gyroscope 6 axes, communication I2C | `Frennove_dosier/Datasheet/MPU-6050 Product Specification.pdf`<br>`Frennove_dosier/Datasheet/MPU-6050 Register Map and Descriptions.pdf`<br>`Frennove_dosier/C/Sketches/Sketch_26.1_Acceleration_Detection/Sketch_26.1_Acceleration_Detection.ino` |
| Servomoteur SG90 | Actionneur pour une pince ou un mécanisme | `Frennove_dosier/C/Sketches/Sketch_18.1_Servo_Sweep/Sketch_18.1_Servo_Sweep.ino` |
| Écran LCD 1602 avec interface I2C | Affichage d’informations | `Frennove_dosier/Datasheet/LCD1602.pdf`<br>`Frennove_dosier/Datasheet/PCF8574_datasheet.pdf`<br>`Frennove_dosier/C/Sketches/Sketch_20.1_Display_the_string_on_LCD1602/Sketch_20.1_Display_the_string_on_LCD1602.ino` |
| Buzzers et LED | Signaux sonores et lumineux | `Frennove_dosier/C/Sketches/Sketch_07.1_Doorbell/Sketch_07.1_Doorbell.ino`<br>`Frennove_dosier/C/Sketches/Sketch_05.1_RandomColorLight/Sketch_05.1_RandomColorLight.ino` |
| Pilote moteur L293D | Premiers essais sur breadboard uniquement ; pas le pilote du robot final | `Frennove_dosier/Datasheet/L293D.pdf`<br>`Frennove_dosier/C/Sketches/Sketch_17.2_Control_Motor_by_L293D/Sketch_17.2_Control_Motor_by_L293D.ino` |

## 2. Matériel à prévoir hors du kit

Les éléments ci-dessous ne figurent pas dans l’inventaire du kit utilisé. Les fiches en ligne documentent le composant indiqué ; pour un module assemblé, vérifier aussi la référence exacte du vendeur.

| Composant | Quantité | Utilisation prévue | Documentation en ligne |
|---|---:|---|---|
| Module suiveur de ligne à capteur TCRT5000 | 1 | Détection de ligne et de contraste | [Fiche technique Vishay du TCRT5000](https://www.vishay.com/docs/83760/tcrt5000.pdf) |
| Capteurs de vitesse à fourche optique avec comparateur LM393 | 2 | Mesure de rotation des roues et odométrie | [Fiche technique du comparateur LM393 — Texas Instruments](https://www.ti.com/lit/ds/symlink/lm393.pdf). La documentation de la carte complète dépendra de sa référence. |
| Pilote moteur TB6612FNG | 1 | Commande des deux moteurs du robot | [Fiche technique Toshiba du TB6612FNG](https://toshiba.semicon-storage.com/info/TB6612FNG_datasheet_en_20141001.pdf?did=10660&prodName=TB6612FNG) |
| Moteurs à courant continu TT, rapport 1:48 | 2 | Motorisation du châssis | Choisir la fiche technique correspondant au modèle acheté. |
| Châssis modulaire à deux roues motrices | 1 | Support mécanique du robot | Choisir la documentation correspondant au modèle retenu. |

> Vérifier l’inventaire réel avant toute commande. Le L293D du kit sert aux essais de base ; le TB6612FNG est le pilote prévu pour le robot final.

> Les exemples Freenove sont des supports d’apprentissage. Leurs broches peuvent différer du brochage prévu pour RoboLab : adapter les GPIO avant de les utiliser sur le robot.

## 3. Architecture matérielle et logicielle

- **Microcontrôleur :** carte Freenove ESP32-S3-WROOM, et non un Arduino classique.
- **Langage et environnement :** C/C++ avec Arduino IDE (support ESP32 3.x) ou PlatformIO. Avec ESP32 3.x, utiliser notamment l’API PWM actuelle (`ledcAttach()`).
- **Motorisation finale :** deux moteurs TT 1:48 pilotés par un TB6612FNG. Le L293D du kit est réservé aux essais sur breadboard.
- **Alimentation :** le module batterie 5 V à puce IP5306 peut se couper si la tension descend sous 4,4 V. Prévoir une rampe d’accélération PWM d’environ 300 ms et démarrer les deux moteurs de façon décalée pour limiter le pic de courant.

### Brochage prévu

| Fonction | Broches ESP32-S3 |
|---|---|
| Moteur gauche — TB6612FNG | `GPIO5` (PWMA), `GPIO6` (AIN1), `GPIO7` (AIN2) |
| Moteur droit — TB6612FNG | `GPIO15` (PWMB), `GPIO16` (BIN1), `GPIO17` (BIN2) |
| Veille du TB6612FNG | `GPIO18` (STBY) |
| Encodeur gauche | `GPIO10` et `GPIO11` |
| Encodeur droit | `GPIO12` et `GPIO13` |
| Bus I2C — ports A et B | `GPIO8` (SDA), `GPIO9` (SCL) |
| Port C — par exemple, ultrason | `GPIO14`, `GPIO21` |
| Port D analogique | `GPIO2`, `GPIO4` |
| Port E | `GPIO47`, `GPIO42` |
| Mesure de la batterie (`VBAT`) | `GPIO1` |

## 4. À intégrer au site et aux cours

- Présenter les modules du kit et distinguer clairement le matériel à prévoir.
- Ajouter une page ou une section dédiée au brochage de l’ESP32-S3 et aux ports A à E.
- Construire les exemples de code autour du matériel réellement installé sur le robot.
