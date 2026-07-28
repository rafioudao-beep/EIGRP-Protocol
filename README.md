# Projet EIGRP – Étude et implémentation du protocole de routage EIGRP

Projet réalisé dans le cadre du module **Réseaux Avancés : Routage et Commutation**, filière Génie en Cybersécurité et Systèmes Embarqués, ENSA Tétouan (année universitaire 2025–2026).

**Réalisé par :** DAO Wend Data Ambdou Rafiou
**Encadré par :** Pr. Fouad AYTOUNA

## 📌 À propos

Ce projet propose une étude théorique et pratique du protocole de routage **EIGRP** (Enhanced Interior Gateway Routing Protocol), protocole hybride développé par Cisco et standardisé via la RFC 7868. Il couvre :

- l'architecture interne d'EIGRP (découverte des voisins, tables de données, protocole RTP) ;
- l'algorithme de convergence **DUAL** et le calcul de la métrique composite ;
- une maquette de simulation sous **Cisco Packet Tracer**, avec trois routeurs (R1, R2, R3) interconnectés en triangle via des liens série WAN, chacun relié à un réseau local (switch + PC) ;
- les configurations de base et avancées (interfaces passives, authentification, résumé de routes, route par défaut, EIGRP pour IPv6) ;
- les vérifications et tests de convergence (simulation de panne de lien) ;
- une comparaison finale avec OSPF et RIPv2.

## 🗺️ Topologie

La maquette repose sur une topologie triangulaire à trois routeurs, permettant de disposer de chemins redondants et ainsi de valider le mécanisme de basculement de DUAL lors des tests de convergence. Le routeur R2 simule en plus une connexion vers un FAI via une interface de loopback, à l'origine d'une route par défaut redistribuée dans EIGRP.

| Périphérique | Interface | Adresse IP | Masque |
|---|---|---|---|
| R1 | Fa0/0 | 172.16.1.1 | /24 |
| R1 | S0/0/0 | 172.16.3.1 | /30 |
| R2 | Fa0/0 | 172.16.2.1 | /24 |
| R2 | S0/0/0 | 172.16.3.2 | /30 |
| R2 | Lo1 (FAI) | 10.1.1.1 | /30 |
| R3 | Fa0/0 | 192.168.1.1 | /24 |

*(plan d'adressage complet en VLSM disponible dans le rapport)*

## 📂 Contenu du dépôt

| Fichier | Description |
|---|---|
| [`Rapport_Projet_EIGRP.pdf`](./Rapport_Projet_EIGRP.pdf) | Rapport complet du projet : théorie, topologie, configurations CLI, vérifications, comparaison avec OSPF/RIPv2 |
| [`Présentation_Projet_EIGRP.pdf`](./Présentation_Projet_EIGRP.pdf) | Support de présentation du projet |
| [`Projet_Protocole_EIGRP.pkt`](./Projet_Protocole_EIGRP.pkt) | Fichier Cisco Packet Tracer de la maquette (à ouvrir avec Packet Tracer) |

> 📖 **Pour tous les détails techniques** (fondements théoriques, configurations CLI complètes, vérifications, tests de convergence et comparaison avec OSPF/RIPv2), consultez directement le **rapport**.
> 🎞️ Pour un aperçu synthétique du projet, consultez la **présentation**.
> 🖧 Pour manipuler et tester la topologie, ouvrez le fichier **.pkt** dans Cisco Packet Tracer.

## 🧭 Plan du rapport

1. Concepts de base du routage
2. Étude du protocole EIGRP (architecture, algorithme DUAL, métrique)
3. Conception de la topologie
4. Implémentation et configuration EIGRP
5. Vérifications et tests
6. Comparaison avec OSPF et RIPv2
7. Conclusion et perspectives

## 🛠️ Outils utilisés

- **Cisco Packet Tracer** – simulation de la topologie réseau
- **Cisco IOS CLI** – configuration des routeurs

## 📚 Références

- RFC 7868 – Cisco's Enhanced Interior Gateway Routing Protocol (EIGRP), IETF, 2016
- Cisco Systems, *Cisco IOS IP Routing: EIGRP Command Reference*, 2022
