---
layout: "article"
lang: "fr"
slug: "chapter-5"
title: "Chapitre 5 : les outils pour construire et gérer des agents — résumé"
desc: "Résumé du chapitre 5 : modèle, conversation, agent et flux de travail, les trois familles d'outils (assistants prêts et API, plateformes d'automatisation visuelle, frameworks de code), et comment comparer les coûts sans mélanger les unités."
og: "/og-chapter-5.png"
available: [ar, en, fr]
permalink: "/fr/chapter-5.html"
---

<p class="lead">Avant de choisir un nom dans une liste, décidez ce que vous construisez. Un modèle de langage est la partie qui comprend l'entrée et produit du texte ou une sortie structurée. Une interface de conversation permet à une personne de lui parler directement. Un agent reçoit un objectif et des outils qu'il peut demander à utiliser, peut décider de l'outil dont il a besoin et répéter des étapes jusqu'à un résultat ou une condition d'arrêt, et l'exécution réelle de l'outil reste la responsabilité du système qui relie le modèle à cet outil.</p>

<figure>
<svg viewBox="0 0 760 148" role="img" aria-label="Trois familles d’outils" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Assistants et API</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">les plus rapides à tester</text>
<rect x="265" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Plateformes visuelles</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">relient des services existants</text>
<rect x="515" y="28" width="230" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Frameworks de code</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">plus de contrôle, plus d’entretien</text>
</g></svg>
<figcaption>Dessiné pour ce site : les trois familles que compare le chapitre 5.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 148" role="img" aria-label="Trois unités à ne pas mélanger dans un calcul de coût" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Ce que compte la plateforme</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">exécutions ou crédits</text>
<rect x="265" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Ce que compte le fournisseur</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">appels au modèle</text>
<rect x="515" y="28" width="230" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Le temps de revue</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">souvent le plus gros poste</text>
</g></svg>
<figcaption>Dessiné pour ce site : les trois unités que le chapitre 5 sépare avant de comparer les coûts.</figcaption>
</figure>

## Modèle, conversation, agent, flux de travail

Un flux de travail est une suite d'étapes que le système exécute dans un ordre ou selon des règles fixées d'avance. Il peut contenir une étape d'IA, et cette étape ne transforme pas tout le flux en agent. Dans une commande de boutique hypothétique, l'arrivée d'une commande peut déclencher son enregistrement, l'envoi d'une confirmation et la création d'une tâche de préparation ; le chemin est connu et ne demande aucun modèle pour décider de l'étape suivante. Un agent de service client, à l'inverse, peut devoir lire un message ambigu, chercher le numéro de commande puis choisir le bon outil de consultation, et cette partie contient une décision pendant l'exécution.

Les deux se combinent : des règles fixes pour le transport, l'enregistrement et les approbations, et un agent dans un endroit étroit qui demande de l'interprétation de langage ou un choix entre alternatives. On ne commence pas avec une équipe de plusieurs agents simplement parce que le nom de la tâche semble ambitieux, car plus d'agents ajoutent de la coordination, du temps, du coût et des modes de panne supplémentaires. Essayez d'abord une étape de modèle, puis un agent avec des outils limités, et passez à la coordination de plusieurs agents seulement quand les tests montrent que la tâche demande des spécialités séparées, des frontières de permission différentes ou un traitement en parallèle.

## Trois familles d'outils

### Assistants prêts et API de modèles

Le point d'entrée habituel est une application de conversation utilisée sans programmation, et une plateforme peut aussi proposer des connexions à des services ou une API qui permet à votre propre programme d'envoyer des demandes au modèle et d'en recevoir les résultats. Avec une application prête, le produit se choisit selon la tâche et l'environnement ; avec une API, vous devenez responsable de la partie qui envoie les demandes et gère les outils et les résultats.

Ne confondez pas ce qu'une interface de conversation peut faire avec ce qu'une API ou une fonction d'agent précise peut faire, car ce que l'une sait faire ne se transpose pas automatiquement à l'autre. Le chapitre donne des exemples de la distinction : les agents d'espace de travail dans ChatGPT sont disponibles sur certains forfaits professionnels et diffèrent de la conversation ordinaire ; dans Claude, l'interface prête diffère de l'intégration programmée et certains connecteurs peuvent être expérimentaux ; dans Gemini, les tâches de l'application personnelle (avec des limites et des restrictions sur les comptes professionnels) diffèrent de l'API où c'est l'application hôte qui exécute les fonctions. La question pratique : est-ce que je veux un assistant pour un usage personnel, une intégration que je construis, ou une fonction disponible pour le compte de mon organisation ?

