---
layout: "article"
lang: "fr"
slug: "intro"
title: "Introduction : passer de l'usage de l'IA à la gestion d'agents — résumé"
desc: "Résumé de l'introduction : la différence entre un assistant de conversation, un flux de travail fixe et un agent, ce qui change dans le travail, pourquoi l'humain garde l'objectif et la responsabilité, et un court exercice pour choisir une tâche."
og: "/og-intro.png"
available: [ar, en, fr]
permalink: "/fr/intro.html"
---

<p class="lead">Le livre ne commence pas par « comment utiliser l'IA ? ». Il commence par une question plus difficile : quel résultat je veux, quelle part du travail je peux confier à un système, et comment je vérifierai ce qu'il a fait.</p>

<figure>
<svg viewBox="0 0 760 144" role="img" aria-label="Trois questions avant de déléguer un travail" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Quel résultat je veux</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">et qui l’utilise</text>
<rect x="265" y="28" width="230" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Combien je délègue</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">et ce qui me reste</text>
<rect x="515" y="28" width="230" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Comment je vérifie</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">ce qui a été fait</text>
</g></svg>
<figcaption>Dessiné pour ce site : les trois questions par lesquelles l’introduction commence avant toute délégation.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 300" role="img" aria-label="Trois niveaux : conversation, flux de travail, agent" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="15">
<rect x="30" y="40" width="200" height="90" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="70" text-anchor="middle" fill="#0d3b66" font-weight="700">Conversation</text>
<text x="130" y="95" text-anchor="middle" fill="#33414f">vous menez chaque étape</text>
<text x="130" y="115" text-anchor="middle" fill="#5b6773" font-size="13">rédiger, résumer, demander</text>
<rect x="280" y="40" width="200" height="90" rx="10" fill="#eef5f9" stroke="#1d7874"/>
<text x="380" y="70" text-anchor="middle" fill="#0d3b66" font-weight="700">Flux de travail</text>
<text x="380" y="95" text-anchor="middle" fill="#33414f">étapes fixées d'avance</text>
<text x="380" y="115" text-anchor="middle" fill="#5b6773" font-size="13">des règles qui s'exécutent dans l'ordre</text>
<rect x="530" y="40" width="200" height="90" rx="10" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/>
<text x="630" y="70" text-anchor="middle" fill="#0d3b66" font-weight="700">Agent</text>
<text x="630" y="95" text-anchor="middle" fill="#33414f">choisit outils et étapes</text>
<text x="630" y="115" text-anchor="middle" fill="#5b6773" font-size="13">dans les limites reçues</text>
<path d="M240 85H270" stroke="#8aa4b8" stroke-width="2" marker-end="url(#fr)"/>
<path d="M490 85H520" stroke="#8aa4b8" stroke-width="2" marker-end="url(#fr)"/>
<defs><marker id="fr" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 z" fill="#8aa4b8"/></marker></defs>
<text x="380" y="180" text-anchor="middle" fill="#0d3b66" font-weight="700">L'autonomie croît vers la droite</text>
<text x="380" y="205" text-anchor="middle" fill="#5b6773" font-size="14">et plus elle croît, plus il faut des limites, une relecture et une trace</text>
<line x1="40" y1="230" x2="720" y2="230" stroke="#e2e8ee" stroke-width="2"/>
<text x="40" y="255" fill="#5b6773" font-size="13">Règle simple : commencez par la solution la plus simple qui donne un résultat acceptable</text>
</g></svg>
<figcaption>Dessiné pour ce site : la progression décrite dans l'introduction, de la conversation au flux de travail puis à l'agent.</figcaption>
</figure>

## D'un outil isolé à une façon de travailler

Un outil améliore une étape : rédiger une réponse, ordonner des idées, extraire des points d'un fichier. Un système relie cette étape à un objectif plus large. Il part d'un message client, rassemble les informations de commande, classe la question, prépare une réponse, puis la présente à une personne pour relecture. La valeur ne vient pas du nombre d'outils possédés. Elle vient du fait que le travail circule clairement entre eux, sans que personne ne perde de vue qui est responsable en chemin.

