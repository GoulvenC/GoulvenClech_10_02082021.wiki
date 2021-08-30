# Bienvenue sur la documentation de Learn@Home

Learn@Home est une application qui met en relation des enfants en difficulté scolaire avec des tuteurs bénévoles. Projet 10 de la formation OpenClassrooms "Développeur Front End".

L'application se compose pour l'instant d'une [page de connection]() menant à un [tableau de bord](). Une sidebar permet ensuite de naviguer entre le tableau de bord, un [calendrier](), la [liste de tâche]() et le [messagerie instantanée]() (chat). Deux types d'utilisateurs sont possibles, enseignants ou apprenants, les utilisateurs non enregistrés n'ont pas accès à l'application au delà de la page de connection.

![diagramme représentant le lien entre les pages](assets/app.drawio.png)

## Organisation de la documentation

Chaque page de la documentation représente une page de l'application, pour chacune vous trouverez : -> les objectifs de la page -> les questions qu'ils restent à poser au client -> les composants principaux à développer -> les user stories de la page -> un diagramme cas d'usage

En dehors de la documentation, retrouvez :

- la [maquette interactive](https://www.figma.com/file/dAm7MhasgXrfUIHmcs5rCQ/Learn%40Home) de l'application
- le [Kanban du projet](https://github.com/GoulvenC/GoulvenClech_10_02082021/projects/1)

## Stack technique

Une première proposition de stack, à discuter avec le client en fonction du budget et des exigences en termes de fiabilité / disponibilité.

***Front end :*** Application React, possibilité de passer mobile facilement via React native, technologie moderne et facile de recruter. Je recommanderais TypeScript ou ReScript, pour un code plus fiable et maintenable. Tailwind CSS (et UI ?) pour le style. GraphQL pour communiquer avec le back end sans fetch toute l'API et typer statiquement les requêtes.

***Back end :*** Simple API qui va gérer plusieurs tables de la DB : utilisateurs (avec son profil, ses contacts, etc), tâches, événements... Relativement simple, peut-être fait dans la technologie qui plait le plus aux devs déjà dans l'équipe et sur laquelle on peut recruter facilement.

***Back end chat :*** Application Elixir pour profiter de la haute disponibilité et de la fiabilité de la VW BEAM de Erlang dans un langage moderne et une syntaxe Ruby-like. Potentiellement utiliser Phoenix / Phoenix Liveview pour le rendu.  

***Database :*** PostGreSQL si Elixir. Stocke les données des deux back ends.