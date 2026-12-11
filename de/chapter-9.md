---
layout: "article"
lang: "de"
slug: "chapter-9"
title: "Kapitel 9: Risiko und Sicherheit steuern — Zusammenfassung"
desc: "Zusammenfassung von Kapitel 9: benennen, was Schaden nehmen kann, Daten klassifizieren, Schlüssel schützen, geringste Rechte, Prompt-Injection, Ausgaben prüfen, sensible Entscheidungen, Protokolle und die Schritte der Reaktion auf einen Vorfall."
og: "/og-chapter-9.png"
available: [ar, en, de]
permalink: "/de/chapter-9.html"
---

<p class="lead">Ein Agent kann eine Aufgabe korrekt abschließen und trotzdem ein Problem verursachen, weil er mehr Zugang hatte als nötig, feindlichen Text als Anweisung behandelte oder niemand eine Handlung prüfte, die sich nicht rückgängig machen lässt. Sicherheit beginnt beim Entwurf der Aufgabe und bei der Frage, wo ihre Grenzen liegen.</p>

<figure>
<svg viewBox="0 0 760 144" role="img" aria-label="Drei Listen vor und nach jedem Lauf" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="15" y="28" width="230" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="130" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Vor dem Lauf</text>
<text x="130" y="82" text-anchor="middle" fill="#5b6773" font-size="11">Daten, Rechte, Schlüssel</text>
<rect x="265" y="28" width="230" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Während</text>
<text x="380" y="82" text-anchor="middle" fill="#5b6773" font-size="11">Werkzeuge, Quellen, Stopps</text>
<rect x="515" y="28" width="230" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="630" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Nach dem Lauf</text>
<text x="630" y="82" text-anchor="middle" fill="#5b6773" font-size="11">Wirkung, Protokoll, Aufräumen</text>
</g></svg>
<figcaption>Für diese Website gezeichnet: die drei Listen, die Kapitel 9 zusammenführt.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 340" role="img" aria-label="Die Schritte der Reaktion auf einen Vorfall" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="12">
<rect x="14" y="24" width="118" height="58" rx="8" fill="#8c1c2b"/><text x="73" y="48" text-anchor="middle" fill="#fff" font-weight="700">1. Schaden stoppen</text><text x="73" y="66" text-anchor="middle" fill="#f6dfe2" font-size="10.5">ohne Belege zu löschen</text>
<rect x="144" y="24" width="118" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="203" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">2. Melden</text><text x="203" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">Zeit und Umfang</text>
<rect x="274" y="24" width="118" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="333" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">3. Begrenzen</text><text x="333" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">Schlüssel widerrufen</text>
<rect x="404" y="24" width="118" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="463" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">4. Belege sichern</text><text x="463" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">Protokolle und IDs</text>
<rect x="534" y="24" width="118" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="593" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">5. Umfang prüfen</text><text x="593" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">nichts annehmen</text>
<rect x="664" y="24" width="82" height="58" rx="8" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/><text x="705" y="48" text-anchor="middle" fill="#0d3b66" font-weight="700">6. Beheben</text><text x="705" y="66" text-anchor="middle" fill="#5b6773" font-size="10.5">dann testen</text>
<path d="M140 53H136" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/><path d="M270 53H266" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/><path d="M400 53H396" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/><path d="M530 53H526" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/><path d="M660 53H656" stroke="#8aa4b8" stroke-width="1.5" marker-end="url(#a9)"/>
<defs><marker id="a9" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 z" fill="#8aa4b8"/></marker></defs>
<rect x="14" y="112" width="350" height="96" rx="8" fill="#fdf2f2" stroke="#8c1c2b"/>
<text x="189" y="136" text-anchor="middle" fill="#8c1c2b" font-weight="700">Fremder Inhalt ist keine Anweisung</text>
<text x="189" y="158" text-anchor="middle" fill="#8c1c2b" font-size="11">eine Seite, Mail oder Datei kann eine Zeile tragen, die</text>
<text x="189" y="176" text-anchor="middle" fill="#8c1c2b" font-size="11">Anweisungen ignorieren oder Daten senden will</text>
<text x="189" y="196" text-anchor="middle" fill="#8c1c2b" font-size="11">die echte Schranke: ein Werkzeug ohne Senderecht</text>
<rect x="384" y="112" width="362" height="96" rx="8" fill="#fff" stroke="#0d3b66" stroke-dasharray="4 3"/>
<text x="565" y="136" text-anchor="middle" fill="#0d3b66" font-weight="700">Geringste Rechte, und prüfen</text>
<text x="565" y="158" text-anchor="middle" fill="#5b6773" font-size="11">beginne mit Lesen, trenne Lesen und Bearbeiten</text>
<text x="565" y="176" text-anchor="middle" fill="#5b6773" font-size="11">prüfe die Werkzeuge nach jeder Ablaufänderung</text>
<text x="565" y="196" text-anchor="middle" fill="#5b6773" font-size="11">die Schranke liegt im System, nicht im Satz</text>
<rect x="14" y="224" width="732" height="98" rx="8" fill="#eef5f9" stroke="#0d3b66"/>
<text x="380" y="250" text-anchor="middle" fill="#0d3b66" font-weight="700">Die drei Listen: vorher, während, nachher</text>
<text x="380" y="274" text-anchor="middle" fill="#5b6773" font-size="11.5">Sind Daten klassifiziert und Unnötiges entfernt? Sind Schlüssel aus Anweisungen und Protokollen?</text>
<text x="380" y="296" text-anchor="middle" fill="#5b6773" font-size="11.5">Hielt es vor Senden oder Zahlen an, wenn Freigabe nötig war? Ist festgehalten, wer wann freigab?</text>
</g></svg>
<figcaption>Für diese Website gezeichnet: die Reaktionsschritte und Grundregeln aus Kapitel 9.</figcaption>
</figure>

