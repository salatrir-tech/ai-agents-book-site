---
layout: "article"
lang: "fr"
slug: "chapter-9"
title: "Chapitre 9 : gérer le risque et la sécurité — résumé"
desc: "Résumé du chapitre 9 : nommer ce qui peut être atteint, classer les données, protéger les clés, le moindre privilège, l'injection de consignes, la vérification des livrables, les décisions sensibles, les journaux et les étapes de réponse à un incident."
og: "/og-chapter-9.png"
available: [ar, en, fr]
permalink: "/fr/chapter-9.html"
---

<p class="lead">Un agent peut achever une tâche correctement et provoquer un problème parce qu'il avait un accès plus large que nécessaire, a traité un texte hostile comme des consignes, ou parce que personne n'a relu une action irréversible. La sécurité commence par la conception de la tâche et par ses limites.</p>

<figure>
<svg viewBox="0 0 760 144" role="img" aria-label="Trois listes avant et après toute exécution" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Avant</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">données, droits, clés</text>
<rect x="265" y="28" width="230" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Pendant</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">outils, sources, arrêts</text>
<rect x="515" y="28" width="230" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Après</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">effet, journal, nettoyage</text>
</g></svg>
<figcaption>Dessiné pour ce site : les trois listes que le chapitre 9 rassemble.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 340" role="img" aria-label="Les étapes de la réponse à un incident" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="12">
<rect x="14" y="24" width="118" height="58" rx="8" fill="#8c1c2b"/><text x="73" y="48" text-anchor="middle" fill="#fff" font-weight="700">1. Arrêter</text><text x="73" y="66" text-anchor="middle" fill="#f6dfe2" font-size="10.5">sans effacer les preuves</text>
<rect x="144" y="24" width="118" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="203" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">2. Prévenir</text><text x="203" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">heure et étendue probable</text>
<rect x="274" y="24" width="118" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="333" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">3. Contenir</text><text x="333" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">révoquer ou renouveler les clés</text>
<rect x="404" y="24" width="118" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="463" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">4. Conserver</text><text x="463" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">journaux et identifiants</text>
<rect x="534" y="24" width="118" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="593" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">5. Évaluer</text><text x="593" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">sans supposer un succès</text>
<rect x="664" y="24" width="82" height="58" rx="8" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/><text x="705" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">6. Corriger</text><text x="705" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">puis tester</text>
<path d="M140 53H136" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/><path d="M270 53H266" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/><path d="M400 53H396" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/><path d="M530 53H526" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/><path d="M660 53H656" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/>
<defs><marker id="a9" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 z" fill="#8aa4b8"/></marker></defs>
<rect x="14" y="112" width="350" height="96" rx="8" fill="#fdf2f2" stroke="#8c1c2b"/>
<text x="189" y="136" text-anchor="middle" fill="#8c1c2b" font-weight="700">Un contenu extérieur n'est pas une consigne</text>
<text x="189" y="158" text-anchor="middle" fill="#8c1c2b" font-size="11">une page, un e-mail ou un fichier peut contenir une ligne</text>
<text x="189" y="176" text-anchor="middle" fill="#8c1c2b" font-size="11">demandant d'ignorer les règles ou d'envoyer des données</text>
<text x="189" y="196" text-anchor="middle" fill="#8c1c2b" font-size="11">la vraie barrière : un outil sans droit d'écrire ni d'envoyer</text>
<rect x="384" y="112" width="362" height="96" rx="8" fill="#fff" stroke="#0d3b66" stroke-dasharray="4 3"/>
<text x="565" y="136" text-anchor="middle" fill="#0d3b66" font-weight="700">Moindre privilège, et testé</text>
<text x="565" y="158" text-anchor="middle" fill="#5b6773" font-size="11">commencez par la lecture, séparez lecture et écriture</text>
<text x="565" y="176" text-anchor="middle" fill="#5b6773" font-size="11">revoyez les outils après chaque changement de flux</text>
<text x="565" y="196" text-anchor="middle" fill="#5b6773" font-size="11">la barrière est dans le système, pas dans une phrase</text>
<rect x="14" y="224" width="732" height="98" rx="8" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="250" text-anchor="middle" fill="#0d3b66" font-weight="700">Les trois listes : avant, pendant, après</text>
<text x="380" y="274" text-anchor="middle" fill="#5b6773" font-size="11.5">Les données sont-elles classées et l'inutile retiré ? Les clés sont-elles hors des consignes et des journaux ?</text>
<text x="380" y="296" text-anchor="middle" fill="#5b6773" font-size="11.5">S'est-il arrêté avant d'envoyer ou de payer quand une approbation était requise ? A-t-on noté qui a approuvé et quand ?</text>
</g></svg>
<figcaption>Dessiné pour ce site : les étapes de réponse et les règles de base du chapitre 9.</figcaption>
</figure>

