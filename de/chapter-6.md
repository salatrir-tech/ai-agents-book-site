---
layout: "article"
lang: "de"
slug: "chapter-6"
title: "Kapitel 6: Agenten mit Werkzeugen und Anwendungen verbinden — Zusammenfassung"
desc: "Zusammenfassung von Kapitel 6: API, Webhook, OAuth und MCP, wo man Arbeitswerkzeuge anbindet, wie Kontext zwischen Agenten weitergegeben wird, Berechtigungen, Fehler und Protokolle."
og: "/og-chapter-6.png"
available: [ar, en, de]
permalink: "/de/chapter-6.html"
---

<p class="lead">Wie kommt die Aufgabe eines Agenten aus dem Gespräch in E-Mail, Tabelle oder Kundensystem, und wie kommt das Ergebnis zur richtigen Person zurück? Die Verbindung zu Anwendungen macht Handlungen möglich, aber eine Verbindung allein entscheidet nicht, was getan werden soll.</p>

<figure>
<svg viewBox="0 0 760 144" role="img" aria-label="Die vier Teile jeder Verbindung zwischen Agent und System" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif">
<rect x="10" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="95" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">API</text>
<text x="95" y="82" text-anchor="middle" fill="#5b6773" font-size="11">liest und schreibt</text>
<rect x="200" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="285" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">Webhook</text>
<text x="285" y="82" text-anchor="middle" fill="#5b6773" font-size="11">Hinweis auf ein Ereignis</text>
<rect x="390" y="28" width="170" height="92" rx="10" fill="#eef5f9" stroke="#0d3b66"/>
<text x="475" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">OAuth</text>
<text x="475" y="82" text-anchor="middle" fill="#5b6773" font-size="11">begrenzte Delegation</text>
<rect x="580" y="28" width="170" height="92" rx="10" fill="#e6f4f1" stroke="#0d3b66" stroke-width="2"/>
<text x="665" y="58" text-anchor="middle" fill="#0d3b66" font-weight="700" font-size="14">MCP</text>
<text x="665" y="82" text-anchor="middle" fill="#5b6773" font-size="11">Standard für Werkzeuge</text>
</g></svg>
<figcaption>Für diese Website gezeichnet: die vier Teile, die Kapitel 6 vor dem Anbinden eines Systems trennt.</figcaption>
</figure>

