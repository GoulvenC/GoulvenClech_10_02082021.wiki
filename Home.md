# Bienvenue sur la documentation de Learn@Home

Learn@Home est une application qui met en relation des enfants en difficulté scolaire avec des enseignants bénévoles. Projet 10 de la formation OpenClassrooms "Développeur Front End", dans lequel je dois me mettre dans la peau du chef de projet et définir les besoins de l'application.

A partir des besoins du client, définis lors d'une première réunion, j'ai créé une [documentation Github](https://github.com/GoulvenC/GoulvenClech_10_02082021/wiki) contenant pour chaque page de l'application : l'objectif de la page, les questions que je dois préciser avec le client, les composants essentiels qui doivent être dévelopés, des user stories et un diagramme cas d'usage (réalisés avec [Draw.io](https://app.diagrams.net/)).

J'ai également réalisé avec [Figma](https://www.figma.com/) une première ébauche d'une [maquette dynamique](ttps://www.figma.com/file/dAm7MhasgXrfUIHmcs5rCQ/Learn%40Home). Enfin, j'ai d'ors et déjà commencé à remplir un [projet Github](https://github.com/GoulvenC/GoulvenClech_10_02082021/projects/1) (Kanban) avec les prinpales tâches à réaliser.

**Documentation**
- [Home](https://github.com/GoulvenC/GoulvenClech_10_02082021/wiki) ([organisation application](https://github.com/GoulvenC/GoulvenClech_10_02082021/wiki#organisation-application) | [stack technique](https://github.com/GoulvenC/GoulvenClech_10_02082021/wiki#stack-technique))
- Pages de l'application : [Connection](https://github.com/GoulvenC/GoulvenClech_10_02082021/wiki/Page-de-connection) | [Tableau de bord](https://github.com/GoulvenC/GoulvenClech_10_02082021/wiki/Page-tableau-de-bord) | [Tâches](https://github.com/GoulvenC/GoulvenClech_10_02082021/wiki/Page-tableau-de-bord) | [Chat](https://github.com/GoulvenC/GoulvenClech_10_02082021/wiki/Page-tableau-de-bord) | [Calendrier](https://github.com/GoulvenC/GoulvenClech_10_02082021/wiki/Page-tableau-de-bord)

**Liens utiles :**
- [Répo Github](https://github.com/GoulvenC/GoulvenClech_10_02082021)
- [Maquette de l'application](https://www.figma.com/file/dAm7MhasgXrfUIHmcs5rCQ/Learn%40Home) 
- [Kanban du projet](https://github.com/GoulvenC/GoulvenClech_10_02082021/projects/1)

## Organisation application

![diagramme représentant le lien entre les pages](assets/app.drawio.png)

L'application se compose pour l'instant d'une [page de connection](https://github.com/GoulvenC/GoulvenClech_10_02082021/wiki/Page-de-connection) menant à un [tableau de bord](https://github.com/GoulvenC/GoulvenClech_10_02082021/wiki/Page-tableau-de-bord). Une sidebar permet ensuite de naviguer entre le tableau de bord, un [calendrier](https://github.com/GoulvenC/GoulvenClech_10_02082021/wiki/Page-tableau-de-bord), la [liste des tâches](https://github.com/GoulvenC/GoulvenClech_10_02082021/wiki/Page-tableau-de-bord) et le [messagerie instantanée](https://github.com/GoulvenC/GoulvenClech_10_02082021/wiki/Page-tableau-de-bord) (chat). Deux types d'utilisateurs sont possibles, enseignants ou apprenants, les utilisateurs non enregistrés n'ont pas accès à l'application au delà de la page de connection.

## Stack technique

Une première proposition de stack, à discuter avec le client en fonction du budget et des exigences en termes de fiabilité / disponibilité.

***Front end :*** Application React, possibilité de passer mobile facilement via React native, technologie moderne et facile de recruter. Je recommanderais TypeScript ou ReScript, pour un code plus fiable et maintenable. Tailwind CSS (et UI ?) pour le style. GraphQL pour communiquer avec le back end sans fetch toute l'API et typer statiquement les requêtes.

***Back end :*** Simple API qui va gérer plusieurs tables de la DB : utilisateurs (avec son profil, ses contacts, etc), tâches, événements... Relativement simple, peut-être fait dans la technologie qui plait le plus aux devs déjà dans l'équipe et sur laquelle on peut recruter facilement.

***Back end chat :*** Application Elixir pour profiter de la haute disponibilité et de la fiabilité de la VW BEAM de Erlang dans un langage moderne et une syntaxe Ruby-like. Potentiellement utiliser Phoenix / Phoenix Liveview pour le rendu.  

***Database :*** PostGreSQL si Elixir. Stocke les données des deux back ends.