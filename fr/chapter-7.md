---
layout: "article"
lang: "fr"
slug: "chapter-7"
title: "Chapitre 7 : bâtir une entreprise dirigée par une équipe d'agents — résumé"
desc: "Résumé du chapitre 7 : une entreprise virtuelle et son modèle, ce qui circule entre les rôles, le cycle de travail de la détection du client au suivi, les exceptions et l'escalade, les permissions et la relecture humaine, et l'exploitation quotidienne et hebdomadaire."
og: "/og-chapter-7.png"
available: [ar, en, fr]
permalink: "/fr/chapter-7.html"
---

<p class="lead">Avoir plusieurs agents ne crée pas une entreprise qui tourne toute seule. Ce qui rend un modèle gérable, c'est que chaque rôle sait ce qu'il reçoit, ce qu'il transmet, ce qu'il a le droit de faire, et quand il s'arrête pour demander une décision.</p>

<figure>
<svg viewBox="0 0 760 254" role="img" aria-label="Les six états d’une tâche" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="105" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="190" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Nouvelle</text>
<text x="190" y="82" text-anchor="middle" fill="#5b6773" font-size="11">pas commencée</text>
<rect x="295" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">En cours</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">quelqu’un la porte</text>
<rect x="485" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="570" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Attente d’info</text>
<text x="570" y="82" text-anchor="middle" fill="#5b6773" font-size="11">une question</text>
<rect x="105" y="138" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="190" y="168" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Attente de revue</text>
<text x="190" y="192" text-anchor="middle" fill="#5b6773" font-size="11">décision requise</text>
<rect x="295" y="138" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="168" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Terminée</text>
<text x="380" y="192" text-anchor="middle" fill="#5b6773" font-size="11">selon un critère</text>
<rect x="485" y="138" width="170" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="570" y="168" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Impossible</text>
<text x="570" y="192" text-anchor="middle" fill="#5b6773" font-size="11">avec une raison</text>
</g></svg>
<figcaption>Dessiné pour ce site : les six états de tâche que le chapitre 7 rend visibles à chaque rôle.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 330" role="img" aria-label="Le cycle de travail, de la question au suivi" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="12.5">
<rect x="18" y="30" width="130" height="56" rx="8" fill="#0d3b66"/><text x="83" y="54" text-anchor="middle" fill="#fff" font-weight="700">Message ou commande</text><text x="83" y="72" text-anchor="middle" fill="#dbe7f0" font-size="11">du site ou de l'e-mail</text>
<rect x="168" y="30" width="130" height="56" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="233" y="54" text-anchor="middle" fill="#0d3b66" font-weight="700">Coordinateur</text><text x="233" y="72" text-anchor="middle" fill="#5b6773" font-size="11">vérifie et oriente</text>
<rect x="318" y="30" width="130" height="56" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="383" y="54" text-anchor="middle" fill="#0d3b66" font-weight="700">Rôle spécialisé</text><text x="383" y="72" text-anchor="middle" fill="#5b6773" font-size="11">vente, support, opérations</text>
<rect x="468" y="30" width="130" height="56" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="533" y="54" text-anchor="middle" fill="#0d3b66" font-weight="700">Transmission documentée</text><text x="533" y="72" text-anchor="middle" fill="#5b6773" font-size="11">faits et leur source</text>
<rect x="618" y="30" width="116" height="56" rx="8" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/><text x="676" y="54" text-anchor="middle" fill="#0d3b66" font-weight="700">Décision humaine</text><text x="676" y="72" text-anchor="middle" fill="#5b6773" font-size="11">pour les effets d'argent</text>
<path d="M152 58H164" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a7)"/><path d="M302 58H314" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a7)"/><path d="M452 58H464" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a7)"/><path d="M602 58H614" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a7)"/>
<defs><marker id="a7" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 z" fill="#8aa4b8"/></marker></defs>
<rect x="18" y="120" width="346" height="70" rx="8" fill="#fdf2f2" stroke="#8c1c2b"/>
<text x="191" y="144" text-anchor="middle" fill="#8c1c2b" font-weight="700">Une exception n'est pas une erreur mineure</text>
<text x="191" y="164" text-anchor="middle" fill="#8c1c2b" font-size="11.5">données contradictoires · demande hors politique · échec répété</text>
<text x="191" y="182" text-anchor="middle" fill="#8c1c2b" font-size="11.5">s'arrêter, consigner, escalader vers le décideur</text>
<rect x="396" y="120" width="346" height="70" rx="8" fill="#fff" stroke="#0d3b66" stroke-dasharray="4 3"/>
<text x="569" y="144" text-anchor="middle" fill="#0d3b66" font-weight="700">Pas de relance sans contrôle</text>
<text x="569" y="164" text-anchor="middle" fill="#5b6773" font-size="11.5">action irréversible : regardez d'abord le résultat</text>
<text x="569" y="182" text-anchor="middle" fill="#5b6773" font-size="11.5">sinon expéditions et messages partent deux fois</text>
<rect x="18" y="212" width="724" height="96" rx="8" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="238" text-anchor="middle" fill="#0d3b66" font-weight="700">États d'une tâche : nouvelle · en cours · en attente d'information · en attente de relecture · terminée · impossible</text>
<text x="380" y="264" text-anchor="middle" fill="#5b6773" font-size="11.5">Chaque état a un propriétaire clair et une étape suivante ; une journée ne se ferme pas parce que le compteur est élevé</text>
<text x="380" y="288" text-anchor="middle" fill="#5b6773" font-size="11.5">La revue hebdomadaire demande : où une personne est-elle intervenue ? Quelles erreurs se répètent ? Quel changement tester ?</text>
</g></svg>
<figcaption>Dessiné pour ce site : le cycle de travail tel que le chapitre 7 le décrit.</figcaption>
</figure>