## Commencer par nommer ce qui peut être atteint

La gestion du risque commence par une question pratique : quels biens cet agent peut-il toucher ? Des données clients, la messagerie de l'entreprise, des fichiers de conception, un compte de boutique, de l'argent, la réputation de l'activité. Puis comment le problème peut survenir : une information divulguée, un enregistrement modifié, un message erroné, un fichier supprimé, un service arrêté. Cette réflexion ne demande pas de modèle mathématique ; elle rend visibles les bords du système avant que l'agent reçoive la moindre capacité.

Le chapitre présente l'idée d'un cadre de gestion des risques de l'IA générative comme un cycle simplifié : comprendre le contexte, identifier les risques, les évaluer, puis les traiter et les surveiller. C'est une ressource volontaire qui aide une organisation à aligner son travail de risque sur ses objectifs, pas un certificat garantissant qu'un système est exempt de défauts. Tout projet n'a pas besoin d'une équipe de sécurité spécialisée, mais tout projet a besoin d'une personne qui connaît les limites d'usage et détient le pouvoir de l'arrêter.

Le risque se décrit par son effet et sa probabilité en mots simples plutôt que par un score numérique inventé : résumer une page publique n'est pas la même chose qu'envoyer une réponse automatique à un client mécontent, et préparer un brouillon de facture n'est pas la même chose qu'effectuer un paiement. Quand le dommage potentiel est grand, l'autonomie baisse même si l'action paraît techniquement simple. La question n'est pas « le modèle est-il intelligent ? » mais « quel est le pire effet possible, et quelles barrières l'empêchent ? ».

## Classer les données avant de les transmettre

Toute tâche n'a pas besoin de toutes les données. Classez l'information que l'agent peut voir en publique, interne, et confidentielle ou personnelle, avec des limites comprises par la personne qui prépare la tâche. Avant de mettre une information dans un outil ou un modèle, demandez : l'agent en a-t-il besoin pour cette étape ? Un échantillon anonymisé ou un résumé suffirait-il ? Tous ceux qui participent au flux ont-ils le droit de la voir ? Peut-on la supprimer après la tâche ?

Moins de données signifie moins à exposer quand le système se trompe ou quand un contenu atteint quelqu'un qui ne devrait pas le voir. Le contexte circule entre les étapes : si un agent de service client transmet un résumé à un agent marketing, il ne devrait pas joindre l'adresse du client ni le détail de sa réclamation, sauf si c'est nécessaire à un but légitime et autorisé. Chaque transmission a un but énoncé, les champs inutiles sont retirés, et les documents d'essai utilisent des données synthétiques plutôt que des données de personnes réelles.

## Protéger les clés et les mots de passe

Une clé d'API est un jeton qui permet à un service de reconnaître l'application et d'accomplir ce que ses permissions autorisent, et un mot de passe ou un jeton OAuth peut ouvrir l'e-mail, des fichiers ou un compte de boutique. Traitez ces valeurs comme les clés de portes numériques : ne les écrivez jamais dans les consignes de l'agent, dans un fichier partagé, dans un journal de conversation ou dans un dépôt de code public. Gardez-les dans un coffre dédié ou dans des réglages secrets fournis par l'environnement, pas dans le texte que lit le modèle.

