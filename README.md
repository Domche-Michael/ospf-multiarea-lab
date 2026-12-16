# Laboratoire OSPFv2 multizone – EVE-NG

Laboratoire construit sur **EVE-NG** pour comprendre comment un réseau d'entreprise multisite apprend ses routes avec **OSPFv2** et comment il réagit aux pannes.
*OSPFv2 multi-area lab on EVE-NG: area types, path cost and failover, inter-area summarization, LSA type 7 to type 5 translation and adjacency troubleshooting.*

## Topologie
- **10 routeurs**, **4 commutateurs** et **5 PC**
- **Backbone redondant en area 0**, relié à des zones de types différents (schéma simplifié ci-dessous)

```mermaid
flowchart LR
    subgraph A0[Area 0 – backbone redondant]
        ABR1((ABR)) --- ABR2((ABR))
    end
    ABR1 --- N[Zone normale]
    ABR1 --- S[Zone Stub]
    ABR2 --- TS[Zone Totally Stub]
    ABR2 --- NS[Zone NSSA]
    NS --- P[Réseau partenaire<br/>redistribué]
```

## Objectifs
| Objectif | Ce que j'observe |
|---|---|
| Types de zones | Comparer les routes apprises dans les zones **normale**, **Stub**, **Totally Stub** et **NSSA** |
| Coût et bascule | Effet du **coût OSPF** sur le choix du chemin, puis **bascule** après la coupure d'un lien |
| Résumé de routes | **Résumer** les routes entre les zones sur les ABR |
| Routes externes | Suivre l'annonce d'un réseau partenaire : **LSA type 7** dans la zone NSSA, traduite en **LSA type 5** par l'ABR |
| Dépannage | Diagnostiquer les problèmes de voisinage OSPF |

## Cas de dépannage reproduit : Router ID en double
- **Symptôme :** l'adjacence OSPF ne s'établit pas correctement entre deux routeurs.
- **Diagnostic :** le journal affiche le message **`%OSPF-4-DUP_RTRID_NBR`** : deux routeurs utilisent le même Router ID.
- **Solution :** attribuer un Router ID unique (`router-id` sous le processus OSPF), puis réinitialiser le processus (`clear ip ospf process`).
- **Leçon :** toujours définir le Router ID explicitement au lieu de le laisser choisir automatiquement.

## Commandes de vérification utilisées
```
show ip ospf neighbor
show ip ospf interface brief
show ip route ospf
show ip ospf database
show ip ospf border-routers
```

## Outils
EVE-NG · Cisco IOS · OSPFv2

## Liens
- Automatisation de cette même topologie avec Netmiko : [network-automation](https://github.com/Domche-Michael/network-automation)

## Auteur
**Yves Michaël Domche Koudjou** – technicien réseaux et systèmes, Cisco CCNA – objectif : administrateur réseau et cybersécurité
[Portfolio](https://domche-michael.github.io) · [LinkedIn](https://www.linkedin.com/in/yves-michael-domche-koudjou)