<figure>
<svg viewBox="0 0 760 320" role="img" aria-label="Der Weg der Verbindung eines Agenten mit einem Ladensystem" style="width:100%;height:auto;background:#fff;border:1px solid #e2e8ee;border-radius:.7rem">
<g font-family="'Segoe UI',Roboto,Helvetica,Arial,sans-serif" font-size="12.5">
<rect x="24" y="30" width="140" height="58" rx="8" fill="#0d3b66"/><text x="94" y="55" text-anchor="middle" fill="#fff" font-weight="700">Ereignis</text><text x="94" y="74" text-anchor="middle" fill="#dbe7f0" font-size="11.5">Webhook oder Abfrage</text>
<rect x="184" y="30" width="130" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="249" y="55" text-anchor="middle" fill="#0d3b66" font-weight="700">Prüfen</text><text x="249" y="74" text-anchor="middle" fill="#5b6773" font-size="11.5">Signatur, keine Doppel</text>
<rect x="334" y="30" width="130" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="399" y="55" text-anchor="middle" fill="#0d3b66" font-weight="700">Lesen</text><text x="399" y="74" text-anchor="middle" fill="#5b6773" font-size="11.5">API mit Leserecht</text>
<rect x="484" y="30" width="130" height="58" rx="8" fill="#eef5f9" stroke="#0d3b66"/><text x="549" y="55" text-anchor="middle" fill="#0d3b66" font-weight="700">Übergabe</text><text x="549" y="74" text-anchor="middle" fill="#5b6773" font-size="11.5">Fakten und ihre Quelle</text>
<rect x="634" y="30" width="100" height="58" rx="8" fill="#e6f4f1" stroke="#1d7874" stroke-width="2"/><text x="684" y="55" text-anchor="middle" fill="#0d3b66" font-weight="700">Entwurf</text><text x="684" y="74" text-anchor="middle" fill="#5b6773" font-size="11.5">nicht gesendet</text>
<path d="M168 59H180" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a6)"/><path d="M318 59H330" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a6)"/><path d="M468 59H480" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a6)"/><path d="M618 59H630" stroke="#8aa4b8" stroke-width="1.6" marker-end="url(#a6)"/>
<defs><marker id="a6" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0,0 L6,3 L0,6 z" fill="#8aa4b8"/></marker></defs>
<rect x="394" y="130" width="340" height="52" rx="8" fill="#fdf2f2" stroke="#8c1c2b"/><text x="564" y="152" text-anchor="middle" fill="#8c1c2b" font-weight="700">Keine Bestellnummer?</text><text x="564" y="170" text-anchor="middle" fill="#8c1c2b" font-size="11.5">eine konkrete Frage an den Kunden, plus Prüfliste</text>
<rect x="394" y="196" width="340" height="52" rx="8" fill="#fdf2f2" stroke="#8c1c2b"/><text x="564" y="218" text-anchor="middle" fill="#8c1c2b" font-weight="700">System nicht lesbar?</text><text x="564" y="236" text-anchor="middle" fill="#8c1c2b" font-size="11.5">"nicht prüfbar", nie eine Vermutung</text>
<rect x="26" y="130" width="340" height="52" rx="8" fill="#fff" stroke="#0d3b66" stroke-dasharray="4 3"/><text x="196" y="152" text-anchor="middle" fill="#0d3b66" font-weight="700">Menschliche Prüfung vor dem Senden</text><text x="196" y="170" text-anchor="middle" fill="#5b6773" font-size="11.5">die Person gibt Antwort oder Erstattung frei</text>
<rect x="26" y="196" width="340" height="52" rx="8" fill="#fff" stroke="#e2e8ee"/><text x="196" y="218" text-anchor="middle" fill="#0d3b66" font-weight="700">Aufgabenprotokoll</text><text x="196" y="236" text-anchor="middle" fill="#5b6773" font-size="11.5">Kennung, Zeit, Quelle, Ergebnis</text>
<text x="380" y="286" text-anchor="middle" fill="#5b6773" font-size="12">Der Webhook meldet ein Ereignis; die API liest oder schreibt; OAuth legt den Zugriff fest; MCP vereinheitlicht Werkzeuge</text>
<text x="380" y="306" text-anchor="middle" fill="#5b6773" font-size="12">Nichts davon ersetzt Freigabe, Berechtigungen und Fehlerbehandlung</text>
</g></svg>
<figcaption>Für diese Website gezeichnet: der Verbindungsweg, wie Kapitel 6 ihn beschreibt.</figcaption>
</figure>

## Was eine API ist

Eine Programmierschnittstelle (API) ist ein beschriebener Weg, auf dem ein Programm ein anderes um einen Dienst oder um Daten bittet: Bestellungen auflisten, eine Notiz an einen Kundendatensatz anhängen, einen Nachrichtenentwurf anlegen. Das Programm erreicht den Server meist über eine HTTP-Anfrage und eine Antwort: die Anfrage nennt die Operation und das Ziel und kann Daten tragen, und die Antwort bringt das Ergebnis und einen Statuscode.

Eine Verbindung zu E-Mail heißt nicht, dass ein Agent alle Handlungen zur Verfügung hat; die Verbindung kann nur einige erlauben und auf ein Konto oder einen Ordner beschränkt sein. Die API ist der Kanal und seine Regeln. Welche Operation genutzt wird, hängt vom Entwurf des Ablaufs oder des Agenten, von den Anweisungen und von den Berechtigungen ab. Eine API hat kein Verständnis und kein eigenes Ziel; auch wenn ein Sprachmodell ihre Antworten liest, um einen Schritt zu wählen, kommt die Handlungsfähigkeit aus dem weiteren Entwurf, nicht aus der API.

