```markdown
# CyberTrace v1.0
**infoTools.py** est un script Python interactif conçu pour **Termux** (Android) ou tout environnement Linux.  
Il offre un ensemble d'outils pour la collecte d'informations réseau et système, adaptés à la **cybersécurité éthique** et à l'apprentissage.

## ✨ Fonctionnalités

### Outils Réseau
- 📍 **Localiser une IP** (géolocalisation avec Google Maps link)
- 🌐 **Voir votre IP publique**
- 🛰 **Traceroute**
- 📡 **Ping**
- 🔍 **Whois lookup**

### Outils Système & Réseau
- `ifconfig` → Voir IP locale et interfaces réseau
- `netstat` → Connexions réseau actives
- `ss` → Ports ouverts
- `arp -a` → Table ARP (appareils connectés en local)
- `uptime` → Temps depuis le dernier démarrage
- `top` → Utilisation CPU/RAM en temps réel
- `df -h` → Utilisation du stockage
- `du -sh` → Taille d'un dossier
- `whoami` → Utilisateur actuel
- `uname -a` → Infos système

## 📥 Installation

### 1. Cloner le dépôt
```bash
git clone https://github.com/ML/CyberTrace.git

cd CyberTrace
```

### 2. Installer les dépendances
```bash
pkg update && pkg upgrade
pkg install python
pkg install traceroute
pkg install net-tools
pkg install iproute2
pkg install whois
pip install colorama requests
```

### 3. Rendre le script exécutable
```bash
chmod +x CyberTrace.py
```

## ▶️ Utilisation

**Méthode exécutable :**
```bash
./CyberTrace.py
```

**Méthode classique :**
```bash
python CyberTrace.py
```

Naviguez dans le menu et sélectionnez les outils souhaités.
Appuyez sur **Entrée** pour revenir au menu après chaque action.

## 🎯 Exemple d'utilisation
```
[1] Localiser une IP
CIBLE IP > 8.8.8.8
--- Informations Géographiques ---
Query       : 8.8.8.8
Country     : United States
City        : Mountain View
ISP         : Google LLC
Lien Google Maps: https://www.google.com/maps?q=37.4223,-122.085
```

## 🖥️ Compatibilité
- ✅ Termux (Android)
- ✅ Linux (Ubuntu, Debian, Kali, etc.)
- ✅ macOS (partiellement)
- ⚠️ Windows (support limité)

## ⚠️ Avertissement légal

**CyberTrace** est conçu uniquement pour des fins éducatives, d'audit interne, ou de pentest avec autorisation explicite.
L'auteur (ML) n'est pas responsable de toute mauvaise utilisation.

---

## 📊 Roadmap

- [ ] Interface web légère
- [ ] Scan de ports basique
- [ ] Export des résultats en JSON/CSV
- [ ] Mode batch pour script automation
- [ ] Support de plus d'API de géolocalisation

---

**CyberTrace** - *Follow the digital footprints* 🕵️
```

