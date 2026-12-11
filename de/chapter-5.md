---
layout: "article"
lang: "de"
slug: "chapter-5"
title: "Kapitel 5: Werkzeuge für den Bau von Agenten wählen — Zusammenfassung"
desc: "Zusammenfassung von Kapitel 5: erst entscheiden, was gebaut wird, dann das Produkt wählen; drei Werkzeugfamilien (fertige Assistenten und Modell-APIs, visuelle Automatisierungsplattformen, Code-Frameworks) und wie man Kosten vergleicht, ohne Einheiten zu vermischen."
og: "/og-chapter-5.png"
available: [ar, en, de]
permalink: "/de/chapter-5.html"
---

<p class="lead">Bevor du einen Namen aus einer Liste wählst, entscheide, was du baust. Ein Sprachmodell ist der Teil, der Eingaben versteht und Text oder eine strukturierte Ausgabe erzeugt. Eine Chat-Oberfläche lässt einen Menschen direkt mit ihm sprechen. Ein Agent erhält ein Ziel und Werkzeuge, die er zu nutzen bitten kann, kann entscheiden, welches Werkzeug er braucht, und Schritte wiederholen, bis er ein Ergebnis oder eine Stoppbedingung erreicht, und die tatsächliche Ausführung des Werkzeugs bleibt Verantwortung des Systems, das das Modell damit verbindet.</p>

<figure>
<svg viewBox="0 0 760 148" role="img" aria-label="Drei Familien von Werkzeugen" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Assistenten und APIs</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">am schnellsten zu testen</text>
<rect x="265" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Visuelle Plattformen</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">verbinden bestehende Dienste</text>
<rect x="515" y="28" width="230" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Code-Frameworks</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">mehr Kontrolle, mehr Pflege</text>
</g></svg>
<figcaption>Für diese Website gezeichnet: die drei Familien, die Kapitel 5 vergleicht.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 148" role="img" aria-label="Drei Einheiten, die man bei Kosten nicht mischen darf" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Was die Plattform zählt</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">Läufe oder Credits</text>
<rect x="265" y="28" width="230" height="96" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Was der Anbieter zählt</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">Modellaufrufe</text>
<rect x="515" y="28" width="230" height="96" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Prüfzeit</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">oft die größte Position</text>
</g></svg>
<figcaption>Für diese Website gezeichnet: die drei Einheiten, die Kapitel 5 vor dem Kostenvergleich trennt.</figcaption>
</figure>

## Modell, Chat, Agent, Workflow

Ein Workflow ist eine Folge von Schritten, die das System in einer vorab festgelegten Reihenfolge oder nach festen Regeln ausführt. Er kann einen KI-Schritt enthalten, und dieser Schritt macht den ganzen Ablauf nicht zum Agenten. In einer hypothetischen Ladenbestellung kann der Eingang einer Bestellung das Erfassen, das Senden einer Bestätigung und das Anlegen einer Kommissionieraufgabe auslösen; der Weg ist bekannt und braucht kein Modell, um den nächsten Schritt zu entscheiden. Ein Kundenservice-Agent dagegen muss vielleicht eine unklare Nachricht lesen, nach der Bestellnummer suchen und dann das richtige Nachschlagewerkzeug wählen, und dieser Teil enthält eine Entscheidung während der Ausführung.

Beides lässt sich verbinden: feste Regeln für Transport, Erfassung und Freigaben und ein Agent an einer engen Stelle, die Sprachdeutung oder eine Wahl zwischen Alternativen braucht. Du beginnst nicht mit einem Team mehrerer Agenten, nur weil der Name der Aufgabe groß klingt, denn mehr Agenten bringen Koordination, Zeit, Kosten und zusätzliche Fehlermuster. Probiere zuerst einen Modellschritt, dann einen Agenten mit begrenzten Werkzeugen, und gehe erst zur Koordination mehrerer Agenten über, wenn Tests zeigen, dass die Aufgabe getrennte Fachlichkeiten, unterschiedliche Berechtigungsgrenzen oder parallele Verarbeitung braucht.

## Drei Werkzeugfamilien

### Fertige Assistenten und Modell-APIs

Der übliche Einstieg ist eine Chat-Anwendung ohne Programmierung, und eine Plattform kann zusätzlich Verbindungen zu Diensten oder eine API bieten, mit der dein eigenes Programm Anfragen an das Modell schickt und seine Ergebnisse erhält. Bei einer fertigen Anwendung wählt man das Produkt nach Aufgabe und Umgebung; bei einer API wirst du dafür verantwortlich, den Teil zu bauen, der Anfragen schickt und Werkzeuge und Ergebnisse verwaltet.

Verwechsle nicht, was eine Chat-Oberfläche kann, mit dem, was eine API oder eine bestimmte Agentenfunktion kann, denn was eines davon kann, überträgt sich nicht automatisch auf das andere. Das Kapitel gibt Beispiele für die Unterscheidung: Arbeitsbereich-Agenten in ChatGPT sind in bestimmten Geschäftsplänen verfügbar und unterscheiden sich vom gewöhnlichen Chat; bei Claude unterscheidet sich die fertige Oberfläche von der programmatischen Integration, und manche Konnektoren können experimentell sein; bei Gemini unterscheiden sich die Aufgaben der persönlichen App (mit Grenzen und Einschränkungen bei Arbeitskonten) von der API, in der die hostende Anwendung die Funktionen ausführt. Die praktische Frage: Will ich einen Assistenten für den persönlichen Gebrauch, eine Integration, die ich baue, oder eine Funktion, die dem Konto meiner Organisation zur Verfügung steht?

