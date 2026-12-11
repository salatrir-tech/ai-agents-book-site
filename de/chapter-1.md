---
layout: "article"
lang: "de"
slug: "chapter-1"
title: "Kapitel 1: die Welt der KI-Agenten verstehen — Zusammenfassung"
desc: "Zusammenfassung von Kapitel 1: Modell, Assistent, Agent und Workflow, die Bestandteile eines Agenten, der Kreislauf aus Planen, Handeln und Beobachten, die fünf Stufen der Selbstständigkeit und wann einfache Automatisierung genügt."
og: "/og-chapter-1.png"
available: [ar, en, de]
permalink: "/de/chapter-1.html"
---

<p class="lead">Eine digitale Aufgabe lässt sich in einem einzigen Gespräch erledigen, durch einen festen automatisierten Workflow oder durch einen Agenten, der seine Schritte und Werkzeuge im Lauf der Ausführung wählt. Die richtige Wahl beginnt bei der Art der Aufgabe, nicht dabei, wie verlockend das Wort "Agent" klingt.</p>

<figure>
<svg viewBox="0 0 760 144" role="img" aria-label="Fünf Stufen der Selbstständigkeit" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="-5" y="28" width="138" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="64" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Schlägt vor</text>
<text x="64" y="82" text-anchor="middle" fill="#5b6773" font-size="11">ohne Ausführung</text>
<rect x="153" y="28" width="138" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="222" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Bereitet vor</text>
<text x="222" y="82" text-anchor="middle" fill="#5b6773" font-size="11">dann Prüfung</text>
<rect x="311" y="28" width="138" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Begrenzte Aktion</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">nach Kontrolle</text>
<rect x="469" y="28" width="138" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="538" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Wählt Schritte</text>
<text x="538" y="82" text-anchor="middle" fill="#5b6773" font-size="11">in Grenzen</text>
<rect x="627" y="28" width="138" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="696" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Weite Delegation</text>
<text x="696" y="82" text-anchor="middle" fill="#5b6773" font-size="11">mit Aufsicht</text>
</g></svg>
<figcaption>Für diese Website gezeichnet: die fünfstufige Leiter der Selbstständigkeit aus Kapitel 1.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 330" role="img" aria-label="Die Bestandteile eines Agenten und der Kreislauf" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="14">
<rect x="30" y="30" width="230" height="70" rx="9" fill="#eef5f9" stroke="#0d3b66"/><text x="145" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700">Modell</text><text x="145" y="80" text-anchor="middle" fill="#5b6773" font-size="12">liest, schlägt vor, entwirft</text>
<rect x="30" y="115" width="230" height="70" rx="9" fill="#eef5f9" stroke="#0d3b66"/><text x="145" y="143" text-anchor="middle" fill="#0d3b66" font-weight="700">Anweisungen und Ziel</text><text x="145" y="165" text-anchor="middle" fill="#5b6773" font-size="12">was als fertig gilt, wann Stopp</text>
<rect x="30" y="200" width="230" height="70" rx="9" fill="#eef5f9" stroke="#0d3b66"/><text x="145" y="228" text-anchor="middle" fill="#0d3b66" font-weight="700">Werkzeuge</text><text x="145" y="250" text-anchor="middle" fill="#5b6773" font-size="12">in einem anderen System lesen</text>
<rect x="520" y="115" width="210" height="70" rx="9" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/><text x="625" y="143" text-anchor="middle" fill="#0d3b66" font-weight="700">Orchestrator</text><text x="625" y="165" text-anchor="middle" fill="#5b6773" font-size="12">führt aus, stoppt, fragt nach</text>
<path d="M265 65 L515 140" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#e1)"/>
<path d="M265 150 H515" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#e1)"/>
<path d="M265 235 L515 175" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#e1)"/>
<defs><marker id="e1" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 z" fill="#8aa4b8"/></marker></defs>
<rect x="520" y="230" width="210" height="70" rx="9" fill="#fff" stroke="#0d3b66" stroke-dasharray="4 3"/><text x="625" y="258" text-anchor="middle" fill="#0d3b66" font-weight="700">Kontext und Gedächtnis</text><text x="625" y="280" text-anchor="middle" fill="#5b6773" font-size="12">was es jetzt braucht, nicht alles</text>
<path d="M625 205 V228" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#e1)"/>
<text x="380" y="320" text-anchor="middle" fill="#5b6773" font-size="12">Der Kreislauf: Ziel verstehen, Schritt wählen, handeln, Ergebnis lesen, entscheiden</text>
</g></svg>
<figcaption>Für diese Website gezeichnet: die Bestandteile eines Agenten, wie Kapitel 1 sie beschreibt.</figcaption>
</figure>

