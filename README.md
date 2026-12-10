---
title: "Atelier - Snort"
description: "Installe Snort sur une machine Linux, configure les règles de la communauté et des règles personnalisées, puis vérifie la détection d'attaques lancées depuis une machine attaquante."
show_toc: true
---

## Introduction

La détection d'intrusion consiste en un ensemble de techniques et méthodes utilisées pour détecter des activités suspectes au niveau d'un réseau et/ou d'un équipement.  
Il existe plusieurs catégories de systèmes de détection d'intrusion : les systèmes basant leur analyse sur des signatures, ceux qui détectent les anomalies, ceux qui utilisent la réputation IP.  
Les systèmes qui se basent sur la signature (ports particuliers, mots clés dans les données utiles...) fonctionnent de la même façon que les antivirus. Ils tentent de trouver des traces particulières dans les paquets examinés.  
Les systèmes de la seconde catégorie détectent les anomalies dans les en-têtes des paquets par rapport aux protocoles standards.  
Enfin, ceux qui se basent sur la réputation reconnaissent les menaces en fonction de leur niveau de réputation. Ils collectent et suivent différents attributs de fichier tels que la source, la signature, l'âge et les statistiques d'utilisation des utilisateurs utilisant le fichier. Un moteur de réputation peut également être utilisé.  
**Snort** est un système de détection d'intrusion réseau (***Network Intrusion Detection System***) open source couramment utilisé. Il permet d'analyser les flux de données par rapport à une base de données de signatures, mais aussi de détecter les anomalies.  
Dans cet atelier, tu vas te servir de 2 VM, l'une étant configurée en IDS avec Snort, et l'autre servant de machine **attaquante**.

## 🎯 Objectifs

- ✅ Installer Snort de différentes manières
- ✅ Configurer Snort avec des règles préétablies
- ✅ Mettre en place des règles de surveillance ciblées

---

## ✔️ Étape 1 - Prérequis

Pour pouvoir faire cette ressource, tu as besoin de 2 machines paramétrées comme ceci :

- 1 machine Linux **Snort** :
  - Son rôle est de recevoir les attaques et d'analyser le flux réseau
  - Elle a la configuration réseau `10.10.1.10/24` avec le `mode promiscuité` activé
- 1 machine Linux **BadGuy** :
  - Elle va attaquer la machine **Snort**
  - Elle a l'adresse IP `10.10.1.20/24`

Cette configuration a été choisie pour limiter le nombre de machines à utiliser.  
Si tu fais cet atelier avec des VM et que ta machine hôte le permet, ajoute une VM Linux `GoodGuy` avec la configuration IP `10.10.1.65/24`.  
Les attaques se feront en direction de cette machine, au lieu de la machine **Snort**.
{:.alert-info}

## 🔧 Étape 2 - Installation de Snort

Sur la machine **Snort**, tu vas installer le logiciel Snort.

### Méthode 1 - Avec apt

Sur la machine Snort, exécute la ligne de commande `apt install snort`.  
Indique l'adresse de réseau `10.10.1.0/24` à l'installation de Snort.

