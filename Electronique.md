## Participants  
* Lelièvre Léo : branchement du système, conception du code Micropython, réalisation du schéma électronique 
* Haulet Nicolas : branchement du système, conception du code Micropython, réalisation du schéma électronique 


## Matériel utilisé
* 2 leds rouges
* 2 leds vertes
* 6 boutons poussoirs 
* 4 résistances 220 ohms
* 1 buzzer 
* 1 RaspBerry PiPico W
* 1 breadboard

## Schéma électronique  
<img width="1079" height="546" alt="Capture d&#39;écran 2026-05-12 164141" src="https://github.com/user-attachments/assets/c435b260-c117-4d83-9bfa-4cb93ced77b9" />  

## Fonctionnement  
C'est un système de quiz qui communique avec un site web. Deux boutons sont utilisés pour prendre la main, et 4 autres boutons pour sélectionnés une réponse A,B,C ou D. Les leds permettent d'avoir un retour visuel sur la personne qui à la main et le buzzer permet de savoir si la réponse est bonne ou mauvaise. Lors de l'appui d'un des boutons, son identifiant est envoyé en JSON vers le site web. Le site web compare le choix enregistré avec la bonne réponse, il renvoie le résultat, et permet un retour audio grâce au buzzer, permettant de savoir sans regarder le site web, si la réponse est bonne ou mauvaise. La communication entre le Pipico et le site web se fait avec MQTT.