## Modell, Assistent, Agent und Workflow

Ein Sprachmodell ist ein Programm, das Muster in Sprache lernt und dann Text nach dem erzeugt, was es erhält. Es ist der Teil, der die Anfrage versteht und die Antwort erzeugt, aber es schickt keine E-Mail und ändert nicht von selbst einen Datensatz in einem Laden. Es kann vorschlagen, was zu tun ist; einen externen Dienst zu erreichen und die Handlung auszuführen, braucht eine Verbindung und eine Berechtigung.

Ein Assistent ist eine Oberfläche, mit der ein Mensch mit einem Modell arbeitet, meist im Gespräch. Ein Chatfenster macht nicht jede Nutzung zum Agenten: wenn du eine Produktbeschreibung anfragst und einen Absatz bekommst, den du selbst einfügst, hat dir ein Modell geholfen und das System die Aufgabe nicht weitergeführt.

Ein Agent ist ein System, das ein Modell nutzt, um innerhalb eines bekannten Ziels und bekannter Grenzen zu entscheiden, was es als Nächstes tut. Er kann Werkzeuge aufrufen, ihre Ergebnisse lesen und entscheiden, ob er einen weiteren Schritt braucht. Ein Workflow ist eine Reihe von Schritten, die ein Mensch im Voraus entworfen hat, meist durch ein Ereignis oder eine Bedingung ausgelöst. Er kann einen Schritt enthalten, der ein Modell zum Sortieren oder Entwerfen nutzt, und die folgenden Schritte bleiben vorab festgelegt.

Die praktische Unterscheidung ist eine Frage: Wer entscheidet über den nächsten Schritt? Wenn der Entwurf Reihenfolge, Übergänge und erwartete Ergebnisse festlegt, hast du Automatisierung. Wenn das Modell anhand des Zustands und der Ergebnisse zwischen verfügbaren Handlungen wählt, hast du Agentenverhalten. Viele Systeme verbinden beides: ein fester Ablauf nimmt die Anfrage an, übergibt einen unklaren Teil an einen Agenten und übernimmt dann wieder die Kontrolle, um das Ergebnis zu prüfen oder eine menschliche Freigabe zu verlangen.

## Woraus ein Agent besteht

Ein Agent ist kein magisches Modell, das allein arbeitet. Er ist eine Anordnung von Teilen, und jedes definiert eine Seite seiner Fähigkeit und seiner Grenzen.

- <strong>Das Modell</strong> liest die Eingabe, schlägt den nächsten Schritt vor und schreibt die Ausgabe. Scheinbare Klugheit einer Antwort sollte nicht mit einer tatsächlichen Berechtigung verwechselt werden.
- <strong>Anweisungen und Ziel</strong> beschreiben das gewünschte Ergebnis, den Kontext, die Form der Ausgabe und was das System nicht tun darf. "Kümmere dich um Kunden" ist ein vages Ziel. "Lies die Kundennachricht, entscheide, ob sie nach dem Status einer Bestellung oder nach einem Produkt fragt, sammle bei Bedarf die Bestellnummer, erstelle dann einen Antwortentwurf und versende ihn nicht" ist eine Anweisung, die sich testen lässt.
- <strong>Werkzeuge</strong> sind der Weg zu Informationen oder Handlungen außerhalb des Textes: suchen, eine Datei lesen, Bestände prüfen, einen E-Mail-Entwurf anlegen. Ein Werkzeug hat Eingaben, Ausgaben und Berechtigungen, und seine wirkliche Fähigkeit ist die, die das System ihm gegeben hat, nicht die, die sein Name vermuten lässt.
- <strong>Kontext</strong> ist das, was das Modell in diesem Moment braucht: die Anfrage, die Anweisungen, abgerufene Informationen, Werkzeugergebnisse und die relevanten früheren Nachrichten. Kontext wird ausgewählt, nicht vollgestopft, weil unnötiges Detail das Wichtige schwerer sichtbar macht.
- <strong>Gedächtnis</strong> ist der Weg, Informationen für später zu bewahren, vom Gesprächsprotokoll bis zu Vorlieben, die Sitzungen überdauern. Nicht jede Aufgabe braucht Langzeitgedächtnis, und unnötiges Aufbewahren fügt Dinge hinzu, die organisiert und geschützt werden müssen.
- <strong>Der Orchestrator</strong> verwaltet den Austausch zwischen Modell und Werkzeugen: er schickt die Anfrage, erhält das gewählte Werkzeug und seine Eingaben, führt es aus, wenn es erlaubt ist, und gibt das Ergebnis zurück. Er kann die Aufgabe an einer Grenze anhalten, bei einem Werkzeugfehler oder wenn ein Mensch etwas freigeben muss.