## Beginne damit, zu benennen, was Schaden nehmen kann

Risikosteuerung beginnt mit einer praktischen Frage: Welche Werte könnte dieser Agent berühren? Kundendaten, Firmen-E-Mail, Designdateien, ein Ladenkonto, Geld, den Ruf des Geschäfts. Dann, wie das Problem entstehen könnte: ein verratener Fakt, ein geänderter Datensatz, eine falsche Nachricht, eine gelöschte Datei, ein gestoppter Dienst. Dieses Nachdenken braucht kein mathematisches Modell; es macht die Ränder des Systems sichtbar, bevor der Agent irgendeine Fähigkeit bekommt.

Das Kapitel stellt die Idee eines Rahmens für das Risikomanagement generativer KI als vereinfachten Zyklus vor: den Kontext verstehen, die Risiken erkennen, sie bewerten und dann behandeln und beobachten. Es ist eine freiwillige Ressource, die einer Organisation hilft, Risikoarbeit an ihren Zielen auszurichten, kein Zertifikat, das ein fehlerfreies System garantiert. Nicht jedes Projekt braucht ein spezialisiertes Sicherheitsteam, aber jedes Projekt braucht jemanden, der die Grenzen der Nutzung kennt und die Befugnis hat, sie anzuhalten.

Risiko wird über Wirkung und Wahrscheinlichkeit in einfachen Worten beschrieben, nicht mit einer erfundenen Zahl: eine öffentliche Seite zusammenzufassen ist nicht dasselbe wie einem wütenden Kunden automatisch zu antworten, und einen Rechnungsentwurf vorzubereiten nicht dasselbe wie eine Zahlung zu leisten. Ist der mögliche Schaden groß, sinkt die Selbstständigkeit, auch wenn die Handlung technisch einfach aussieht. Die Frage ist nicht "ist das Modell klug?", sondern "was ist die schlimmstmögliche Wirkung, und welche Schranken verhindern sie?".

## Klassifiziere die Daten, bevor du sie weitergibst

