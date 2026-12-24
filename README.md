# Diagnostic d'une panne de sous-réseau avec Cisco Packet Tracer

Projet personnel réalisé seul, en simulation, avec **Cisco Packet Tracer 9.2.0** (décembre 2026).

Un PC placé par erreur dans un autre sous-réseau ne communique plus, même branché sur le même switch. Ce projet le démontre, l'explique et le corrige, en reproduisant une situation fréquente en support informatique : un poste qui « n'a plus réseau » alors que son câble est bien branché.

📄 **[Rapport complet (PDF)](docs/rapport-packet-tracer-panne.pdf)** · 🌐 **[Étude de cas sur mon portfolio](https://samakoun-dev.github.io/projets/packet-tracer-panne/)**

## Architecture

![Topologie : un switch 2960 et quatre PC en 192.168.10.0/24](docs/topologie.svg)

| Machine | Port du switch | Adresse IPv4 | Masque | Passerelle |
| --- | --- | --- | --- | --- |
| PC0 | FastEthernet0/1 | 192.168.10.1 | 255.255.255.0 | aucune |
| PC1 | FastEthernet0/2 | 192.168.10.2 | 255.255.255.0 | aucune |
| PC2 | FastEthernet0/3 | 192.168.10.3 | 255.255.255.0 | aucune |
| PC3 | FastEthernet0/4 | 192.168.10.4 | 255.255.255.0 | aucune |

Matériel simulé : 1 switch Cisco Catalyst 2960-24TT (niveau 2), 4 PC, 4 câbles cuivre droits. Pas de routeur.

## Démarche

1. **Réseau de référence** : câblage en étoile, adressage statique, puis `ping` de PC0 vers les trois autres PC : 0 % de perte.
2. **Panne provoquée** : l'adresse de PC3 passe de `192.168.10.4` à `192.168.20.4`, masque inchangé.
3. **Symptômes** : 100 % de perte entre PC3 et le reste du réseau, dans les deux sens, alors que la liaison de PC3 reste verte.
4. **Diagnostic par couches** : couche physique correcte (voyants verts), puis `ipconfig` sur PC0 et PC3 : les deux postes ne sont pas dans le même réseau (`192.168.10.0/24` contre `192.168.20.0/24`) et n'ont pas de passerelle.
5. **Solution** : PC3 repasse en `192.168.10.4`. Les pings reviennent à 0 % de perte dans les deux sens.

## Pourquoi la communication échoue

![Décision d'un PC avant l'envoi d'un paquet](docs/decision.svg)

Avant d'envoyer un paquet, un PC compare l'adresse de destination à son propre réseau grâce à son masque. Même réseau : il l'envoie directement à travers le switch. Autre réseau : il la confie à sa passerelle par défaut (un routeur). Ici, aucun PC n'a de passerelle, donc le paquet n'est jamais envoyé. Le switch, de niveau 2, ne fait pas passer les paquets d'un réseau IP à un autre.

## Captures

| Étape | Capture |
| --- | --- |
| Réseau de référence : pings réussis | [01-pings-ok.png](01-pings-ok.png) |
| Panne vue depuis PC0 | [02-panne-ping-pc0.png](02-panne-ping-pc0.png) |
| Panne vue depuis PC3 | [03-panne-ping-pc3.png](03-panne-ping-pc3.png) |
| `ipconfig` sur PC0 | [04-ipconfig-pc0.png](04-ipconfig-pc0.png) |
| `ipconfig` sur PC3 | [05-ipconfig-pc3.png](05-ipconfig-pc3.png) |
| Après correction, depuis PC0 | [06-solution-pings-ok (2).png](<06-solution-pings-ok (2).png>) |
| Après correction, depuis PC3 | [06-solution-pings-ok (1).png](<06-solution-pings-ok (1).png>) |

## Fichiers

- `reseau-panne-sous-reseau.pkt` : le réseau, à ouvrir avec Cisco Packet Tracer
- `docs/rapport-packet-tracer-panne.pdf` : le rapport détaillé
- `docs/topologie.svg`, `docs/decision.svg` : les schémas

## Compétences mobilisées

Adressage IPv4 et masque de sous-réseau · rôle d'un switch de niveau 2 · tests avec `ping` et `ipconfig` · diagnostic par couches · documentation d'un incident (symptômes, cause, solution, vérification).

## Pour aller plus loin

Si PC3 devait réellement rester dans un autre réseau, la solution serait d'ajouter un routeur entre les deux sous-réseaux et de configurer une passerelle par défaut sur chaque poste.

---

Samakoun Kamissoko · [Portfolio](https://samakoun-dev.github.io) · [LinkedIn](https://www.linkedin.com/in/samakoun-kamissoko)
