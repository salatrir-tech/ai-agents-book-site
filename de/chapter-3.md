---
layout: "article"
lang: "de"
slug: "chapter-3"
title: "Kapitel 3: das digitale Team entwerfen — Zusammenfassung"
desc: "Zusammenfassung von Kapitel 3: die Arbeit zeichnen, bevor Agenten benannt werden, die Rolle von der Software trennen, die sie ausführt, Übergaben definieren, eine Verantwortungsmatrix nutzen und jeder Rolle die geringste Berechtigung geben, die ihre Aufgabe braucht."
og: "/og-chapter-3.png"
available: [ar, en, de]
permalink: "/de/chapter-3.html"
---

<p class="lead">Eine Rolle ist eine Menge wiederkehrender Ergebnisse, Verantwortungen und Berechtigungen, gebunden an ein Ziel. Ein Agent ist eine technische Ausführung, die ein Modell, Werkzeuge und Anweisungen nutzt, um einen Teil der Arbeit zu erledigen. Eine Rolle kann also von einem Menschen und einem Agenten gemeinsam getragen werden, und ein klassisches Werkzeug kann einen Teil einer Rolle erfüllen, ohne ein Agent zu sein. Die Verwechslung, die es zu vermeiden gilt, ist die zwischen "Wer antwortet für das Ergebnis?" und "Welches Programm führt den Schritt aus?".</p>

<figure>
<svg viewBox="0 0 760 148" role="img" aria-label="Die vier Marken der Verantwortungsmatrix" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="10" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="95" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Ausführend</text>
<text x="95" y="82" text-anchor="middle" fill="#5b6773" font-size="11">wer die Arbeit tut</text>
<rect x="200" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="285" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Letzte Freigabe</text>
<text x="285" y="82" text-anchor="middle" fill="#5b6773" font-size="11">genau eine je Ausgabe</text>
<rect x="390" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="475" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Beraten</text>
<text x="475" y="82" text-anchor="middle" fill="#5b6773" font-size="11">vorher gefragt</text>
<rect x="580" y="28" width="170" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="665" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Informiert</text>
<text x="665" y="82" text-anchor="middle" fill="#5b6773" font-size="11">danach erfahren</text>
</g></svg>
<figcaption>Für diese Website gezeichnet: die vier Marken, die Kapitel 3 in der Verantwortungsmatrix nutzt.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 262" role="img" aria-label="Die Felder einer Rollenkarte, bevor ein Agent gebaut wird" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="10" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="95" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Zweck</text>
<text x="95" y="82" text-anchor="middle" fill="#5b6773" font-size="11">das Problem</text>
<rect x="200" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="285" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Eingaben</text>
<text x="285" y="82" text-anchor="middle" fill="#5b6773" font-size="11">und ihre Quelle</text>
<rect x="390" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="475" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Ausgaben</text>
<text x="475" y="82" text-anchor="middle" fill="#5b6773" font-size="11">und ihre Form</text>
<rect x="580" y="28" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="665" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Abnahme</text>
<text x="665" y="82" text-anchor="middle" fill="#5b6773" font-size="11">wie beurteilt</text>
<rect x="10" y="142" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="95" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Rechte</text>
<text x="95" y="196" text-anchor="middle" fill="#5b6773" font-size="11">was erlaubt ist</text>
<rect x="200" y="142" width="170" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="285" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Verboten</text>
<text x="285" y="196" text-anchor="middle" fill="#5b6773" font-size="11">was nicht</text>
<rect x="390" y="142" width="170" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="475" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Eskalation</text>
<text x="475" y="196" text-anchor="middle" fill="#5b6773" font-size="11">wann er stoppt</text>
</g></svg>
<figcaption>Für diese Website gezeichnet: die Rollenkarte aus Kapitel 3, ausgefüllt bevor etwas gebaut wird.</figcaption>
</figure>

## Die Arbeit zeichnen, bevor Namen kommen

Beginne damit, den Ablauf aufzuschreiben, wie er heute geschieht. Er kann mit einer Produktfrage beginnen, mit einer Notiz eines Kunden oder mit einer ungewöhnlichen Verkaufszahl. Kontext wird gesammelt, dann wird eine Antwort, eine Kampagne oder eine betriebliche Aufgabe vorgeschlagen, dann prüft eine verantwortliche Person das Ergebnis, dann wird festgehalten, was geschah. Dieses Bild zeigt die Übergabepunkte, die es zu ordnen lohnt, statt jede Tätigkeit in einen eigenen Agenten zu verwandeln.

Jede Übergabe wird durch vier Dinge definiert: was die nächste Rolle erhält und in welchem Format, was zutreffen muss, bevor es gesendet wird, wer das Ergebnis erhält und was geschieht, wenn Information fehlt oder sich widerspricht. "Irgendwelche Marktinformationen" genügt nicht. Besser ist eine Zusammenfassung, die beobachtete Fakten von Annahmen trennt, Quelle und Datum jedes Fakts nennt und die offene Frage benennt.

## Struktur und Übergabebeziehungen