## D'une liste d'agents à un travail qui se relie

Le chapitre présente une petite boutique imaginaire de fournitures de bureau écologiques : les questions des clients arrivent par le site et par e-mail, la boutique a besoin de contenus qui expliquent ses produits, de commandes relues puis préparées, et d'informations qui aident le propriétaire à voir ce qui marche et ce qui bloque. Une partie de ce travail peut être confiée à des agents, mais avoir plusieurs agents ne crée pas une entreprise qui tourne toute seule.

Le chapitre traite l'agent comme un composant qui travaille dans des procédures définies, pas comme un employé autonome qui porte la responsabilité. Le propriétaire de l'entreprise reste responsable du but, de la politique, des promesses faites aux clients et des actions qui peuvent changer l'argent, le stock ou la réputation.

La conception part du résultat : un client trouve une information exacte, les bonnes commandes reçoivent un traitement adapté, et les problèmes inhabituels arrivent à une personne capable de les résoudre. On dessine ensuite le flux de travail, puis on décide si chaque partie a besoin d'un agent : une étape déterministe comme enregistrer une commande ou envoyer un avis fixe convient à l'automatisation ordinaire, classer un message ambigu ou résumer beaucoup de commentaires peut demander un modèle qui comprend la langue, et un agent qui choisit un outil ou décide entre des chemins devrait avoir des permissions plus étroites parce que sa marge de choix est plus large.

L'équipe numérique peut réunir un coordinateur de flux, un observateur du marché, un rôle de contenu et de marketing, un assistant commercial, un assistant de support, un assistant d'opérations de commande et un analyste de performance. Ce sont des rôles métier, pas forcément sept programmes séparés : dans une jeune entreprise, un agent peut traiter des tâches proches. Aucun rôle ne s'ajoute parce que son nom sonne utile, seulement quand il existe un travail continu avec des entrées claires et un livrable vérifiable.

## Ce qui circule entre les rôles

Une transmission est un ensemble d'informations qui passe d'un rôle à un autre pour que le destinataire puisse continuer sans deviner. Il ne suffit pas que l'agent marketing dise à l'agent commercial « il y a de l'intérêt pour les carnets » ; il joint un résumé précis : d'où vient la question, le type de produit, ce que le client a dit, s'il a demandé un prix ou des caractéristiques, et un lien vers le dossier d'origine si nécessaire. Ce qui n'est pas connu est dit aussi, car « inconnu » vaut mieux que combler le manque par une déduction.

