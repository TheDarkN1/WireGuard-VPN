# 🔐 WireGuard + interface web sur Proxmox (CT LXC)

Installer un serveur VPN **WireGuard** avec l'interface web **WGDashboard** dans un conteneur LXC Proxmox, en une seule commande.

## 📑 Sommaire

- [📋 Prérequis](#-prérequis)
- [⚙️ Installation](#️-installation)
- [🌐 Première connexion](#-première-connexion)
- [🔧 Paramètres par défaut des pairs](#-paramètres-par-défaut-des-pairs)
- [📡 Ouvrir le port sur la box](#-ouvrir-le-port-sur-la-box)
- [📱 Ajouter un appareil](#-ajouter-un-appareil)
- [🚀 Démarrage automatique](#-démarrage-automatique)
- [🔄 Mise à jour](#-mise-à-jour)
- [🛡️ Sécurité](#️-sécurité)
- [🧰 Dépannage](#-dépannage)
- [❤️ Crédits](#️-crédits)

## 📋 Prérequis

- Un nœud Proxmox VE avec accès root au Shell.
- Un accès à la box ou au routeur pour rediriger un port.
- Une IP publique non partagée (pas de CGNAT).

## ⚙️ Installation

Dans le **Shell du nœud Proxmox**, en root :

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/ct/wireguard.sh)"
```

> [!NOTE]
> Ce script vient du projet community-scripts. Ce n'est pas un outil officiel de Proxmox.

Pendant l'installation :

1. Choisir les **paramètres par défaut**.
2. Choisir **Debian 13**.
3. Répondre **`y`** à la question sur **WGDashboard**. Sans réponse, l'interface web n'est pas installée.

### 📦 Configuration obtenue

| Élément | Valeur |
|---|---|
| Conteneur | Non privilégié, 1 CPU, 512 Mo de RAM, 4 Go de disque |
| Interface VPN | `wg0` |
| Réseau VPN | `10.0.0.1/24` |
| Port WireGuard | `51820/UDP` |
| Port de l'interface web | `10086/TCP` |

> [!WARNING]
> Si le réseau local est déjà en `10.0.0.x`, changer l'adresse de `wg0` (par exemple `10.8.0.1/24`) avant de créer des pairs.

## 🌐 Première connexion

1. Ouvrir `http://IP_DU_CT:10086`.
2. Se connecter avec `admin` / `admin`.
3. **Changer le mot de passe immédiatement.**
4. Activer `wg0` si elle est arrêtée.

## 🔧 Paramètres par défaut des pairs

Dans WGDashboard : **Réglages (Settings)** → **Paramètres par défaut des pairs**.

| Champ | Valeur conseillée |
|---|---|
| DNS | `1.1.1.1`, ou l'IP de la box ou d'un Pi-hole |
| Adresses autorisées au Endpoint | `0.0.0.0/0` (tout le trafic IPv4 passe par le VPN) |
| MTU | `1420` |
| Keepalive permanent | `25` |
| Pre-Shared Key Default | Facultatif, ajoute une couche de sécurité |
| Endpoint externe du pair | IP publique ou nom de domaine, sans `http://` ni port |

### 🔎 Trouver son IP publique

```bash
curl -4 ifconfig.me
```

Pour accéder **seulement au réseau local** à travers le VPN, remplacer `0.0.0.0/0` par les réseaux voulus :

```text
10.0.0.0/24, 192.168.1.0/24
```

> [!TIP]
> Si l'IP publique change, utiliser un nom de domaine dynamique (DuckDNS, No-IP, etc.).

## 📡 Ouvrir le port sur la box

1. Donner une IP fixe au conteneur (bail DHCP statique).
2. Configurer la redirection de port :

| Protocole | Port externe | Destination | Port interne |
|---|---|---|---|
| UDP | 51820 | IP du CT | 51820 |

## 📱 Ajouter un appareil

1. Ouvrir `wg0` dans WGDashboard.
2. Ajouter un pair (un par appareil).
3. Scanner le QR code avec l'application WireGuard.
4. Tester avec un téléphone en 4G/5G, Wi-Fi coupé.

## 🚀 Démarrage automatique

Sur le nœud Proxmox, en remplaçant `100` par l'ID du CT :

```bash
pct set 100 --onboot 1
pct exec 100 -- systemctl enable wg-quick@wg0
```

## 🔄 Mise à jour

Relancer la commande d'installation **dans la console du CT** (pas sur le nœud) : le script propose alors la mise à jour.

## 🛡️ Sécurité

> [!CAUTION]
> Ne jamais exposer le port `10086` sur Internet. Utiliser l'interface depuis le réseau local ou à travers le VPN.

- 🔑 Ne jamais publier de clé privée, de QR code ou de fichier `wg0.conf` sur GitHub.
- 📱 Créer un pair différent pour chaque appareil.
- 🗑️ Supprimer le pair d'un appareil perdu ou inutilisé.

## 🧰 Dépannage

Sur le nœud Proxmox, en remplaçant `100` par l'ID du CT :

```bash
modprobe wireguard
pct exec 100 -- systemctl status wg-dashboard --no-pager
pct exec 100 -- wg show
```

| Problème | À vérifier |
|---|---|
| 🌐 L'interface web ne s'ouvre pas | Service `wg-dashboard` démarré, bonne IP, port `10086` |
| 🔌 Le VPN ne se connecte pas | `wg0` active, port UDP 51820 redirigé, bon endpoint, pas de CGNAT |
| 🌍 Connecté mais pas d'Internet | DNS du pair, adresses autorisées, règles NAT de `wg0` |
| 🏠 Connecté mais pas d'accès au réseau local | Même plage d'adresses des deux côtés, adresses autorisées |

## ❤️ Crédits

- [WireGuard](https://www.wireguard.com/)
- [WGDashboard](https://wgdashboard.dev/)
- [Proxmox VE community-scripts](https://community-scripts.org/scripts/wireguard)