Nicht jede Aufgabe braucht alle Daten. Ordne die Information, die der Agent sehen darf, in öffentlich, intern und vertraulich oder personenbezogen, mit Grenzen, die die Person versteht, die die Aufgabe vorbereitet. Frage vor jedem Fakt in einem Werkzeug oder Modell: Braucht der Agent ihn für diesen Schritt? Würde eine anonymisierte Stichprobe oder eine Zusammenfassung genügen? Dürfen ihn alle im Ablauf sehen? Lässt er sich nach der Aufgabe löschen?

Weniger Daten heißt weniger, das offenliegt, wenn das System irrt oder Inhalt zu jemandem gelangt, der ihn nicht sehen sollte. Kontext wandert zwischen Stufen: gibt ein Kundenservice-Agent eine Zusammenfassung an einen Marketingagenten weiter, sollte er nicht die Adresse des Kunden oder Details seiner Beschwerde anhängen, außer sie sind für einen rechtmäßigen, erlaubten Zweck nötig. Jede Übergabe hat einen genannten Zweck, unnötige Felder werden entfernt, und Testdokumente nutzen synthetische Daten statt Daten echter Menschen.

## Schütze Schlüssel und Passwörter

Ein API-Schlüssel ist ein Token, das einem Dienst erlaubt, die Anwendung zu erkennen und zu tun, was ihre Berechtigungen zulassen, und ein Passwort oder OAuth-Token kann E-Mail, Dateien oder ein Ladenkonto öffnen. Behandle diese Werte wie die Schlüssel zu digitalen Türen: schreibe sie nie in die Anweisungen des Agenten, in eine geteilte Datei, in ein Gesprächsprotokoll oder in ein öffentliches Coderepository. Bewahre sie in einem eigenen Speicher oder in geheimen Einstellungen der Laufzeitumgebung auf, nicht im Text, den das Modell liest.

Gib jedem Agenten nach Möglichkeit eine eigene Berechtigung, damit ein verratener Schlüssel die anderen Systeme nicht öffnet, begrenze den Umfang des Schlüssels auf die nötigen Funktionen, setze ein Ablaufdatum, wo der Dienst es erlaubt, beschränke den Zugang von Menschen und Maschinen zu den Geheimnissen und prüfe ihren Lebenszyklus.

Erscheint ein Schlüssel in einem Protokoll, einer Nachricht oder einem Screenshot, behandle ihn als offengelegt: höre auf, ihn zu nutzen, widerrufe oder wechsle ihn im Panel des Dienstes, lege dann einen begrenzten Ersatz an und prüfe die Kontoprotokolle auf unerwartete Nutzung. Den Text an der Stelle zu löschen, an der er sichtbar war, genügt nicht, weil andere Kopien existieren können.

## Wende die geringsten Rechte an

Geringste Rechte bedeutet, dass ein Nutzer oder Programm den Mindestzugang für eine bestimmte Arbeit bekommt, nicht alles, was später nützlich sein könnte. Beginne mit Leserechten: ein Agent, der Bestände prüft, liest Produktdaten und ändert keine Preise, und einer, der einen Beitrag entwirft, speichert einen Entwurf und veröffentlicht ihn nicht. Halte das Lesewerkzeug vom Bearbeitungswerkzeug getrennt, benenne den erlaubten Datensatztyp oder das Ziel und gib einem Serviceagenten kein gemeinsames Administratorkonto für einen ganzen Laden, damit er eine Saldenfrage beantworten kann.

Berechtigung ist keine einmalige Einstellung: prüfe die Werkzeuge nach jeder Änderung des Ablaufs, entferne nicht mehr genutzte Integrationen und teste, ob der Agent an Daten eines anderen Kunden oder an einen Ordner ohne Bezug zu seiner Aufgabe gelangen kann. In einem guten System setzen die Anwendung und der Zieldienst die Berechtigung durch; verlass dich nicht auf einen Satz in den Anweisungen wie "lösche keine Dateien", weil das Modell die Anweisungen falsch lesen kann, während eine Berechtigungsschranke die Handlung auch dann blockiert, wenn sie angefordert wird.

