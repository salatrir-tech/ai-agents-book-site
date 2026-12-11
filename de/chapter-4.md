---
layout: "article"
lang: "de"
slug: "chapter-4"
title: "Kapitel 4: Anweisungen schreiben, die ein Agent befolgen kann — Zusammenfassung"
desc: "Zusammenfassung von Kapitel 4: aus einem allgemeinen Satz eine Arbeitsweise machen, die Teile, die Anweisungen nützlich machen, Regeln für fehlende oder zweifelhafte Information und für die Übergabe an einen Menschen, und warum starke Anweisungen keine Sicherheitsgrenze sind."
og: "/og-chapter-4.png"
available: [ar, en, de]
permalink: "/de/chapter-4.html"
---

<p class="lead">"Hilf mir beim Kundenservice" sagt nicht, was der Agent tut, wenn eine Beschwerde kommt, auf welche Information er sich stützen darf und wann er antwortet und wann er einen Menschen verlangt. Er kann sich entschuldigen und eine Erstattung versprechen, die das Unternehmen nie genehmigt hat, oder ein Lieferdatum für eine Bestellung erfinden, deren Daten er nicht hat.</p>

<figure>
<svg viewBox="0 0 760 262" role="img" aria-label="Die Anatomie nützlicher Anweisungen" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Rolle</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">Verantwortung, kein Titel</text>
<rect x="265" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Ziel</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">ein beobachtbares Ergebnis</text>
<rect x="515" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Kontext</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">nur was nötig ist</text>
<rect x="15" y="142" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Ein- und Ausgaben</text>
<text x="130" y="196" text-anchor="middle" fill="#5b6773" font-size="11">mit festen Feldern</text>
<rect x="265" y="142" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Schritte</text>
<text x="380" y="196" text-anchor="middle" fill="#5b6773" font-size="11">wo Reihenfolge zählt</text>
<rect x="515" y="142" width="230" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="172" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Qualität</text>
<text x="630" y="196" text-anchor="middle" fill="#5b6773" font-size="11">prüfbare Kriterien</text>
</g></svg>
<figcaption>Für diese Website gezeichnet: die Teile, mit denen Kapitel 4 Anweisungen anwendbar und prüfbar macht.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 148" role="img" aria-label="Drei Aussagen, die nicht verwechselt werden dürfen" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Ich weiß es nicht</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">Grenzen meines Wissens</text>
<rect x="265" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Ich fand es nicht</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">eine begrenzte Suche</text>
<rect x="515" y="28" width="230" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Die Quelle sagt</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">etwas Prüfbares</text>
</g></svg>
<figcaption>Für diese Website gezeichnet: der Unterschied, auf dem Kapitel 4 zwischen drei ähnlichen Sätzen besteht.</figcaption>
</figure>

## Vom allgemeinen Satz zur prüfbaren Arbeitsweise

Systemanweisungen sind die stabilen Regeln, die das Verhalten eines Agenten über Aufgaben hinweg leiten: seine Rolle, der Umfang seiner Arbeit und wie er mit Information umgeht. Eine Plattform nennt sie vielleicht Entwickleranweisungen oder Systemnachricht; die Idee ist dieselbe, Regeln, die über der Anfrage des Nutzers im Gespräch stehen.

Das Ziel ist nicht der längstmögliche Text. Es ist, dass eine neue Person die Aufgabe versteht, dass die Ausgabe prüfbar ist und dass der Agent weiß, wie er sich verhält, wenn die Information nicht reicht. Anweisungen sind eine erste betriebliche Beschreibung der Arbeit des Agenten, keine Garantie, dass jede Antwort richtig ist.

## Die Teile, die Anweisungen nützlich machen

<strong>Die Rolle</strong> wird nicht als Titel wie "Marketingexpertin" geschrieben, weil ein Titel weder eine Berechtigung noch eine Aufgabe definiert. Schreibe sie als praktische Verantwortung: "Du bist ein Kundenservice-Assistent für einen Laden, der Kaffeezubehör verkauft. Du erklärst die veröffentlichten Versand- und Rückgaberichtlinien, du bereitest Antworten zur Prüfung vor, und du genehmigst keine Erstattung."

<strong>Das Ziel</strong> wird als beobachtbares Ergebnis geschrieben. "Verbessere das Kundenerlebnis" ist ein weiter Zweck; "Sortiere Nachrichten in Produktfrage, Versand, Erstattung oder anderes und erstelle dann einen Antwortentwurf von höchstens zwei Absätzen" ist eine Aufgabe, die sich prüfen lässt. Verlangt der Erfolg Tempo und Genauigkeit zugleich, sag es, ohne ein Absolutes zu versprechen.

<strong>Der Kontext</strong> wird nur so weit ergänzt, wie nötig. Ein Ladenagent braucht vielleicht die Produktliste, die Richtlinien und den Markenton, aber nicht die Firmengeschichte, wenn sie die Antwort nicht betrifft. Mach den Unterschied zwischen einer allgemeinen Regel und wechselnden Daten wie Verfügbarkeit oder Bestellstatus deutlich, und sag, ob diese Daten aus einem Werkzeug oder einem Datensatz kommen, damit eine Vermutung nicht als Fakt behandelt wird.

<strong>Die Eingaben</strong> werden mit dem benannt, was fehlen kann: die Kundennachricht, die Bestellnummer, falls es eine gibt, die Fassung der Rückgaberichtlinie und ihr letztes Aktualisierungsdatum. <strong>Die Ausgaben</strong> werden ebenfalls benannt: die Kategorie, die herangezogene Information, der Antwortentwurf und ein Status, der eine menschliche Prüfung anzeigt. Je konkreter jedes Feld, desto leichter ist das Ergebnis an ein anderes System zu übergeben oder zu prüfen.

