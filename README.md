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
Am Anfang war mir nicht klar, wie man Versionierung überhaupt dokumentieren soll, wenn noch gar kein Code existiert. Wichtig finde ich, dass Semantic Versioning nur funktioniert, wenn sich alle an die Commit-Konvention halten, deswegen hoffe ich, dass sich auch alle daran halten werden. Nach der Erfahrung mit der Aufgabenverteilung letzte Woche habe ich da ehrlich gesagt etwas Zweifel.

**Gefühle gegenüber DevOps:**
Am Morgen hatten wir eine praktische Übung, um WIP kennenzulernen. Ehrlich gesagt fand ich den Sinn davon sehr gut, jedoch hat es in unserer Gruppe nicht wirklich funktioniert, da bei jedem Fehler jemand beschuldigt wurde und man so nur mehr unter Stress kam.
Bei der Versionierung hat mir gefallen, dass man sieht, wie alles einen Zusammenhang hat: Commit-Konvention, Branches, Versionen und später dann die CI/CD-Pipeline, die aufeinander aufbauen. Das war für mich der erste Moment, wo die einzelnen Themen jetzt nicht mehr wirklich getrennt wirken.

**Vergleich mit meinem Unternehmen:**
Ich habe tatsächlich die Versionierung so gestaltet wie bei uns in der Firma. Wir arbeiten ebenfalls mit Breaking Changes, Neuen Features und einfachen Bugfixes. Deswegen war dann schlussendlich das Entscheiden davon einfacher, da ich es bereits so kenne.

**Verbesserungspotenzial im Unternehmen:**
Was mir aufgefallen ist, ist dass nicht alle sich an die einheitlichen Commit-Messages halten. Das könnte man bei uns verbessern. Das würde das ganze auch übersichtlicher machen, dass man sieht, welcher Commit zu was gehört.

**Teamentscheid & Alternativen:**
Gautham und ich haben abgemacht, dass ich die Versionierung und er die Branching-Strategie macht. Weil ich mit der Versionierung bereits fertig war, habe ich am Nachmittag die Branching-Strategie zusätzlich weiter ausgebaut. Bei der Versionierung habe ich entschieden, dass jeder Microservice eine eigene Version bekommt, weil die beiden Services unabhängig deployt werden. Die Alternative wäre eine gemeinsame Version gewesen. Die Versionierung machen wir vorerst manuell. Automatisieren macht natürlich erst Sinn, wenn wir dann auch wirklich Code und eine CI haben.
Bei der Branching-Strategie haben wir GitHub-Flow gewählt: pro Issue ein Feature-Branch, Merge nur über einen Merge-Request. Ich habe zuerst überlegt, wieso man nicht Trunk-Based nehmen sollte, dann hat mir KI aber genauer erklärt, dass Trunk-Based nur mit guter CI und Tests funktioniert, die wir noch nicht haben. Wir haben darum festgehalten, dass wir dann wechseln könnten, sobald CI/CD dazukommt.
Ehrlich gesagt muss ich sagen, dass ich die Versionierung geschrieben habe, bevor die Branching-Strategie fertig war, obwohl die beiden direkt zusammenhängen. Das war bisschen nervig. Ich musste darum Annahmen treffen und am Nachmittag nochmals einiges anpassen. Nächstes Mal würde ich zuerst die gemeinsamen Grundlagen kurz zusammen festlegen und erst dann getrennt weiterarbeiten.

**KI-Nutzung:**
Ich habe Claude Code benutzt für die Vorlage der Versionierung und Branching-Strategie.
- Geholfen hat die KI vor allem beim Verstehen: „Wieso nicht Trunk-Based?“ wurden mit Bezug auf unsere Theorie beantwortet.
- Zu viel war wieder die erste Vorlage: Sie war viel zu lang und hatte auch einen ganzen Teil zur Branching-Strategie, obwohl ich da nur für die Versionierung zuständig war. Ich habe sie dann natürlich gekürzt.

**Sonstiges:**
In der Feedbackrunde hat die Lehrperson gesagt, dass ich im Lernjournal mehr Selbstreflexion zeigen könnte. Ich habe gemerkt, dass ich bisher negr beschrieben habe, was ich gemacht habe, und weniger, wie ich über die Themen genau fühle und meine Arbeit und was ich selbst besser machen könnte. Das versuche ich ab jetzt mehr einzubauen.
Beim Zeitlogging hatte ich das Gefühl, dass ich im Vergleich zum Rest deutlich mehr mache, das kann aber auch daran liegen, dass das Zeitlogging von den Anderen nicht aktiv geführt wird.

**Erkenntnis / Nächster Schritt:**
Versionierung und Branching-Strategie kann man nicht getrennt voneinander planen. Nächstes Mal legen wir bei Aufgaben zuerst die gemeinsamen Grundlagen fest, bevor wir getrennt weiterarbeiten. Als Nächstes müssen wir die Namenskonvention klären, und sobald es Code gibt, setzen wir die ersten Tags (`flughafen-v0.1.0`, `flug-v0.1.0`). Ausserdem will ich noch ansprechen, dass alle ihr Zeitlogging ins gemeinsame Log eintragen.