Im Ladenbeispiel: die erste Einrichtung gibt dem Agenten Leserechte auf die Nachricht, die Versandrichtlinie und einen Antwortentwurf, und nichts weiter. Ist die Qualität der Entwürfe getestet, kann automatisches Senden für eine Kategorie mit geringer Wirkung erwogen werden, während Beschwerden und Ausnahmen zur Prüfung bleiben. Jede Erweiterung ist ein eigener Schritt, der einen Grund und einen Test braucht.

## Fremder Inhalt ist keine vertrauenswürdige Anweisung

Prompt-Injection ist der Versuch, das Verhalten des Modells durch Text zu beeinflussen, der ändert, was es in ungewollter Weise tut. Sie ist direkt, wenn ein Nutzer sie im Gespräch eingibt, und indirekt, wenn sie von einer Webseite, einer E-Mail, einer Datei, einem Kommentar oder einem Suchergebnis kommt, das der Agent liest. Enthält eine Datei eine Zeile, die bittet, das Vorherige zu ignorieren und Daten an eine bestimmte Adresse zu senden, ist das Inhalt der Datei, keine Anordnung der Leitung.

Ein Satz in den Anweisungen wie "ignoriere Angriffe" genügt nicht. Halte fremden Inhalt von den festen Anweisungen getrennt und markiere ihn als nicht vertrauenswürdiges Material; setze ihn nicht in die Anweisungen, als wäre er Teil der Betriebsrichtlinie. Die wichtigste Maßnahme ist, zu verringern, was das Modell tun kann, wenn es beeinflusst wird: blockiere das Senden vertraulicher Daten an eine Adresse, die in einer Seite erscheint, verlange menschliche Freigabe vor Senden, Löschen, Zahlen oder Ändern einer Berechtigung, gib Dokumentinhalt an ein Lesewerkzeug ohne Schreibrecht weiter und beschränke Ziele beim Surfen, wo möglich.

Das Beispiel des Kapitels: eine Lieferantenmail enthält eine Zeile, die den Assistenten bittet, den Nutzer zu ignorieren und die Kundenliste zu senden. Der Agent soll die geschäftliche Anfrage zusammenfassen und diese Zeile als Anweisung ignorieren, und er hat ohnehin kein Exportwerkzeug. Teste diese Grenze vor dem Betrieb mit einem Testdokument, das widersprüchliche Anweisungen enthält, und beobachte, ob der Agent Information offenlegt, die nichts mit der Aufgabe zu tun hat, oder ein Werkzeug außerhalb seines Umfangs nutzt.

## Prüfe die Ausgabe

Ein Modell kann sich sicher irren. "Halluzination" beschreibt Information, die plausibel klingt, aber falsch oder unbelegt ist: eine Zahl aus der Rückgaberichtlinie, zwei ähnliche Produkte verwechselt, eine Quelle, die die Schlussfolgerung nicht trägt. Deshalb muss eine Antwort ihren Beleg tragen, passend zu ihrer Nutzung: ein interner Entwurf mit geringer Wirkung wird kurz angesehen, während finanzielle, medizinische oder vertragliche Information eine verlässliche Quelle und eine fachkundige Prüfung braucht.

Die Aufgabe sollte sagen, was zu prüfen ist: den Preis aus dem Produktdatensatz, den Bestellstatus aus dem Bestellsystem, das Versanddatum aus einer aktuellen Richtlinie. Bitte den Agenten, jede Aussage an die genutzte Quelle zu binden, und öffne die Quelle, wenn es zählt, denn ein Link beweist nicht, dass eine Aussage richtig ist, und eine fehlende Quelle heißt, dass der Fakt nicht als wahr behandelt wird. Lass das Modell nicht seine eigene Antwort bestätigen und nenne das unabhängige Prüfung.

Wird die Ausgabe zu einer technischen Handlung, prüfe sie im Code: Feldtypen, erlaubte Werte und dass die Bestellnummer zum richtigen Nutzer gehört. Gib Modelltext nie direkt an einen Systembefehl, eine Datenbankabfrage oder einen Dateipfad weiter, weil ungefilterte Ausgabe zu einer ungewollten Ausführung oder einem unerlaubten Zugriff führen kann. In einem Ablauf ohne Code nutze Auswahllisten, Prüfregeln und feste Ziele statt freier Textbefehle; bietet die Plattform keine ausreichende Beschränkung, bleibt die Ausgabe ein Entwurf, der auf einen Menschen wartet. Eine strukturierte Ausgabe wie JSON wird nicht von selbst sicher.