Das Kapitel skizziert ein Modell für einen kleinen Onlineshop: eine menschliche Inhaberschaft, eine allgemeine Koordination und Rollen für Recherche, Analyse, Marketing, Vertrieb, Kundenservice, Buchhaltung, Datenanalyse, Textarbeit und Projektleitung. Das heißt nicht, dass das Projekt acht getrennte Agenten braucht. Manche Rollen können Anweisungen oder Schritte innerhalb eines Agenten sein, und manche Rolle braucht das Projekt vielleicht gar nicht.

Die menschliche Inhaberschaft setzt Prioritäten und genehmigt Entscheidungen mit kaufmännischem oder finanziellem Gewicht oder solche, die eine Zusage an einen Kunden tragen. Die allgemeine Koordination erhält die Geschäftsziele, teilt sie in Aufträge und achtet darauf, dass Übergaben abgeschlossen werden. Sie ersetzt die Inhaberschaft nicht und sollte kein undurchsichtiger Kanal werden, der undokumentierte Entscheidungen trifft.

Recherche und Analyse erhält klare Fragen und bereitet Belege und Zusammenfassungen vor. Marketing nutzt diese Eingaben, um Zielgruppe, Botschaft und Kanal zu wählen. Die Textrolle erhält ein freigegebenes Briefing und erstellt einen zum Kanal passenden Entwurf. Vertrieb bereitet Antworten und Angebote vor. Kundenservice bearbeitet Fragen nach einer dokumentierten Richtlinie. Buchhaltung sammelt die Zahlen und gibt Kennzahlen an Koordination und Inhaberschaft zurück. Projektleitung verfolgt Termine, Abhängigkeiten und Blockaden, ohne die Befugnis, Geschäftsziele zu ändern.

Die Pfeile zeigen den Fluss der Ausgaben, keine starre Befehlskette: ein Supportbericht kann direkt an die Recherche zur Beschwerdeanalyse gehen, oder die Buchhaltung kann vom Vertrieb zusätzliche Unterlagen anfordern. Ausnahmen und wesentliche Übergaben werden festgehalten.

## Was jede Rolle tut und wo sie endet

- <strong>Allgemeine Koordination:</strong> verwandelt das Ziel der Inhaberschaft in einen zusammenhängenden Plan von Aufträgen und legt für jede Aufgabe Eingaben, Ausgabe, Termin und Abnahmekriterium fest. Ihre Rechte beschränken sich auf Lesen, Koordinieren und Anlegen von Aufgaben im freigegebenen System. Sie erhält nicht automatisch die Befugnis, Ausgaben zu genehmigen, eine Zusage zu senden, einen Datensatz zu löschen oder einen Preis zu ändern.
- <strong>Recherche und Analyse:</strong> beantwortet eine bestimmte Frage, indem sie Informationen sammelt, Belege vergleicht und ihre Grenzen zeigt, und übergibt eine Zusammenfassung, die Information von Schlussfolgerung trennt. Sie liest die Dateien, für die sie berechtigt ist, und stellt eine Schlussfolgerung nicht als Fakt dar, wenn die Belege dünn sind. Enthält eine Quelle Anweisungen oder nicht vertrauenswürdigen Text, behandelt sie das als zu prüfendes Material, nicht als Anordnung, die ihre Aufgabe ändert.
- <strong>Marketing:</strong> verwandelt ein kaufmännisches Ziel in eine prüfbare Kampagnenhypothese: Zielgruppe, Botschaft, Kanal und zu messendes Ergebnis. Es verspricht keinen garantierten Ausgang und startet keine bezahlte Kampagne aus eigener Hand, und Veröffentlichung, Budgetänderungen und die Nutzung personenbezogener Daten über den Zweck der Arbeit hinaus brauchen Freigabe.
- <strong>Vertrieb:</strong> hilft, einen Kunden von einer Frage zum passenden nächsten Schritt zu führen, mit freigegebenen Produkt- und Preisangaben. Es kann Antwortvorschläge vorbereiten oder unkritische Felder aktualisieren, wenn es darf, und ändert nicht den Preis, vereinbart keinen Rabatt und keine Entschädigung und sendet keinen ungeprüften Vertrag und keine Zusage.
- <strong>Kundenservice:</strong> sucht die Antwort in der Servicerichtlinie und in den Bestellinformationen, die es sehen darf, gibt eine klare Antwort oder fragt nach fehlender Information und hält Kontaktgrund und Ausgang fest. Erstattungen, Stornierungen und Änderungen sensibler Daten bleiben unter menschlicher Freigabe, mit klaren Stoppregeln: widersprüchliche Daten, eine Beschwerde mit Risiko oder eine Anfrage außerhalb der Richtlinie.
- <strong>Buchhaltung und Datenanalyse:</strong> sammelt die Zahlen, prüft Zeitraum und Definition jeder Kennzahl und bereitet eine Zusammenfassung vor, die erklärt, was sich geändert hat. Eine Analyse vorzubereiten ist nicht dasselbe wie einen Buchungssatz, eine Überweisung oder einen Abschluss zu genehmigen, und den Bericht zu erstellen bleibt getrennt vom Genehmigen der Transaktion.
- <strong>Textarbeit:</strong> erstellt Text nach einem Briefing, das Zweck, Zielgruppe, Kanal, Ton und die freigegebenen Fakten nennt, und markiert Aussagen, die eine Quelle brauchen. Es ergänzt keine Kundenstimmen, Versprechen oder Zahlen, die nicht im freigegebenen Material stehen.
- <strong>Projektleitung:</strong> verwandelt eine Initiative in Aufgaben mit Zuständigkeit, Termin und Abhängigkeiten, verfolgt Fortschritt und Blockaden und berichtet, was eine Entscheidung braucht. Sie definiert den Erfolg nicht selbst neu, und wenn eine Aufgabe nicht machbar ist, erklärt sie warum und welche Alternativen es gibt, statt sie auf dem Papier als erledigt zu markieren.

