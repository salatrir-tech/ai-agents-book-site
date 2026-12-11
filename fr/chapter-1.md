---
layout: "article"
lang: "fr"
slug: "chapter-1"
title: "Chapitre 1 : comprendre l'univers des agents IA — résumé"
desc: "Résumé du chapitre 1 : modèle, assistant, agent et flux de travail, les pièces dont un agent est fait, la boucle planifier-agir-observer, les cinq niveaux d'autonomie, et quand l'automatisation simple suffit."
og: "/og-chapter-1.png"
available: [ar, en, fr]
permalink: "/fr/chapter-1.html"
---

<p class="lead">Une tâche numérique peut se faire en une seule conversation, par un flux automatisé fixe, ou par un agent qui choisit ses étapes et ses outils pendant qu'il travaille. Le bon choix part de la nature de la tâche, pas de l'attrait du mot « agent ».</p>

<figure>
<svg viewBox="0 0 760 144" role="img" aria-label="Cinq niveaux d’autonomie" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="-5" y="28" width="138" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="64" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Suggère</text>
<text x="64" y="82" text-anchor="middle" fill="#5b6773" font-size="11">sans exécuter</text>
<rect x="153" y="28" width="138" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="222" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Prépare</text>
<text x="222" y="82" text-anchor="middle" fill="#5b6773" font-size="11">puis revue</text>
<rect x="311" y="28" width="138" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Action limitée</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">après contrôle</text>
<rect x="469" y="28" width="138" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="538" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Choisit les étapes</text>
<text x="538" y="82" text-anchor="middle" fill="#5b6773" font-size="11">dans les limites</text>
<rect x="627" y="28" width="138" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="696" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Délégation large</text>
<text x="696" y="82" text-anchor="middle" fill="#5b6773" font-size="11">sous supervision</text>
</g></svg>
<figcaption>Dessiné pour ce site : l’échelle des cinq niveaux d’autonomie du chapitre 1.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 330" role="img" aria-label="Les pièces d'un agent et la boucle qu'il exécute" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="14">
<rect x="30" y="30" width="230" height="70" rx="9" fill="#eef5f9" stroke="#0d3b66"/><text x="145" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700">Modèle</text><text x="145" y="80" text-anchor="middle" fill="#5b6773" font-size="12">lit, propose, rédige</text>
<rect x="30" y="115" width="230" height="70" rx="9" fill="#eef5f9" stroke="#0d3b66"/><text x="145" y="143" text-anchor="middle" fill="#0d3b66" font-weight="700">Consignes et objectif</text><text x="145" y="165" text-anchor="middle" fill="#5b6773" font-size="12">ce qui compte comme fini, ce qui doit arrêter</text>
<rect x="30" y="200" width="230" height="70" rx="9" fill="#eef5f9" stroke="#0d3b66"/><text x="145" y="228" text-anchor="middle" fill="#0d3b66" font-weight="700">Outils</text><text x="145" y="250" text-anchor="middle" fill="#5b6773" font-size="12">lire ou écrire dans un autre système</text>
<rect x="520" y="115" width="210" height="70" rx="9" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/><text x="625" y="143" text-anchor="middle" fill="#0d3b66" font-weight="700">Orchestrateur</text><text x="625" y="165" text-anchor="middle" fill="#5b6773" font-size="12">exécute, arrête, demande validation</text>
<path d="M265 65 L515 140" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#e1)"/>
<path d="M265 150 H515" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#e1)"/>
<path d="M265 235 L515 175" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#e1)"/>
<defs><marker id="e1" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 z" fill="#8aa4b8"/></marker></defs>
<rect x="520" y="230" width="210" height="70" rx="9" fill="#fff" stroke="#0d3b66" stroke-dasharray="4 3"/><text x="625" y="258" text-anchor="middle" fill="#0d3b66" font-weight="700">Contexte et mémoire</text><text x="625" y="280" text-anchor="middle" fill="#5b6773" font-size="12">ce dont il a besoin maintenant, pas tout</text>
<path d="M625 205 V228" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#e1)"/>
<text x="380" y="320" text-anchor="middle" fill="#5b6773" font-size="12">La boucle : comprendre l'objectif, choisir une étape, agir, lire le résultat, décider</text>
</g></svg>
<figcaption>Dessiné pour ce site : les pièces d'un agent telles que le chapitre 1 les décrit.</figcaption>
</figure>

## Modèle, assistant, agent et flux de travail