Ein Führungspunkt ist hier wichtig: Gib einem Agenten keine Schreibrechte in allen Systemen, nur weil er ein Datum lesen muss. Wenn seine Aufgabe ist, einen Bestellstatus zu prüfen, genügt ein enges Lesewerkzeug; wenn er eine Antwort senden soll, mache das Senden zu einem eigenen, prüfbaren Schritt.

## Wie ein Agent plant, handelt und aus dem Gesehenen lernt

Der Lauf eines Agenten lässt sich als Kreislauf aus vier Bewegungen beschreiben: er versteht das Ziel und was verfügbar ist, wählt einen Schritt oder einen kurzen Plan, führt über ein Werkzeug eine Handlung aus oder erzeugt eine Antwort, und liest dann das Ergebnis und vergleicht es mit dem Erwarteten, um zu entscheiden, ob die Aufgabe fertig ist oder mehr Arbeit braucht.

Das Beispiel der verspäteten Lieferung zeigt es. Das System liest die Bestellnummer, ruft das Werkzeug des Ladens auf und liest dann das Ergebnis des Versanddienstes. Sagt das Ergebnis, dass die Adresse geklärt werden muss, fragt es den Kunden nach der fehlenden Angabe, statt einen Grund für die Verzögerung zu erfinden. Ist kein Verfolgungswerkzeug verfügbar oder die Bestellung nicht zu identifizieren, ist diese Beobachtung ein Signal zum Anhalten oder Übergeben, keine Einladung zum Raten.

Planen heißt nicht, vor jeder Handlung eine lange Liste zu schreiben. Ein Agent kann einen Schritt wählen, das Ergebnis prüfen und dann den nächsten entscheiden, was hilft, wenn die Information vorab nicht bekannt ist. Aber je länger der Kreislauf, desto mehr Raum zum Abdriften, deshalb bekommt er einen Rahmen: eine Höchstzahl an Versuchen, erlaubte Handlungen und klare Bedingungen für das Ende. Im Geschäftsentwurf geht es nicht darum, alles im Modell sichtbar zu machen, sondern die Schritte verständlich: Welche Information bekam es, welches Werkzeug, was gab das Werkzeug zurück, und was ließ es weitermachen oder anhalten? Ein Protokoll der Handlungen ist für die Prüfung klarer als eine Antwort allein.

Das Kapitel gibt ein hypothetisches Beispiel eines Ladens für Kaffeezubehör, in dem ein Kunde fragt, ob eine bestimmte Mühle zu seiner Maschine passt. Der Agent kann im Katalog nach den technischen Daten suchen, nach dem Maschinenmodell fragen, wenn es nicht genannt wurde, und dann vergleichen. Fehlt Information, ist das gute Verhalten eine konkrete Frage; sagt der Katalog die Verträglichkeit nicht klar, sagt er, dass der Katalog sie nicht belegt, und gibt die Frage an einen Menschen. Kein Rabatt, keine Bestelländerung, keine Bestätigung der Verträglichkeit anhand ähnlicher Namen. Die Qualität eines Agenten zeigt sich darin, wann er weitermacht, wann er fragt und wann er anhält, nicht darin, wie viele Werkzeuge er aufrufen kann.

## Stufen der Selbstständigkeit: eine Entwurfsleiter, keine Eigenschaft

Selbstständigkeit ist eine Skala, nichts, was ein System hat oder nicht hat. Das Kapitel bietet fünf praktische Stufen, die beschreiben, wie viel das System entscheidet, was ein Fehler kostet und wo ein Mensch eingreift.

