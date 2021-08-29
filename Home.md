# Bienvenue sur la documentation de Learn@Home

Learn@Home est une application qui met en relation des enfants en difficulté scolaire avec des tuteurs bénévoles. Projet 10 de la formation OpenClassrooms "Développeur Front End".

***Ressources tiers :***

- la [maquette interactive](https://www.figma.com/file/dAm7MhasgXrfUIHmcs5rCQ/Learn%40Home) de l'application

- le [Kanban du projet](https://github.com/GoulvenC/GoulvenClech_10_02082021/projects/1)

## Organisation de la documentation

Chaque page de ce wiki correspond à une page de l'application, et contiens :

- Le rôle de la page

- Les questions qu'il reste à poser au client

- les user stories 

- un diagramme cas d'usage

## Réfléxion sur la technique

***Front end :*** Application React, possibilité de passer mobile facilement via React native, technologie moderne et facile de recruter. Je recommanderais TypeScript ou ReScript, pour un code plus fiable et maintenable. Tailwind CSS (et UI ?) pour le style. GraphQL pour communiquer avec le back end sans fetch toute l'API et typer statiquement les requêtes.

***Back end :*** Simple API qui va gérer plusieurs tables de la DB : utilisateurs (avec son profil, ses contacts, etc), tâches, événements... Relativement simple, peut-être fait dans la technologie qui plait le plus aux devs déjà dans l'équipe et sur laquelle on peut recruter facilement.

***Back end chat :*** Elixir.

***Database :*** PostGreSQL si Elixir. Stocke les données des deux back ends.