Un modèle de langage est un programme qui apprend des régularités dans la langue puis produit du texte selon ce qu'il reçoit. C'est la partie qui comprend la demande et génère la réponse, mais il n'envoie pas d'e-mail et ne modifie pas un enregistrement dans une boutique tout seul. Il peut suggérer ce qu'il faudrait faire ; atteindre un service extérieur et exécuter l'action demandent une connexion et une permission.

Un assistant est une interface qui permet à une personne d'interagir avec un modèle, généralement par la conversation. Avoir une fenêtre de discussion ne transforme pas chaque usage en agent : si vous demandez une description de produit et recevez un paragraphe que vous collez vous-même, un modèle vous a aidé et le système n'a pas fait avancer la tâche.

Un agent est un système qui utilise un modèle pour décider de ce qu'il fera ensuite, dans un objectif connu et des limites connues. Il peut appeler des outils, lire leurs résultats et décider s'il a besoin d'une étape de plus. Un flux de travail est une suite d'étapes conçues à l'avance par une personne, généralement déclenchée par un événement ou une condition. Il peut inclure une étape qui utilise un modèle pour trier ou rédiger, et les étapes suivantes restent fixées d'avance.

La distinction pratique tient en une question : qui décide de l'étape suivante ? Si le concepteur a fixé l'ordre, les transitions et les résultats attendus, vous avez de l'automatisation. Si le modèle choisit entre des actions disponibles selon l'état et les résultats, vous avez un comportement d'agent. Beaucoup de systèmes combinent les deux : un flux fixe reçoit la demande, confie une partie ambiguë à un agent, puis reprend la main pour vérifier le résultat ou demander une validation humaine.

## De quoi un agent est fait

Un agent n'est pas un modèle magique qui travaillerait seul. C'est un agencement de pièces, chacune définissant un côté de sa capacité et de ses limites.

- <strong>Le modèle</strong> lit l'entrée, suggère l'étape suivante et écrit la sortie. Une intelligence apparente dans une réponse ne doit pas être confondue avec la détention d'une vraie permission.
- <strong>Les consignes et l'objectif</strong> décrivent le résultat voulu, le contexte, la forme de la sortie et ce que le système ne doit pas faire. « Gérer les clients » est un objectif vague. « Lire le message du client, décider s'il porte sur un statut de commande ou sur un produit, récupérer le numéro de commande si nécessaire, puis produire un brouillon de réponse sans l'envoyer » est une consigne qui peut être testée.
- <strong>Les outils</strong> sont les moyens d'atteindre une information ou une action hors du texte : chercher, lire un fichier, vérifier un stock, créer un brouillon d'e-mail. Un outil a des entrées, des sorties et des permissions, et sa capacité réelle est ce que le système lui a accordé, pas ce que son nom suggère.
- <strong>Le contexte</strong> est ce dont le modèle a besoin à cet instant : la demande, les consignes, l'information retrouvée, les résultats des outils et les messages antérieurs pertinents. Le contexte se choisit, il ne s'entasse pas, car un détail inutile rend la partie importante plus difficile à voir.
- <strong>La mémoire</strong> est le moyen de conserver une information pour plus tard, du journal de conversation aux préférences qui survivent entre les sessions. Toute tâche n'a pas besoin de mémoire longue, et une conservation inutile ajoute des choses à organiser et à protéger.
- <strong>L'orchestrateur</strong> gère l'échange entre le modèle et les outils : il envoie la demande, reçoit l'outil choisi et ses entrées, l'exécute si c'est autorisé, puis renvoie le résultat. Il peut arrêter la tâche à une limite, sur un échec d'outil, ou quand une personne doit approuver quelque chose.

Un point de gestion compte ici : ne donnez pas à un agent un accès en écriture à tous les systèmes sous prétexte qu'il a besoin de lire une information. Si son travail est de vérifier un statut de commande, un outil de lecture étroit suffit ; s'il doit envoyer une réponse, faites de l'envoi une étape séparée qui peut être relue.

## Comment un agent planifie, agit et apprend de ce qu'il voit

Faire tourner un agent se décrit comme une boucle de quatre mouvements : il comprend l'objectif et ce qui est disponible, choisit une étape ou un petit plan, exécute une action par un outil ou produit une réponse, puis lit le résultat et le compare à ce qu'il attendait pour décider si la tâche est finie ou demande encore du travail.

