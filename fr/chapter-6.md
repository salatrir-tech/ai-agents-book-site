---
layout: "article"
lang: "fr"
slug: "chapter-6"
title: "Chapitre 6 : relier les agents aux outils et aux applications — résumé"
desc: "Résumé du chapitre 6 : API, webhook, OAuth et MCP, où relier les outils de travail, le passage du contexte entre agents, les permissions, les erreurs et les journaux."
og: "/og-chapter-6.png"
available: [ar, en, fr]
permalink: "/fr/chapter-6.html"
---

<p class="lead">Comment la tâche d'un agent passe-t-elle de la conversation à l'e-mail, au tableur ou au système client, puis comment son résultat revient-il à la bonne personne ? Se connecter aux applications rend les actions possibles, mais une connexion ne décide pas à elle seule ce qu'il faut faire.</p>

<figure>
<svg viewBox="0 0 760 144" role="img" aria-label="Les quatre pièces de toute connexion agent-système" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="10" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="95" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">API</text>
<text x="95" y="82" text-anchor="middle" fill="#5b6773" font-size="11">lit et écrit</text>
<rect x="200" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="285" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Webhook</text>
<text x="285" y="82" text-anchor="middle" fill="#5b6773" font-size="11">un avis d’événement</text>
<rect x="390" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="475" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">OAuth</text>
<text x="475" y="82" text-anchor="middle" fill="#5b6773" font-size="11">délégation limitée</text>
<rect x="580" y="28" width="170" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="665" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">MCP</text>
<text x="665" y="82" text-anchor="middle" fill="#5b6773" font-size="11">un standard d’outils</text>
</g></svg>
<figcaption>Dessiné pour ce site : les quatre pièces que le chapitre 6 sépare avant de relier un système.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 320" role="img" aria-label="Le chemin de connexion d'un agent à un système de boutique" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="12.5">
<rect x="24" y="30" width="140" height="58" rx="8" fill="#0d3b66"/><text x="94" y="55" text-anchor="middle" fill="#fff" font-weight="700">Événement</text><text x="94" y="74" text-anchor="middle" fill="#dbe7f0" font-size="11.5">webhook ou interrogation</text>
<rect x="184" y="30" width="130" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="249" y="55" text-anchor="middle" fill="#0d3b66" font-weight="700">Vérifier</text><text x="249" y="74" text-anchor="middle" fill="#5b6773" font-size="11.5">signature, pas de doublon</text>
<rect x="334" y="30" width="130" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="399" y="55" text-anchor="middle" fill="#0d3b66" font-weight="700">Lire</text><text x="399" y="74" text-anchor="middle" fill="#5b6773" font-size="11.5">API en lecture seule</text>
<rect x="484" y="30" width="130" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="549" y="55" text-anchor="middle" fill="#0d3b66" font-weight="700">Transmettre</text><text x="549" y="74" text-anchor="middle" fill="#5b6773" font-size="11.5">faits et leur source</text>
<rect x="634" y="30" width="100" height="58" rx="8" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/><text x="684" y="55" text-anchor="middle" fill="#0d3b66" font-weight="700">Brouillon</text><text x="684" y="74" text-anchor="middle" fill="#5b6773" font-size="11.5">non envoyé</text>
<path d="M168 59H180" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a6)"/><path d="M318 59H330" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a6)"/><path d="M468 59H480" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a6)"/><path d="M618 59H630" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a6)"/>
<defs><marker id="a6" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 z" fill="#8aa4b8"/></marker></defs>
<rect x="394" y="130" width="340" height="52" rx="8" fill="#fdf2f2" stroke="#8c1c2b"/><text x="564" y="152" text-anchor="middle" fill="#8c1c2b" font-weight="700">Pas de numéro de commande ?</text><text x="564" y="170" text-anchor="middle" fill="#8c1c2b" font-size="11.5">une question précise au client, plus une file de relecture</text>
<rect x="394" y="196" width="340" height="52" rx="8" fill="#fdf2f2" stroke="#8c1c2b"/><text x="564" y="218" text-anchor="middle" fill="#8c1c2b" font-weight="700">Système illisible ?</text><text x="564" y="236" text-anchor="middle" fill="#8c1c2b" font-size="11.5">« vérification impossible », jamais une supposition</text>
<rect x="26" y="130" width="340" height="52" rx="8" fill="#fff" stroke="#0d3b66" stroke-dasharray="4 3"/><text x="196" y="152" text-anchor="middle" fill="#0d3b66" font-weight="700">Relecture humaine avant envoi</text><text x="196" y="170" text-anchor="middle" fill="#5b6773" font-size="11.5">l'employé approuve la réponse ou le remboursement</text>
<rect x="26" y="196" width="340" height="52" rx="8" fill="#fff" stroke="#e2e8ee"/><text x="196" y="218" text-anchor="middle" fill="#0d3b66" font-weight="700">Journal de la tâche</text><text x="196" y="236" text-anchor="middle" fill="#5b6773" font-size="11.5">identifiant, heure, source, résultat</text>
<text x="380" y="286" text-anchor="middle" fill="#5b6773" font-size="12">Le webhook annonce qu'un événement a eu lieu ; l'API lit ou écrit ; OAuth fixe l'étendue de l'accès ; MCP standardise l'offre des outils</text>
<text x="380" y="306" text-anchor="middle" fill="#5b6773" font-size="12">Aucun d'eux ne remplace l'approbation, les permissions et le traitement des échecs</text>
</g></svg>
<figcaption>Dessiné pour ce site : le chemin de connexion tel que le chapitre 6 le décrit.</figcaption>
</figure>

