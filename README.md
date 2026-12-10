# Lernjournal – DevOps-Modul

**Name:** Levin Wiederkehr
**Team:** Gruppe 1 - Flughafen und Flüge
**Projektdokumentation:** [https://github.com/OriCat101/m324-flughafen/]

> Dieses Lernjournal (D5) ist ein freiwilliges, persönliches Journal und fokussiert auf die **Reflexion**.
> Fachliche Nachweise und der KI-Nachweis werden in der Projektdokumentation geführt (siehe Link oben).
> Nicht jeder Eintrag muss alle Punkte der Vorlage abdecken – arbeitet man mehrere Tage am gleichen Thema, darf ein Eintrag auch kürzer sein.

---

## Inhaltsverzeichnis

- [Vorlage für einen Eintrag](#vorlage-für-einen-eintrag)
- [Woche 1](#woche-1)
- [Woche 2](#woche-2)
- [Woche 3](#woche-3)
- [Woche 4](#woche-4)
- [Woche 5](#woche-5)
- [Woche 6](#woche-6)
- [Woche 7](#woche-7)
- [Woche 8](#woche-8)
- [Woche 9](#woche-9)
- [Woche 10](#woche-10)
- [Abschlussreflexion](#abschlussreflexion)


## Vorlage für einen Eintrag

```markdown
### TT.MM.JJJJ – Thema des Tages

**Vorbehalte**
Welche Vorbehalte habe ich gegenüber dem heutigen Thema/Inhalt? Wieso?

**Gefühle gegenüber DevOps:**
Wie stehe ich gerade zu DevOps / zum Thema? Woher kommt dieses Gefühl und wie gehe ich damit um?

**Vergleich mit meinem Unternehmen:**
Wie decken sich meine Erfahrungen im Betrieb mit den heutigen Inhalten?

**Verbesserungspotenzial im Unternehmen:**
Was könnte man in meinem Unternehmen bezüglich dieses Themas verbessern?

**Teamentscheid & Alternativen:**
Wofür hat sich das Team entschieden? Bin ich einverstanden? Welche Alternativen sehe ich?

**KI-Nutzung:**
- Wo hat KI geholfen?
- Wo war sie falsch oder zu allgemein?
- Welche Vorschläge habe ich verworfen – und warum?
- Welche Entscheidungen habe ich selbst getroffen?
- Wie habe ich die Vorschläge geprüft? (Tests, Logs, Pipeline-Ausgaben, Reviews, Screenshots, Quellen)

**Sonstiges:**
Weitere Gedanken, Feedback zum Modultag oder zur Lehrperson (Kritik oder Lob).

**Erkenntnis / Nächster Schritt:**
Was nehme ich mit? Was mache ich nächstes Mal anders?
```

---

## Woche 1

### 13.11.2026 – Umgebung definieren

**Vorbehalte:**
Ich bin unsicher, ob die Struktur und der Aufbau unseres Projekts passen ist, so wie es im Auftrag beschrieben ist.

**Gefühle gegenüber DevOps:**
Bisher ist alles noch ganz in Ordnung. Das Team harmoniert bisher ganz gut, jeder hat seine Aufgabe übernommen und hat Hilfe angeboten falls diese bestand. GitHub ist nicht meine erste Wahl, aber der Rest der Teams kennt sich damit gut aus und ich komme damit zurecht. Ich hatte bisschen Schwierigkeiten beim Erstellen des Kanban-Boards in GitHub, habe aber die nötige Hilfe bekommen.

**Vergleich mit meinem Unternehmen:**
In unserem Team arbeiten wir mit Azure DevOps. Der Aufbau ist aber ziemlich ähnlich. In meinem Unternehmen wird weniger mit Branches gearbeitet, ich kenne es aber aus anderen Teams in denen ich für kurze Zeit in einer Stage gearbeitet habe.

**Verbesserungspotenzial im Unternehmen:**
Noch zu wenig Therie um das genau sagen zu können.

**Teamentscheid & Alternativen:**
Das Team hat sich für Springboot entschieden. Ich arbeite nicht damit, habe aber bereits in der Schule Berührungspunkte damit gehabt, weswegen ich damit einverstanden habe. Ich arbeite im Unternehmen mit Delphi und React, aber da vor Allem Delphi keiner der anderen Teammitgliedern kennt, ist es natürlich klar, dass wir diese Programmiersprache nicht verwenden. Als Alternative hätte ich noch Python gesehen, aber auch da haben andere Teammitgliedern keine Erfahrung mit.

**KI-Nutzung:**
Ich habe KI für die Vorlage vom Lernjournal und Time-Logging verwendet. Ich habe Claude Code Opus 5.5 verwendet. Er hat mir deutlich zu viel Text und Einträge erstellt als nötig. Es wurden nicht notwendige Erklärungen für das Lernjournal und das Time Logging erstellt. Diese haben erklärt wofür dieses Dokument gebraucht wird, was in unserem Zusammenhang nicht gebraucht wird. Das ergibt natürlich sind, da er den genauen Auftrag nicht kennt und dadurch Annahmen macht.  

**Erkenntnis / Nächster Schritt:**
Ich habe heute das erste Mal GitHub-Projects kennengelernt. Das hat mich ziemlich fasziniert und werde ich definitiv auch in privaten Projekten wiederverwenden. Der nächste Schritt wird die Aufgabe T1 sein, welche wir nächste Woche angehen. Ich bin gespannt wie sich das entwickelt und das Team harmonieren wird, wenn dann wirklich programmiert wird.


## Woche 2

### 27.11.2026 – DevOps-Kultur: CALMS und The Three Ways (T1)

**Vorbehalte:**
CALMS und The Three Ways wirken irgendwie auf den ersten Blick sehr theoretisch. Als ich die Gemeinsamkeiten-Tabelle ausgefüllt habe, wurde mir klar, dass sie beide eigentlich etwa dasselbe beschreiben, nur aus einem anderen Blickwinkel. Etwas kritisch sehe ich nur, dass man mit CALMS zwar gut beschreiben kann, aber nicht objektiv, ob ein Team „DevOps kann“.

**Gefühle gegenüber DevOps:**
Definitiv positiver als nach Woche 1. Die Fallstudie mit TechNova hat mir gezeigt, dass DevOps nicht nur eine CI/CD-Pipeline ist, weil das war irgendwie der erste Eindruck, sondern dass ohne diesen Kulturwandel die Pipeline nur die bestehenden Fehler automatisieren würde. Das macht das Thema für mich angenehmer. Wir verwenden ja bereits DevOps bei mir in der Firma, jedoch habe ich mich nie genau damit befasst, was es eigentlich genau alles ist. Für mich war das meistens einfach nur Pipeline mit automatisierten Tests usw.

**Vergleich mit meinem Unternehmen:**
Wir arbeiten in der Firma mit Azure DevOps und nicht mit GitHub, was ich persönlich etwas angenehmer finde. Das Prinzip ist natürlich trotzdem ziemlich gleich. Wir haben auch erst seit neustem damit angefangen, richtig mit Pull Requests zu arbeiten. Zuvor haben wir das nicht gemacht, sondern haben einfach immer nur commited in den Main Branch. Ich hatte jetzt auch eine Aufgabe in der Firma, bei der ich eine neue Pipeline anlegen musste und da ist mir aufgefallen, dass es sehr viel einfacher war, wenn man auch die Theorie dahinter kennt. Anders gesagt, nicht einfacher die Pipeline aufzubauen, sondern zu verstehen weshalb man das macht. Vorher war für mich einfach eine Pipeline und nicht mehr.

**Verbesserungspotenzial im Unternehmen:**
Sowas wie eine Art wiki wäre gut. Eine Möglichkeit um zu verstehen, weshalb wir im Unternehmen so arbeiten. Ein Wiki mit Anleitungen und Erklärungen wäre dabei hilfreich. Ich hatte zwar etwas Einführung zu dem Thema, aber nur praktisch, wie ich damit arbeiten muss, aber nicht wie das alles funktioniert und weshalb wir das wirklich machen,.

**Teamentscheid & Alternativen:**
Ich habe die Vorlage für das Teamdokument erstellt und den Grossteil vom DevOps-Kultur-Dokument (T1) ausgefüllt (Theorie, Vergleich, Bewertung, Transfer). Im Transfer habe ich mich entschieden, Automation als grössten Handlungsbedarf zu setzen und nicht Culture. Das habe ich gemacht, weil eine Pipeline Releases sicherer macht und dadurch Konflikte wegnimmt. Ich bin mir aber nicht ganz sicher, ob das richtig ist. Die Theorie sagt, dass Culture das Fundament ist. Eine Alternative wäre gewesen, mit Culture und Sharing zu starten und erst danach zu automatisieren.
Ausserdem habe ich ein fiktives, realistisches IT-Team statt meinen Lehrbetrieb als Transfer-Beispiel gewählt. Ein echtes Beispiel wäre persönlicher gewesen, aber ein fiktives Beispiel hat sich offener beschreiben lassen und da es bei mir in der Firma keinen spezifischen Fall gab.
Bei der Aufgabenverteilung fiel mir auf, dass vieles bei mir lag und die Tabelle „Eigene Zuordnung“ von den nicht ausgefüllt wurde, obwohl ich es öfters gesagt habe und auch nochmal eine Mitteilung im Teams geschickt habe. Nächstes Mal sollten wir die Aufgaben auf dem Kanban-Board klarer aufteilen.

**KI-Nutzung:**
Claude Code hat mir eine Vorlage für das Teamdokument (Abschnitte und Tabellen nach Aufgaben 1–5) erstellt und das fiktive, realistische Transfer-Beispiel vorgeschlagen. Die Vorlage die Claude erstellt hat, hatte Spalten, die wir nicht gebraucht haben (z. B. „Leitfrage“), und hat es als ein Online-Dokument erstellt, obwohl es natürlich gedacht als für Markdown im Repo. Die ganzen unnötigen Punkte im Dokument habe ich dann selbstständig entfernt und angepasst. Die Nutzung ist im KI-Nachweis in der Projektdokumentation festgehaltens.

**Erkenntnis / Nächster Schritt:**
Bei DevOps ist als erstes die Zusammenarbeit am wichtigsten und erst danach die Werkzeuge. Nächstes mal müssen wir im Team die Aufgaben genauer aufteilen und jeweils das Kanban-Board auch aktiver nutzen, sodass alles übersichtlicher ist und jeder seine Aufgaben hat.

## Woche 3

### 04.12.2026 – Semantic Versioning (D2) und Branching-Strategie (D1)

**Vorbehalte:**
Am Anfang war mir nicht klar, wie man Versionierung überhaupt dokumentieren soll, wenn noch gar kein Code existiert. Eine Versionsnummer für ein Projekt ohne Code wirkte für mich zuerst etwas sinnlos. Ich habe dann aber gemerkt, dass es nicht darum geht, schon Versionen zu vergeben, sondern die Regeln festzulegen, bevor es chaotisch wird. Kritisch sehe ich, dass Semantic Versioning nur funktioniert, wenn sich alle an die Commit-Konvention halten. Nach der Erfahrung mit der Aufgabenverteilung letzte Woche bin ich da ehrlich gesagt etwas skeptisch.

**Gefühle gegenüber DevOps:**
_(selbst ergänzen: Wie hat sich die praktische Aufgabe zu WIP und Input am Morgen angefühlt? Was hast du dabei gemerkt?)_
Bei der Versionierung hat mir gefallen, dass man sieht, wie alles zusammenhängt: Commit-Konvention, Branches, Versionen und später die CI/CD-Pipeline bauen aufeinander auf. Das war für mich der erste Moment, wo die einzelnen Themen nicht mehr getrennt wirken.

**Vergleich mit meinem Unternehmen:**
_(selbst ergänzen: Wie wird bei euch in der Firma versioniert? Gibt es Tags, Releases oder eine feste Branch-Strategie in Azure DevOps?)_

**Verbesserungspotenzial im Unternehmen:**
_(selbst ergänzen, z. B. ob eine einheitliche Commit-Konvention oder automatische Versionierung bei euch etwas bringen würde)_

**Teamentscheid & Alternativen:**
Gautham und ich haben abgemacht, dass ich die Versionierung und er die Branching-Strategie macht. Weil ich mit der Versionierung früher fertig war, habe ich am Nachmittag die Branching-Strategie zusätzlich weiter ausgebaut. Bei der Versionierung habe ich entschieden, dass jeder Microservice eine eigene Version bekommt (Tags wie `flughafen-v0.2.0`), weil die beiden Services unabhängig deployt werden. Die Alternative wäre eine gemeinsame Version gewesen. Das wäre einfacher, aber man sieht dann nicht mehr, welcher Service sich geändert hat. Die Versionierung machen wir vorerst manuell. Automatisieren (z. B. mit release-please) macht erst Sinn, wenn wir Code und eine CI haben.
Bei der Branching-Strategie haben wir GitHub-Flow gewählt: pro Issue ein Feature-Branch, Merge nur über einen MR mit Review. Ich hatte zuerst die Frage, wieso nicht Trunk-Based, habe dann aber verstanden, dass Trunk-Based nur mit guter CI und Tests funktioniert, die wir noch nicht haben. Wir haben darum festgehalten, dass wir einen Wechsel prüfen, sobald CI/CD dazukommt.
Selbstkritisch muss ich sagen, dass ich die Versionierung geschrieben habe, bevor die Branching-Strategie fertig war, obwohl die beiden direkt zusammenhängen. Ich musste darum Annahmen treffen und am Nachmittag nochmals einiges anpassen. Nächstes Mal würde ich zuerst die gemeinsamen Grundlagen (z. B. auf welchem Branch versioniert wird) kurz zusammen festlegen und erst dann getrennt weiterarbeiten. Die Namenskonvention mit `#` im Branch-Namen finde ich nicht ideal, das muss ich noch mit Gautham besprechen.

**KI-Nutzung:**
Ich habe Claude Code (Opus 5.5) für die Vorlage und das Ausfüllen der Versionierung, das Erweitern der Branching-Strategie, das Zeitlogging und die Links im Readme verwendet.
- Geholfen hat die KI vor allem beim Verstehen: Fragen wie „Braucht es ein Änderungsprotokoll?“ oder „Wieso nicht Trunk-Based?“ wurden mit Bezug auf unsere Theorie beantwortet.
- Zu viel war wieder die erste Vorlage: Sie war viel zu lang und hatte auch einen ganzen Teil zur Branching-Strategie, obwohl ich zu dem Zeitpunkt nur für die Versionierung zuständig war. Ich habe sie zweimal kürzen lassen.
- Falsch bzw. angenommen waren einige Zeiten im Zeitlogging. Die Feedbackrunde, das Lesen von D2 und der Start am Nachmittag haben gefehlt oder waren falsch geschätzt. Das habe ich selbst korrigiert, weil die KI nur aus den Commit-Zeiten schätzen konnte.
- Selbst entschieden habe ich, nur die Versionierung zu machen, die Einträge einfach zu halten und dass jedes Feature einen eigenen Branch bekommt.
- Geprüft habe ich die Vorschläge, indem ich sie mit unserer Theorie (T3) und dem Auftrag verglichen habe.

Mir ist aufgefallen, dass ich heute sehr viel über die KI gemacht habe. Das ging schnell, aber ich muss aufpassen, dass ich die Entscheide trotzdem selbst verstehe und im Fachgespräch erklären kann.

**Sonstiges:**
In der Feedbackrunde hat die Lehrperson gesagt, dass ich im Lernjournal mehr Selbstreflexion zeigen soll. Ich habe gemerkt, dass ich bisher vor allem beschrieben habe, *was* ich gemacht habe, und weniger, *wie* es mir dabei ging und was ich selbst besser machen könnte. Das versuche ich ab jetzt bewusster zu machen.
Beim Zeitlogging hatte ich das Gefühl, dass ich im Vergleich zum Rest deutlich mehr mache. Als ich genauer hingeschaut habe, war das gemeinsame Zeitlogging aber unvollständig, weil einige ihre Zeiten nur persönlich oder gar nicht eingetragen haben. Statt mich darüber zu ärgern, will ich es im Team ansprechen, damit wir eine faire Grundlage haben.

**Erkenntnis / Nächster Schritt:**
Versionierung und Branching-Strategie kann man nicht getrennt voneinander planen. Nächstes Mal legen wir bei zusammenhängenden Aufgaben zuerst die gemeinsamen Grundlagen fest, bevor wir getrennt weiterarbeiten. Als Nächstes müssen wir die Namenskonvention klären, und sobald es Code gibt, setzen wir die ersten Tags (`flughafen-v0.1.0`, `flug-v0.1.0`). Ausserdem will ich im Team ansprechen, dass alle ihr Zeitlogging ins gemeinsame Log eintragen.



## Woche 4

### TT.MM.JJJJ – _Thema_



## Woche 5

### TT.MM.JJJJ – _Thema_



## Woche 6

### TT.MM.JJJJ – _Thema_



## Woche 7

### TT.MM.JJJJ – _Thema_



## Woche 8

### TT.MM.JJJJ – _Thema_



## Woche 9

### TT.MM.JJJJ – _Thema_



## Woche 10

### TT.MM.JJJJ – _Thema_



---

## Abschlussreflexion

### Gesamtbild
Wie hat sich das Modul insgesamt angefühlt? Was habe ich gelernt?

### Entwicklung meiner Haltung zu DevOps
Wie stand ich zu Beginn zu DevOps, wie heute? Woher kommt die Veränderung?

### Fazit zur KI-Nutzung
Wo war KI insgesamt hilfreich, wo nicht? Wie gehe ich künftig damit um?

### Übertrag auf mein Unternehmen
Was möchte ich in meinem Betrieb anstossen oder verändern?

### Feedback zur Modulumsetzung und Lehrperson
Kritikpunkte und Lob.