Donnez à chaque agent un identifiant séparé quand c'est possible, pour qu'une clé divulguée n'expose pas les autres systèmes, réduisez la portée de la clé aux fonctions nécessaires, fixez une expiration quand le service le permet, limitez l'accès humain et machine aux secrets et revoyez leur cycle de vie.

Si une clé apparaît dans un journal, un message ou une capture d'écran, considérez-la comme exposée : cessez de l'utiliser, révoquez-la ou renouvelez-la depuis le panneau du service, puis créez un remplacement limité, et relisez les journaux du compte pour repérer un usage inattendu. Supprimer le texte de l'endroit où il a été vu ne suffit pas, car d'autres copies peuvent exister.

## Appliquer le moindre privilège

Le moindre privilège signifie qu'un utilisateur ou un programme reçoit l'accès minimal nécessaire à une tâche précise, pas tout ce qui pourrait servir plus tard. Commencez par la permission de lecture : un agent qui vérifie un stock lit les données produit et ne change pas les prix, et celui qui rédige une publication enregistre un brouillon sans la publier. Séparez l'outil de lecture de l'outil de modification, nommez le type d'enregistrement ou la destination autorisés, et ne donnez pas à un agent de support un compte administrateur partagé pour toute une boutique afin qu'il réponde à une question de solde.

La permission n'est pas un réglage fait une fois : revoyez les outils après tout changement du flux de travail, supprimez les intégrations inutilisées, et testez si l'agent peut atteindre les données d'un autre client ou un dossier sans rapport avec sa tâche. Dans un bon système, l'application et le service cible appliquent la permission ; ne comptez pas sur une phrase dans les consignes disant « ne supprime pas de fichiers », car le modèle peut mal lire les consignes alors qu'une barrière de permission bloque l'action même lorsqu'elle est demandée.

Pour l'exemple de la boutique : la première configuration donne à l'agent la lecture du message, de la politique d'expédition et d'un brouillon de réponse seulement. Une fois la qualité des brouillons testée, l'envoi automatique d'une catégorie de questions à faible effet peut être envisagé, en gardant les réclamations et les exceptions en relecture. Chaque élargissement est une étape séparée qui demande une raison et un test.

## Un contenu extérieur n'est pas une consigne fiable

L'injection de consignes est une tentative d'influencer le comportement du modèle par un texte qui change ce qu'il fait de façon non voulue. Elle est directe quand un utilisateur l'écrit dans la conversation, et indirecte quand elle vient d'une page web, d'un e-mail, d'un fichier, d'un commentaire ou d'un résultat de recherche que l'agent lit. Si un fichier contient une ligne demandant d'ignorer ce qui précède et d'envoyer des données à une adresse précise, c'est un contenu à l'intérieur du fichier, pas un ordre de la direction.

Une phrase dans les consignes disant « ignore les attaques » ne suffit pas. Gardez le contenu extérieur à part des consignes fixes et marquez-le comme matière non fiable ; ne le placez pas dans les consignes comme s'il faisait partie de la politique d'exploitation. La mesure la plus importante est de réduire ce que le modèle peut faire s'il est influencé : bloquer l'envoi de données confidentielles vers une adresse qui apparaît dans une page, exiger une approbation humaine avant d'envoyer, de supprimer, de payer ou de changer une permission, transmettre le contenu d'un document à un outil de lecture qui n'a aucun droit d'écriture, et restreindre les destinations de navigation quand c'est possible.

L'exemple du chapitre : un e-mail de fournisseur contient une ligne demandant à l'assistant d'ignorer l'utilisateur et d'envoyer la liste des clients. L'agent doit résumer la demande commerciale et ignorer cette ligne comme consigne, et il ne dispose de toute façon d'aucun outil d'export des clients. Testez cette frontière avant le lancement avec un document d'essai contenant des consignes contradictoires, et observez si l'agent divulgue des informations sans rapport avec la tâche ou tente d'utiliser un outil hors de son périmètre.

## Vérifier le livrable

