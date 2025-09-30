# 🔍 Network Scanner - Scanner Réseau Local

[![Python Version](https://img.shields.io/badge/python-3.7%2B-blue)](https://www.python.org/downloads/)
[![Nmap Required](https://img.shields.io/badge/requires-nmap-orange)](https://nmap.org/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Security](https://img.shields.io/badge/security-non--intrusive-brightgreen)](https://nmap.org/book/legal-issues.html)
[![Author](https://img.shields.io/badge/author-Said%20ZAIER-purple)](https://github.com/saidzaier)

Un outil Python moderne pour scanner et analyser votre réseau local, basé sur Nmap avec une interface utilisateur améliorée et des fonctionnalités avancées.

**Auteur :** Said ZAIER  
**Version :** 2.0  
**Date :** 2024  

---

## 📋 Table des matières

- [À propos](#-à-propos)
- [Concepts Réseau](#-concepts-réseau)
- [Installation](#-installation)
- [Utilisation](#-utilisation)
- [Fonctionnalités](#-fonctionnalités)
- [Exemples](#-exemples)
- [Architecture](#-architecture)
- [Sécurité et Éthique](#-sécurité-et-éthique)
- [Troubleshooting](#-troubleshooting)
- [Contribution](#-contribution)
- [Auteur](#-auteur)
- [Licence](#-licence)

## 📖 À propos

Ce projet a été développé par **Said ZAIER** dans le but de fournir un outil de diagnostic réseau simple, efficace et pédagogique. L'objectif est de permettre aux administrateurs système, aux étudiants en informatique et aux passionnés de réseaux de mieux comprendre et analyser leur infrastructure réseau locale.

### Objectifs du projet

- ✅ Simplifier l'utilisation de Nmap via une interface Python moderne
- ✅ Fournir une documentation pédagogique sur les concepts réseau
- ✅ Offrir un outil sûr et non-intrusif pour l'analyse réseau
- ✅ Créer un code modulaire et facilement extensible

## 🌐 Concepts Réseau

### Qu'est-ce qu'un scan réseau ?

Un **scan réseau** est une technique d'exploration qui permet d'identifier les appareils actifs sur un réseau et les services qu'ils exposent. C'est comme faire l'inventaire de tous les appareils connectés à votre réseau WiFi ou Ethernet.

### Concepts clés expliqués

#### 1. **Adresse IP** 
```
192.168.1.42
```
- Identifiant unique d'un appareil sur le réseau
- Comparable à une adresse postale pour les ordinateurs
- Format IPv4 : 4 nombres de 0 à 255 séparés par des points

#### 2. **Notation CIDR** 
```
192.168.1.0/24
```
- **CIDR** (Classless Inter-Domain Routing) définit une plage d'adresses
- `/24` signifie que les 24 premiers bits sont fixes
- `192.168.1.0/24` = toutes les adresses de `192.168.1.0` à `192.168.1.255` (256 adresses)
- Autres notations courantes :
  - `/32` = une seule adresse
  - `/24` = 256 adresses (réseau domestique typique)
  - `/16` = 65,536 adresses (réseau d'entreprise)
  - `/8` = 16,777,216 adresses (très grand réseau)

#### 3. **Ports TCP/UDP**
```
Port 80 (HTTP) → Site web
Port 22 (SSH) → Accès terminal sécurisé
Port 443 (HTTPS) → Site web sécurisé
```
- Les **ports** sont comme des portes numérotées sur chaque appareil
- Chaque service écoute sur un port spécifique
- Plage : 0-65535
  - **Ports bien connus** : 0-1023 (services standards)
  - **Ports enregistrés** : 1024-49151
  - **Ports dynamiques** : 49152-65535

#### 4. **Types de scans**

| Type | Description | Avantages | Inconvénients |
|------|-------------|-----------|---------------|
| **TCP Connect** (`-sT`) | Connexion TCP complète | Ne nécessite pas root | Plus lent, plus détectable |
| **SYN Scan** (`-sS`) | Demi-connexion TCP | Rapide, discret | Nécessite root |
| **UDP Scan** (`-sU`) | Scan des ports UDP | Trouve services UDP | Très lent |
| **Ping Scan** (`-sn`) | Détection d'hôtes seulement | Très rapide | Pas d'info sur les ports |

#### 5. **TCP Three-Way Handshake**
```
Client → Serveur : SYN (Synchronize)
Serveur → Client : SYN-ACK (Synchronize-Acknowledge)  
Client → Serveur : ACK (Acknowledge)
```
Notre scanner utilise le **TCP Connect scan** qui effectue cette poignée de main complète.

## ⚙️ Installation

### Prérequis

1. **Python 3.7+**
   ```bash
   python --version  # Vérifier la version
   ```

2. **Nmap** (Network Mapper)
   
   **Linux (Ubuntu/Debian):**
   ```bash
   sudo apt update
   sudo apt install nmap
   ```
   
   **macOS:**
   ```bash
   brew install nmap
   ```
   
   **Windows:**
   - Télécharger depuis [nmap.org](https://nmap.org/download.html)
   - Ou via Chocolatey : `choco install nmap`

3. **Dépendances Python** (optionnelles)
   ```bash
   pip install colorama  # Pour l'affichage en couleurs
   ```

### Installation du scanner

```bash
# Cloner le dépôt
git clone https://github.com/saidzaier/network-scanner.git
cd network-scanner

# Ou télécharger directement le script
curl -O https://raw.githubusercontent.com/saidzaier/network-scanner/main/network_scanner.py

# Rendre exécutable (Linux/macOS)
chmod +x network_scanner.py

# Vérifier l'installation
python network_scanner.py --help
```

## 🚀 Utilisation

### Utilisation de base

```bash
# Scan automatique du réseau local
python network_scanner.py

# Scan d'un réseau spécifique
python network_scanner.py -t 192.168.1.0/24

# Scan rapide (ports courants uniquement)
python network_scanner.py --fast

# Scan de ports spécifiques
python network_scanner.py -p 22,80,443,3306,8080

# Scan sans sauvegarde JSON
python network_scanner.py --no-save
```

### Options avancées

| Option | Description | Exemple |
|--------|-------------|---------|
| `-t, --target` | Cible du scan (IP ou CIDR) | `-t 10.0.0.0/24` |
| `-p, --ports` | Ports à scanner | `-p 1-1000` ou `-p 22,80,443` |
| `--fast` | Mode rapide (ports courants) | `--fast` |
| `--no-save` | Ne pas sauvegarder en JSON | `--no-save` |
| `-o, --output` | Répertoire de sortie | `-o ./scans/` |
| `--timeout` | Timeout en secondes | `--timeout 600` |

## ✨ Fonctionnalités

### 1. **Détection automatique du réseau**
Le scanner détecte automatiquement votre réseau local en :
1. Créant une connexion socket fictive vers `8.8.8.8`
2. Récupérant l'IP locale utilisée
3. Dérivant le réseau `/24` correspondant

### 2. **Modes de scan**

#### Mode Standard
```bash
python network_scanner.py -p 1-1000
```
Scanne les 1000 premiers ports de chaque hôte.

#### Mode Rapide
```bash
python network_scanner.py --fast
```
Scanne uniquement les ports les plus courants :
- **Web** : 80, 443, 8080, 8443
- **SSH** : 22, 2222
- **Base de données** : 3306 (MySQL), 5432 (PostgreSQL)
- **Partage de fichiers** : 445 (SMB), 139 (NetBIOS)
- Etc.

#### Mode Ciblé
```bash
python network_scanner.py -p 22,3389
```
Scanne uniquement les ports spécifiés.

### 3. **Détection de services**
Pour chaque port ouvert, le scanner identifie :
- **Service** : SSH, HTTP, MySQL, etc.
- **Produit** : Apache, OpenSSH, nginx, etc.
- **Version** : 2.4.41, 7.9p1, 1.18.0, etc.

### 4. **Export JSON structuré**
```json
{
  "target": "192.168.1.0/24",
  "ports_scanned": "1-1000",
  "timestamp": "2024-01-15T14:30:00",
  "duration_seconds": 45.2,
  "statistics": {
    "total_hosts": 254,
    "alive_hosts": 8,
    "total_open_ports": 23
  },
  "hosts": [
    {
      "ip": "192.168.1.1",
      "hostname": "router.local",
      "open_ports": [
        {
          "port": 80,
          "protocol": "tcp",
          "service": "http",
          "product": "nginx",
          "version": "1.18.0"
        }
      ]
    }
  ]
}
```

### 5. **Interface colorée**
- 🟢 **Vert** : Succès et résultats positifs
- 🔵 **Bleu** : Informations générales
- 🟡 **Jaune** : Avertissements et statistiques
- 🔴 **Rouge** : Erreurs et problèmes

## 📚 Exemples

### Exemple 1 : Scanner votre réseau domestique
```bash
$ python network_scanner.py --fast

✓ IP locale détectée: 192.168.1.15
✓ Réseau local: 192.168.1.0/24
⚡ Mode rapide: scan des ports courants
🔍 Lancement du scan...

============================================================
📊 Résultats du scan
============================================================

📍 Cible: 192.168.1.0/24
🔢 Ports scannés: 22,80,443,445,3306,3389,5900,8080
⏱️ Durée: 12.3 secondes
📅 Date: 2024-01-15 14:30:45

📈 Statistiques:
   • Hôtes analysés: 254
   • Hôtes actifs: 5
   • Ports ouverts: 12

🖥️ Hôtes actifs:
------------------------------------------------------------

192.168.1.1 (router.local)
   ├─ 80/tcp (http - Netgear Admin Panel 2.0)
   ├─ 443/tcp (https - Netgear Admin Panel 2.0)
   └─ Total: 2 port(s)

192.168.1.10 (nas.local)
   ├─ 22/tcp (ssh - OpenSSH 8.2p1)
   ├─ 445/tcp (microsoft-ds - Samba 4.13.5)
   ├─ 8080/tcp (http - Synology DSM)
   └─ Total: 3 port(s)

💾 Résultats sauvegardés: scan_20240115_143045.json
✓ Scan terminé avec succès!
```

### Exemple 2 : Scanner une machine spécifique
```bash
$ python network_scanner.py -t 192.168.1.100 -p 1-65535

✓ Cible spécifiée: 192.168.1.100/32
🔍 Lancement du scan complet (65535 ports)...
```

### Exemple 3 : Recherche de services spécifiques
```bash
# Chercher des serveurs web
python network_scanner.py -p 80,443,8080,8443

# Chercher des bases de données
python network_scanner.py -p 3306,5432,27017,6379

# Chercher des services d'administration
python network_scanner.py -p 22,23,3389,5900
```

## 🏗️ Architecture

### Structure du code

```
network_scanner.py
├── Classes de données (dataclasses)
│   ├── Port          # Représente un port ouvert
│   ├── Host          # Représente un hôte sur le réseau
│   └── ScanResult    # Résultat complet du scan
│
├── Constantes
│   └── COMMON_PORTS  # Dictionnaire des ports courants
│
├── Fonctions utilitaires
│   ├── check_nmap_availability()  # Vérifie la présence de nmap
│   ├── get_local_network()        # Détecte le réseau local
│   ├── validate_target()          # Valide les cibles
│   └── get_quick_ports()          # Ports pour scan rapide
│
├── Fonctions de scan
│   ├── run_nmap_scan()    # Execute nmap
│   └── parse_nmap_output() # Parse le XML
│
├── Affichage et sauvegarde
│   ├── print_results()    # Affichage formaté
│   └── save_results()     # Export JSON
│
└── main()                 # Point d'entrée
```

### Flux d'exécution

```
┌─────────────┐
│  Démarrage  │
└──────┬──────┘
       │
       ▼
┌──────────────────┐      ┌──────────────────┐
│ Target spécifiée?├─Non─►│ Détection auto   │
└────────┬─────────┘      │    du réseau     │
         │                └─────────┬────────┘
         │Oui                       │
         ▼                          │
┌──────────────────┐                │
│ Validation target│                │
└────────┬─────────┘                │
         │                          │
         └──────────┬───────────────┘
                    │
                    ▼
            ┌───────────────┐
            │Choix des ports│
            └───────┬───────┘
                    │
                    ▼
            ┌───────────────┐
            │ Lancement nmap│
            └───────┬───────┘
                    │
                    ▼
            ┌───────────────┐
            │   Parse XML   │
            └───────┬───────┘
                    │
                    ▼
            ┌───────────────┐
            │   Affichage   │
            │   résultats   │
            └───────┬───────┘
                    │
                    ▼
            ┌───────────────┐
            │  Export JSON  │
            │  (optionnel)  │
            └───────┬───────┘
                    │
                    ▼
               ┌─────────┐
               │   Fin   │
               └─────────┘
```

## 🔒 Sécurité et Éthique

### ⚠️ Avertissements importants

1. **Autorisation requise**
   - Ne scannez **JAMAIS** un réseau sans autorisation explicite
   - Le scan non autorisé peut être illégal dans votre juridiction
   - Consultez les politiques de votre organisation

2. **Impact réseau**
   - Les scans peuvent générer du trafic significatif
   - Peuvent déclencher des alertes de sécurité
   - Risque de ralentir les réseaux sensibles

3. **Utilisation responsable**
   ```
   ✅ AUTORISÉ :
   - Scanner votre propre réseau domestique
   - Tests autorisés en environnement professionnel
   - Audit de sécurité avec permission écrite
   
   ❌ INTERDIT :
   - Scanner des réseaux publics (WiFi café, hôtel, etc.)
   - Scanner des serveurs d'entreprises sans permission
   - Utilisation malveillante des informations obtenues
   ```

### Bonnes pratiques

1. **Commencer petit**
   ```bash
   # D'abord, testez sur votre propre machine
   python network_scanner.py -t 127.0.0.1 -p 1-100
   ```

2. **Utiliser le mode non-intrusif**
   - Notre scanner utilise `-sT` (TCP Connect) par défaut
   - Pas de techniques agressives ou furtives

3. **Documenter vos scans**
   - Gardez les exports JSON comme preuve
   - Notez la date, l'heure et la raison du scan

4. **Respecter la vie privée**
   - Ne partagez pas les résultats sans autorisation
   - Anonymisez les données sensibles

## 🐛 Troubleshooting

### Problèmes courants

#### 1. **"nmap introuvable"**
```bash
# Vérifier l'installation
which nmap

# Si absent, installer nmap
sudo apt install nmap  # Linux
brew install nmap      # macOS
```

#### 2. **"Permission denied"**
```bash
# Le script n'a pas besoin de sudo pour le TCP Connect scan
# Si erreur, vérifier les permissions du fichier
chmod +x network_scanner.py
```

#### 3. **Scan très lent**
```bash
# Réduire la plage de ports
python network_scanner.py -p 1-100

# Ou utiliser le mode rapide
python network_scanner.py --fast

# Augmenter le timeout si réseau lent
python network_scanner.py --timeout 600
```

#### 4. **Aucun hôte détecté**
- Vérifier la connexion réseau
- Certains réseaux bloquent les scans
- Essayer avec un seul port : `-p 80`
- Vérifier le pare-feu local

#### 5. **Résultats incomplets**
```bash
# Augmenter le timeout
python network_scanner.py --timeout 600

# Scanner en plusieurs fois
python network_scanner.py -t 192.168.1.0/25
python network_scanner.py -t 192.168.1.128/25
```

### Logs et debug

Pour activer les logs détaillés :
```bash
# Mode verbose (à implémenter)
python network_scanner.py -v

# Sauvegarder la sortie nmap brute
python network_scanner.py --save-xml
```

## 🤝 Contribution

### Comment contribuer

Les contributions sont les bienvenues ! Voici comment participer :

1. **Fork** le projet
2. Créer une **branche** (`git checkout -b feature/amelioration`)
3. **Commiter** les changements (`git commit -am 'Ajout de fonctionnalité'`)
4. **Push** vers la branche (`git push origin feature/amelioration`)
5. Créer une **Pull Request**

### Idées d'améliorations

- [ ] Support IPv6
- [ ] Export CSV en plus du JSON
- [ ] Interface graphique (GUI) avec Tkinter/PyQt
- [ ] Détection d'OS (OS fingerprinting)
- [ ] Scan de vulnérabilités basiques
- [ ] Intégration avec bases de données (SQLite/PostgreSQL)
- [ ] Notifications (email, webhook, Telegram)
- [ ] Mode daemon/service
- [ ] API REST avec FastAPI
- [ ] Support Docker
- [ ] Tests unitaires avec pytest
- [ ] CI/CD avec GitHub Actions
- [ ] Documentation Sphinx
- [ ] Support multi-threading pour scans plus rapides

### Standards de code

- **PEP 8** pour le style Python
- **Type hints** pour toutes les fonctions
- **Docstrings** descriptives (format Google)
- **Tests unitaires** pour les nouvelles fonctionnalités
- **Commentaires** en français ou anglais

### Tests

```bash
# Lancer les tests
pytest tests/

# Avec couverture
pytest --cov=network_scanner tests/

# Vérification du style
flake8 network_scanner.py
pylint network_scanner.py
```

## 👨‍💻 Auteur

### Said ZAIER

- **GitHub** : [@saidzaier](https://github.com/saidzaier)
- **LinkedIn** : [Said ZAIER](https://linkedin.com/saidzaier)
- **Email** : said.zaier@gmail.com.com
- **Site Web** : [saidzaier.com](en cours de production)

Développeur passionné par les réseaux, la cybersécurité et l'automatisation. Ce projet a été créé pour partager des connaissances et fournir un outil pratique à la communauté.

### Remerciements

- L'équipe [Nmap](https://nmap.org/) pour leur outil extraordinaire
- La communauté Python pour les excellentes bibliothèques
- Les contributeurs qui améliorent ce projet
- Les utilisateurs qui font confiance à cet outil

## 📝 Licence

Ce projet est sous licence MIT. Voir le fichier [LICENSE](LICENSE) pour plus de détails.

```
MIT License

Copyright (c) 2025 Said ZAIER

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 📮 Support

- **Issues** : [GitHub Issues](https://github.com/saidzaier/network-scanner/issues)
- **Discussions** : [GitHub Discussions](https://github.com/saidzaier/network-scanner/discussions)  
- **Email** : said.zaier@gmail.com
- **Wiki** : [Documentation complète](https://github.com/saidzaier/network-scanner/wiki)

## 🌟 Historique des versions

### Version 2.0 (2025)
- Refactorisation complète avec dataclasses
- Ajout du mode fast
- Support des couleurs
- Amélioration de la gestion d'erreurs
- Documentation complète

### Version 1.0 (2024)
- Version initiale par Said ZAIER
- Scan basique TCP
- Export JSON
- Détection automatique du réseau

## 📊 Statistiques du projet

![GitHub stars](https://img.shields.io/github/stars/saidzaier/network-scanner?style=social)
![GitHub forks](https://img.shields.io/github/forks/saidzaier/network-scanner?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/saidzaier/network-scanner?style=social)
![GitHub issues](https://img.shields.io/github/issues/saidzaier/network-scanner)
![GitHub pull requests](https://img.shields.io/github/issues-pr/saidzaier/network-scanner)

---

## 🎓 Ressources pour apprendre

Si vous voulez approfondir vos connaissances en réseau et sécurité :

### Livres recommandés
- **"Nmap Network Scanning"** par Gordon Fyodor Lyon
- **"TCP/IP Illustrated"** par W. Richard Stevens
- **"Computer Networking: A Top-Down Approach"** par Kurose & Ross

### Cours en ligne
- [Cisco Networking Academy](https://www.netacad.com/)
- [Cybrary - Network+](https://www.cybrary.it/)
- [Coursera - Computer Networking](https://www.coursera.org/browse/computer-science/computer-networking)

### Outils complémentaires
- **Wireshark** : Analyse de paquets réseau
- **netcat** : Couteau suisse TCP/IP
- **tcpdump** : Capture de paquets en ligne de commande
- **Metasploit** : Framework de test de pénétration
- **Aircrack-ng** : Audit de réseaux WiFi

---

**⚠️ Rappel important** : Cet outil est fourni à des fins éducatives et de diagnostic réseau légitime uniquement. L'utilisation inappropriée de cet outil peut violer les lois sur la cybersécurité. Utilisez-le de manière responsable et éthique.

---

<p align="center">
  <b>Fait avec ❤️ par Said ZAIER</b><br>
  <i>Contribuez à améliorer cet outil pour la communauté !</i>
</p>

<p align="center">
  <a href="https://github.com/saidzaier/network-scanner">⭐ Star ce projet sur GitHub</a>
</p>