Chaque tâche reçoit une courte fiche : identifiant, heure de création, source, objectif, entrées, action autorisée, livrable, niveau de confiance ou raison du doute, état actuel et rôle suivant. Cela n'implique pas un système complexe : la fiche peut être une ligne dans un tableur partagé, et l'important est que l'état soit visible et ne vive pas dans des conversations dispersées.

Les états utiles sont : nouvelle, en cours, en attente d'information, en attente de relecture humaine, terminée, impossible à faire. Chaque état a un propriétaire clair et une étape suivante. Si une tâche attend une relecture, celle-ci doit montrer ce qui demande une décision, les options et l'effet de chaque option ; si elle est impossible, elle a besoin d'une raison, comme une connexion échouée à la source de données ou des informations de stock contradictoires.

Dans la gestion des commandes, l'état de la commande est tenu à part de l'état du paiement, de la préparation et du retour. Le mot « ouverte » seul ne dit pas à l'équipe quoi faire ; la commande peut demander une confirmation de paiement, une préparation ou un retour traité. Chaque transmission porte une règle d'acceptation : un résumé de marché ne passe pas au marketing sans la période couverte, des liens vers ses preuves et une séparation entre observation et hypothèse, et une demande commerciale ne passe pas aux opérations comme commande confirmée avant d'apparaître dans le système de la boutique comme commande réelle. Cela empêche une possibilité ou une phrase générée de devenir un fait commercial.

## Le cycle de travail, de la détection du client au suivi