## Qu'est-ce qu'une API ?

Une interface de programmation (API) est une façon décrite pour qu'un programme demande un service ou des données à un autre programme : lister les commandes, ajouter une note à une fiche client, créer un brouillon de message. Le programme atteint généralement le serveur par une requête et une réponse HTTP : la requête nomme l'opération et la destination et peut porter des données, et la réponse porte le résultat et un code d'état.

Avoir une connexion à l'e-mail ne signifie pas qu'un agent dispose de toutes les actions ; la connexion peut n'en autoriser que quelques-unes, et peut être limitée à un compte ou à un dossier. L'API est le canal et ses règles. Le choix de l'opération dépend de la conception du flux de travail ou de l'agent, des consignes et des permissions. Une API n'a ni compréhension ni objectif propres ; même quand un modèle de langage lit ses réponses pour choisir une étape, l'agentivité vient de la conception d'ensemble, pas de l'API.

Avant de choisir une connexion, écrivez des réponses pratiques à quatre questions : quel événement déclenche la tâche ? Quelles données sont nécessaires ? Quel changement est autorisé ? Et quelle preuve montre que l'étape a réussi ? Par exemple : un message au sujet d'une commande retournée arrive (l'événement), le numéro de commande et le motif du retour sont les données, créer un ticket interne est le changement, et l'apparition du numéro de ticket avec son statut est la preuve.

## Le webhook : un avis quand quelque chose se produit

Un webhook est un message qu'un service envoie automatiquement à une adresse de réception lorsqu'un événement précis se produit. Avec une API classique, un autre programme demande « y a-t-il une nouvelle commande ? » à intervalles réguliers ; un webhook dit « il y a une nouvelle commande maintenant ». Cela réduit les interrogations répétées, mais ne signifie pas que l'avis est complet ni que le destinataire doit le croire sans vérifier.

À la mise en place, vous choisissez les événements voulus, l'adresse de réception et l'action suivante. Le système récepteur vérifie que l'avis vient bien de la partie attendue et que son contenu n'a pas changé en chemin, comme dans le schéma de signature partagée que documentent des services tels que GitHub. Un service peut renvoyer un avis quand il ne reçoit pas de réponse convenable, donc le traitement est conçu pour supporter l'arrivée deux fois du même événement : vérifiez l'identifiant de l'événement ou de la commande avant de créer un doublon.

Un webhook seul ne suffit souvent pas : il peut ne porter que le numéro de commande et le type d'événement, et le système utilise alors ce numéro pour demander les détails par l'API. Il est utile de séparer « un avis est arrivé » de « le traitement est fini » : enregistrer l'arrivée, la vérifier, puis récupérer les données et continuer. Si le service de la boutique est injoignable, réessayez selon une politique définie ou mettez la tâche dans une file de relecture au lieu de la perdre silencieusement.

## OAuth : déléguer sans partager de mot de passe

OAuth 2.0 est un cadre de délégation qui permet à une application d'obtenir un accès limité à un service au nom du titulaire du compte, après son consentement. Au lieu de donner à un outil le mot de passe de l'e-mail ou de la boutique, l'utilisateur accepte un ensemble défini de permissions, et l'application reçoit un jeton d'accès qu'elle utilise pour demander les ressources protégées. La portée décrit la permission, comme lire les messages ou modifier des lignes d'un tableur.

Si un flux de travail doit lire les messages et ajouter une étiquette, il n'a pas besoin de la permission d'envoyer ou de supprimer. Ne demandez que les permissions nécessaires, et quand une étape ultérieure en exige une nouvelle, faites-en un point de consentement séparé plutôt que de l'accorder dès le départ. Un jeton d'accès n'est pas un mot de passe de rechange à faire circuler dans les conversations : gardez-le dans un coffre de secrets ou un réglage de connexion sécurisé, et ne le placez jamais dans des consignes, des journaux ou des fichiers de projet. Avoir OAuth ne rend pas une application sûre en soi : il faut encore savoir qui reçoit les données, relire les permissions affichées, et limiter les comptes et ressources qu'elle peut atteindre.

## MCP : une façon standard d'offrir contexte et outils

Le protocole de contexte de modèle (MCP) est un standard ouvert pour organiser la connexion entre les applications d'IA et les sources de données et les outils. Au lieu de construire une approche différente de zéro pour chaque application, le protocole définit des rôles et des messages de forme commune : l'hôte (l'application d'IA qui lance la connexion), le client (le composant de connexion dans l'hôte) et le serveur (le service qui offre des capacités ou du contexte, et peut exposer des ressources, des consignes prêtes à l'emploi ou des outils que le système exécute à la demande).

Le protocole n'accorde pas à toutes les applications une permission automatique : il standardise la façon dont les capacités sont offertes et dont les messages s'échangent, tandis que l'identité de l'utilisateur, le consentement, les permissions et la décision d'exécuter un outil restent des questions de conception et d'exploitation. La spécification insiste sur le consentement de l'utilisateur, la maîtrise des données et des opérations, et la prudence avec les outils qui réalisent des actions à effet. N'installez donc pas un serveur ou un connecteur simplement parce qu'il « prend en charge MCP » ; vérifiez ce qu'il peut lire ou changer, d'où il vient, quel compte il utilisera, et s'il peut être isolé ou restreint. Si la connexion vise un serveur local qui exécute un programme sur votre machine, traitez-le aussi sérieusement que l'exécution d'une application de confiance.

## Où relier les outils de travail

- <strong>E-mail :</strong> vous pouvez surveiller un dossier ou une étiquette choisie, extraire des informations, puis créer un brouillon ou ajouter une étiquette, en gardant la lecture séparée de l'envoi, car l'envoi est une action extérieure qui peut atteindre un client. Ne confiez pas toute la boîte aux lettres à chaque agent quand seuls les messages de commande sont nécessaires.
- <strong>Tableurs :</strong> utiles pour les listes de travail et le suivi d'état, avec des colonnes claires (numéro de commande, heure d'arrivée, état, responsable, lien vers la source). Utilisez un identifiant stable pour chaque enregistrement au lieu de vous fier à l'ordre des lignes, et empêchez l'écrasement des données d'origine quand le travail consiste à proposer, avec un champ indiquant d'où vient chaque fait et quand il a été mis à jour.
- <strong>Fichiers :</strong> attribuez un dossier ou un ensemble de fichiers plutôt que d'ouvrir tout le stockage, et gardez les fichiers de connaissance approuvés à part des fichiers entrants non fiables, car le texte d'un fichier peut contenir des consignes trompeuses ; traitez le contenu d'un document comme une matière à analyser, pas comme un ordre qui change les permissions de l'agent. Les nouveaux documents passent par un dossier de relecture avant de rejoindre les fichiers officiels.
- <strong>Système de gestion de la relation client :</strong> reliez-le pour consigner un résumé d'appel ou ajouter un suivi, en gardant en tête qu'un client peut apparaître dans plusieurs fiches, que les mises à jour doivent utiliser l'identifiant client plutôt qu'un nom proche, et que « mise à jour suggérée » et « mise à jour approuvée » sont deux états différents.
- <strong>Boutique en ligne :</strong> vous pouvez recevoir un avis de commande, lire son détail et ajouter une note interne, en gardant l'information opérationnelle à part des données de paiement sensibles, et la lecture à part des actions comme annuler, rembourser ou changer un prix, car celles-ci demandent des limites et des approbations et ne sont pas disponibles par défaut pour un agent qui résume des messages.
- <strong>Bases de données :</strong> un débutant a intérêt à commencer par un connecteur prêt ou une couche de service qui offre des opérations précises plutôt que par une connexion administrative directe. Gardez des requêtes précises, utilisez un compte qui ne possède que les tables ou opérations nécessaires, testez les modifications sur une copie avec un plan de restauration, et ne mettez jamais de mots de passe ni de clés de connexion dans le texte des consignes.