1. <strong>Vorschlagen, nicht ausführen:</strong> der Agent liest die Anfrage und gibt eine Antwort oder Empfehlung, und ein Mensch führt jede äußere Handlung aus. Passt zu Zusammenfassungen und Entwürfen mit geringem Risiko.
2. <strong>Vorbereiten und prüfen:</strong> er sammelt die Daten und bereitet einen Entwurf vor oder füllt ein Formular, und ein Mensch prüft, bevor gesendet oder gespeichert wird. Passt zu Kundenantworten und Angeboten.
3. <strong>Begrenzte Ausführung nach Prüfung:</strong> er führt eine definierte Handlung unter einer prüfbaren Regel aus, etwa eine Nachricht etikettieren oder eine klare Anfrage erfassen, und ungewöhnliche Fälle bleiben zur Prüfung.
4. <strong>Schritte innerhalb von Grenzen wählen:</strong> der Agent entscheidet, welches verfügbare Werkzeug er in welcher Reihenfolge nutzt, und das System hält ihn an, wenn eine Grenze überschritten wird oder eine erhebliche Wirkung auftritt.
5. <strong>Erweiterte Delegation mit Aufsicht:</strong> er übernimmt eine längere Kette von Schritten, verfolgt die Ergebnisse und übergibt bei Ausnahmen, und braucht Stoppbedingungen, ein Protokoll und regelmäßige Prüfung. Das bedeutet keine unbegrenzte Befugnis.

Die Stufe wählt man nach den Folgen der Handlung, nicht danach, was das Modell in einem geglückten Test geschafft hat. Einen rückgängig machbaren Entwurf vorzubereiten ist weniger riskant, als einem Kunden eine Zusage zu senden, und ein Bestandsprotokoll zu lesen ist weniger wichtig als eine Menge zu ändern. Die Stufe verschiebt sich auch mit Datenqualität und Prüfbarkeit: kann das System das Ergebnis automatisch prüfen, lässt sich ein begrenzter Schritt erlauben; hängt der Erfolg an einer unscharfen Deutung, ist es besser, nachzufragen oder die Aufgabe einem Menschen zu geben.

## Arten von Agenten in der kaufmännischen Arbeit

Die Arten unterscheiden sich nach der Arbeit, nicht nach dem Plattformnamen, und ein Produkt kann mehrere verbinden.

- <strong>Recherche- und Suchagent:</strong> sammelt Informationen aus verfügbaren Quellen und fasst sie zusammen, wobei er zeigt, worauf er sich stützt, und füllt keine Lücke in der Beleglage mit einer Vermutung.
- <strong>Kundenservice-Agent:</strong> sortiert die Nachricht, sieht den Bestellstatus nach und bereitet eine Antwort vor. Er kann einfache vordefinierte Fälle senden und eine komplexe Beschwerde an einen Menschen geben. Die Antwort zu erstellen und sie zu senden sind zwei verschiedene Rechte.
- <strong>Analyseagent:</strong> macht aus Dateien oder Betriebsdaten Beobachtungen und Rückfragen, und die kaufmännische Entscheidung, etwa einen Preis zu ändern oder ein Produkt zu stoppen, bleibt bei der Inhaberin oder dem Inhaber des Geschäfts.
- <strong>Koordinationsagent:</strong> erhält ein breiteres Ziel, zerlegt es und leitet die Teile an Werkzeuge oder Teilsysteme. Koordination braucht kein Team selbstständiger Agenten; ein Koordinator mit festem Ablauf und einem menschlichen Prüfpunkt genügt.
- <strong>Agent für Content-Produktion:</strong> hilft, eine Produktbeschreibung oder einen Kampagnenentwurf aus freigegebenen Angaben zu erstellen, und veröffentlicht nicht direkt, wenn der Text Aussagen enthält, die geprüft werden müssen, oder eine Zusage an eine Marke.

Im Beispiel, eine Frage in einen Support-Entwurf zu verwandeln, sagt die Nachricht, dass das Produkt unvollständig ankam und der Kunde heute eine Lösung will. Der Agent stellt fest, dass es um eine bestehende Bestellung geht, findet oder erfragt die Bestellnummer, liest den Versanddatensatz und bereitet einen Entwurf vor, der sagt, was das System weiß, und den nächsten Schritt gemäß Richtlinie vorschlägt. Passt der Fall zu einer klaren Regel, legt er den Entwurf einem Menschen zur Freigabe vor; widersprechen sich die Daten oder deckt die Richtlinie den Fall nicht, gibt er ihn weiter, ohne Entschädigung zu versprechen.

