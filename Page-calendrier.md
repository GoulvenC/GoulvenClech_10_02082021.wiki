**Objectif :**

Page de calendrier, sur laquelle s’affichent les différents événements, rendez-vous de l’utilisateur. Permet également aux enseignants de créer des événements

**Questions au client :**

- Les étudiants peuvent-ils créer des événements ?
- Les dates de rendu des tâches apparaissent ?

**Composants à développer :**

- Calendrier + navigation calendrier
- Composant événement
- Modale création événement
- Sidebar (globale)

## User stories

### En tant qu'utilisateur, je veux lire mes évenements du mois : 

Etant sur la page calendrier

Alors tout mes événements du mois s'affiche sur le calendrier

### En tant qu'utilisateur, je veux voir mes événements d'un autre mois : 

Etant sur la page calendrier

Quand je clique sur le bouton suivant ou précédent en haut du calendrier, de part et d'autre du nom du mois en cours

Alors le calendrier me montre les événements d'un mois différent

### En tant qu'utilisateur, je veux acceder à la création d'évenement : 

Etant sur la page calendrier

Quand je clique sur le bouton "Créer un évenement"

Alors une modale s'ouvre avec un formulaire pour créer un événement et un bouton de confirmation

### En tant qu'utilisateur, je veux créer un événement personnel : 

Etant sur la modale création d'événement

Quand je remplis les champs obligatoires du formulaire et que je clique sur le bouton de confirmation

Alors je suis de retour sur le calendrier, et l'événement apparait à la date prévue

### En tant qu'enseignant, je veux inviter des personnes à un événement : 

Etant sur la modale création d'événement

Quand je remplis les champs obligatoires du formulaire, j'ajoute les adresses mails / identifiants des étudiants à inviter dans le champ "Invitations", et que je clique sur le bouton de confirmation

Alors je suis de retour sur le calendrier, et l'événement apparait à la date prévue avec les invités

### En tant qu'utilisateur, je veux supprimer un événement : 

Etant sur la page calendrier

Quand je clique sur l'incone poubelle d'un événement et que je confirme 

Alors je suis de retour sur le calendrier, et l'événement a disparu

## Diagramme cas d'usage

![](assets/calendrier-usage.drawio.png)