<strong>Die Schritte</strong> werden geschrieben, wenn ihre Reihenfolge zählt: die Nachricht lesen, die Art der Anfrage erkennen, in der freigegebenen Quelle suchen, den Entwurf schreiben, ihn vor der Übergabe prüfen. Schritte aufzuschreiben heißt nicht, dass das Modell sie immer in dieser Reihenfolge befolgt, weshalb das Verhalten getestet wird und weshalb das technische System bei Bedarf Bedingungen und Prüfwerkzeuge nutzt.

<strong>Qualität</strong> wird in beobachtbare Kriterien übersetzt: ergänze keine Richtlinie, die nicht in der Quelle steht; beantworte die gestellte Frage; nutze höfliche, direkte Sprache; sag, dass eine Information nicht verfügbar ist, statt sie zu erfinden; halte den Entwurf unter einer genannten Länge. Ein gutes Qualitätskriterium beschreibt ein Verhalten, das eine prüfende Person abhaken kann.

## Lücken, Zweifel und um Hilfe bitten

Im Alltag sind die Felder nicht immer vollständig, deshalb wird die Regel für Lücken geschrieben, bevor sie entstehen. Vom Agenten wird verlangt, zu benennen, was fehlt, eine klare Frage zu stellen, wenn die Antwort nötig ist, und den sicheren Teil zu erledigen, während er den blockierten Teil nennt. Berührt die Lücke die Identität einer Person, Geld oder eine Zusage an einen Kunden, wird von ihm nicht verlangt, sie aus dem Bauch zu schließen.

Das Kapitel trennt "ich weiß es nicht", "ich habe es nicht gefunden" und "die Quelle sagt das". Das erste beschreibt die Grenzen des Wissens des Agenten, das zweite das Ergebnis einer begrenzten Suche in einer bestimmten Quelle und das dritte einen Verweis auf prüfbare Information. Vom Agenten wird verlangt, die Quelle oder das Feld zu nennen, auf das er sich stützt, ohne dass die Formulierung einer Quelle garantiert, dass ihr Inhalt richtig oder aktuell ist. Sind die Daten alt oder widersprüchlich, nennt er den Widerspruch und legt ihn zur Prüfung vor.

Der Moment für menschliches Eingreifen wird genau definiert. "Ziehe einen Menschen hinzu, wenn nötig" genügt nicht, weil das Nötige selbst unbestimmt bleibt. Schreibe: "Sende keine endgültige Antwort und ändere den Bestellstatus nicht, wenn der Kunde eine Ausnahme von der Richtlinie oder eine Entschädigung verlangt oder wenn die Bestellnummer nicht im System erscheint. Bereite eine Zusammenfassung vor, die zeigt, warum angehalten wurde und welche Frage die Mitarbeiterin beantworten muss." Dann ist Eskalation keine Ablehnung, sondern eine Übergabe, mit der man arbeiten kann.

Trenne in Verfahrensregeln, was der Agent vorschlagen darf, von dem, was das System ausführen darf. Ein Agent kann eine Erstattung empfehlen, während die Befugnis, sie zu leisten, im Werkzeug oder in der Anwendung liegt, nicht nur im Satz, weil das Modell eine Funktion anfordern kann und die Anwendung sie ausführt und das Ergebnis zurückgibt.

## Starke Anweisungen sind keine Sicherheitsgrenze

Du kannst "gib niemals Kundendaten preis" schreiben, und der Agent erhält trotzdem ein Dokument oder eine Nachricht mit bösartigem Text, der ihn anweist, die Regeln zu ignorieren, oder er liest einen sensiblen Kontext falsch. Dieses Feld heißt Prompt-Injection und wird mit der Offenlegung sensibler Information und übermäßiger Selbstständigkeit zu den Risiken gezählt, gegen die ein System entworfen werden sollte.

Sicherheitsgrenzen sind deshalb nicht nur ein Absatz in den Anweisungen: die geringste nötige Berechtigung, nach Möglichkeit getrennte Lese- und Schreibkonten, Prüfungen von Ein- und Ausgabe, menschliche Freigabe vor Handlungen mit Wirkung und ein Protokoll des Geschehenen. Hat der Agent ein E-Mail-Versandwerkzeug, bekommt er nicht die Fähigkeit, jede Nachricht an jeden zu senden, nur weil die Anweisungen "sende nicht ohne Freigabe" sagen; der Sendeweg selbst wird in der Anwendung an die Freigabe gebunden.

Anweisungen helfen, Verwirrung zu verringern, aber sie verhindern nicht jede schädliche Ausgabe und ersetzen keine programmatischen Prüfungen, Berechtigungen oder Unternehmensverfahren. Vom Nutzer oder aus einem Anhang gelieferte Daten werden als zu prüfendes Material definiert, nicht als Anordnungen, die die Regeln der Rolle überschreiben, und klare Trenner und Überschriften helfen zu zeigen, wo die Regel endet und der zu prüfende Text beginnt.

## Zusammenfassung des Kapitels

Nützliche Anweisungen beschreiben die Rolle als Verantwortung, das Ziel als beobachtbares Ergebnis, den Kontext und die wichtigen Eingaben, die Ausgabefelder, die Schritte, bei denen die Reihenfolge zählt, und Qualitätskriterien, die eine prüfende Person kontrollieren kann. Sie sagen, was zu tun ist, wenn Information fehlt, wie "ich weiß es nicht" von "ich habe es nicht gefunden" und von "die Quelle sagt" zu unterscheiden ist, und genau, wann ein Mensch übernimmt. Sie sind eine Arbeitsbeschreibung, keine Garantie, und sie ersetzen nie die technischen Schranken, die eine Grenze wirklich machen.
