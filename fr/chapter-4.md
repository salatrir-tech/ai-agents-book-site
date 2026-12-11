---
layout: "article"
lang: "fr"
slug: "chapter-4"
title: "Chapitre 4 : écrire des consignes professionnelles pour les agents — résumé"
desc: "Résumé du chapitre 4 : d'une phrase générale à une méthode vérifiable, les parties qui rendent une consigne utile, les manques et le doute, le moment de l'intervention humaine, et pourquoi une bonne consigne n'est pas une barrière de sécurité."
og: "/og-chapter-4.png"
available: [ar, en, fr]
permalink: "/fr/chapter-4.html"
---

<p class="lead">« Aide-moi pour le service client » ne dit pas ce que l'agent fait quand une réclamation arrive, sur quelle information il peut s'appuyer, ni quand il répond et quand il demande une personne. Il risque de s'excuser et de promettre un remboursement que l'entreprise n'a jamais autorisé, ou d'inventer une date de livraison pour une commande dont il ne détient pas les données.</p>

<figure>
<svg viewBox="0 0 760 262" role="img" aria-label="L’anatomie d’instructions utiles" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Rôle</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">une responsabilité, pas un titre</text>
<rect x="265" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">But</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">un résultat observable</text>
<rect x="515" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Contexte</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">seulement le nécessaire</text>
<rect x="15" y="142" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Entrées et sorties</text>
<text x="130" y="196" text-anchor="middle" fill="#5b6773" font-size="11">avec des champs nommés</text>
<rect x="265" y="142" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Étapes</text>
<text x="380" y="196" text-anchor="middle" fill="#5b6773" font-size="11">quand l’ordre compte</text>
<rect x="515" y="142" width="230" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Qualité</text>
<text x="630" y="196" text-anchor="middle" fill="#5b6773" font-size="11">des critères vérifiables</text>
</g></svg>
<figcaption>Dessiné pour ce site : les parties avec lesquelles le chapitre 4 rend les instructions applicables et vérifiables.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 148" role="img" aria-label="Trois énoncés à ne pas confondre" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Je ne sais pas</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">les limites de mes connaissances</text>
<rect x="265" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Je ne l’ai pas trouvé</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">une recherche limitée</text>
<rect x="515" y="28" width="230" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">La source dit</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">du vérifiable</text>
</g></svg>
<figcaption>Dessiné pour ce site : la différence que le chapitre 4 exige entre trois énoncés qui se ressemblent.</figcaption>
</figure>

## D'une phrase générale à une méthode vérifiable

Les consignes système sont les règles stables qui guident le comportement d'un agent d'une tâche à l'autre : son rôle, le périmètre de son travail et sa façon de traiter l'information. Une plateforme peut les appeler consignes de développement ou message système ; l'idée est la même, des règles qui se situent au-dessus de la demande de l'utilisateur dans la conversation.

Le but n'est pas le texte le plus long possible. Il est qu'une personne nouvelle puisse comprendre la tâche, que le livrable puisse être vérifié, et que l'agent sache comment se comporter quand l'information ne suffit pas. Les consignes sont une première description opérationnelle du poste de l'agent, pas une garantie que chaque réponse est juste.

## Les parties qui rendent une consigne utile

<strong>Le rôle</strong> ne s'écrit pas comme un titre du genre « expert marketing », car un titre ne définit ni une permission ni une tâche. Écrivez-le comme une responsabilité pratique : « Tu es assistant du service client pour une boutique qui vend du matériel de café. Tu expliques les politiques de livraison et de retour publiées, tu prépares des réponses à relire, et tu n'approuves pas de remboursement. »

<strong>L'objectif</strong> s'écrit comme un résultat observable. « Améliorer l'expérience client » est un but large ; « classe les messages en question produit, livraison, remboursement ou autre, puis produis un brouillon de réponse de deux paragraphes au maximum » est une tâche vérifiable. Si le succès exige à la fois rapidité et exactitude, dites-le sans promettre l'absolu.

<strong>Le contexte</strong> ne s'ajoute qu'en fonction du besoin. Un agent de boutique peut avoir besoin de la liste des produits, des politiques et du ton de la marque, mais pas de l'histoire de l'entreprise si elle n'affecte pas la réponse. Rendez claire la différence entre une règle générale et une donnée changeante comme la disponibilité en stock ou le statut d'une commande, et précisez si cette donnée vient d'un outil ou d'un dossier, pour qu'une supposition ne soit pas traitée comme un fait.

<strong>Les entrées</strong> sont nommées avec ce qui peut manquer : le message du client, le numéro de commande s'il existe, la version de la politique de retour et la date de sa dernière mise à jour. <strong>Les livrables</strong> le sont aussi : la catégorie, l'information utilisée, le brouillon de réponse, et un statut qui appelle une relecture humaine. Plus chaque champ est précis, plus il est facile de transmettre le résultat à un autre système ou de le relire.