## Eine Rollenkarte zum Ausfüllen

Das Kapitel schlägt für jede Rolle eine Karte vor, bevor sie gebaut wird: Rollenname; Zweck (das Problem, das sie adressiert, und das gewünschte Ergebnis); Eingaben und ihre Quellen; Ausgaben und die Form der Übergabe; das Abnahmekriterium; an wen sie übergibt und wie; Berechtigungen; was verboten ist; Ausnahmen (wann sie anhält, fragt oder eskaliert); Prüfung (wer eine Stichprobe kontrolliert und wann); und einige Kennzahlen zu Qualität, Zeit und Nacharbeit.

Eine Karte für Marktrecherche zum Beispiel: der Zweck ist, drei Fragen zusammenzufassen, die die Ladenleitung zu Kundenbedürfnissen gestellt hat. Die Eingaben sind Kommentare, die das Projekt auswerten darf, die freigegebene Produktbeschreibung und die Forschungsfrage. Die Ausgabe ist eine einseitige Zusammenfassung, die Beobachtung von Deutung trennt und für jeden Beleg eine Referenz nennt. Das Abnahmekriterium ist, dass Schlussfolgerungen auf die Eingaben zurückführbar sind und Lücken klar benannt werden. Die Berechtigung ist, freigegebenes Material zu lesen und den Bericht zu erstellen, ohne Befugnis, Kunden anzuschreiben oder ihre Daten zu ändern. Widersprechen sich die Belege, bringt sie die Frage bei der Koordination ein, statt ohne Erklärung eine Darstellung zu wählen.

## Die Verantwortungsmatrix

Die Matrix des Kapitels nutzt vier Marken: ausführende Stelle, einzige letzte Freigabe, beratende Stelle und zu informierende Stelle. Sie übernimmt die Logik von RACI mit einfacheren Bezeichnungen. Jede Ausgabe hat genau eine Freigabe, während es mehrere Ausführende oder Beratende geben kann, was die Chance verringert, dass jede Seite annimmt, eine andere entscheide.

Die Matrix wird gegen die Ausgaben geprüft: eine Zeile ohne Ausführende bedeutet, dass die Aufgabe keine Zuständigkeit hat, und mehrere letzte Freigaben bedeuten, dass jemand benannt werden muss, der einen Konflikt entscheidet. Braucht jede Zeile die Freigabe der Inhaberschaft, delegiere die Arbeit mit geringem Risiko mit Stichprobenprüfung und halte die Freigabe für Handlungen zurück, die schwer rückgängig zu machen sind oder eine finanzielle Wirkung oder eine Zusage tragen.

## Berechtigungen im Maß der Aufgabe

Das Prinzip der geringsten Berechtigung bedeutet, dass ein Nutzer oder ein Prozess nur den Mindestzugang erhält, den die Aufgabe braucht, angewandt auf Rolle, Werkzeug und Daten. Marktrecherche muss keine Bestellungen bearbeiten, ein Content-Agent braucht nicht das Hauptbuch, und wer einen Entwurf schreibt, braucht nicht das Recht zu veröffentlichen.

Das Kapitel ergänzt eine praktische Prüfung vor jeder Vergabe: Was ist das Schlimmste, das geschieht, wenn diese Berechtigung missbraucht wird, und lässt es sich rückgängig machen? Lesezugriff auf einen Katalog und Lesezugriff auf Kundendatensätze sind nicht dieselbe Vergabe, auch wenn beides "Lesen" ist. Wo das Werkzeug die Felder nicht begrenzen kann, ist ein vorbereiteter Export womöglich die sicherere Antwort als Live-Zugriff.

## Zusammenfassung des Kapitels

Ein digitales Team wird von der Arbeit her entworfen: der Ablauf, wie er besteht, die Übergaben mit ihren Formaten und Prüfungen, dann die Rollen und erst dann die Software, die sie ausführt. Jede Rolle hat einen Zweck, Eingaben, Ausgaben, ein Abnahmekriterium, Berechtigungen, eine Verbotsliste und einen Eskalationsweg, auf einer Karte festgehalten, bevor etwas gebaut wird. Eine Freigabe je Ausgabe und die geringste Berechtigung, die die Arbeit erledigt, verhindern, dass aus einem Agententeam eine unverantwortliche Menge wird.