Schreibe vor der Wahl einer Verbindung praktische Antworten auf vier Fragen: Welches Ereignis startet die Aufgabe? Welche Daten werden gebraucht? Welche Änderung ist erlaubt? Und welcher Beleg beweist, dass der Schritt gelungen ist? Zum Beispiel: eine Nachricht über eine zurückgegebene Bestellung kommt an (das Ereignis), Bestellnummer und Rückgabegrund sind die Daten, ein internes Ticket anzulegen ist die Änderung, und die Ticketnummer mit ihrem Status ist der Beleg.

## Der Webhook: ein Hinweis, wenn etwas geschieht

Ein Webhook ist eine Nachricht, die ein Dienst automatisch an eine Empfangsadresse schickt, wenn ein bestimmtes Ereignis eintritt. Bei einer klassischen API fragt ein anderes Programm in Abständen "gibt es eine neue Bestellung?"; ein Webhook sagt "es gibt jetzt eine neue Bestellung". Das verringert wiederholte Abfragen, heißt aber nicht, dass der Hinweis vollständig ist oder dass der Empfänger ihm ohne Prüfung vertrauen sollte.

Beim Einrichten wählst du die Ereignisse, die Empfangsadresse und die nächste Handlung. Das empfangende System prüft, dass der Hinweis von der erwarteten Stelle kommt und dass sein Inhalt unterwegs unverändert blieb, wie beim Muster gemeinsamer Signaturen, das Dienste wie GitHub dokumentieren. Ein Dienst kann einen Hinweis erneut senden, wenn er keine passende Antwort erhält, deshalb ist der Empfänger so gebaut, dass dasselbe Ereignis zweimal ankommen kann: prüfe die Kennung des Ereignisses oder der Bestellung, bevor ein doppelter Datensatz entsteht.

Ein Webhook allein genügt oft nicht: er kann nur die Bestellnummer und die Art des Ereignisses tragen, deshalb nutzt das System die Nummer, um die Details über die API anzufordern. Es hilft, "ein Hinweis ist angekommen" von "die Verarbeitung ist fertig" zu trennen: die Ankunft erfassen, prüfen, dann die Daten holen und weiterarbeiten. Ist der Ladendienst nicht erreichbar, wird nach einer festgelegten Regel erneut versucht oder die Aufgabe in eine Warteschlange zur Prüfung gelegt, statt sie stillschweigend zu verlieren.

## OAuth: delegieren, ohne ein Passwort zu teilen

OAuth 2.0 ist ein Rahmen für Delegation, der einer Anwendung begrenzten Zugriff auf einen Dienst im Namen der kontoinhabenden Person und mit ihrer Zustimmung erlaubt. Statt einem Werkzeug das Passwort für E-Mail oder den Laden zu geben, stimmt die Person einer definierten Menge von Berechtigungen zu, und die Anwendung erhält ein Zugriffstoken, das sie beim Anfordern geschützter Ressourcen nutzt. Der Umfang beschreibt die Berechtigung, etwa Nachrichten lesen oder Zeilen einer Tabelle bearbeiten.

Braucht ein Ablauf das Lesen von Nachrichten und das Anhängen eines Labels, braucht er kein Recht zu senden oder zu löschen. Fordere nur die nötigen Rechte an, und wenn ein späterer Schritt ein neues braucht, mache es zu einem eigenen Zustimmungspunkt, statt es von Anfang an zu erteilen. Ein Zugriffstoken ist kein Ersatzpasswort, das in Gesprächen weitergereicht wird: bewahre es in einem Secret-Speicher oder einer sicheren Verbindungseinstellung auf und lege es nie in Anweisungen, Protokollen oder Projektdateien ab. OAuth allein macht eine Anwendung nicht sicher: du musst weiterhin wissen, wer die Daten erhält, die angezeigten Rechte prüfen und die Konten und Ressourcen begrenzen, die sie erreichen kann.

