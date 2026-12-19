# C.O.P.S. pour Foundry VTT

Système non officiel pour jouer à **C.O.P.S.**, le jeu de rôle policier dans le Los Angeles du futur proche, sur **Foundry VTT v13 et v14**, en français.

Il automatise les jets à seuil, le combat, l'encaissement, les soins, les poursuites, les interrogatoires, la progression et la création des personnages. Il ne contient aucun texte ni aucune illustration des livres : **il faut posséder le jeu pour y jouer**.

## Installation

**Foundry VTT** : écran de configuration → *Systèmes de jeu* → *Installer un système* → coller ce manifeste en bas de la fenêtre :

```
https://github.com/Crashbacker/foundry-cops/releases/latest/download/system.json
```

**The Forge** : même procédure, depuis l'écran de configuration de Foundry ouvert par The Forge (*Game Configuration*).

Les mises à jour arrivent ensuite par le bouton *Mettre à jour* de Foundry. Le système n'a besoin d'aucun module : ses icônes sont incluses.

## Premiers pas

1. Créez un monde avec le système **C.O.P.S.**
2. Créez un acteur **Cops** : l'assistant de création se lance (21 points de caractéristiques, compétences, origine et études, relations, deux stages, dotation).
3. Les compendiums **C.O.P.S.** contiennent les compétences, les stages, l'arsenal, les protections, le matériel, le garage, des PNJ génériques, les tables, un journal des règles et des macros.
4. Cliquez sur une caractéristique, une compétence ou une arme de la fiche pour lancer les dés. Les boutons des cartes de chat enchaînent la suite : encaissement, défense, ancienneté, dégâts.

Les actions d'un joueur sur un personnage qu'il ne possède pas (dégâts infligés à un PNJ, soins, cartes de chat) sont appliquées par le MJ : **gardez un MJ connecté** pendant la partie.

## Ce que le système gère

| Domaine | Automatisation |
|---|---|
| Jets | Réserve = caractéristique, seuil = compétence (6+ pour une caractéristique), réussites demandées, relance des 10, marge |
| Dés bleus | Réussite double, bonus de stage proposés dans la fenêtre de jet |
| Adrénaline et ancienneté | +1 dé avant le jet ; bouton « Ancienneté » pour réussir de justesse ; nuit de repos |
| Combat à distance | Attitude et initiative déclarées, portées, coup par coup, rafales (une ou plusieurs cibles), tir de couverture, localisation, protections par zone, dommages, balles perdues, tir dans une mêlée, visée |
| Contact | Jets d'opposition, attitudes, surnombre, coups, projection, immobilisation, armes de contact |
| Encaissement et santé | Tient / secoué / hors de combat, jets de récupération, inconscience, stabilisation, premiers soins, guérison |
| Poursuites | Fenêtre de suivi pour le MJ : dés blancs et noirs, annonces, distance, résolution des tours, crash tests. Annonces guidées (qui a la main, qui annonce en premier, ±1). Les **conducteurs** annoncent et lancent depuis leur fiche ; les **passagers** tirent avec la difficulté de poursuite |
| Véhicules | Structure, blindage, table d'impact, dégâts qui gênent la conduite |
| Interrogatoires | Évaluation psychologique, attitudes de l'interrogateur, résistance du suspect qui monte, éléments nouveaux |
| Progression | Coûts en XP, achat des stages avec vérification des prérequis |
| PNJ | Valeurs relatives, génération, styles (dont une dizaine aux effets automatiques) |

Quand les règles se contredisent, le livre de règles fait foi, puis le supplément 10-99.

## Mise à jour d'un monde

À la première ouverture après une mise à jour, le MJ voit une migration se faire seule (icônes, anciennes données). **Faites une sauvegarde du monde avant de mettre à jour.**

Versions antérieures à la 2.1.0 : le système s'appelait `cops-v3`. C'est désormais un autre système pour Foundry (`foundry-cops`) : installez-le comme un nouveau système, créez vos mondes avec lui, et désinstallez l'ancien.

## Communauté

- Le site **[cops.ludicrpg.com](https://cops.ludicrpg.com/)** : ressources de la communauté pour C.O.P.S., dont l'atlas interactif de Los Angeles.
- Le **[Discord de la communauté C.O.P.S.](https://discord.gg/xyBXnHcTgw)** : pour échanger avec d'autres meneurs et joueurs, poser une question ou partager vos parties.

## Signaler un problème

Ouvrez une *issue* sur ce dépôt en indiquant la version du système (*Paramètres* → *Informations*), celle de Foundry, et ce qui s'est passé. Une capture de la console (F12) aide beaucoup.

## Crédits

- Version 2 : **Crashbacker**.
- Version 1 : **SokK** (dépôt `SebsokK/cops-v3`, plus maintenu), dont cette version est une refonte.
- Merci à la communauté C.O.P.S. : le site [cops.ludicrpg.com](https://cops.ludicrpg.com/) et le [Discord](https://discord.gg/xyBXnHcTgw).
- Icônes : [game-icons.net](https://game-icons.net), licence [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), par Lorc, Delapouite, Skoll, Sbed, John Colburn, Andy Meneely, Lucas et DarkZaitzev. Le détail par icône est dans `icons/CREDITS.md`.

C.O.P.S. est une marque de ses ayants droit. Ce système est un projet de fans, gratuit et sans lien avec eux.