<strong>Observer le marché et façonner le message :</strong> l'agent d'observation rassemble une matière précise (questions récurrentes, avis, notes de l'équipe support) et la classe par thèmes comme le prix, la solidité, l'usage et la livraison. Il ne déclare pas un thème « tendance de marché » parce qu'il est apparu dans quelques messages ; il joint l'échantillon et la période et marque la différence entre l'information et sa propre interprétation. Le rôle marketing reçoit ensuite le résumé et propose des sujets de publication ou une amélioration de la description produit, et son livrable est un brouillon, pas une publication, vérifié pour que les caractéristiques et les affirmations reposent sur des informations approuvées par le propriétaire, sans comparaison inventée avec un concurrent et sans promesse de fonction non prouvée.

<strong>Vendre et répondre avant l'achat :</strong> l'assistant commercial identifie le sujet du message et cherche la réponse dans un catalogue approuvé ; il peut envoyer une information routinière documentée quand la réponse correspond aux données produit, mais il ne change pas un prix, ne crée pas de remise et ne promet pas une disponibilité non vérifiée. Si un client montre une intention d'achat, cela ne signifie pas qu'une commande payée existe : l'assistant consigne le résumé ou l'ajoute à une liste de suivi dans la limite de sa permission, puis transmet le lien et le contexte à un commercial ou au système de la boutique, et le point de transmission est explicite : « demande qualifiée, pas une commande » ou « commande enregistrée, numéro tel ». Cette différence protège l'équipe des opérations de préparer une commande jamais achetée.

<strong>Service client et commandes :</strong> l'assistant de support classe les messages en questions d'usage, statut d'expédition, changement d'adresse, annulation, remplacement ou réclamation. Il peut répondre aux consignes générales d'une base de connaissance approuvée en indiquant la source et la date de dernière mise à jour. Modifier les données d'expédition, annuler une commande déjà en préparation ou offrir un dédommagement s'arrête à la règle fixée par la boutique et est escaladé. L'assistant d'opérations vérifie le dossier officiel avant toute étape, lit l'état du paiement, du stock et de la préparation, puis décide de l'action autorisée. Si le paiement est en attente, le stock insuffisant ou l'adresse incomplète, il ne suppose pas que la commande est prête à expédier ; il la met en attente avec une raison claire et prévient la personne responsable.

La séparation entre proposer et exécuter compte ici : un agent peut proposer d'annuler une commande, mais exécuter l'annulation peut libérer de l'argent, du stock ou notifier un client. L'exécution se limite donc à une règle d'approbation claire ou reste entre les mains d'une personne. Les actions généralement interdites incluent changer des comptes bancaires, émettre un remboursement non routinier, supprimer un enregistrement et modifier la politique de retour.

<strong>La boucle après-vente :</strong> après la livraison, l'assistant de support peut résumer les motifs de contact, mettre en avant les cas non résolus et rassembler les questions qui pourraient appeler une mise à jour d'une page produit ou d'un guide d'utilisation, en les transmettant à l'analyste de performance avec des références vers les bons dossiers plutôt qu'avec plus de données personnelles que l'analyse n'en a besoin. L'analyste compare les résultats à une période ou à un objectif fixé par le propriétaire et explique les limites de l'échantillon, et il ne décide pas seul d'augmenter la dépense publicitaire ou de changer un prix. Les retours clients deviennent alors une matière pour améliorer la description, les consignes ou le processus d'expédition, sans que chaque réclamation devienne la preuve d'un défaut général.

## Une exception n'est pas une erreur mineure

Une exception est un cas que la règle habituelle ne couvre pas, ou auquel manque une information nécessaire : un changement d'adresse demandé après le départ de l'expédition, un écart entre le stock enregistré et le rayon, un message répété faute de réponse. Dans ces cas, l'agent ne force pas le chemin à tout prix : il classe la cause, arrête les actions qui pourraient ajouter du dommage, et porte le cas à la personne nommée.

On distingue un échec passager d'un échec qui demande une décision. Une panne temporaire lors de la récupération de données produit peut être réessayée après une attente fixée et avec un maximum clair, tandis qu'un conflit entre les données de paiement et la commande d'un client ne se règle pas en réessayant. Décidez d'avance ce qui peut être répété sans risque et ce qui doit être escaladé.

Une action irréversible n'est jamais relancée sans vérifier son résultat : si la connexion se coupe après l'envoi d'une demande d'expédition au transporteur, le système ne sait pas si elle est arrivée, et la renvoyer aussitôt peut créer deux expéditions ; cherchez donc d'abord un numéro de suivi ou laissez la tâche à une personne. De même, quand la confirmation d'un message à un client n'apparaît pas, vérifiez le journal d'envoi avant de renvoyer.

Chaque exception a besoin de cinq éléments : une description de ce qui s'est passé, les données examinées, l'action que l'agent a arrêtée, la raison de l'escalade, et la décision humaine avec son résultat. Si la raison de l'escalade est toujours une donnée produit manquante, le correctif probable est la mise à jour de la base de connaissance, pas l'élargissement des permissions de l'agent.

## Permissions et relecture humaine

Avant que l'équipe tourne, écrivez les permissions de chaque rôle : ce qu'il peut lire, ce qu'il peut proposer et ce qu'il peut réellement changer. La permission de lecture est moins risquée que l'écriture, et écrire un brouillon est moins risqué que publier ou envoyer de l'argent. L'accès aux données se limite à ce dont la tâche a besoin : l'assistant marketing travaille sur les informations produit et de contenu sans voir les données de paiement, et l'assistant de support a besoin du détail d'une commande pour résoudre un problème précis, pas de toute la liste des clients téléchargée.

La permission est graduée : un agent commence par des suggestions qui n'exécutent rien, il est ensuite testé sur des données d'exemple ou un échantillon relu par une personne, et une fois qu'une tâche à faible risque s'avère fiable, une action limitée comme étiqueter des messages ou préparer un brouillon de réponse peut être autorisée. Dédommager des clients, changer des prix ou publier des affirmations sensibles restent sous approbation explicite.

La relecture humaine a besoin d'une question à laquelle on peut répondre : ne montrez pas un long texte à un responsable en lui demandant de le « relire » ; montrez la décision requise, la source des données, les options, l'effet de chacune et ce que l'agent recommande et pourquoi, et laissez le relecteur refuser, modifier ou demander plus d'informations. Consignez l'identité de l'approbateur et l'heure de la décision pour les actions qui ont des effets.

La relecture reste indispensable en particulier pour : changer un prix ou une politique de la boutique, approuver une nouvelle campagne, répondre à une réclamation très sensible, émettre un remboursement ou une réponse financière, confirmer une commande inhabituelle, traiter des informations personnelles ou financières, et changer un réglage d'intégration ou une permission. Relisez régulièrement un échantillon des réponses automatiques routinières, car la relecture n'est pas une punition infligée à l'agent mais un moyen de repérer un changement dans les données, les consignes ou le comportement des clients avant que l'erreur se répète.

## Exploitation quotidienne et hebdomadaire

La journée commence par la lecture de la liste prioritaire, pas par le lancement de tous les agents en désordre : le coordinateur vérifie les nouvelles commandes et les tâches bloquées, confirme l'état des connexions et des sources de données, traite les messages selon l'effet et l'échéance (un changement d'adresse avant expédition n'est pas une question générale sur la couleur d'un produit), puis répartit le travail et s'assure que chaque élément a un propriétaire et une étape suivante. Quand un service tombe ou qu'une donnée manque, il arrête la partie qui en dépend et montre l'obstacle au lieu de produire des livrables qui semblent complets.