Cette famille convient pour tester vite une idée, écrire des consignes et des tâches limitées qui n'exigent pas de flux complexe entre plusieurs systèmes. Ses limites apparaissent quand il faut une répétition contrôlée sur beaucoup d'enregistrements, des conditions précises, un journal d'exploitation unique, ou la maîtrise complète de ce qui se passe après l'appel d'un outil. Une conversation avec le modèle ne signifie pas que l'action extérieure a eu lieu ; vérifiez son effet dans le système cible.

### Plateformes d'automatisation visuelle

Des plateformes comme n8n, Make et Zapier permettent de construire des flux qui relient des applications sous forme d'étapes visibles : un point de départ (un formulaire ou un message qui arrive), puis des actions et des conditions (lire un enregistrement, envoyer une alerte). Elles conviennent pour relier rapidement des services existants et voir l'ordre des étapes au lieu d'écrire tout un programme.

Un chemin visible n'est pas forcément un agent : si chaque événement mène à une suite connue d'étapes, c'est de l'automatisation classique même quand une étape résume avec un modèle. Un agent s'ajoute quand une tâche ne se traite pas par des règles fixes, comme interpréter une description libre puis choisir une action dans une liste fixe, tandis que le reste du flux demeure fixe et que l'agent ne reçoit pas de permissions plus larges que cet endroit n'en a besoin.

Chaque plateforme compte différemment : des exécutions chez n8n, des crédits chez Make, des tâches chez Zapier. Ne comparez pas deux chiffres avant de savoir ce que chacun compte, et comptez le nombre d'exécutions du flux, le nombre d'étapes et toute consommation séparée chez le fournisseur du modèle, car le prix de la plateforme seul ne révèle pas le coût de faire tourner un agent.

### Frameworks de code

Un framework est une bibliothèque ou un environnement de développement dans lequel un programmeur définit comment la tâche circule entre les étapes, quelles données restent conservées, et quand le modèle ou un outil est appelé. Il n'accorde pas forcément au modèle une autorité quelconque et ne fournit pas automatiquement chaque service extérieur : vous choisissez le fournisseur du modèle, mettez en place la connexion et les outils, testez le code et le surveillez.

Le chapitre donne deux exemples. <strong>LangGraph</strong> est un framework de bas niveau pour construire des applications à état, où le processus est représenté comme un graphe : les nœuds exécutent des étapes, les arêtes définissent les transitions, et un état partagé porte les données, avec la possibilité de mêler des étapes de code déterministes et des étapes pilotées par le modèle, de conserver l'état et de faire une pause pour relecture humaine. Il aide quand il faut des branches, des reprises ou un redémarrage à partir d'un point antérieur, mais il demande des compétences de programmation, la configuration du fournisseur de modèle, des tests et de la maintenance. <strong>CrewAI</strong> est un framework Python axé sur la coordination d'agents ayant des rôles ou des tâches spécialisés, avec la possibilité de définir le flux de travail, son état et ses branches. Choisir entre les deux n'est pas un concours avec un vainqueur ; cela dépend des compétences de l'équipe et de la forme de la tâche.

Le chapitre avertit aussi sur des détails pratiques : une bibliothèque peut être gratuite alors que l'hébergement et la surveillance autour sont des services séparés, une version auto-hébergée d'une plateforme visuelle ajoute une responsabilité de sécurité et d'exploitation, et avoir un flux ne signifie pas que chaque étape à l'intérieur est un agent séparé. Les licences et les forfaits changent, lisez-les sur leurs pages officielles.

## Comparer les coûts sans mélanger les unités

L'approche du chapitre consiste à écrire d'abord les unités : ce que compte la plateforme, ce que compte le fournisseur du modèle, et ce que coûte votre propre travail. Estimez ensuite un mois réaliste, pas un mois parfait : combien d'exécutions, combien d'étapes chacune, combien d'appels au modèle par exécution, et combien de temps de relecture une personne y passe.

Trois pièges sont nommés. Comparer un prix d'abonnement avec un prix à l'usage comme s'il s'agissait de la même chose. Oublier le temps de relecture et de correction, qui est souvent la ligne la plus lourde. Et supposer que l'option la moins chère à faible volume le reste quand le volume augmente, ou l'inverse.

## Résumé du chapitre

Décidez ce que vous construisez avant de nommer un produit : une étape de modèle, un flux de travail, un agent unique ou un ensemble coordonné. Les assistants prêts et les API sont le moyen le plus rapide de tester ; les plateformes visuelles relient des services existants et rendent l'ordre visible ; les frameworks de code donnent la maîtrise de l'état, des branches et des pauses au prix de la programmation et de la maintenance. Quelle que soit la famille, vérifiez ce que compte la plateforme, ce que compte le fournisseur, et ce que coûte la personne qui relit le livrable, et contrôlez les forfaits et licences sur les pages officielles plutôt que dans un résumé.
