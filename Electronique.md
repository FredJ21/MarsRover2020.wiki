Le rover est équipé de 10 moteurs : 
* 6 moteurs à courant continu avec encodeur
* 4 servos moteurs pour les roues directionnelles

Les moteurs à courant continu sont pilotés par une carte de puissance équipée d'un microprocesseur STM32.
* Cette carte est autonome pour la gestion de la vitesse et pour l'accélération (PID)
* elle alimente les moteurs et gère les impulsions des encodeurs
* elle reçois ses instructions par son bus I2C
* elle est équipée de deux pont en H de type VNH5019 (12A) afin de piloter deux moteurs
* Le rover est donc équipé de 3 cartes afin ce contrôler les 6 moteurs   

Un autre module est chargé de la gestion des deux moteurs pas à pas de la Supercam

L'ensemble est piloté par une Raspberry PI , au centre de l'architecture

### Schéma global - Commande 

<a href="https://raw.githubusercontent.com/FredJ21/MarsRover2020/master/DOC/electro/Schema_Global_cmd.png">
<img src="https://raw.githubusercontent.com/FredJ21/MarsRover2020/master/DOC/electro/Schema_Global_cmd.png"  height="500">
</a>  

***

### Schéma global - Alimentation électrique 

<a href="https://raw.githubusercontent.com/FredJ21/MarsRover2020/master/DOC/electro/Schema_Global_power.png">
<img src="https://raw.githubusercontent.com/FredJ21/MarsRover2020/master/DOC/electro/Schema_Global_power.png"  height="500">
</a>  

***

