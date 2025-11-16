# Landing Zone Initiale

Créer la base réseau Azure (Hub-Spoke) avec Terraform pour héberger les futurs workloads.

**Stack**: Terraform, Azure VNet, NSG

---

## Scope du projet

Ce projet suit l'architecture **Azure CAF Landing Zone** mais ne déploie que l'infrastructure réseau de base.

### Infrastructure déployée (low-cost)
- VNets et Subnets (structure réseau complète)
- NSG avec règles de sécurité
- VNet Peering entre Hub et Spokes
- Resource Groups par subscription

### Services mentionnés (architecture CAF)
- Azure Firewall
- VPN Gateway / ExpressRoute
- Azure Bastion

**Note**: Les services avancés (Firewall, VPN, Bastion) sont coûteux. Dans ce training, on créé uniquement les subnets réservés pour ces services (GatewaySubnet, AzureFirewallSubnet, AzureBastionSubnet) mais sans déployer les ressources dedans. Cela permet d'apprendre l'architecture CAF complète tout en restant en free tier / low-cost.

---

## Architecture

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

**Documentation détaillée**: Voir [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

---

## Objectifs d'apprentissage

### Concepts réseau
- [ ] Différence Hub vs Spoke
- [ ] Pourquoi centraliser le trafic
- [ ] VNet Peering et routing
- [ ] NSG et règles de sécurité

### Architecture Landing Zone
- [ ] Séparation Corp / Online / Sandbox
- [ ] Rôle de chaque subnet dans le Hub
- [ ] Flow du trafic réseau

### Terraform pour Azure
- [ ] Créer des VNets et Subnets
- [ ] Configurer les NSG rules
- [ ] Setup VNet Peering
- [ ] Modules Terraform réutilisables

---

## Stack technique

```
Terraform  →  Azure Provider  →  Azure Resources

├── VNet (Virtual Network)
├── Subnets
├── NSG (Network Security Groups)
├── VNet Peering
└── Resource Groups
```

---

## Structure du repository

```
.
├── README.md                    # Vue d'ensemble
├── docs/
│   └── ARCHITECTURE.md          # Documentation technique détaillée
└── terraform/                   # Infrastructure as Code (à venir)
```