L'exemple de l'expédition en retard le montre. Le système lit le numéro de commande, appelle l'outil de la boutique, puis lit le résultat du transporteur. Si le résultat indique que l'adresse doit être précisée, il demande au client l'information manquante au lieu d'inventer une raison du retard. Si aucun outil de suivi n'est disponible ou si la commande ne peut pas être identifiée, l'observation est un signal pour s'arrêter ou escalader, pas une invitation à deviner.

Planifier ne veut pas dire écrire une longue liste avant chaque action. Un agent peut choisir une étape, examiner le résultat puis décider de la suivante, ce qui aide quand l'information n'est pas connue d'avance. Mais plus la boucle est longue, plus il y a de place pour dériver : on lui donne donc un cadre, un nombre maximal d'essais, des actions autorisées et des conditions de fin claires. En conception métier, le but n'est pas d'exposer tout ce qui se passe dans le modèle mais de rendre les étapes compréhensibles : quelle information a-t-il reçue, quel outil, qu'a renvoyé l'outil, et qu'est-ce qui l'a fait continuer ou s'arrêter ? Une trace des actions est plus claire à relire qu'une réponse finale seule.

Le chapitre donne l'exemple hypothétique d'une boutique de fournitures de café où un client demande si un moulin précis convient à sa machine. L'agent peut chercher les caractéristiques dans le catalogue, demander le modèle de machine s'il n'a pas été mentionné, puis comparer. Si une information manque, le bon comportement est une question précise ; si le catalogue n'énonce pas clairement la compatibilité, il dit que le catalogue ne l'établit pas et passe la question à une personne. Pas de remise, pas de modification de commande, pas de confirmation de compatibilité fondée sur des noms proches. La qualité d'un agent se voit à sa capacité de savoir quand avancer, quand demander et quand s'arrêter, pas au nombre d'outils qu'il sait appeler.

## Les niveaux d'autonomie : une échelle de conception, pas une propriété

L'autonomie est une échelle, pas quelque chose qu'un système possède ou non. Le chapitre propose cinq niveaux pratiques qui décrivent ce que le système décide, ce que coûte une erreur et où une personne intervient.

1. <strong>Suggérer, sans exécuter :</strong> l'agent lit la demande et donne une réponse ou une recommandation, et une personne réalise toute action extérieure. Convient au résumé et à la rédaction à faible risque.
2. <strong>Préparer et faire relire :</strong> il rassemble les données et prépare un brouillon ou remplit un formulaire, et une personne relit avant l'envoi ou l'enregistrement. Convient aux réponses clients et aux devis.
3. <strong>Exécution limitée après contrôle :</strong> il réalise une action définie selon une règle vérifiable, comme étiqueter un message ou enregistrer une demande claire, et les cas inhabituels restent en relecture.
4. <strong>Choisir ses étapes dans des limites :</strong> l'agent décide quel outil disponible utiliser et dans quel ordre, et le système l'arrête quand une limite est franchie ou qu'un effet important apparaît.
5. <strong>Délégation étendue sous supervision :</strong> il prend en charge une chaîne d'étapes plus longue, suit les résultats et escalade les exceptions, et demande des conditions d'arrêt, une trace et une relecture régulière. Cela ne signifie pas une autorité sans bornes.

Le niveau se choisit d'après les conséquences de l'action, pas d'après ce que le modèle a réussi lors d'un test réussi. Préparer un brouillon réversible est moins risqué qu'envoyer un engagement à un client, et lire un journal de stock compte moins que modifier une quantité. Le niveau évolue aussi avec la qualité des données et la vérifiabilité : si le système peut vérifier le résultat automatiquement, une étape limitée peut être autorisée ; si le succès dépend d'une interprétation floue, mieux vaut demander une précision ou confier la tâche à une personne.

## Les types d'agents dans le travail commercial

Les types se distinguent par le travail, pas par le nom de la plateforme, et un même produit peut en combiner plusieurs.