## Wann einfache Automatisierung genügt

Wähle einfache Automatisierung, wenn die Schritte bekannt sind, die Eingaben strukturiert und die Entscheidung ohne wechselnde Deutung ist. Wenn jede neue Bestellung dieselbe Bestätigung in derselben Form braucht, ist eine Regel, die die Bestätigung beim Eingang einer Bestellung sendet, leichter zu testen als ein Agent, der jedes Mal entscheidet, wie er bestätigt. Automatisierung macht auch den Fehlerpunkt sichtbar: das Ereignis kam nicht an, die Verbindung schlug fehl oder die Regel passte nicht.

Wähle einen Agenten, wenn Fälle sich von Anfrage zu Anfrage unterscheiden und das System Text oder Kontext verstehen, ein Werkzeug unter Alternativen wählen oder nach einem unerwarteten Ergebnis weitermachen muss. Das ist keine Lizenz für breite Freiheit: die Ausführung kann auf einem kontrollierten Weg bleiben, mit der Wahl auf wenige Möglichkeiten beschränkt. Oft ist der beste Entwurf eine Mischung: ausdrückliche Regeln für die festen Teile, ein Modell oder ein Agent für den Teil, der Deutung braucht, und menschliche Freigabe für die Handlung mit Gewicht.

Beschreibe vor dem Hinzufügen eines Agenten die Aufgabe in einem Satz: Welches Ereignis startet sie, welches Ergebnis willst du, wie oft kommen Fälle, die die Regel nicht deckt, lässt sich das Ergebnis prüfen, und was passiert, wenn das System sich irrt? Vergleiche in jedem Fall die Qualität des Ergebnisses, die Betriebskosten und die Prüfzeit mit dem, was vor der Automatisierung geschah.

Das Beispiel des Kapitels: Ein Laden, der einen Hinweis will, wenn der Bestand fünf Stück erreicht, ist mit einer automatischen Warnung bedient. Eine Einkaufsmenge aus wechselnder Nachfrage, Lieferzeiten der Lieferanten und Saisonalität vorzuschlagen, braucht ein analytisches Modell oder einen Agenten, der die Faktoren sammelt und eine Empfehlung entwirft, und die Einkaufsentscheidung braucht weiterhin Grenzen, die die Inhaberin oder der Inhaber setzt: zugelassene Lieferanten, eine Ausgabengrenze und vielleicht eine Freigabe vor dem Senden.

## Fragen vor der Wahl einer Lösung

- Sind die Schritte der Aufgabe fest, oder ändern sie sich mit der Bedeutung der Eingabe?
- Brauche ich nur eine Antwort oder ein Lesen oder Schreiben in einem externen System?
- Welche Werkzeuge sind wirklich nötig, und welches ist die geringste Berechtigung für jedes?
- Welches Ergebnis lässt sich prüfen, bevor die Aufgabe als erledigt gilt?
- Welche Fälle müssen die Ausführung anhalten oder mehr Information verlangen?
- Welche Handlungen brauchen menschliche Freigabe, bevor sie wirken?

## Zusammenfassung des Kapitels

Das Modell erzeugt eine Antwort, der Assistent bietet eine Oberfläche, der Agent kann seine Schritte lenken und Werkzeuge innerhalb von Grenzen nutzen, und der Workflow führt eine vorab festgelegte Reihenfolge aus. Ein Agent besteht aus einem Modell, Anweisungen, Werkzeugen, Kontext und bei Bedarf Gedächtnis, mit einem Mechanismus zur Orchestrierung, der die Aufrufe ausführt und die Ergebnisse zurückgibt. Selbstständigkeit kommt in Stufen, bestimmt durch die Wirkung der Handlung und dadurch, wie weit sie prüfbar ist: wo die Schritte klar und die Eingaben strukturiert sind, ist Automatisierung einfacher; wo Fälle variieren und die Entscheidung Deutung braucht, kann die Aufgabe einen begrenzten Agenten oder einen Entwurf verdienen, der beides verbindet.