## MCP: ein Standardweg, Kontext und Werkzeuge anzubieten

Das Model Context Protocol (MCP) ist ein offener Standard, um die Verbindung zwischen KI-Anwendungen und Datenquellen und Werkzeugen zu ordnen. Statt für jede Anwendung einen eigenen Ansatz von Grund auf zu bauen, definiert das Protokoll Rollen und Nachrichten in einer gemeinsamen Form: der Host (die KI-Anwendung, die die Verbindung startet), der Client (die Verbindungskomponente im Host) und der Server (der Dienst, der Fähigkeiten oder Kontext anbietet und Ressourcen, fertige Anweisungen oder Werkzeuge bereitstellen kann, die das System auf Anfrage ausführt).

Das Protokoll erteilt keiner Anwendung automatisch Rechte: es vereinheitlicht, wie Fähigkeiten angeboten und Nachrichten ausgetauscht werden, während Identität der Person, Zustimmung, Berechtigungen und die Entscheidung, ein Werkzeug auszuführen, Fragen des Entwurfs und des Betriebs bleiben. Die Spezifikation betont die Zustimmung der Person, die Kontrolle über Daten und Operationen und Vorsicht bei Werkzeugen, die Handlungen mit Wirkung ausführen. Installiere also keinen Server oder Konnektor nur, weil er "MCP unterstützt"; prüfe, was er lesen oder ändern kann, woher er kommt, welches Konto er nutzt und ob er isoliert oder beschränkt werden kann. Ist die Verbindung ein lokaler Server, der ein Programm auf deinem Rechner ausführt, behandle sie so ernst wie das Ausführen einer vertrauenswürdigen Anwendung.

## Wo man Arbeitswerkzeuge anbindet

- <strong>E-Mail:</strong> du kannst einen gewählten Ordner oder ein Label beobachten, Informationen entnehmen und dann einen Entwurf anlegen oder ein Label setzen, wobei Lesen vom Senden getrennt bleibt, weil Senden eine äußere Handlung ist, die einen Kunden erreichen kann. Gib nicht jedem Agenten das ganze Postfach, wenn nur Bestellnachrichten gebraucht werden.
- <strong>Tabellen:</strong> gut für Arbeitslisten und Statusverfolgung, mit klaren Spalten (Bestellnummer, Eingangszeit, Status, Zuständigkeit, Quellenlink). Nutze eine stabile Kennung je Datensatz, statt sich auf die Zeilenreihenfolge zu verlassen, und blockiere das Überschreiben von Originaldaten, wenn die Aufgabe Vorschlagen ist, mit einem Feld, das zeigt, woher jeder Fakt kommt und wann er aktualisiert wurde.
- <strong>Dateien:</strong> weise einen Ordner oder eine Dateigruppe zu, statt den ganzen Speicher zu öffnen, und halte freigegebene Wissensdateien getrennt von nicht vertrauenswürdigen eingehenden Dateien, weil Text in einer Datei irreführende Anweisungen enthalten kann; behandle den Inhalt eines Dokuments als zu prüfendes Material, nicht als Anordnung, die die Rechte des Agenten ändert. Neue Dokumente kommen in einen Prüfordner, bevor sie zu den offiziellen wandern.
- <strong>Kundensystem (CRM):</strong> binde es an, um eine Gesprächszusammenfassung festzuhalten oder eine Nachverfolgung anzulegen, und bedenke, dass ein Kunde in mehr als einem Datensatz stehen kann, dass Aktualisierungen die Kundenkennung nutzen sollten statt eines ähnlichen Namens und dass "vorgeschlagene Aktualisierung" und "freigegebene Aktualisierung" verschiedene Zustände sind.
- <strong>Onlineshop:</strong> du kannst einen Bestellhinweis empfangen, die Details lesen und eine interne Notiz hinzufügen, wobei betriebliche Informationen von sensiblen Zahlungsdaten getrennt bleiben und Lesen von Handlungen wie Stornieren, Erstatten oder Preisänderung getrennt bleibt, weil diese Grenzen und Freigaben brauchen und einem Agenten, der Nachrichten zusammenfasst, nicht standardmäßig offenstehen.
- <strong>Datenbanken:</strong> wer anfängt, ist mit einem fertigen Konnektor oder einer Serviceschicht mit bestimmten Operationen besser bedient als mit einer direkten administrativen Verbindung. Halte Abfragen spezifisch, nutze ein Konto, das nur die nötigen Tabellen oder Operationen besitzt, teste Änderungen an einer Kopie mit Wiederherstellungsplan und lege niemals Passwörter oder Verbindungsschlüssel in den Text der Anweisungen.

