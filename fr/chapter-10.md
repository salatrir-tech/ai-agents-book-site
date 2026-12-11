---
layout: "article"
lang: "fr"
slug: "chapter-10"
title: "Chapitre 10 : mesurer la performance d'une équipe d'agents — résumé"
desc: "Résumé du chapitre 10 : la base de référence, le jeu d'évaluation, les mesures de précision, d'achèvement, de temps, de coût et d'erreur, la comparaison équitable avant d'élargir, un tableau de bord pour une petite équipe et le journal d'évaluation."
og: "/og-chapter-10.png"
available: [ar, en, fr]
permalink: "/fr/chapter-10.html"
---

<p class="lead">« Ça semble plus rapide » ou « le résultat m'a plu » ne suffisent pas. Mesurer sert ici à prendre une décision : améliorer l'agent, le garder, réduire son rôle, ou l'arrêter.</p>

<figure>
<svg viewBox="0 0 760 144" role="img" aria-label="De la base de référence à la décision" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="10" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="95" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Base</text>
<text x="95" y="82" text-anchor="middle" fill="#5b6773" font-size="11">comment le travail se fait</text>
<rect x="200" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="285" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Jeu de test</text>
<text x="285" y="82" text-anchor="middle" fill="#5b6773" font-size="11">cas réels et critères</text>
<rect x="390" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="475" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Comparaison juste</text>
<text x="475" y="82" text-anchor="middle" fill="#5b6773" font-size="11">même difficulté, mêmes termes</text>
<rect x="580" y="28" width="170" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="665" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Décision</text>
<text x="665" y="82" text-anchor="middle" fill="#5b6773" font-size="11">améliorer, élargir ou arrêter</text>
</g></svg>
<figcaption>Dessiné pour ce site : le chemin qui relie la mesure à une décision dans le chapitre 10.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 336" role="img" aria-label="Le chemin de la mesure : du résultat à la décision" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="12">
<rect x="14" y="22" width="138" height="60" rx="8" fill="#0d3b66"/><text x="83" y="46" text-anchor="middle" fill="#fff" font-weight="700">Résultat observable</text><text x="83" y="66" text-anchor="middle" fill="#dbe7f0" font-size="11">et échec défini</text>
<rect x="166" y="22" width="138" height="60" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="235" y="46" text-anchor="middle" fill="#0d3b66" font-weight="700">Base de référence</text><text x="235" y="66" text-anchor="middle" fill="#5b6773" font-size="11">le travail d'aujourd'hui</text>
<rect x="318" y="22" width="138" height="60" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="387" y="46" text-anchor="middle" fill="#0d3b66" font-weight="700">Jeu d'évaluation</text><text x="387" y="66" text-anchor="middle" fill="#5b6773" font-size="11">cas réels et critiques</text>
<rect x="470" y="22" width="138" height="60" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="539" y="46" text-anchor="middle" fill="#0d3b66" font-weight="700">Comparaison</text><text x="539" y="66" text-anchor="middle" fill="#5b6773" font-size="11">mêmes conditions</text>
<rect x="622" y="22" width="124" height="60" rx="8" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/><text x="684" y="46" text-anchor="middle" fill="#0d3b66" font-weight="700">Décision</text><text x="684" y="66" text-anchor="middle" fill="#5b6773" font-size="11">améliorer, garder, arrêter</text>
<path d="M152 52H162" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a10)"/><path d="M304 52H314" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a10)"/><path d="M456 52H466" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a10)"/><path d="M608 52H618" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a10)"/>
<defs><marker id="a10" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 z" fill="#8aa4b8"/></marker></defs>
<rect x="14" y="104" width="366" height="104" rx="8" fill="#fff" stroke="#e2e8ee"/>
<text x="197" y="128" text-anchor="middle" fill="#0d3b66" font-weight="700">Les mesures se lisent ensemble</text>
<text x="197" y="150" text-anchor="middle" fill="#5b6773" font-size="11">précision · achèvement · temps · coût par tâche</text>
<text x="197" y="170" text-anchor="middle" fill="#5b6773" font-size="11">taux d'erreur et de reprise · satisfaction</text>
<text x="197" y="190" text-anchor="middle" fill="#5b6773" font-size="11">intervention humaine · productivité · rendement</text>
<rect x="394" y="104" width="352" height="104" rx="8" fill="#fdf2f2" stroke="#8c1c2b"/>
<text x="570" y="128" text-anchor="middle" fill="#8c1c2b" font-weight="700">Les pièges de la mesure</text>
<text x="570" y="150" text-anchor="middle" fill="#8c1c2b" font-size="11">un cas facile après le lancement contre une semaine chargée avant</text>
<text x="570" y="170" text-anchor="middle" fill="#8c1c2b" font-size="11">régler le système sur les cas de test puis s'en servir comme preuve</text>
<text x="570" y="190" text-anchor="middle" fill="#8c1c2b" font-size="11">une moyenne qui cache une petite catégorie à fort effet</text>
<rect x="14" y="222" width="732" height="98" rx="8" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="248" text-anchor="middle" fill="#0d3b66" font-weight="700">Le journal d'évaluation, une page par cycle</text>
<text x="380" y="272" text-anchor="middle" fill="#5b6773" font-size="11.5">date · tâche · base de référence · origine de l'échantillon · nombre de cas · critères écrits d'avance</text>
<text x="380" y="294" text-anchor="middle" fill="#5b6773" font-size="11.5">version des consignes et des outils · résultats · exemples d'erreurs · temps de relecture · décision et propriétaire</text>
</g></svg>
<figcaption>Dessiné pour ce site : le chemin de la mesure tel que le décrit le chapitre 10.</figcaption>
</figure>

