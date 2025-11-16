# Architecture Landing Zone

Documentation technique complète de l'architecture réseau Hub-Spoke.

---

## Organisation des Subscriptions

**Choix: Multi-Subscription**

```
Sub "Connectivity"  → Hub VNet
Sub "Corp"          → Spoke Corp VNet
Sub "Online"        → Spoke Online VNet
Sub "Sandbox"       → Spoke Sandbox VNet
```

---

## Architecture réseau Hub-Spoke

```
        ┌─────────────────────┐
        │     Hub VNet        │
        │   (Connectivity)    │
        └──────────┬──────────┘
                   │
         ┌─────────┼─────────┐
         │         │         │
    ┌────▼───┐ ┌──▼────┐ ┌──▼────┐
    │ Spoke  │ │Spoke  │ │Spoke  │
    │  Corp  │ │Online │ │Sandbox│
    └────────┘ └───────┘ └───────┘
```

## Structure détaillée

### Le Hub (Centre)

```
┌────────────────────────────────────┐
│          Hub VNet                  │
│                                    │
│  ┌──────────────────────────────┐ │
│  │  GatewaySubnet               │ │  VPN/ExpressRoute
│  └──────────────────────────────┘ │
│  ┌──────────────────────────────┐ │
│  │  AzureFirewallSubnet         │ │  Firewall
│  └──────────────────────────────┘ │
│  ┌──────────────────────────────┐ │
│  │  AzureBastionSubnet          │ │  Accès sécurisé
│  └──────────────────────────────┘ │
│  ┌──────────────────────────────┐ │
│  │  Management Subnet           │ │  Outils monitoring
│  └──────────────────────────────┘ │
└────────────────────────────────────┘
```

**Rôle du Hub**:
- Point central pour TOUT le trafic réseau
- Contient les services partagés (Firewall, VPN, Bastion)
- Contrôle qui parle à qui
- Simplifie la sécurité (un seul point à surveiller)

### Les Spokes (Applications)

```
┌─────────────────────┐
│    Spoke Corp       │
│                     │
│  ┌───────────────┐  │
│  │  App Subnet   │  │  VMs, App Services
│  └───────────────┘  │
│  ┌───────────────┐  │
│  │  Data Subnet  │  │  Databases
│  └───────────────┘  │
└─────────────────────┘
Applications internes

┌─────────────────────┐
│   Spoke Online      │
│                     │
│  ┌───────────────┐  │
│  │  Web Subnet   │  │  Frontend
│  └───────────────┘  │
│  ┌───────────────┐  │
│  │  App Subnet   │  │  Backend
│  └───────────────┘  │
│  ┌───────────────┐  │
│  │  Data Subnet  │  │  Databases
│  └───────────────┘  │
└─────────────────────┘
Applications publiques

┌─────────────────────┐
│   Spoke Sandbox     │
│                     │
│  ┌───────────────┐  │
│  │  Test Subnet  │  │  Expérimentation
│  └───────────────┘  │
└─────────────────────┘
Environnement de test
```

**Rôle des Spokes**:
- Réseaux isolés pour chaque type d'application
- Se connectent AU Hub (pas entre eux directement)
- Chaque spoke a ses propres règles de sécurité

## Flow du trafic réseau

### Communication Spoke → Hub → Spoke

```
  Spoke Corp                Hub                 Spoke Online
      │                     │                        │
      │  1. Traffic out     │                        │
      ├────────────────────>│                        │
      │                     │                        │
      │                     │  2. NSG + Firewall     │
      │                     │     check rules        │
      │                     │                        │
      │                     │  3. Traffic forward    │
      │                     ├───────────────────────>│
      │                     │                        │
```

**Pourquoi passer par le Hub?**
- Centraliser les règles de sécurité
- Logger tout le trafic
- Bloquer les communications non autorisées
- Simplifier la gestion

**Bonne pratique**: Spoke → Hub → Spoke via VNet Peering (connexion privée Azure, PAS via Internet)

### Communication Internet → Spoke Online

```
   Internet               Hub                  Spoke Online
      │                   │                         │
      │  1. Incoming      │                         │
      ├──────────────────>│                         │
      │                   │                         │
      │                   │  2. Firewall + NSG      │
      │                   │     inspect             │
      │                   │                         │
      │                   │  3. Forward if allowed  │
      │                   ├────────────────────────>│
      │                   │                         │
```

## NSG (Network Security Groups)

Les **règles de sécurité** qui contrôlent le trafic.

```
┌─────────────────────────────────────┐
│   NSG - Spoke Corp Subnet           │
│                                     │
│  ALLOW:                             │
│  ✓ From Hub subnets                 │
│  ✓ Port 443 (HTTPS)                 │
│  ✓ Port 22/3389 (SSH/RDP from Hub)  │
│                                     │
│  DENY:                              │
│  ✗ Direct Internet access           │
│  ✗ Communication vers autres Spokes │
│  ✗ Ports non autorisés              │
└─────────────────────────────────────┘
```

### Stratégie NSG par Spoke

**Corp (Internal Apps)**:
- Pas d'Internet direct
- Communication via Hub uniquement
- Accès depuis réseau d'entreprise (via VPN/ExpressRoute dans GatewaySubnet)

**Online (Public Apps)**:
- Internet entrant (ports spécifiques)
- Internet sortant contrôlé
- Isolation des autres Spokes

**Sandbox (Testing)**:
- Plus permissif pour tests
- Jamais accès DIRECT à Corp/Online (doit passer par Hub)
- Isolation des workloads de production

## Concepts clés à comprendre

### Hub-Spoke vs Flat Network

```
FLAT Network                      HUB-SPOKE Network

  ┌────┐   ┌────┐   ┌────┐              ┌────┐
  │App1├───┤App2├───┤App3│              │Hub │
  └────┘   └─┬──┘   └────┘              └─┬──┘
             │                         ┌──┼──┐
           ┌─┴──┐                      │  │  │
           │App4│                   ┌──▼──▼──▼──┐
           └────┘                   │App1│App2│App3│
                                   └────┴────┴────┘
  Tout le monde parle à tout        Communication contrôlée
  le monde                           via point central
```

### Peering VNet

**Comment les VNets se connectent**:

```
Hub VNet ←─────peering─────→ Spoke VNet
```

**IMPORTANT - Connexion Privée**:
- Le peering = connexion PRIVÉE Azure (backbone Microsoft)
- La communication Hub ↔ Spoke ne passe JAMAIS par Internet
- Le trafic reste dans le réseau Azure (latence faible, sécurisé)
- Hub peut router le trafic entre Spokes
- Spoke ne peut PAS router (juste envoyer/recevoir)