## Kontext und Weitergabe von Information zwischen Agenten

Kontext ist die Information, die ein Agent für die aktuelle Aufgabe braucht, nicht die ganze Datenbank. Gib die kleinste ausreichende Menge in klarer, gleichbleibender Form weiter: statt eines langen Gesprächs über einen Kunden eine Zusammenfassung mit Kundennummer, Kontaktgrund, bestätigten Fakten und dem, was noch zu prüfen ist.

Wenn eine Aufgabe von einem Agenten an einen anderen wandert, genügt "mach hier weiter" nicht. Baue ein kurzes Übergabepaket mit der Aufgabenkennung, dem Ziel, den relevanten Daten, dem Erledigten, dem Ergebnis, der Quelle jedes Fakts und dem, was offen ist oder eine Freigabe braucht. Ergänze Datum oder Status bei Fakten, die sich ändern können, etwa einem Bestellstatus, damit ein Agent nicht mit veralteter Information handelt.

Es hilft, wenn jeder Fakt eine Beschreibung seiner Herkunft trägt: "in der Kundennachricht gesagt", "aus dem Bestelldatensatz gelesen" oder "eine unbestätigte Schlussfolgerung". Widersprechen sich zwei Systeme, überlasse die Wahl nicht dem Zufall: benenne das Referenzsystem für jede Art von Fakt oder lege eine Ausnahme zur Prüfung vor.

## Beispiel: von einer Bestellfrage zu einer vorgeschlagenen Antwort

Eine Nachricht fragt, wann eine Bestellung versendet wird. Der Weg beginnt mit einem Webhook, wenn die Nachricht im Anfrageordner landet, oder mit einem geplanten Lauf, der den Ordner prüft. Das System prüft den Hinweis, falls einer genutzt wurde, entnimmt die Bestellnummer, liest Bestellstatus und voraussichtliches Versanddatum über den Ladenkonnektor, und ein Analyseagent schreibt eine kurze Zusammenfassung mit dem Fakt und seiner Quelle. Dann gleicht der Ablauf die Bestellnummer in der Verfolgungstabelle ab und ergänzt den Link zum Datensatz und die Prüfzeit, ein Kundenservice-Agent erstellt einen Antwortentwurf und sendet ihn nicht, und eine Mitarbeiterin prüft den Entwurf und sendet ihn selbst.

Gibt es keine Bestellnummer, rät der Agent nicht: er bereitet eine Frage vor, die den Kunden nach der Bestellnummer fragt, und legt sie in die Prüfliste. Widerspricht der Versandstatus in der Tabelle dem Ladensystem, nutzt das System die vorab gewählte Quelle oder legt den Fall einer Mitarbeiterin vor. Ist der Ladendienst ausgefallen, wird die Aufgabe als "nicht prüfbar" erfasst und nie als versendet beschrieben. Die Qualität des Weges hängt nicht daran, wie überzeugend das Modell einen Satz schreiben kann, sondern daran, dass Quelle, Fehlerzustand und Grenzen der Handlung benannt sind.