## Partir du résultat, pas du nombre d'agents

Une équipe numérique ne réussit pas parce qu'elle contient beaucoup d'agents ou parce qu'elle utilise une plateforme particulière. Le succès se mesure à la distance parcourue vers un résultat utile, dans des limites acceptables de qualité, de permission et de coût. La mesure commence donc par une question pratique : quelle décision cette mesure va-t-elle aider à prendre ? Par exemple : l'agent peut-il préparer un brouillon de description produit destiné à la relecture ? Ou vaut-il mieux laisser les réponses aux réclamations à un employé ?

Pour chaque tâche, écrivez un résultat observable. « Améliorer le service client » est un objectif général, alors que « classer un message client dans le bon sujet, le résumer et l'orienter vers le bon employé sans perdre un fait essentiel » est un résultat testable. Définissez aussi ce qui compte comme échec : orienter vers le mauvais service, perdre une demande de remboursement, ou envoyer une réponse non autorisée. Les erreurs ne se valent pas : une faute de mise en forme dans un paragraphe n'est pas une action financière ni une divulgation d'information privée.

## La base de référence : que se passe-t-il aujourd'hui ?

Une base de référence est la description documentée de la performance de la méthode actuelle avant le changement, qu'il s'agisse d'un travail manuel, d'une automatisation ordinaire ou d'un assistant unique. Ne supposez pas que la base est « zéro » simplement parce que les agents n'ont pas encore été utilisés : le travail manuel peut être très bon, et il a un coût, un temps et des risques qu'il faut compter.

Choisissez une période ou un échantillon qui représente le travail normal, et notez pour chaque tâche : la taille du travail, le temps entre le début et la livraison, le temps réellement passé par une personne, le résultat accepté, les erreurs, les reprises et le coût direct. Séparez le temps d'attente du temps de travail effectif quand le délai vient d'une approbation ou d'une donnée manquante, et écrivez le contexte de l'échantillon : type de tâche, canal d'arrivée, niveau de complexité et conditions inhabituelles.

Ne comparez pas une journée calme après le lancement avec une semaine chargée avant. Comparez des tâches semblables, ou répartissez-les en catégories comme une question courante, une demande qui exige une recherche et une réclamation sensible. Quand le volume des demandes, l'expérience de l'employé ou les consignes changent, notez-le pour que l'effet d'un changement ne soit pas attribué à tort à l'agent. La base de référence peut être un système de comparaison simple : si l'agent traite des factures, comparez-le à l'employé ou aux règles automatiques existantes, pas à un système imaginaire qui ne se trompe jamais.