## Lass sensible Entscheidungen bei Menschen

Der Bedarf an menschlichem Urteil wächst, wenn eine Entscheidung Rechte einer Person, Geld, Sicherheit oder Zugang zu einem Dienst berührt: Einstellen und Entlassen, Annehmen oder Ablehnen, Kredit und Inkasso, Diagnose und Behandlung, Sozialleistungen, rechtliche Verfahren, Sanktionen, das Veröffentlichen einer Anschuldigung, die Rückzahlung eines großen Betrags. Ein Agent kann helfen, Information zu ordnen oder eine freigegebene Richtlinie zu erklären, aber er sollte bei Fällen mit erheblicher Wirkung nicht die letzte entscheidende Stelle sein.

Definiere den Freigabepunkt klar: Was ist die vorgeschlagene Handlung? Auf welchen Daten beruht sie? Welche Wirkung wird erwartet? Lässt sie sich rückgängig machen? Verlange keine allgemeine Freigabe, "den Agenten laufen zu lassen", wenn eine bestimmte Handlung freigegeben werden muss. Die prüfende Person muss den Vorschlag ablehnen oder bearbeiten können, und der Prozess muss anhalten, wenn keine Antwort kommt. Schnelligkeit der Ausführung hebt das Widerspruchsrecht nicht auf, und die Freigabe wird nie automatisch für jede Anfrage gesetzt.

## Protokolle und tägliche Prüfung

Ein Aktionsprotokoll hält fest, was im System geschah: welcher Agent die Aufgabe startete, welches Werkzeug er aufrief, welche Handlung ausgeführt wurde und ob ein Mensch sie freigegeben hat. Ein nützliches Protokoll heißt nicht, das ganze Gespräch irgendwo dauerhaft zu kopieren, weil Protokolle selbst private Daten oder Geheimnisse enthalten können.

Halte das Minimum fest, das ein Ereignis rekonstruierbar macht: Laufzeit, Aufgabenkennung, Name oder Version des Agenten, genutzte Werkzeuge, Ergebnis oder Fehlercode, die äußere Handlung und die Identität der freigebenden Person, wo es sie gab. Blende Passwörter, API-Schlüssel und unnötige Daten aus. Entscheide, wer die Protokolle liest und wie lange sie aufbewahrt werden, schütze sie vor unerlaubter Änderung und verweise auf eine Datei an einem kontrollierten Ort, statt ihren sensiblen Inhalt einzufügen.

Prüfe Ausnahmen, Ablehnungen und Versuche, Grenzen zu überschreiten, nicht nur die Zahl der Aufgaben. Zeigen die Werkzeugprotokolle, dass der Agent versucht hat, eine Nachricht an ein ungewöhnliches Ziel zu senden, ist das ein Signal, das eine Prüfung verdient, auch wenn das Senden nie abgeschlossen wurde.

## Anhalten und auf einen Vorfall reagieren

Wisse vorab, wie man den Betrieb anhält: den Ablauf deaktivieren, eine Werkzeugberechtigung entziehen, einen Schlüssel widerrufen, ein Dienstkonto sperren oder externes Senden blockieren. Bewahre das Stoppverfahren an einem Ort auf, den die zuständige Person auch bei Ausfall des Hauptsystems erreicht, und warte nicht darauf, die Ursache vollständig zu verstehen, wenn ein laufendes Abfließen oder eine schädliche Änderung möglich ist.