- <strong>Agent de recherche et de collecte :</strong> rassemble l'information des sources disponibles et la résume en montrant sur quoi il s'est appuyé, et ne comble pas un manque de preuve par une supposition.
- <strong>Agent de service client :</strong> classe le message, consulte le statut de la commande et prépare une réponse. Il peut envoyer des cas simples prédéfinis et transmettre une réclamation complexe à une personne. Rédiger la réponse et l'envoyer sont deux permissions différentes.
- <strong>Agent d'analyse :</strong> transforme des fichiers ou des données d'exploitation en observations et en questions à creuser, et la décision commerciale, comme changer un prix ou arrêter un produit, reste au propriétaire de l'entreprise.
- <strong>Agent de coordination :</strong> reçoit un objectif plus large, le découpe et oriente les parties vers des outils ou des sous-systèmes. La coordination n'exige pas une équipe d'agents indépendants ; un coordinateur avec un flux fixe et un point de relecture humaine suffit.
- <strong>Agent de production de contenu :</strong> aide à préparer une description de produit ou un brouillon de campagne à partir de caractéristiques approuvées, et ne publie pas directement quand le texte contient des affirmations à vérifier ou un engagement envers une marque.

Dans l'exemple du passage d'une question à un brouillon de support, le message indique que le produit est arrivé incomplet et que le client veut une solution aujourd'hui. L'agent établit que le message concerne une commande existante, trouve ou demande le numéro de commande, lit le dossier d'expédition, et prépare un brouillon qui énonce ce que le système sait et propose l'étape suivante selon la politique. Si le cas correspond à une règle claire, il place le brouillon devant une personne pour approbation ; si le dossier est contradictoire ou si la politique ne couvre pas le cas, il le transmet sans promettre de dédommagement.

## Quand l'automatisation simple suffit

Choisissez l'automatisation simple quand les étapes sont connues, les entrées structurées et la décision ne demande pas d'interprétation variable. Si chaque nouvelle commande exige le même message de confirmation dans la même forme, une règle qui envoie la confirmation à l'arrivée d'une commande est plus facile à tester qu'un agent qui décide chaque fois comment confirmer. L'automatisation rend aussi visible le point de panne : l'événement n'est pas arrivé, la connexion a échoué, ou la règle ne correspondait pas.

Choisissez un agent quand les cas diffèrent d'une demande à l'autre et que le système doit comprendre du texte ou du contexte, choisir un outil parmi plusieurs, ou continuer après un résultat inattendu. Ce n'est pas une permission de grande liberté : l'exécution peut rester sur un chemin contrôlé avec un choix limité à quelques options. Souvent, la meilleure conception est un mélange : des règles explicites pour les parties fixes, un modèle ou un agent pour la partie qui demande de l'interprétation, et une approbation humaine pour l'action qui pèse.

Avant d'ajouter un agent, décrivez la tâche en une phrase : quel événement la déclenche, quel résultat vous voulez, à quelle fréquence apparaissent des cas que la règle ne couvre pas, si le résultat peut être vérifié, et ce qui se passe si le système se trompe. Comparez dans chaque cas la qualité du résultat, le coût de fonctionnement et le temps de relecture avec ce qui existait avant l'automatisation.

L'exemple du chapitre : une boutique qui veut une alerte quand le stock atteint cinq unités est servie par une alerte automatique. Proposer une quantité d'achat à partir d'une demande variable, des délais fournisseurs et de la saisonnalité demande un modèle analytique ou un agent qui rassemble les facteurs et prépare une recommandation, et la décision d'achat a encore besoin de limites fixées par le propriétaire : fournisseurs approuvés, plafond de dépense, et peut-être une approbation avant l'envoi.

## Questions à poser avant de choisir une solution

- Les étapes de la tâche sont-elles fixes, ou changent-elles avec le sens de l'entrée ?
- Ai-je besoin d'une réponse seulement, ou d'une lecture ou d'une écriture dans un système extérieur ?
- Quels outils sont réellement nécessaires, et quelle est la plus petite permission dont chacun a besoin ?
- Quel résultat peut être vérifié avant que la tâche soit considérée comme finie ?
- Quels cas doivent arrêter l'exécution ou demander plus d'information ?
- Quelles actions demandent une approbation humaine avant de produire leur effet ?

## Résumé du chapitre

Le modèle génère une réponse, l'assistant fournit une interface, l'agent peut orienter ses étapes et utiliser des outils dans des limites, et le flux de travail exécute un ordre fixé d'avance. Un agent est fait d'un modèle, de consignes, d'outils, de contexte et, si besoin, de mémoire, avec un mécanisme d'orchestration qui exécute les appels et renvoie les résultats. L'autonomie se décline en niveaux fixés par l'effet de l'action et par sa vérifiabilité : là où les étapes sont claires et les entrées structurées, l'automatisation est plus simple ; là où les cas varient et où la décision demande de l'interprétation, la tâche peut mériter un agent limité ou une conception qui combine les deux.