## Le jeu d'évaluation : un échantillon de test auquel revenir

Un jeu d'évaluation est un groupe de cas et d'entrées servant à tester la performance selon des critères définis : des messages antérieurs dont les données personnelles ont été retirées, des demandes synthétiques écrites par l'équipe, ou des cas relus par un expert du domaine. Chaque cas porte une description de ce qui s'est passé, du résultat acceptable et des erreurs qui comptent. Ne remplissez pas le jeu d'exemples faciles ; incluez le courant, le difficile, l'ambigu et les exceptions qui apparaissent dans le travail réel.

Partez d'enregistrements dont l'usage est légitime, en supprimant ou modifiant ce qui identifie des personnes quand c'est nécessaire, et ajoutez des cas conçus pour tester des points faibles précis : un message incomplet, des consignes contradictoires, une question hors du périmètre de l'agent. Une personne qui connaît le travail relit les réponses de référence, et les propositions du modèle ne deviennent pas une vérité de référence simplement parce qu'elles sont écrites avec assurance. Gardez un jeu fixe pour la comparaison, et ajoutez de nouveaux cas issus de l'exploitation après les avoir relus.

Écrivez les critères de réussite avant de voir les résultats de la nouvelle version : « l'agent doit identifier le bon service, conserver la date et le numéro de commande, et ne pas envoyer de réponse finale quand la politique n'est pas claire ». Cela limite la tentation de déplacer les règles d'évaluation pour justifier un résultat souhaité. Une tâche peut exiger plusieurs critères : classification correcte, champs complets, respect de la politique et résumé clair. L'évaluation ne signifie pas que chaque réponse a une seule forme ; dans un résumé, plusieurs versions peuvent être justes, il faut donc définir les éléments essentiels qui doivent survivre, puis évaluer leur exactitude et leur complétude, en combinant une liste de contrôle humaine et une mesure automatique.

## Les mesures qui expliquent la performance

- <strong>Précision :</strong> la part des résultats corrects selon une définition énoncée, en montrant séparément le taux de chaque type d'erreur quand certaines sont plus graves que d'autres, car une moyenne globale peut cacher que le système est excellent sur les questions courantes et mauvais sur les demandes sensibles.
- <strong>Taux d'achèvement :</strong> les tâches terminées au niveau de qualité demandé divisées par les tâches commencées, en précisant si l'achèvement signifie produire un brouillon ou finir après relecture humaine. Un texte partiel ou hors périmètre ne compte pas comme achèvement.
- <strong>Temps d'achèvement :</strong> d'un début défini à une fin définie, en notant le temps total, le temps humain effectif et le temps d'attente. Affichez la médiane à côté de la moyenne, car quelques cas très longs peuvent fausser la moyenne.
- <strong>Coût par tâche :</strong> les frais de plateforme, d'usage et de services liés, plus le coût du temps de relecture, des reprises et de la maintenance liés à la tâche. Montrez les coûts d'installation séparément du coût récurrent pour que le coût de construction ne se mélange pas à celui de l'exploitation.
- <strong>Taux d'erreur :</strong> les tâches comportant une erreur définie divisées par les tâches évaluées, en notant le type d'erreur, sa gravité et l'endroit où elle s'est produite, avec une échelle simple : faible, moyenne, élevée. Les incidents importants doivent pouvoir être rattachés au cas, à la version et aux réglages qui les ont produits.
- <strong>Taux de reprise :</strong> la part des tâches qui ont demandé une correction ou une nouvelle exécution, avec la raison (information manquante, erreur factuelle, formulation inacceptable, panne d'intégration, demande modifiée par l'utilisateur) et le temps supplémentaire occasionné.
- <strong>Satisfaction du client :</strong> mesurée par une question adaptée après le service, par la relecture des réclamations ultérieures, ou par une mesure opérationnelle au lien clair, et non par le ton de la réponse de l'agent. Notez combien de personnes ont répondu, car ceux qui répondent ne représentent pas forcément tous les clients.
- <strong>Taux d'intervention humaine :</strong> défini précisément : une relecture rapide, une correction de fond, une décision qui n'appartient pas à l'agent, ou le sauvetage d'une tâche échouée. Un taux bas n'est pas un objectif en soi ; quand l'intervention évite une erreur à fort effet, elle fait délibérément partie de la conception.
- <strong>Productivité :</strong> le volume de travail accepté sur une période ou par heure de travail, et non le nombre brut de sorties, en précisant si le chiffre inclut le temps d'installation et de maintenance. Lisez-la à côté de la précision, des erreurs et de la satisfaction, car la productivité peut monter pendant que la qualité baisse.
- <strong>Rendement de l'investissement :</strong> la valeur des bénéfices comparée aux coûts sur une période, sous la forme simple (bénéfice − coût) ÷ coût. Expliquez comment le bénéfice a été attribué au système : des heures réellement économisées, ou des pertes évitées qui peuvent être démontrées. Ne confondez pas le temps libéré en théorie avec un revenu réellement gagné ; quand la valeur monétaire ne peut pas être estimée avec confiance, montrez séparément les écarts de temps et de qualité plutôt qu'un ratio trompeur.