## Berechtigungen, Fehler und Protokolle

Schreibe Berechtigungen als konkrete Handlungen, nicht als allgemeinen Satz wie "Zugriff auf den Laden": der Sortieragent liest Betreff und Text einer Nachricht und setzt ein Label, der Statusagent liest Bestellungen und ändert sie nicht, der Antwortagent erstellt einen Entwurf und sendet nicht, und nur die Mitarbeiterin gibt ein Senden oder eine Erstattung frei. Trenne die Verbindungskonten, wo möglich, und nutze nicht das allgemeine Administratorkonto für alles. Die Freigabe sollte zum Gewicht der Handlung passen: eine interne, unkritische Tabelle zu lesen braucht keine Prüfung jeder Zeile, während das Senden einer äußeren Nachricht, das Ändern eines Bestellstatus oder das Löschen einer Datei besser einer menschlichen Bestätigung folgt.

Fehler sind nicht alle gleich: ein vorübergehender Ausfall, ein abgelaufenes Autorisierungstoken, eine abgelehnte Operation wegen fehlender Berechtigung, ein leeres Ergebnis oder fehlende Daten seitens des Nutzers. Jeder braucht eine klare Meldung und einen anderen Schritt: einen vorübergehenden Fehler nach einer Wartezeit wiederholen, eine Handlung, die doppelt wirken kann, nicht ohne Prüfung wiederholen, den aktuellen Zustand prüfen, wenn unklar ist, ob die Operation gelungen ist, und einen Berechtigungsfehler eskalieren, statt endlos zu wiederholen.

Führe ein kurzes, prüfbares Protokoll: die Aufgabenkennung, die Zeit des Ereignisses, das Quellsystem, die angeforderte Handlung, wer oder was sie gestartet hat, das Ergebnis, den Grund eines Fehlers und die Referenz der Ausnahme. Eine Korrelationskennung hilft, zusammengehörige Ereignisse zu sammeln, auch wenn sie mehrere Dienste durchlaufen. Mach das Protokoll nicht zu einer zweiten Kopie des Postfachs oder der Kundendatenbank: blende sensible Felder aus, entscheide, wer die Protokolle sieht und wie lange sie aufbewahrt werden, und protokolliere nie Zugriffstoken oder Passwörter.

Richte eine Möglichkeit ein, den Ablauf bei einem unerwarteten Muster anzuhalten: ein Anstieg der Fehler, eine plötzliche Änderung des Nachrichtenvolumens oder der Versuch einer Handlung außerhalb des Umfangs. Anhalten kann bedeuten, den Schreibschritt vorübergehend abzuschalten, jeden Fall zur menschlichen Prüfung zu leiten oder das Zugriffstoken zu widerrufen. Wichtig ist, vorab zu wissen, wer die Entscheidung zum Anhalten trägt und wie die Arbeit wieder aufgenommen wird, wenn die Ursache verstanden ist.

## Zusammenfassung des Kapitels

Die API definiert, wie man Daten anfordert oder Operationen in einem anderen Dienst ausführt, der Webhook sendet einen Hinweis bei einem Ereignis, OAuth ordnet einen begrenzten delegierten Zugriff ohne Weitergabe des Kontopassworts, und MCP vereinheitlicht, wie Kontext und Werkzeuge zwischen KI-Anwendungen und Diensten angeboten werden, ersetzt aber keine Freigaben und Sicherheitskontrollen. In jedem Fall: beginne beim Ereignis, den Daten, der Handlung und dem Ergebnis, und entwirf dann die Kontextübergabe, die Berechtigungen, die Fehlerbehandlung und das Protokoll. Anwendungen zu verbinden macht einen Arbeitsablauf möglich; er entscheidet nicht selbst über seinen Zweck und wird dadurch nicht von allein zum Agenten.