<strong>Les étapes</strong> s'écrivent quand leur ordre compte : lire le message, identifier le type de demande, chercher dans la source approuvée, écrire le brouillon, le vérifier avant de le transmettre. Écrire les étapes ne signifie pas que le modèle les suivra toujours dans l'ordre, c'est pourquoi le comportement est testé et pourquoi le système technique utilise des conditions et des outils de vérification là où c'est nécessaire.

<strong>La qualité</strong> se transforme en critères observables : ne pas ajouter une politique absente de la source ; répondre à la question posée ; employer un langage poli et direct ; dire qu'une information est indisponible plutôt que l'inventer ; garder le brouillon sous une longueur donnée. Un bon critère de qualité décrit un comportement qu'un relecteur peut cocher.

## Manques, doute et demande d'aide

Dans le travail quotidien, les champs ne sont pas toujours complets, c'est pourquoi la règle sur les manques s'écrit avant qu'ils arrivent. On demande à l'agent d'identifier ce qui manque, de poser une question claire quand la réponse est nécessaire, et de compléter la partie sûre en énonçant la partie bloquée. Si le manque touche l'identité d'une personne, de l'argent ou un engagement envers un client, il ne lui est pas demandé de combler le vide par intuition.

Le chapitre sépare « je ne sais pas », « je ne l'ai pas trouvé » et « la source dit ceci ». Le premier décrit les limites de la connaissance de l'agent, le deuxième le résultat d'une recherche limitée dans une source précise, et le troisième une référence à une information vérifiable. On demande à l'agent de nommer la source ou le champ sur lequel il s'est appuyé, sans que la formulation d'une source garantisse que son contenu est exact ou à jour. Si la donnée est ancienne ou contradictoire, il énonce la contradiction et la porte en relecture.

Le moment de l'intervention humaine se définit précisément. « Consulte un humain en cas de besoin » ne suffit pas, car le besoin lui-même n'est pas défini. Écrivez : « N'envoie pas de réponse finale et ne change pas le statut de la commande si le client demande une exception à la politique, ou un dédommagement, ou si le numéro de commande n'apparaît pas dans le système. Prépare un résumé indiquant pourquoi tu t'es arrêté et à quelle question l'employé doit répondre. » L'escalade n'est alors pas un refus mais une transmission exploitable.

Dans les règles de procédure, séparez ce que l'agent peut proposer de ce que le système peut exécuter. Un agent peut recommander un remboursement tandis que l'autorité de l'émettre est fixée dans l'outil ou l'application, pas dans la phrase seule, car le modèle peut demander une fonction alors que c'est l'application qui l'exécute et renvoie le résultat.

## Une bonne consigne n'est pas une barrière de sécurité

Vous pouvez écrire « ne révèle jamais de données clients », et l'agent peut tout de même recevoir un document ou un message contenant un texte malveillant lui demandant d'ignorer les règles, ou mal lire un contexte sensible. Ce domaine est connu sous le nom d'injection de consignes, et il figure avec la divulgation d'informations sensibles et l'autonomie excessive parmi les risques contre lesquels un système doit être conçu.

Les limites de sécurité ne sont donc pas un paragraphe dans les consignes : la plus petite permission nécessaire, des comptes de lecture séparés des comptes d'écriture quand c'est possible, des contrôles d'entrée et de sortie, une approbation humaine avant les actions à effet, et une trace de ce qui s'est passé. Si l'agent dispose d'un outil d'envoi d'e-mails, il ne reçoit pas la capacité d'envoyer n'importe quel message à n'importe qui simplement parce que les consignes disent « n'envoie pas sans approbation » ; le chemin d'envoi lui-même est conditionné à une approbation dans l'application.

Les consignes aident à réduire la confusion, mais elles n'empêchent pas chaque sortie nuisible et ne remplacent ni les contrôles programmés, ni les permissions, ni les procédures de l'entreprise. Les données fournies par l'utilisateur ou dans une pièce jointe sont définies comme des entrées à examiner, pas comme des ordres qui écrasent les règles du rôle, et des séparateurs et des titres clairs aident à montrer où finit la règle et où commence le texte à analyser.

## Résumé du chapitre

Une consigne utile décrit un rôle comme une responsabilité, un objectif comme un résultat observable, le contexte et les entrées qui comptent, les champs du livrable, les étapes où l'ordre importe et des critères de qualité qu'un relecteur peut vérifier. Elle dit quoi faire quand l'information manque, comment distinguer « je ne sais pas » de « je ne l'ai pas trouvé » et de « la source dit », et exactement quand une personne prend le relais. C'est une description de travail, pas une garantie, et elle ne remplace jamais les barrières techniques qui rendent une limite réelle.