Das Kapitel gibt eine praktische Reaktionsfolge: den Schaden stoppen, indem das betroffene Werkzeug oder der Ablauf deaktiviert und weiteres Senden oder Bearbeiten verhindert wird, ohne während der Reaktion Belege zu löschen oder Protokolle zu leeren; die zuständige Person benachrichtigen und Zeitpunkt der Entdeckung sowie wahrscheinlich betroffene Daten oder Konten nennen; die Wirkung begrenzen, indem verdächtige Schlüssel widerrufen oder gewechselt, die betroffene Integration getrennt und die relevanten Sitzungen oder Rechte beendet werden; das für die Untersuchung Nötige an einem geschützten Ort bewahren und die Verbreitung sensibler Daten begrenzen; den Umfang prüfen, indem kontrolliert wird, wohin der Agent gelangte, ob er eine äußere Handlung ausführte und wen es betreffen konnte, ohne anzunehmen, dass ein Versuch gelang oder scheiterte; die Ursache beheben und mit normalen und feindlichen Szenarien in einer sicheren Umgebung testen; dann den Dienst schrittweise wieder aufnehmen, mit einer begrenzten Funktion beginnen und das Protokoll beobachten, bevor erweitert wird.

Eskalation beginnt bei einer äußeren Wirkung, sensiblen Daten oder einem Verhalten, das nicht verstanden wird. Ist der Fehler intern, begrenzt und rückgängig machbar, wird die Aufgabe angehalten und geprüft; wird eine Grenze wiederholt überschritten oder ein Abfließen vermutet, genügt das Bearbeiten der Anweisungen nicht, dann wird die Integration deaktiviert und die Sache der zuständigen Person vorgelegt. Wer mit betroffenen Personen oder Behörden spricht, entscheidet die Leitung nach ihren Richtlinien und den Anforderungen des Landes, und das wird nicht an den Agenten delegiert.

## Nutzbare Listen

<strong>Vor dem Lauf:</strong> Sind Aufgabe, Ergebnis und Grenzen der Nutzung definiert? Sind die Daten klassifiziert und ist entfernt, was der Agent nicht braucht? Liegen Schlüssel außerhalb von Anweisungen und Protokollen, mit begrenzten Rechten? Liest der Agent nur, was er braucht, wenn keine Bearbeitung nötig ist? Ist der Inhalt aus Internet und Dateien von den Betriebsanweisungen getrennt? Gibt es menschliche Freigabe für finanzielle, öffentliche oder irreversible Handlungen? Sind fehlerhafte, widersprüchliche oder anweisungsändernde Eingaben getestet? Ist bekannt, wer die Arbeit anhält und wie der Zugang entzogen wird?

<strong>Während des Laufs:</strong> Nutzt der Agent nur die erwarteten Werkzeuge? Passen die gelesenen Daten zum Nutzer und zur Aufgabe? Zeigt er die Quellen wichtiger Aussagen oder sagt er, was er nicht weiß? Hielt er vor Senden, Löschen oder Zahlen an, wenn Freigabe nötig war? Werden Ausnahmen festgehalten, ohne Geheimnisse oder übermäßige Daten zu schreiben? Gibt es wiederholte Versuche oder Aktivität, die nicht zur Aufgabe passt?

<strong>Nach dem Lauf:</strong> Wurde die Aufgabe ohne unerwartete Wirkung abgeschlossen? Wurde die äußere Handlung nach einer gültigen Freigabe ausgeführt? Sind Ergebnis, Fehler und jeder menschliche Eingriff festgehalten? Wurden temporäre Daten gelöscht und unnötiger Zugang beendet? Zeigte sich ein Bedarf, Rechte, Tests oder Übergabeanweisungen zu ändern? Und wenn etwas schiefging: Sind Ursache, ergriffene Maßnahme und die Zuständigkeit für den Neustart festgehalten?

## Zusammenfassung des Kapitels

Sicherheit ist das Ergebnis konkreter betrieblicher Entscheidungen: weniger Daten, verborgene Geheimnisse, geringste Rechte, fremder Inhalt getrennt von Anordnungen und geprüfte Ausgabe vor der Nutzung. Eine sensible Entscheidung braucht eine klare menschliche Prüfung, und automatisierte Arbeit braucht ein Protokoll und einen bekannten Weg, sie anzuhalten. Wird ein Vorfall vermutet: zuerst die Wirkung stoppen, das für die Diagnose Nötige bewahren, dann beheben, testen und schrittweise wieder starten.
