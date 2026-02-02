# LimeVote - BDE Polytech Grenoble
<img src="assets/banner.png">

LimeVote BDE PG est un modèle de thème et de questionnaire destiné à être utilisé avec LimeSurvey pour le vote de la liste proposée au renouvellement du Bureau lors des assemblées générales de printemps du BDE Polytech Grenoble. Il a été développé pendant le mandat 2022-2023 et utilisé pour la première fois pour l'élection du mandat 2023-2024.

> MàJ 02-2026 : avant de publier ce guide qui prenait la poussière sur mon disque dur, j'ai mis à jour le thème pour le rendre compatible avec les nouvelles versions de LimeSurvey.

## Fondements et besoins 
Dans le cadre des élections des campagnes, deux modalités de vote étaient envisageables : le vote en _présentiel_ et le vote à _distance_.

Le vote en présentiel présente des avantages évidents en termes de convivialité et de symbolique. Cependant, il implique une logistique lourde : membres du BDE pour encadrer le scrutin, garantir son intégrité, gérer les créneaux de vote, etc. À cela s'ajoutent des contraintes importantes : élèves en alternance, départs en stage, différents campus. Ces facteurs rendent l'organisation d'un vote physique complexe.

Le recours au vote en ligne s'est imposé comme une solution plus souple et inclusive.

Afin de garantir un scrutin fiable et simple à administrer, plusieurs exigences ont été définies :
- _Unicité du vote_ : chaque participant ne doit pouvoir voter qu'une fois. LimeSurvey permet de restreindre le nombre de réponses à une soumission unique par personne.
- _Restriction aux membres_ : le vote doit être réservé aux adhérents. Le système d'invitations de LimeSurvey permet de contrôler l'accès au scrutin.
- _Gestion de plusieurs sujets_ : le scrutin doit pouvoir couvrir plusieurs décisions ou élections simultanément. LimeSurvey autorise l'ajout d'un nombre illimité de questions.
- _Dépouillement rapide et fiable_ : les résultats doivent être facilement exploitables, avec la possibilité de suivre l'évolution du scrutin en temps réel.

## Installation