## Woche 4

### 11.12.2026 – Start P2: User Stories verstehen und Datenbanken planen

**Vorbehalte:**
Beim Lesen von P2 war ich am Anfang verwirrt. Der Auftrag klingt so, als hätten wir schon Code oder ein Projekt bekommen, das wir noch erweitern müssen. Erst als ich im Repo der Lehrperson nachgeschaut habe, wurde klar, dass mit „das Projekt“ die User Stories gemeint sind und wir den Code komplett selbst schreiben. Schwierigkeiten sehe ich dabei, dass jetzt viel auf einmal kommt.

**Gefühle gegenüber DevOps:**
Ich bin froh, dass es jetzt auch endlich ans Programmieren geht. Ich bin gespannt, den ganzen Prozess, mit den Strategien in Aktion zu sehen und wie gut das funktionieren wird.
Genau deswegen habe ich jetzt gemerkt, dass die Dokumente aus den letzten Wochen jetzt Sinn ergeben. Die Branching-Strategie und die Versionierung waren bisher nur Theorie, jetzt müssen wir sie wirklich anwenden.

**Vergleich mit meinem Unternehmen:**
Wir haben in der Firma ein Datenbank-System für alles. Der läuft einfach separat auf einem Server. Ehrlich gesagt habe ich bisher noch nicht gesehen, wie dieser genau aufgebaut ist.
Wir arbeiten in der Firma ja mit Azure DevOps und ich finde das deutlich angenehmer als GitHub, wenns ums Thema User Stories usw geht. Bei uns gibt es ein EPIC, dann jeweils User Stories und Bugs dazu und dazu jeweils einzelne Tasks. In Github verwirrt mich der Aufbau ein bisschen, ich komme aber ganz klar damit.

**Verbesserungspotenzial im Unternehmen:**
Unser Team ist bereits dabei, bei unserem Produkt, eine neue Middleware einzubauen. Das finde ich wichtig und ist ein guter Schritt. Dies bezüglich wäre ich gerne mehr dabei und würde auch daran mehr direkt mitarbeiten wollen. Das ist aber eher ein persönlicher Wunsch, als eine Verbesserung.

**Teamentscheid & Alternativen:**
Am Morgen haben wir im Team den Projektstand besprochen. Danach habe ich Albaraa geholfen, den Stoff von letzter Woche (Branching-Strategie, Versionierung) nachzuholen, weil er krank war. Das Erklären hat mir selbst geholfen, weil ich gemerkt habe, was ichwirklich verstanden habe und wo ich noch unsicher bin.
Für die Datenbanken haben wir entschieden, dass jeder Microservice seinen eigenen Postgres-Container bekommt. Die Alternative wäre eine gemeinsame Datenbank gewesen. Das wäre laut Auftrag sogar erlaubt, aber mit getrennten Containern ist klarer, dass der Flug-Service die Flughafendaten über den Endpoint holen muss und nicht direkt aus der Datenbank. Albaraa und ich übernehmen zusammen diesen Auftrag.
Die Feature-Branches erstelle ich bewusst noch nicht. Zuerst muss das Grundgerüst (Datenbanken, zwei leere Spring-Boot-Projekte) im main sein. Sonst baut jeder in seinem Branch ein eigenes Setup und haben dann später Konflikte beim Mergen.

**KI-Nutzung:**
Ich habe Claude Code (Opus 5.5) verwendet, um den Auftrag P2 zu verstehen und das Datenbank-Setup zu planen.
- Geholfen hat die KI beim Verstehen des Auftrags. Sie hat P2 mit P1 und D3 verglichen und gezeigt, dass es keinen vorgegebenen Code gibt.
- Beim Zeitlogging hat die KI die Zeiten grob anhand meiner Commits geschätzt. Ausserdem hat sie gesagt, dass ich Feature-Branches geplant habe, obwohl ich sie noch gar nicht erstellt habe. Das habe ich korrigiert.
- Selbst entschieden habe ich, zuerst die Datenbanken aufzusetzen und erst danach die Branches für die User Stories zu erstellen.

**Sonstiges:**
In der Besprechung mit der Lehrperson haben wir Feedback zur letzten Woche bekommen.
Wir haben uns gemeinsam mit dem Lehrer das Bewertungsformular angeschaut, wie das aufgebaut ist und wie die Bewertung genau funktioniert.

**Erkenntnis / Nächster Schritt:**
Bevor ich einen Auftrag anfange, lese ich die Unterlagen auch im Lehrer-Repo genau und nicht nur den Auftrag allein. Nächste Woche setzen Albaraa und ich die Datenbanken auf. Danach erstellen wir die Feature-Branches für die User Stories. Ausserdem will ich im Team ebenfalls nochmal ansprechen, dass alle ihr Zeitlogging eintragen sollen.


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
