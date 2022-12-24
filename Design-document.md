# Design document pour l'application ChatThat

## Introduction:

ChatThat est une application d'apprentissage des langues basée sur React, NextJS et Tailwind qui permet à l'utilisateur de générer des conversations de la vie réelle dans deux langues et de y répondre (principalement à l'aide de la voix). Les conversations sont générées par l'IA, de sorte que nous pouvons demander n'importe quelle conversation que nous souhaitons et en obtenir un nombre illimité.

## Workflow:

1. L'utilisateur peut taper une demande ou une situation dans une zone de texte et valider pour lancer une requête à l'API GPT.
2. L'API GPT retourne une liste de conversations imaginées basées sur la demande de l'utilisateur, qui sont classées par ordre de difficulté / complexité.
3. L'utilisateur peut sélectionner une des conversations proposées et être redirigé vers la page de chat correspondante.
4. Sur la page de chat, la description de la conversation est affichée en haut de la page. En dessous, une conversation est affichée dans deux langues (langue de l'utilisateur à gauche et langue à apprendre à droite).
5. Le premier message de la conversation est affiché dans les deux langues. Le deuxième message est affiché uniquement dans la langue de l'utilisateur et l'utilisateur doit entrer le texte correspondant dans la partie droite (langue cible).
6. L'utilisateur entre son texte dans la partie de droite et valide pour générer la prochaine phrase de la conversation dans les deux langues et masquer la langue cible pour que l'utilisateur puisse y entrer son texte et le valider à nouveau.
7. Cette étape est répétée jusqu'à ce que la conversation soit terminée.
8. Une fois la conversation terminée, l'application affiche le score de l'utilisateur pour cette conversation (en fonction de sa capacité à traduire correctement) et affiche à nouveau la liste de conversations disponibles pour que l'utilisateur puisse en sélectionner une autre s'il le souhaite.

## Ce que l'app propose:

ChatThat offre une expérience interactive d'apprentissage des langues qui permet à l'utilisateur de générer et de participer à des conversations de la vie réelle dans deux langues de son choix. Les conversations sont générées par l'IA, ce qui permet à l'utilisateur de demander n'importe quelle conversation qu'il souhaite et d'obtenir un nombre illimité de conversations différentes. L'application affiche également le score de l'utilisateur pour chaque conversation afin qu'il puisse suivre ses progrès et cible les domaines à améliorer.

## Tech stack:

- React: framework JavaScript utilisé pour le développement de l'interface utilisateur de l'application.
- NextJS: framework basé sur React qui permet de développer des applications web server-rendered ou statiques.
- Tailwind: framework de design CSS utilisé pour la mise en forme de l'application.
- API OpenAI GPT: utilisée pour générer les conversations à partir de la demande de l'utilisateur.
- Backend (à venir) : sera utilisé pour gérer la monétisation, les utilisateurs, etc.
- Options de paiement (à venir) : seront mises en place pour permettre à l'utilisateur d'accéder à des fonctionnalités premium.

## Future developments:

- Création d'un backend pour gérer la monétisation, les utilisateurs, etc.
- Ajout de fonctionnalités de personnalisation de l'expérience de l'utilisateur, comme la possibilité de sélectionner des thèmes de conversation préférés ou d'ajuster la difficulté des conversations.
- Intégration de fonctionnalités de suivi de l'apprentissage, telles que des statistiques sur les progrès de l'utilisateur et des conseils sur les domaines à améliorer.
- Mise en place d'options de paiement pour accéder à des fonctionnalités premium, comme des conversations plus avancées ou l'accès à des thèmes de conversation spécifiques.
- Expansion de la couverture des langues disponibles pour l'apprentissage.
- Ajout de fonctionnalités de communication avec d'autres utilisateurs, comme la possibilité de participer à des conversations en temps réel avec des personnes parlant la langue cible.
- Développement d'une version mobile de l'application.