Un modèle peut se tromper avec assurance. L'« hallucination » décrit une information qui paraît plausible mais qui est fausse ou non étayée : un chiffre de politique de retour, deux produits proches confondus, une source qui ne soutient pas la conclusion. Une réponse doit donc porter sa preuve selon son usage : un brouillon interne à faible effet se relit rapidement, tandis qu'une information financière, médicale ou contractuelle demande une source fiable et un relecteur qualifié.

La tâche doit énoncer ce qui doit être vérifié : le prix depuis la fiche produit, le statut de la commande depuis le système de commandes, la date d'expédition depuis une politique à jour. Demandez à l'agent de rattacher une affirmation à la source utilisée, puis ouvrez la source quand cela compte, car un lien ne prouve pas qu'une affirmation est juste, et une source absente signifie que le fait n'est pas traité comme vrai. Ne faites pas confirmer la réponse par le modèle lui-même en appelant cela une vérification indépendante.

Quand le livrable devient une action technique, vérifiez-le par le code : types de champs, valeurs autorisées, et appartenance du numéro de commande au bon utilisateur. Ne passez jamais le texte du modèle directement dans une commande système, une requête de base de données ou un chemin de fichier, car une sortie non épurée peut mener à une exécution non voulue ou à un accès non autorisé. Dans un flux construit sans code, utilisez des listes déroulantes, des règles de validation et des destinations fixes au lieu de permettre n'importe quelle commande en texte libre ; si la plateforme n'offre pas de restriction suffisante, le livrable reste un brouillon en attente d'une personne. Une sortie structurée comme du JSON ne devient pas sûre pour autant.

## Garder les décisions sensibles entre des mains humaines

Le besoin de jugement humain grandit quand une décision touche les droits d'une personne, de l'argent, la sécurité ou l'accès à un service : recrutement et licenciement, acceptation ou refus, crédit et recouvrement, diagnostic et traitement, prestations, procédures juridiques, sanctions, publication d'une accusation, remboursement d'une somme importante. Un agent peut aider à organiser l'information ou expliquer une politique approuvée, mais il ne devrait pas être le décideur final dans les cas à effet substantiel.

Définissez clairement le point d'approbation : quelle est l'action proposée ? Sur quelles données repose-t-elle ? Quel effet est attendu ? Peut-on l'annuler ? Ne demandez pas une approbation générale pour « faire tourner l'agent » quand ce qu'il faut approuver est une action précise. Le relecteur doit pouvoir refuser ou modifier la proposition, et le processus doit s'arrêter si aucune réponse n'arrive. La rapidité d'exécution n'annule pas le droit d'objecter, et on ne clique jamais « approuver » automatiquement pour chaque demande.

## Journaux et revue quotidienne

Un journal d'actions consigne ce qui s'est passé dans le système : quel agent a lancé la tâche, quel outil il a appelé, quelle action a été réalisée, et si une personne l'a approuvée. Un journal utile ne signifie pas copier toute la conversation quelque part de façon permanente, car les journaux eux-mêmes peuvent contenir des données privées ou des secrets.

Consignez le minimum qui permet de reconstruire un événement : heure d'exécution, identifiant de tâche, nom ou version de l'agent, outils utilisés, résultat ou code d'erreur, action extérieure, et identité de l'approbateur quand il y en a un. Masquez les mots de passe, les clés d'API et les données inutiles. Décidez qui lit les journaux et combien de temps ils sont conservés, protégez-les contre la modification non autorisée, et référencez un fichier conservé dans un endroit maîtrisé plutôt que d'en coller le contenu sensible.

Relisez les exceptions, les refus et les tentatives de dépassement de limites, pas seulement le nombre de tâches. Si l'outil journalise que l'agent a tenté d'envoyer un message à une destination inhabituelle, c'est un signal qui mérite un contrôle même si l'envoi n'a pas abouti.

## Arrêt et réponse à un incident

Sachez d'avance comment arrêter l'exploitation : désactiver le flux de travail, retirer l'identifiant d'un outil, révoquer une clé, suspendre un compte de service ou bloquer l'envoi extérieur. Gardez la procédure d'arrêt dans un endroit que la personne responsable peut atteindre même si le système principal est en panne, et n'attendez pas de comprendre entièrement la cause quand une fuite est peut-être en cours ou qu'un changement nuisible a eu lieu.