Diese Familie passt, um eine Idee schnell zu prüfen, Anweisungen zu schreiben und begrenzte Aufgaben zu erledigen, die keinen komplexen Ablauf zwischen vielen Systemen brauchen. Ihre Grenzen zeigen sich, wenn du kontrollierte Wiederholung über viele Datensätze, präzise Bedingungen, ein einziges Betriebsprotokoll oder volle Kontrolle darüber brauchst, was nach einem Werkzeugaufruf geschieht. Ein Gespräch mit dem Modell heißt nicht, dass die äußere Handlung geschehen ist; prüfe ihre Wirkung im Zielsystem.

### Visuelle Automatisierungsplattformen

Plattformen wie n8n, Make und Zapier lassen dich Abläufe bauen, die Anwendungen als sichtbare Schritte verbinden: ein Startpunkt (ein Formular oder eine eintreffende Nachricht), dann Aktionen und Bedingungen (einen Datensatz lesen, einen Hinweis senden). Sie passen, um bestehende Dienste schnell zu verbinden und die Reihenfolge der Schritte zu sehen, statt ein ganzes Programm zu schreiben.

Ein sichtbarer Weg ist nicht unbedingt ein Agent: führt jedes Ereignis zu einer bekannten Schrittfolge, ist es klassische Automatisierung, auch wenn ein Schritt mit einem Modell zusammenfasst. Ein Agent kommt hinzu, wenn es eine Aufgabe gibt, die feste Regeln nicht bewältigen, etwa eine freie Beschreibung deuten und dann eine Handlung aus einer festen Liste wählen, während der restliche Ablauf fest bleibt und der Agent nicht mehr Rechte bekommt, als diese Stelle braucht.

Jede Plattform zählt anders: Ausführungen bei n8n, Credits bei Make, Aufgaben bei Zapier. Vergleiche zwei Zahlen nicht, bevor du weißt, was jede zählt, und zähle die Zahl der Ablaufausführungen, die Zahl der Schritte und jeden getrennten Verbrauch beim Modellanbieter, denn der Plattformpreis allein zeigt die Betriebskosten eines Agenten nicht.

### Code-Frameworks

Ein Framework ist eine Bibliothek oder eine Entwicklungsumgebung, in der eine Programmiererin festlegt, wie die Aufgabe zwischen Schritten wandert, welche Daten gespeichert bleiben und wann das Modell oder ein Werkzeug aufgerufen wird. Es überträgt dem Modell nicht unbedingt Befugnisse und liefert nicht automatisch jeden externen Dienst: du wählst den Modellanbieter, richtest die Verbindung und die Werkzeuge ein, testest den Code und beobachtest ihn.

Das Kapitel nennt zwei Beispiele. <strong>LangGraph</strong> ist ein Framework auf niedriger Ebene für zustandsbehaftete Anwendungen, in dem der Prozess als Graph dargestellt wird: Knoten führen Schritte aus, Kanten definieren Übergänge, und ein gemeinsamer Zustand trägt die Daten, mit der Möglichkeit, deterministische Codeschritte mit modellgetriebenen zu mischen und den Zustand zu halten und für menschliche Prüfung zu pausieren. Es hilft, wenn du Verzweigungen, Wiederholungen oder das Fortsetzen von einem früheren Punkt brauchst, verlangt aber Programmierkenntnisse, Einrichtung des Modellanbieters, Tests und Wartung. <strong>CrewAI</strong> ist ein Python-Framework, das sich auf die Koordination von Agenten mit spezialisierten Rollen oder Aufgaben konzentriert, mit der Möglichkeit, den Arbeitsablauf, seinen Zustand und seine Verzweigungen zu definieren. Die Wahl zwischen beiden ist kein Wettbewerb mit einem Sieger; sie hängt von den Fähigkeiten des Teams und der Form der Aufgabe ab.

Das Kapitel warnt auch vor praktischen Details: eine Bibliothek kann kostenlos sein, während die Dienste für Hosting und Überwachung darum herum getrennt sind, eine selbst gehostete Fassung einer visuellen Plattform fügt Sicherheits- und Betriebsverantwortung hinzu, und ein Ablauf bedeutet nicht, dass jeder Schritt darin ein eigener Agent ist. Lizenzen und Pläne ändern sich, lies sie auf den offiziellen Seiten.

## Kosten vergleichen, ohne Einheiten zu vermischen

Der Ansatz des Kapitels ist, zuerst die Einheiten aufzuschreiben: was die Plattform zählt, was der Modellanbieter zählt und was deine eigene Arbeit kostet. Dann schätze einen realistischen Monat, keinen perfekten: wie viele Läufe, wie viele Schritte je Lauf, wie viele Modellaufrufe je Lauf und wie viel Prüfzeit ein Mensch aufwendet.

Drei Fallen werden genannt. Einen Abopreis mit einem Preis pro Nutzung vergleichen, als wären sie dasselbe. Die Zeit für Prüfung und Korrektur vergessen, die oft die größte Position ist. Und annehmen, die billigste Option bei geringem Volumen bleibe die billigste, wenn das Volumen wächst, oder umgekehrt.

## Zusammenfassung des Kapitels

Entscheide, was du baust, bevor du ein Produkt benennst: einen Modellschritt, einen Workflow, einen einzelnen Agenten oder eine koordinierte Gruppe. Fertige Assistenten und APIs sind der schnellste Weg zum Testen; visuelle Plattformen verbinden bestehende Dienste und machen die Reihenfolge sichtbar; Code-Frameworks geben Kontrolle über Zustand, Verzweigungen und Pausen zum Preis von Programmierung und Wartung. Welche Familie auch immer: prüfe, was die Plattform zählt, was der Anbieter zählt und was die prüfende Person kostet, und prüfe Plan- und Lizenzdetails auf den offiziellen Seiten statt in einer Zusammenfassung.