Le livre met en garde contre l'inverse. Ajouter de l'IA à un processus que personne ne comprend a tendance à accélérer la confusion plutôt qu'à la dissiper. Si vous ne savez pas décrire comment les demandes sont traitées aujourd'hui, ajouter un agent ne rendra pas le processus solide.

## Conversation, agent et flux de travail

La première partie sépare trois choses souvent confondues. Un modèle de langage est la technologie qui produit une sortie adaptée à son contexte. Un assistant de conversation est une interface pour lui parler par messages : il explique, rédige et résume, mais il ne devient pas un agent simplement parce qu'une réponse semble intelligente ou assurée.

Un agent est un système à qui l'on confie une tâche à accomplir, capable d'utiliser des outils ou des services hors de la conversation : interroger une source de données, créer un enregistrement, envoyer une demande à un autre système. Il choisit ses outils selon l'état de la tâche, à l'intérieur des limites et des consignes reçues.

Un flux de travail classique est un ensemble d'étapes fixées d'avance. Il peut inclure un modèle de langage dans une étape, pour résumer ou classer, sans que tout le système devienne un agent. La vraie différence n'est pas la présence d'IA. C'est qui choisit l'étape suivante : des règles fixes, ou un système qui décide dans l'autorité qui lui a été donnée.

Le livre souligne aussi que ces frontières ne portent pas le même nom sur toutes les plateformes, donc un nom de produit ne prouve rien. Demandez plutôt : le système choisit-il ses outils ? Reçoit-il le résultat de ce qu'il a exécuté ? Peut-il modifier son plan ou s'arrêter ? Qui approuve les actions qui ont des conséquences ? Une distinction pratique que le livre répète : entre un agent qui propose une action et l'action qui se produit réellement, car appeler un outil ne signifie pas en soi que quelque chose a été fait.

## Ce qui change dans le travail

Quand une personne confie une étape à un système, l'effort se déplace plutôt qu'il ne disparaît. Le temps passé à rédiger des textes répétitifs et à faire circuler des données entre les écrans diminue. Le temps passé à définir précisément ce que l'on veut, à examiner les exceptions, à corriger les consignes et à surveiller la qualité augmente. La responsabilité ne s'évapore pas non plus. Elle passe de l'exécution de chaque action à la conception du processus et à sa surveillance.

Le livre définit la productivité comme une amélioration du résultat qui compte réellement pour le travail, en tenant compte du temps, du coût, des erreurs et des reprises. Des dizaines de brouillons que l'équipe réécrit ne sont pas de la productivité. Une étape routinière devenue plus courte, mais qui ajoute du risque ou de longues relectures, peut n'être aucun gain.

Les tâches diffèrent aussi par ce que coûte une erreur. Suggérer un titre pour une publication est facile à relire. Envoyer un message à un client ou modifier des coordonnées de compte a un effet direct. Plus la conséquence est lourde, ou plus l'annulation est difficile, plus l'autorité doit être étroite et plus le travail a besoin d'une approbation ou d'un contrôle.

## L'humain fixe l'objectif et porte la responsabilité

Un agent ne décide pas seul de ce qui compte pour votre projet. Une personne fixe le résultat, explique le contexte absent des données, décide des limites acceptables, et reste responsable des conséquences qui touchent les clients, l'argent ou la réputation. Ce n'est pas un travail temporaire en attendant que le système devienne plus intelligent. Cela fait partie de la conception.

Un responsable doit transformer des attentes générales en conditions vérifiables. « Un service client rapide » ne précise rien. « Classer le message, extraire le numéro de commande s'il existe, préparer une réponse à partir de la politique de retour, et ne rien envoyer avant relecture humaine » rend les étapes et les limites explicites, et cette description doit elle-même être testée.

Une partie du travail consiste à savoir quand le système doit s'arrêter. Quand les données se contredisent, quand un client demande une exception, ou quand une action est difficile à annuler, il doit exister un moyen clair de confier le cas à une personne. Un transfert n'est pas automatiquement un échec. Il peut être le bon résultat d'un système qui connaît le bord de son autorité.