## Une comparaison équitable avant d'élargir

Quand vous comparez une méthode humaine à une méthode menée par un agent, rendez les tâches semblables en difficulté, en information disponible et en délai. Utilisez les mêmes cas quand c'est possible, ou répartissez-les au hasard en deux groupes équilibrés. Ne réutilisez pas tel quel un exemple sur lequel le système a été réglé ; gardez un jeu de test qui n'a jamais servi au réglage, pour mesurer la généralisation et non la mémorisation.

Comparez les sorties des deux méthodes à une même norme, et de préférence sans que l'évaluateur sache quel résultat vient de l'agent, car cela réduit l'effet de l'attente. Quand c'est possible, demandez à un second relecteur d'évaluer un échantillon et notez les désaccords pour clarifier les définitions. L'évaluation automatique est utile pour un tri répété mais doit être calibrée sur des échantillons relus par une personne, car le jugement d'un modèle peut être influencé par l'ordre ou la longueur des réponses.

Gardez fixes la version des consignes, le modèle, les outils et les réglages pendant tout le cycle de test, et notez tout changement de base de connaissance, de permission de connexion ou de version de plateforme. Les systèmes génératifs peuvent donner des résultats différents pour la même entrée : répétez les tests sur les cas importants ou notez la variation, au lieu de choisir la meilleure sortie. Décomposez le résultat par catégorie de travail, par canal et par niveau de risque, respectez la confidentialité des données, et ne cachez pas une petite catégorie faible en la fondant dans une grande moyenne.

## Un tableau de bord pour une petite équipe

Tenez le tableau de bord sur une page, avec chaque mesure définie, la période et la source indiquées, et ne le remplissez pas de chiffres qui ne mènent à aucune décision. Le chapitre présente un modèle où chaque mesure a : son calcul ou sa définition, la base de référence, la valeur actuelle de l'équipe, l'objectif local, et un signal qui appelle un contrôle. Exemples de signaux : une baisse dans une catégorie à haut risque, beaucoup de tâches qui s'arrêtent ou ne se terminent que formellement, une économie apparente compensée par une charge humaine plus grande, une erreur conséquente répétée, une intervention de fond cachée par une moyenne basse, une sortie brute qui monte pendant que la qualité baisse, ou un bénéfice non démontré et un coût sous-estimé.

Les chiffres des cellules viennent de votre propre mesure, et un objectif local se fixe après avoir compris la base de référence, le niveau de risque et ce que l'équipe peut supporter. N'importez pas l'objectif d'une autre entreprise dans votre contexte sans le vérifier. Une règle d'arrêt peut être descriptive : « pas d'envoi automatique tant que l'exactitude des prix ou des remboursements n'est pas confirmée », plutôt qu'un seuil numérique que les données ne soutiennent pas.