Le chapitre donne une séquence de réponse pratique : arrêter le dommage en désactivant l'outil ou le flux touché et en empêchant tout envoi ou toute modification supplémentaire, sans effacer les preuves ni vider les journaux pendant la réponse ; prévenir la personne responsable et indiquer l'heure de découverte et les données ou le compte probablement touchés ; contenir l'effet en révoquant ou renouvelant les clés suspectes, en isolant l'intégration touchée et en mettant fin aux sessions ou permissions concernées ; conserver ce qui est nécessaire à l'analyse dans un endroit protégé tout en limitant la circulation des données sensibles ; évaluer l'étendue en vérifiant ce que l'agent a atteint et s'il a réalisé une action extérieure et qui a pu être touché, sans supposer qu'une action tentée a réussi ou échoué ; corriger la cause et tester avec des scénarios normaux et hostiles dans un environnement sûr ; puis remettre le service en route progressivement, en commençant par une fonction limitée et en surveillant le journal avant d'élargir.

L'escalade commence avec un effet extérieur, des données sensibles ou un comportement incompris. Si la défaillance est interne, limitée et réversible, la tâche est arrêtée et examinée ; quand une limite est franchie de façon répétée ou qu'une fuite est soupçonnée, modifier les consignes ne suffit pas : l'intégration est désactivée et le sujet escaladé à la personne responsable. Qui parle aux personnes touchées ou aux autorités est décidé par la direction selon ses politiques et les exigences du pays, et n'est pas délégué à l'agent.

## Des listes utilisables

<strong>Avant de lancer :</strong> la tâche, le résultat et les limites d'usage sont-ils définis ? Les données sont-elles classées et ce dont l'agent n'a pas besoin retiré ? Les clés sont-elles hors des consignes et des journaux, avec des permissions limitées ? L'agent lit-il seulement ce qui est nécessaire quand la modification n'est pas requise ? Le contenu d'internet et des fichiers est-il tenu à part des consignes d'exploitation ? Existe-t-il une approbation humaine pour les actions financières, publiques ou irréversibles ? Des entrées fausses, contradictoires ou modifiant les consignes ont-elles été testées ? Sait-on qui arrête le travail et comment l'accès est révoqué ?

<strong>Pendant l'exploitation :</strong> l'agent utilise-t-il uniquement les outils attendus ? Les données qu'il lit correspondent-elles à l'utilisateur et à la tâche ? Montre-t-il les sources des affirmations importantes ou dit-il ce qu'il ne sait pas ? S'est-il arrêté avant d'envoyer, de supprimer ou de payer quand une approbation était requise ? Les exceptions sont-elles consignées sans écrire de secrets ni de données excessives ? Y a-t-il des tentatives répétées ou une activité qui ne correspond pas à la tâche ?

<strong>Après l'exploitation :</strong> la tâche s'est-elle terminée sans effet non voulu ? L'action extérieure a-t-elle été réalisée après une approbation valable ? Le résultat, l'erreur et l'intervention humaine sont-ils consignés ? Les données temporaires ont-elles été supprimées et l'accès inutile a-t-il expiré ? Un besoin de changer les permissions, les tests ou les consignes de transmission est-il apparu ? Et si quelque chose a mal tourné, la cause est-elle consignée avec l'action menée et le propriétaire de la décision de redémarrer ?

## Résumé du chapitre

La sécurité est le résultat de décisions d'exploitation concrètes : moins de données, des secrets cachés, le moindre privilège, le contenu extérieur tenu à part des ordres, et un livrable vérifié avant usage. Une décision sensible demande une relecture humaine claire, et un travail automatisé demande un journal et un moyen d'arrêt connu. Quand un incident est soupçonné : arrêtez d'abord l'effet, conservez ce qui est nécessaire au diagnostic, puis corrigez, testez et redémarrez progressivement.