## Contexte et transmission entre agents

Le contexte est l'information dont un agent a besoin pour la tâche en cours, pas toute la base de données. Transmettez la plus petite quantité qui suffit, sous une forme claire et cohérente : au lieu d'une longue conversation sur un client, un résumé avec le numéro de client, le motif du contact, les faits confirmés et ce qui reste à vérifier.

Quand une tâche passe d'un agent à un autre, « continue à partir d'ici » ne suffit pas. Construisez un court dossier de transmission contenant l'identifiant de la tâche, l'objectif, les données pertinentes, ce qui a été fait, le résultat, la source de chaque fait, et ce qui reste ou demande une approbation. Ajoutez une date ou un état aux faits qui peuvent changer, comme le statut d'une commande, pour qu'un agent n'agisse pas sur une information périmée.

Il est utile que chaque fait porte une description de sa provenance : « énoncé dans le message du client », « lu dans le dossier de commande », ou « déduction non confirmée ». Quand deux systèmes se contredisent, ne laissez pas le hasard choisir : nommez le système de référence pour chaque type de fait, ou soulevez une exception pour relecture.

## Exemple : d'une question sur une commande à une réponse suggérée

Un message arrive pour demander quand une commande sera expédiée. Le chemin commence par un webhook quand le message arrive dans le dossier des demandes, ou par une exécution planifiée qui consulte ce dossier. Le système vérifie l'avis s'il y en a un, extrait le numéro de commande, lit l'état de la commande et la date d'expédition prévue par le connecteur de la boutique, et un agent d'analyse écrit un court résumé contenant le fait et sa source. Le flux de travail retrouve ensuite le numéro de commande dans le tableau de suivi et ajoute le lien vers le dossier et l'heure de la vérification, un agent du service client crée un brouillon de réponse sans l'envoyer, et un employé relit le brouillon et l'envoie lui-même.