En faisant l'installation de Snort par le système **apt**, tu installes une version disponible dans les dépôts Ubuntu, mais ce n'est probablement pas la dernière version à jour.  
La commande `apt-cache policy snort` indique que la version `2.9.15.1` est disponible dans les paquets, or sur le site officiel (info [ici](https://www.snort.org/)) la version 3 est disponible.  
Avec les autres méthodes ci-dessous, tu peux installer la dernière version.
{:.alert-warning}

### Méthode 2 - À partir du site officiel de Snort

**Installation à partir du site officiel snort.org**

Selon ta version, suis le tuto d'installation disponible sur la page d'accueil.

[https://www.snort.org/](https://www.snort.org/)
{:.alert-info}

<details markdown="1">
<summary>Si tu as des messages d'erreurs à l'installation et que tu n'arrives pas à déboguer</summary>

```bash
# Installation bibliothèques supplémentaires
apt-get install build-essential
apt-get install flex bison
apt-get install git libpcap-dev
```

</details>

[Voir la vidéo YouTube](https://www.youtube.com/watch?v=NcNQZm-q29M)

### Méthode 3 - En compilant le code source

**Installation à partir du code source**

Dans cette installation détaillée, tu installes **Snort** à partir du code source.  
Ne fais que la partie **installation**.

[https://kifarunix.com/install-and-configure-snort-3-on-ubuntu/](https://kifarunix.com/install-and-configure-snort-3-on-ubuntu/)
{:.alert-info}

Une fois l'installation terminée, vérifie avec la commande `systemctl status snort` que Snort est en cours d'exécution.  
Dans le résultat de cette commande, tu vois des lignes avec `Preprocessor Object`. Ce sont les **préprocesseurs**. Ce sont des modules d'extension pour arranger ou modifier les paquets de données avant que le moteur de détection n'intervienne. Certains préprocesseurs détectent aussi des anomalies dans les en-têtes des paquets et génèrent alors des alertes.

**Les préprocesseurs dans Snort**

Tu as ici tous les détails sur ces préprocesseurs.

[https://www.oreilly.com/library/view/snort-cookbook/0596007914/ch04.html](https://www.oreilly.com/library/view/snort-cookbook/0596007914/ch04.html)

## 🔧 Étape 3 - Configuration de Snort

Configuration de la carte réseau en mode promiscuité :

```bash
# Avec enp0s8 la carte réseau du réseau interne
ip link set dev enp0s8 promisc on
```

Vérifie avec `ip a` qu'il y a bien `PROMISC` dans la configuration de la carte.  
Désactivation du déchargement d'interface (_Interface Offloading_) pour empêcher Snort de tronquer les gros paquets de plus de 1518 octets :

```bash
# Avec enp0s8 la carte réseau du réseau interne
sudo ethtool -K enp0s8 gro off lro off
```

Vérification (tout doit être à `off`) avec la commande `ethtool -k enp0s8 | grep receive-offload`.

Ces changements sont temporaires et ne sont valables que pendant cette session. Après un reboot, ils reviendront à leur état d'origine.
{:.alert-warning}

Pour les rendre permanents, exécute la commande suivante (en root). Attention à bien changer le nom de l'interface réseau si ce n'est pas `enp0s8` :

```bash
cat > /etc/systemd/system/snort3-nic.service << 'EOL'
[Unit]
Description=Set Snort 3 NIC in promiscuous mode and Disable GRO, LRO on boot
After=network.target

[Service]
Type=oneshot
ExecStart=/usr/sbin/ip link set dev enp0s8 promisc on
ExecStart=/usr/sbin/ethtool -K enp0s8 gro off lro off
TimeoutStartSec=0
RemainAfterExit=yes

[Install]
WantedBy=default.target
EOL
```

Recharge les paramètres de configuration de **systemd** avec `sudo systemctl daemon-reload`.  
Démarre et active le service au boot avec `sudo systemctl enable --now snort3-nic.service`.

## 🔧 Étape 4 - Mise en place de règles

### Début de configuration

Il existe 3 types de règles :

- Les règles de la communauté
- Les règles enregistrées
- Les règles réservées aux abonnés

Ici, tu vas utiliser **les règles de la communauté**.

Le fichier de configuration est `/usr/local/etc/snort/snort_defaults.lua`.  
Crée le répertoire `rules` des règles dans `/usr/local/etc/`.  
Exécute les commandes ci-dessous pour télécharger les règles et décompresser le fichier dans le dossier des règles (qui est `/usr/local/etc/rules/`) :

```bash
cd /usr/local/etc/rules/
sudo wget https://www.snort.org/downloads/community/snort3-community-rules.tar.gz
sudo tar xzf snort3-community-rules.tar.gz
```

Vérifie qu'il y a bien un fichier `snort3-community.rules` dans `/usr/local/etc/rules/snort3-community-rules/`.

### Règles de base

Édite le fichier `/usr/local/etc/snort/snort.lua`.  
Modifie la variable `HOME_NET` avec l'adresse IP de la machine Snort (au lieu de `any`).  
N'oublie pas le CIDR !  
Modifie la variable `EXTERNAL_NET` avec la valeur `'!$HOME_NET'` (au lieu de `any`).

Cette configuration de variables sert à protéger le réseau contre les attaques.  
Ici on met une adresse IP pour `HOME_NET`, mais cela peut être un sous-réseau.  
`EXTERNAL_NET` prend ici toutes les valeurs autres que celles de `HOME_NET`.

Dans la partie `ips = { ...`, remplace `variables = default_variables` par :

```bash
variables = default_variables,
rules = [[ 
    include $RULE_PATH/snort3-community-rules/snort3-community.rules
    ]]
```

Ceci permet d'ajouter les règles de la communauté comme règles par défaut.

Sauvegarde et quitte le fichier.

### Règles personnalisées

Crée un fichier de règles personnalisées `/usr/local/etc/rules/local.rules`.  
Dans ce fichier, ajoute des règles personnalisées, par exemple :

```bash
alert icmp any any -> $HOME_NET any (msg:"ICMP Ping detected"; sid:1000001; rev:1;)
alert tcp any any -> $HOME_NET 22 (msg:"SSH connection attempt"; sid:1000002; rev:1;)
```

Sauvegarde et ferme le fichier.  
Édite le fichier de configuration principal `/usr/local/etc/snort/snort.lua` pour ajouter le chemin de ce fichier de règles personnalisées :

```bash
rules = [[ 
    include $RULE_PATH/snort3-community-rules/snort3-community.rules
    include $RULE_PATH/local.rules
    ]]
```

Redémarre Snort pour appliquer les nouvelles règles.

## 🔧 Étape 5 - Utilisation de la VM attaquante

### Simulation d'attaques

Lance des attaques depuis la machine **BadGuy** vers la machine **Snort** (ou **GoodGuy** si tu utilises 3 machines) pour vérifier la détection :

- Fais un test de ping vers la machine cible
- Fais une tentative de connexion SSH vers la machine cible

### Vérification des alertes

Sur la machine **Snort**, tu dois avoir les alertes générées par les attaques.  
Vérifie le contenu du fichier `/var/log/snort/alert`.

Cet atelier est réussi si tu as bien la détection des attaques sur la machine Snort.