Une instance [LimeSurvey](https://www.limesurvey.org/fr) est nécessaire. La solution retenue à l'époque avait été d'héberger la [Community Edition](https://community.limesurvey.org/) (CE) sur un VPS le temps de l'élection.  
Un sous-domaine **vote**.bdepolytechgrenoble<!---->.fr pointant vers le serveur web servant LimeSurvey avait été mis en place.

Avant de mettre en ligne ce guide, j'ai pris le soin de reproduire l'installation sur une version moderne (6.16.5) de LimeSurvey CE. Je mets à disposition un fichier [docker-compose](https://docs.docker.com/compose/), mais libre à vous de l'installer directement sur l'hôte en suivant la [documentation officielle](https://www.limesurvey.org/manual/Installation_-_LimeSurvey_CE/fr).

### Importation du thème
Ces instructions et toutes les suivantes s'effectuent sur l'interface administrateur de LimeSurvey. Depuis le gestionnaire des thèmes accessible avec le bouton <img src="assets/btn-themes.png" alt="Bouton du gestionnaire des thèmes de LimeSurvey représenté par un pot de peinture" width="20px">, importer le fichier `bdepg_limevote.zip` grâce à la fonction <img src="assets/btn-import.png" alt="Bouton envoyer et installer" width="90px">.

Les instructions pour personnaliser le thème se trouvent [ici](#personnalisation).

## Configuration
Cette section présente des _suggestions_ de configuration ; il est possible de personnaliser selon les besoins. Je ne garantis pas que les suggestions fonctionnent dans 100 % des cas, mettre les mains dans le cambouis peut être nécessaire.

Les paramètres généraux sont accessibles depuis le tableau de bord de l'administration via le bouton
<img src="assets/btn-settings.png" alt="Bouton des paramètres de LimeSurvey représenté par une roue dentée." width="20px">. 
- _Général_ : modifier le nom du site et passer en mode maintenance avec verrouillage strict le temps de la configuration. Sélectionner le thème nouvellement installé comme thème par défaut.
- _Paramètres du courrier électronique_ et _Paramètres de rejet_ : à l'époque, le BDE utilisait [Google Workspace for non profits](https://www.google.com/nonprofits/offerings/workspace/), il a donc été facile de créer une adresse courriel dédiée. Choisir les configurations `SMTP` et `IMAP` et remplir avec les informations du fournisseur de courriel (exemples : [Workspace](https://support.google.com/a/answer/176600?hl=fr), [OVHCloud](https://help.ovhcloud.com/csm/fr-ca-mx-plan-getting-started?id=kb_article_view&sysparm_article=KB0051922)). Il est primordial de s'assurer que l'envoi de courriels fonctionne. Attention aux limites d'envoi de votre fournisseur.
- _Sécurité_ : forcer HTTPS une fois que le certificat est correctement configuré (dans une stack moderne avec un reverse proxy, ça se fait généralement automatiquement). 
- _Langues_ : définir le français par défaut et cacher toutes les autres.

## Utilisation
Deux types de questions sont pertinentes pour une plateforme de vote : les questions à choix unique, généralement utilisées pour le choix de la liste officielle, et les questions à classement pour les fake-listes.

Un modèle de questionnaire (`demo.lss`) est mis à disposition et peut être importé lors de la création d'un nouveau questionnaire. **Note** : ce questionnaire a des options activées ne pouvant pas convenir à tous les cas de figure, vérifiez bien ce que vous en faites.

### Ouverture de session
Le modèle de questionnaire requiert un code d'accès (pour identifier le votant) et la réponse à une question mathématique. Lorsqu'un votant utilise le lien qui lui est envoyé par courriel, le code d'accès est automatiquement rempli.
<img src="assets/login.png">

### Question à choix unique
<img src="assets/qtn-scq.png" alt="Capture d'écran montrant un exemple de question à choix unique.">

### Question à classement
<img src="assets/qtn-rank.png" alt="Capture d'écran montrant un exemple de question à classement.">

### Importation des participants et envoi des courriels

#### Importer les participants
Je conseille l'importation en masse à partir d'un fichier CSV (export Excel ou autre logiciel de gestion d'adhérents). Malgré la présence d'un validateur de courriels, il est toujours préférable de s'assurer en amont de la qualité des données que l'on va donner à LimeSurvey. Il faut s'assurer de mapper correctement nom, prénom et courriel.  
Pour ajouter des participants individuellement, on utilise la fonction <img src="assets/btn-add-contact.png" width="100">.

L'importation peut être plus ou moins longue selon la taille du fichier. Une fois l'importation terminée, les jetons d'accès sont générés. Si ce n'est pas le cas, utiliser le bouton prévu à cet effet. Chaque jeton est unique et permet de s'assurer que seules les personnes autorisées peuvent voter, et ce une seule fois.

En fonction de la configuration de PHP et de votre serveur web, il est possible que vous ayez à effectuer l'importation en plusieurs fois.

#### Activer le questionnaire
Pour envoyer les courriels de participation et recevoir les réponses, il faut activer le questionnaire, en activant bien l'option _accès restreint_.

<img src="assets/restricted.png" width="50%">

#### Envoyer les courriels
Cela se passe dans le menu _Inviter et rappeler_, puis _Envoyer les courriels d'invitation_. Pour le faire individuellement, il faut utiliser l'option _Action_ dans le tableau des participants.
<img src="assets/send-mail.png">

Le courriel configuré dans le questionnaire apparaît ; les champs dynamiques `{FIRSTNAME}`, `{SURVEYURL}` et `{TOKEN}` sont modifiés pour chaque participant.

Si tout se passe bien, voilà ce que les participants vont recevoir.
<img src="assets/mail-ok.png">

#### Envoyer un rappel
LimeSurvey permet d'envoyer des courriels de rappel aux personnes qui n'ont pas encore voté ; c'est une option qui peut être intéressante. Le principe est le même que pour le courriel initial.

## Personnalisation

Il est possible de personnaliser le modèle. J'ai essayé de rendre les choses simples en incluant les options de base directement dans l'interface de gestion du thème. Pour une modification plus poussée, des connaissances en HTML et CSS sont nécessaires, [Twig](https://twig.symfony.com/) est un plus [^1].

[^1]: Petit disclaimer : les templates LimeSurvey sont plutôt bordéliques, avec des blocs Twig imbriqués dans tous les sens et des injections de code un peu sauvages ; j'ai adapté un thème existant, le code résultant n'est pas le plus simple à suivre.

### Descriptions et courriels
Les descriptions des questions sont éditables depuis chaque question. Les courriels sont personnalisables à partir du menu _Modèles de courriels_. Enfin, la page d'accueil et de remerciement peuvent être modifiées depuis la page _Éléments de texte_.

### Logo du BDE
Pour modifier le logo, il faut se rendre dans la section _Images_ des options du thème.

### Couleur principale
Pour modifier la couleur principale (utilisée sur les boutons, les liens et autres éléments de couleur visibles par les utilisateurs), il faut se rendre dans la section _Couleurs_ des options du thème. La couleur principale par défaut est `#024474`.

## Conseils
Avant de vous lancer, il est important de tester le fonctionnement de LimeSurvey : la création de questionnaires et leur configuration, l'envoi de courriels et la gestion des résultats. Faites voter les membres du BDE pour une élection fictive et ajoutez des adresses courriel incorrectes pour observer la réaction de LimeSurvey.

## Licence
Ce thème est dérivé du thème _Vanilla_ de LimeSurvey.  
Il est distribué sous licence GPL-2.0-or-later, conformément à la licence du projet LimeSurvey.
