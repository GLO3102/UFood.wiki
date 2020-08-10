# Installer UFood localement

## Installer les dépendances

### Installer Git
Suivre le guide d'installation de Git pour votre poste de travail :
* [Windows](http://www.git-scm.com/book/en/Getting-Started-Installing-Git#Installing-on-Windows)
* [Mac](http://www.git-scm.com/book/en/Getting-Started-Installing-Git#Installing-on-Mac)
* [Linux](http://www.git-scm.com/book/en/Getting-Started-Installing-Git#Installing-on-Linux)

### Télécharger le code source
Créer un dossier sur votre machine pour conserver le code (Ex: `C:\Users\vseguin\GLO3102\UFood`)

Ouvrir un terminal et se déplacer dans ce dossier:
```
cd C:\Users\vseguin\GLO3102\UFood
```
Cloner le répertoire UFood
```
git clone https://github.com/GLO3102/UFood.git
```

### Installer Docker
Suivre le guide d'installation officiel pour votre poste de travail :
* [Windows](https://docs.docker.com/docker-for-windows/install/)
* [Mac](https://docs.docker.com/docker-for-mac/install/)
* [Linux](https://docs.docker.com/engine/install/ubuntu/)

### Installer MongoDB (facultatif)
Suivre le guide d'installation officiel pour votre poste de travail :
* [Windows](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-windows/)
* [Mac](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-os-x/)
* [Linux](http://docs.mongodb.org/manual/administration/install-on-linux/)

Notez que MongoDb n'est pas nécessaire si vous installez Docker.

### Installer Node JS
* Windows : https://nodejs.org/en/download/
* Mac : https://nodejs.org/en/download/
* Ubuntu : https://nodejs.org/en/download/ (pour autre version linux : [Documentation Node Linux](https://github.com/nodejs/node/wiki))
```
sudo apt-get update
sudo apt-get install nodejs
sudo apt-get install npm
```

Vérifier que Node est installé avec la commande:
```
node -v
```
Vérifier que NPM est installé avec la commande:
```
npm -v
```

### Installer les librairies Node
Lancer la commande:
```
npm install
```
## Lancer l'application avec Docker

Exécuter la commande suivante dans un terminal à l'endroit ou vous avez téléchargé le code source:

```
docker-compose up
```

## Lancer l'application manuellement

### Lancer la base de donnée mongo:
Exécuter la commande suivante:

* Windows:
```
C:\Program Files\MongoDB\Server\XX\bin\mongod.exe (assurez-vous d'avoir créé un dossier C:\data\db avant)
```
Mac:
```
mongod
```
Ubuntu:
```
sudo service mongod start
```

### Lancer le serveur

Exécuter la commande suivante:
```
npm start
```

### Vérifier que UFood marche

Ouvrez votre navigateur à `http://localhost:3000/login` et vous devriez voir un interface de login. 