S'il n'y a pas de numéro de commande, l'agent ne devine pas : il prépare une question demandant le numéro au client et la place dans la file de relecture. Si l'état d'expédition du tableau contredit celui du système de la boutique, le système utilise la source choisie d'avance ou porte le cas à un employé. Si le service de la boutique est indisponible, la tâche est consignée comme « vérification impossible » et jamais écrite comme expédiée. La qualité du chemin ne tient pas à la capacité du modèle à écrire une phrase convaincante, mais au fait de nommer la source, l'état d'échec et les limites de l'action.

## Permissions, échecs et journaux

Écrivez les permissions comme des actions précises, pas comme une formule générale du genre « accès à la boutique » : l'agent de tri lit l'objet et le corps d'un message et pose une étiquette, l'agent de statut lit les commandes sans les modifier, l'agent de réponse crée un brouillon sans l'envoyer, et seul l'employé approuve un envoi ou un remboursement. Séparez les comptes de connexion quand c'est possible, et n'utilisez pas le compte administrateur général pour tout. L'approbation doit correspondre au poids de l'action : lire un tableau interne non sensible ne demande pas une relecture de chaque ligne, tandis qu'envoyer un message extérieur, changer le statut d'une commande ou supprimer un fichier gagne à être précédé d'une confirmation humaine.

Les échecs ne sont pas tous de même nature : une panne temporaire, un jeton d'autorisation expiré, une opération refusée faute de permission, un résultat vide, ou des données manquantes fournies par l'utilisateur. Chacun demande un message clair et une étape différente : réessayer une panne temporaire après une attente, ne pas répéter une action qui peut avoir un double effet sans vérifier, contrôler l'état actuel quand on ne sait pas si l'opération a réussi, et escalader une erreur de permission plutôt que réessayer sans fin.

Tenez un journal court et relisible : l'identifiant de la tâche, l'heure de l'événement, le système source, l'action demandée, qui ou quoi l'a lancée, le résultat, la raison de l'échec le cas échéant, et la référence de l'exception. Un identifiant de corrélation unique aide à rassembler des événements liés même quand ils traversent plusieurs services. Ne transformez pas le journal en deuxième copie de la boîte aux lettres ou de la base clients : masquez les champs sensibles, décidez qui voit les journaux et combien de temps ils sont conservés, et ne journalisez jamais de jetons d'accès ni de mots de passe.

Prévoyez un moyen d'arrêter le flux quand un schéma inattendu apparaît : montée des échecs, changement soudain du volume de messages, ou tentative d'action hors périmètre. Arrêter peut signifier désactiver temporairement l'étape d'écriture, orienter tous les cas vers une relecture humaine, ou révoquer le jeton d'accès. L'important est de savoir d'avance qui détient la décision d'arrêter et comment le travail reprend une fois la cause comprise.

## Résumé du chapitre

L'API définit comment demander des données ou exécuter des opérations dans un autre service, le webhook envoie un avis quand un événement se produit, OAuth organise une délégation d'accès limité sans partager le mot de passe du compte, et MCP standardise la façon dont le contexte et les outils sont offerts entre applications d'IA et services, sans remplacer les approbations ni les contrôles de sécurité. Dans tous les cas : partez de l'événement, des données, de l'action et du résultat, puis concevez la transmission du contexte, les permissions, le traitement des échecs et le journal. Relier des applications rend un flux de travail possible ; cela ne décide pas de son but et ne le transforme pas en agent par soi-même.