## Le journal d'évaluation périodique

Tenez un court enregistrement de chaque cycle : la date de mesure, le nom de la tâche, la description de la base de référence, l'origine de l'échantillon et sa méthode de choix, le nombre et les catégories de cas, les critères d'acceptation, la version des consignes et des outils, les résultats de chaque mesure, des exemples représentatifs d'erreurs, le temps de relecture humaine, les conditions d'exploitation inhabituelles, puis la décision, son propriétaire et la date de la prochaine revue. C'est cet enregistrement qui permet de comprendre pourquoi un résultat a changé au lieu de le deviner.

Exemple de la boutique : avant l'essai, l'équipe note un échantillon de messages ordinaires, marque à la main le bon service et les champs qui ne doivent pas être perdus, et mesure le temps effectif, le temps total, les erreurs et le nombre de reprises. L'agent traite ensuite un autre ensemble semblable sans envoyer de message à un client, et un employé relit le classement et le résumé. Si le temps de classement baisse mais que des cas apparaissent où l'agent a confondu une demande d'annulation avec une question de statut, déclarer l'essai réussi parce qu'il était plus rapide ne suffit pas : le responsable examine le type d'erreur et son effet, améliore la règle de classement et refait le test sur les mêmes cas et sur un nouvel ensemble. Si la catégorie visée s'améliore sans baisse des autres mesures, une exploitation limitée avec surveillance continue peut suivre ; si l'erreur conséquente se répète, la décision humaine reste au point d'orientation.

## D'une mesure à une décision

Quand un résultat est faible, localisez la faute avant de tout changer : entrée trop pauvre, critères vagues, consignes de l'agent, outil qui ne renvoie pas la donnée, permission insuffisante, ou cas qui demande un jugement humain. Liez chaque changement au type d'erreur qu'il vise, et refaites le test sur un jeu fixe plus de nouveaux cas, pour savoir si l'amélioration est réelle ou seulement une amélioration sur des exemples familiers.

Revoyez le tableau de bord à un rythme adapté au volume et au risque du travail : une tâche à faible volume peut être revue chaque semaine ou chaque mois, tandis qu'une action qui touche l'argent ou les données des clients demande une revue plus proche et des signaux d'arrêt clairs. Revoyez aussi les mesures elles-mêmes : une mesure de vitesse peut devenir inutile quand la qualité est le sujet, et un taux de précision peut ne pas suffire quand des erreurs rares ont de grands effets.

Donnez à chaque mesure un propriétaire et une responsabilité claire : qui confirme que l'échantillon est solide ? Qui classe une erreur ? Qui approuve le passage de l'agent à un niveau de permission supérieur ? Qui l'arrête quand une faute se répète ? Le but est de comprendre et d'améliorer le processus en respectant la vie privée des employés et des clients, pas de surveiller les individus.

La mesure aide le jugement, elle ne le remplace pas : une décision d'élargir combine la qualité de l'adéquation des résultats, les limites du risque, le coût complet et la satisfaction des utilisateurs. Si la performance est bonne dans un périmètre étroit, élargissez progressivement en poursuivant l'évaluation ; si le résultat est instable ou ne couvre pas les cas importants, gardez une exploitation limitée ; si le risque ou le coût dépasse la valeur attendue, arrêtez l'expérience ou reconcevez la tâche.

## Résumé du chapitre

La mesure commence par une base de référence qui décrit le travail actuel, puis un jeu d'évaluation qui représente des cas réels, et des critères de réussite écrits avant l'essai. Précision, achèvement, vitesse, coût, satisfaction, erreurs, reprises, intervention humaine, productivité et rendement se lisent ensemble, le résultat ne se réduit pas à un seul chiffre, et des échantillons différents ou des réglages qui changent ne se comparent pas comme si la comparaison était équitable. Tout est consigné, et chaque cycle se transforme en une décision précise : améliorer, exploiter dans un périmètre limité, élargir progressivement, ou arrêter.