## Des attentes réalistes avant de déléguer

Un agent n'est pas un employé qui comprend tout seul l'intention de l'entreprise, ni une boîte qui garantit que chaque sortie est juste. Il peut mal lire une demande, s'appuyer sur trop peu d'informations, ou utiliser un outil au mauvais moment, et une petite erreur peut se multiplier si elle traverse plusieurs étapes sans contrôle. La délégation est donc progressive : une tâche étroite, une sortie vérifiable, puis des permissions plus larges quand l'expérience montre que la qualité tient.

Tout problème n'a pas besoin d'un agent non plus. Les systèmes plus autonomes peuvent coûter plus de temps et d'argent, tandis qu'un flux de travail fixe apporte régularité et prévisibilité sur des tâches claires. Les agents conviennent aux cas ouverts où le nombre d'étapes est difficile à prévoir ou dont le chemin ne peut pas être fixé d'avance. Mesurer le succès en comptant les agents est une erreur : un seul agent qui fait un travail clair peut être plus utile qu'une série d'agents qui se transmettent des sorties contradictoires.

## Deux exemples hypothétiques

Une petite boutique veut répondre aux questions de livraison. Elle commence par un assistant qui prépare des réponses à partir d'une politique écrite, avec une personne qui relit avant tout envoi. Si une question exige le statut d'une commande précise, on ajoute un outil qui lit les données d'expédition. Envoyer un dédommagement ou changer une adresse de livraison reste sous approbation humaine au début. L'autorité grandit de la rédaction vers la consultation, et ne saute pas directement à l'argent.

Une équipe de contenu reçoit bien plus d'idées de sujets qu'elle ne peut en utiliser. Un flux de travail fixe qui enregistre chaque idée dans un tableau et prévient l'éditeur suffit, avec un modèle utilisé à l'étape de tri. Un agent qui choisit ses propres outils ne devient nécessaire que lorsque la tâche demande de chercher dans plusieurs sources, d'identifier ce qui manque et de proposer l'étape suivante.

## Carte du livre

Le livre commence par construire une compréhension de ce qu'est un agent et de la manière dont un responsable doit penser la délégation et les résultats. Il passe ensuite à la conception d'une équipe numérique souple, à l'écriture de consignes testables, puis au choix des outils et à leur connexion aux données et aux systèmes. Il met ensuite ces idées en pratique commerciale et dans l'évaluation d'opportunités de service ou de revenu sans supposer un profit garanti, avant d'aborder le risque, la mesure et un projet complet, et enfin les compétences utiles à un responsable à mesure que les outils changent.

## Un court exercice : choisissez une tâche

Le livre propose un exercice court. Choisissez un travail que vous répétez et écrivez cinq réponses.

1. Quel est le résultat final que vous voulez, et qui l'utilisera ?
2. Quelles sont les étapes actuelles, et lesquelles demandent du jugement ou une connaissance du contexte ?
3. Quel est le plus petit niveau d'aide qui testerait l'idée : une conversation, une étape automatisée, ou un agent ?
4. Quelle action le système ne doit-il jamais faire sans approbation ?
5. Quel signal allez-vous mesurer, et quel type d'erreur vous ferait arrêter l'expérience ?

Le but n'est pas de concevoir toute une équipe. C'est de décrire la tâche telle qu'elle est et de trouver un endroit où tester sans risque.

## Résumé de l'introduction

Gérer des agents commence par la compréhension du travail, pas par la collecte d'outils. La conversation aide à produire une réponse, un flux de travail exécute des étapes connues, et un agent a la latitude de choisir des étapes ou des outils dans des limites. La personne fixe l'objectif, le contexte et les permissions, relit les actions qui pèsent, et porte la responsabilité de la décision. La valeur de l'automatisation se démontre en mesurant le résultat, pas en jugeant son air d'autonomie ou sa vitesse de réponse.
