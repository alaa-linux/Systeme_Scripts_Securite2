# 🛡️ Système, Scripts et Sécurité

## 📌 Description du projet

Ce projet consiste à explorer l’administration système Linux, le scripting Bash avancé et les bonnes pratiques de sécurité.

Il inclut :

* la manipulation de fichiers et commandes Linux
* l’automatisation de tâches système
* la gestion des processus et ressources
* la sécurisation de scripts
* l’exploitation d’API
* la manipulation de données (CSV avec Python)

👉 Projet réalisé sur environnement Debian en machine virtuelle 

---

## 🎯 Objectifs

* Administrer un système Linux
* Automatiser des tâches avec Bash
* Manipuler des données (CSV, fichiers)
* Sécuriser des scripts
* Interagir avec des API
* Comprendre les processus système

---

## 🧪 Environnement

* OS : Debian (VM)
* Shell : Bash
* Langage : Python
* Outils : awk, tar, gzip, curl, ps

---

## 📂 Manipulation de fichiers et recherche

Création et recherche de fichiers :

```bash
touch mon_texte.txt
echo "Que la force soit avec toi" > mon_texte.txt
```

Recherche avec `find` et `grep` :

```bash
find ~ -name "mon_texte.txt" | xargs grep "force"
```

👉 Permet de localiser les fichiers contenant un mot spécifique

---

## 📦 Compression et décompression

Création d’une archive :

```bash
tar -czf plateforme.tar.gz Plateforme/
```

Extraction :

```bash
tar -xzf plateforme.tar.gz
```

👉 Utilisation de :

* `tar` → archivage
* `gzip` → compression

---

## 🧠 Manipulation de texte (CSV + awk)

### 🔹 Création du CSV avec Python

```python
writer.writerow(["Nom", "Âge", "Ville"])
```

📌 Script : 

---

### 🔹 Extraction avec awk

```bash
awk -F ',' '{print $3}' personnes.csv
```

👉 Extraction de la colonne "Ville"

---

## ⚙️ Gestion des processus

Lister les processus :

```bash
ps aux
```

Tuer un processus :

```bash
kill PID
kill -9 PID
```

👉 Différence :

* `kill` → arrêt normal
* `kill -9` → arrêt forcé

---

## 📊 Surveillance système

```bash
top
htop
free -h
```

👉 Analyse :

* CPU
* RAM
* processus actifs

---

## 🔁 Scripts Bash réalisés

---

### 💾 Sauvegarde automatique

📌 Script : 

```bash
tar -czf backup_$(date +'%Y-%m-%d_%H-%M-%S').tar.gz dossier
```

Fonctionnalités :

* sauvegarde compressée
* nom dynamique avec date
* historique des sauvegardes

---

### 🔄 Mise à jour automatisée

📌 Script : 

```bash
sudo apt update
sudo apt upgrade -y
```

Fonctionnalités :

* menu interactif
* gestion utilisateur
* automatisation

---

### 🌐 Installation environnement web

📌 Script : 

```bash
sudo apt install apache2
sudo apt install phpmyadmin
sudo apt install mysql-server
sudo apt install nodejs npm
sudo apt install git
```

👉 Permet de déployer un environnement web complet

---

### 🌍 API + Logging

📌 Script : 

```bash
curl -s "$API_URL"
```

Fonctionnalités :

* requêtes HTTP
* gestion erreurs HTTP
* journalisation :

```bash
echo "$(date) message" >> log.txt
```

---

## 🔐 Sécurité des scripts

Bonnes pratiques appliquées :

* validation des entrées (`$1`, `$2`)
* gestion des erreurs (`if`, `exit`)
* logs
* limitation des permissions :

```bash
chmod 700 script.sh
```

---

## 🔗 Automatisation avancée

Exécution périodique possible avec :

```bash
crontab -e
```

Exemple :

```bash
0 2 * * * /home/user/backup.sh
```

👉 Sauvegarde automatique tous les jours à 2h

---

## 🧰 Outils utilisés

* Linux (Debian)
* Bash
* Python
* curl
* awk
* tar / gzip

---

## 📈 Compétences développées

* Administration système
* Automatisation
* Scripting Bash
* Sécurité informatique
* Manipulation de données
* DevOps (bases solides)

---

## 📌 Conclusion

Ce projet m’a permis de :

* automatiser des tâches critiques
* sécuriser des scripts
* manipuler des données et API
* comprendre en profondeur Linux

👉 Il constitue une base essentielle pour :

* DevOps
* Cybersécurité
* Administration système

---

## 👨‍💻 Auteur

**Alaa Kaid Ahmed**