Pendant la journée, les rôles travaillent par lots ou à l'arrivée d'un événement, les cas inhabituels vont dans une liste de relecture, et les commandes restent liées aux états du système de la boutique plutôt qu'aux messages des agents. À la fin de la période de travail, la personne responsable relit les tâches ouvertes et en retard, les livrables du jour qui demandent une approbation, et les répétitions ou échecs. La journée ne se ferme pas parce que le nombre de tâches terminées est élevé ; l'important est qu'aucun état ne reste sans propriétaire.

La revue hebdomadaire demande : qu'est-ce que l'équipe a terminé ? Où une personne est-elle intervenue ? Quelles erreurs se sont répétées ? La source de données ou la politique de la boutique a-t-elle changé ? Des questions sont-elles apparues auxquelles la base de connaissance ne répond plus ? Et quelle étape unique mérite d'être testée la semaine prochaine ? Le propriétaire relit un échantillon de réponses et de résumés selon un critère énoncé, et ne change pas plusieurs consignes et permissions à la fois, pour que la raison d'une amélioration ou d'une baisse reste visible.

Des indicateurs précoces peuvent être fixés sans inventer de repères de référence : la part des tâches terminées sans reprise, le temps moyen d'attente d'une tâche, le nombre d'escalades et leurs causes, le nombre d'actions arrêtées par le système avant un dommage, et le coût d'exécution d'une tâche quand la donnée existe. Un nombre croissant de messages envoyés ne prouve pas que le service client s'est amélioré.

## Exemple : une commande à l'état douteux

Un message arrive : « J'ai payé le carnet deux fois, annulez la deuxième commande. » L'assistant de support trouve une commande en cours, alors qu'un second paiement apparaît dans le message du client et pas dans le dossier disponible. Il ne promet pas de remboursement et ne crée pas une seconde annulation : il confirme le numéro de commande, classe le cas comme un conflit à vérifier, récupère les données nécessaires sans demander de détails de paiement complets dans un canal inadapté, arrête tout message qui suggérerait que le remboursement a eu lieu, et transmet le cas à la personne du support financier ou au propriétaire.

Une personne relit ensuite le dossier du prestataire de paiement et le dossier de la boutique selon la procédure approuvée et choisit la réponse et l'action, et l'équipe consigne la décision et sa raison. Si les cas se répètent, le propriétaire revoit l'affichage des paiements ou la formation du support. La force de l'équipe ici ne se mesure pas à sa capacité d'agir dans toutes les situations, mais à sa capacité de remarquer ce qu'elle ne sait pas et de porter le problème à la personne qui décide.

## Résumé du chapitre

Une entreprise d'agents est un flux de travail relié, pas un ensemble de personnalités automatisées. Chaque rôle a des entrées, un livrable, une permission et une limite d'arrêt, et une transmission ordonnée empêche de confondre une demande avec une commande, un brouillon avec un message publié, ou un paiement en attente avec un paiement effectué. Les exceptions se traitent par un chemin clair, avec des relances limitées pour les échecs passagers et une escalade pour les cas qui pourraient laisser un effet financier ou opérationnel. L'exploitation commence par une revue quotidienne des tâches bloquées et progresse par une revue hebdomadaire des erreurs, de la qualité et des permissions, et une personne reste responsable de la politique, des promesses et des décisions sensibles.
