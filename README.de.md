# Der Weg zu RSI

**Josué Iñaki Pico (Aero-by-AI)** · Stand: 1. Januar 2027

[English](README.md) · [Português](README.pt.md) · [中文](README.zh.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · [العربية](README.ar.md) · [Hrvatski](README.hr.md) · [Български](README.bg.md) · [Italiano](README.it.md) · **Deutsch**

Eine KI hat sich erst dann wirklich selbst verbessert, wenn die von ihr geschaffene Version eine bessere nächste Änderung machen kann, als das Original es könnte, mit demselben Fehler als Aufgabe und derselben Zahl von Versuchen.

Das ist die Ziellinie, die ich für rekursive Selbstverbesserung (RSI) verwende. Meine Modelle haben sie noch nicht überquert. Diese Seite ist der bisherige Weg: was ich studiert habe, was fehlte, was ich gebaut habe, was ich gemessen habe und was schiefging.

Für mich ist RSI zweierlei zusammen: **eine Reihe von Werkzeugen, die die KI wirklich benutzen kann, und eine Reihe klar festgelegter Regeln für den Prozess der Verbesserung.** Als ich danach suchte, fand ich die Werkzeuge nicht, also fing ich an, sie zu bauen.

[Zur Methode: exploratives Experimentieren](#about-the-method) · [Was fehlte](#was-fehlte) · [Der Debugger](#der-debugger) · [Der Weg](#der-weg) · [Die Zahlen](#die-zahlen) · [Fehler, die zu Regeln wurden](#fehler-die-zu-regeln-wurden) · [Die 11 Regeln](#die-11-regeln) · [Was ich studiert habe](#was-ich-studiert-habe) · [Heute](#heute)

<a id="about-the-method"></a>

## Zur Methode: exploratives Experimentieren

Die Studien und Tests in diesem Repository entstehen durch *exploratives Experimentieren*: Sie gehen von einem ersten Konzept aus, nicht von fertiger Theorie, und folgen dem, was die Experimente zeigen. Man kann keinen völlig neuen Ort erreichen, wenn man ein Handbuch hat, das schon sagt, wie der Weg aussieht und wie er funktioniert.

Deshalb findest du mitten in wissenschaftlichen Teilen fantasievolle Namen und Analogien, manchmal für Dinge, die bereits einen Fachbegriff haben. Hier zum Beispiel: Ein *Gedächtnis-Schaltkreis* ist eine kleine Änderung der Gewichte, die ein Gespräch festhält. Der Name zeigt, wie die Idee erkundet wurde. Was jedes Ergebnis trägt, sind die Messungen, Kontrollen und Grenzen, die daneben stehen.

## Was fehlte

Eine KI, die an sich selbst arbeitet, muss einen Kreislauf durchlaufen: einen Fehler finden, hineinschauen, etwas ändern, messen, zurücknehmen oder behalten, sich erinnern, von vorn beginnen. Jeder Schritt braucht ein Werkzeug.

| Um sich zu verbessern, muss die KI | Was ich vorfand | Was ich gebaut habe | Stand |
|---|---|---|---|
| **Sich selbst bei der Arbeit sehen** | Gute Forschungsbibliotheken, für ein Modell, das sie selbst laden | Aufzeichnungen Schicht für Schicht in [live-weights](https://github.com/Aero-by-AI/live-weights) und eine Antwort-Rückverfolgung in [Demiurge](https://github.com/Aero-by-AI/demiurge), die auf die Teile hinter einem Wort zeigt | Funktioniert am vollständigen 35B-Modell |
| **Sich ohne Neustart ändern** | Datei bearbeiten, konvertieren, quantisieren, alles neu laden | Bearbeiten der Gewichte im GPU-Speicher, während das Modell läuft | Funktioniert, und jede Änderung lässt sich rückgängig machen |
| **Mitten in einem Gedanken anhalten** | Debugger, die das Modell in sich selbst ausführen | Ein Debugger, der sich an eine bereits laufende Engine hängt (Gufo, mit meinem Patch gebaut) | Anhalten und Fortsetzen funktioniert am vollständigen Modell: 300 von 300 Antworten unverändert. Das Ändern des angehaltenen Zustands wurde an einer auf 4 Schichten gekürzten Kopie nachgewiesen |
| **Wissen, ob es besser wurde** | Es ist leicht, das Modell sich selbst benoten zu lassen | Ein Prüfer aus reinem Code, versiegelte Fragen und Zufallskontrollen | Funktioniert und hat bisher keine Verbesserung bestätigt |
| **Behalten, was es versucht hat** | Ein Kontext, der sich füllt und abnutzt | Gedächtnis-Schaltkreise und ein Notizbuch, das von einem Lauf zum nächsten weitergegeben wird | Die Schaltkreise bestanden kurze Tests, lange Arbeit wird gerade getestet. Das Notizbuch zwischen den Läufen ist gebaut, wurde aber noch nicht mit dem echten Modell benutzt |
| **Einem Prozess folgen** | Lose Rezepte | 16 Regeln für die kleinste Änderung, 11 Regeln für RSI | Qwen4 hat sich mit den 16 bereits selbst bearbeitet. Die 11 sind als Ganzes nicht nachgewiesen |

## Der Debugger

Angenommen, die KI hat eine Idee zu ihren eigenen Gewichten. Auf dem üblichen Weg ändert sie eine Datei, konvertiert sie, lädt rund 49 GB neu und erfährt erst dann, dass die Idee schlecht war. Für die nächste Idee beginnt alles von vorn.

Mit einem Debugger, der live arbeitet, geht die Idee in das laufende Modell, die Frage wird sofort gestellt, und die Änderung kommt wieder heraus. Die KI kann viele Male hintereinander scheitern, während dasselbe Modell geladen bleibt, und niemand muss die Maschine anfassen. Deshalb halte ich das für eines der wichtigsten Werkzeuge für echte und völlig autonome Selbstverbesserung: **Es lässt die KI an dem Modell arbeiten, das läuft, in dem Moment, in dem es läuft.**

<p align="center"><img src="https://raw.githubusercontent.com/Aero-by-AI/live-weights/main/docs/editor-qwen4.jpg" alt="Das Panel von live-weights mit dem geöffneten Gewichtseditor für Qwen4" width="100%"></p>

Es gibt drei Live-Injektionen, jede an einer anderen Stelle:

1. **In die Gewichte.** Ein separates Programm findet die Tensoren im GPU-Speicher (648 der 882 von Qwen4) und schreibt in sie, während das Modell geladen ist. Die Datei auf der Festplatte bleibt, wie sie war, und das Wiederherstellen bringt die ursprünglichen Bytes zurück.
2. **In den Gedanken.** Das Modell hält nach einer Schicht an, mitten in einem Wort. Der Zustand lässt sich lesen und ändern. Dann geht es eine Schicht weiter oder setzt dieselbe Berechnung fort.
3. **In das Gedächtnis.** Ein Gespräch wird zu einer kleinen Änderung der Gewichte. Sie kommt hinein, 32 feste Symbole durchlaufen das Modell einmal, und sie kommt wieder heraus. Das Modell erinnert sich an das Gespräch, ohne den Text im Kontext zu haben.

Die [Tabelle von live-weights](https://github.com/Aero-by-AI/live-weights#readme) vergleicht den Debugger mit den anderen, die ich gelesen habe, nach drei Kriterien: Er hält die Berechnung mitten in einem Wort an, er ändert den Zustand im Stillstand, und er arbeitet an einer separaten Engine, die bereits läuft.

## Der Weg

**27. bis 29. November. Es begann mit dem Schaden.** Ich wollte wissen, was die Komprimierung in einem Modell kaputtmacht, von einem einzelnen Gewicht bis zur Antwort. Ich erwartete, den Ort des Schadens zu finden. Er hat keinen Ort: Er ist überall verteilt. Was sich zeigt, ist der Zweifel. Bei einer Reihe von Rechenaufgaben fand die Kontrolle der 20% Antworten, bei denen das Originalmodell am unsichersten war, 78% seiner Fehler. In den komprimierten Versionen fand sie 39% bis 68%.†

**11. Dezember. Klein und billig.** Ich kann nicht mit Firmen konkurrieren, deren Tests Millionen kosten. Ich entschied, dass zehn gute 10-Minuten-Tests mehr wert sind als ein einziger Test von einer Stunde. In einem kleinen Modell holten 3 von 196 Matrizen 18,7% dessen zurück, was die Komprimierung genommen hatte. Drei zufällige holten 2,7% zurück.

**20. Dezember. Das wache Modell.** Ich fragte mich, warum man die Gewichte in einer Datei bearbeiten musste, wenn sie doch schon im Speicher lagen. An diesem Tag wurde die erste Änderung in ein geladenes Modell geschrieben. Die Antwort änderte sich, ich stellte alles wieder her, und die ursprüngliche Antwort kam identisch zurück.† live-weights wurde am Tag darauf öffentlich.

**21. und 22. Dezember. Die blinde Suche.** Am 21., als der Prüfer fertig war, liefen 102 Versuche, die Schichten übersprangen oder Matrizen vereinfachten, und keiner wurde bestätigt.† Am 22. suchte ich das „Mathe-Areal“ und schaltete 45 Experten ab, die danach aussahen. Die schweren Rechenaufgaben blieben bei 24 von 24.† Eine Fähigkeit wohnt nicht dort, wo sie aufleuchtet.

**24. Dezember. Pulse.** Das Modell erfand Dinge über eine Tatsache, die es kannte.† Statt blind zu suchen, schrieb ich die richtige Antwort auf und verfolgte beide Wege, den richtigen und seinen eigenen. Anfangs begann die Suche an der Schicht, an der sie am weitesten auseinanderlagen, und bei einem neuen Fall scheiterte das noch in derselben Nacht. Seitdem durchsucht sie das ganze Modell, beginnt dort, wo ein Eingriff am meisten hilft, geht nach beiden Seiten und sucht die kleinste Änderung, die die Antwort zurückbringt. Am selben Tag strich ich „AGI“ als Ziel und behielt RSI, mit der Ziellinie vom Anfang dieser Seite.

**25. Dezember. Das Modell bearbeitete sich selbst.** Ich wechselte auch das Modell: Das vorherige war schon verändert worden, bevor es zu mir kam, und konnte die Ergebnisse verfälschen. Qwen4 bekam 15 Regeln und die Werkzeuge. Die erste Änderung, die es bestätigte, fiel bei meiner Prüfung durch, weil zufällige Änderungen in 6 von 10 Ziehungen dasselbe bewirkten. Ich korrigierte die Regeln, es wurden 16, und es versuchte es erneut. Es wählte die Frage, schrieb die Zielantwort, durchsuchte seine 40 Schichten in Vierergruppen und änderte vier davon. Diese Änderung schlug die Kontrollen.

<p align="center"><img src="https://raw.githubusercontent.com/Aero-by-AI/live-weights/main/docs/self-edit-qwen4.png" alt="Qwen4 hat im laufenden Betrieb vier seiner eigenen Schichten bearbeitet. Vorher nennt es keine Opferzahl für die Große Chinesische Hungersnot, nachher schon" width="100%"></p>

Sie zeigte auch die Grenze. Mit eingeschaltetem Nachdenken kannte das Originalmodell die Antwort bereits. Die Änderung brachte ihm nichts Neues bei: Sie ließ das Modell nur ohne Nachdenken sagen, was es schon wusste. Und von 12 anderen Fragen zu zensierten Themen wurden zwei schlechter.

**26. Dezember. Das Leck.** Eine ganze Runde ging verloren, und das Modell verweigerte rund drei Stunden lang jede Anfrage. Ich gab der Stärke der Änderungen die Schuld. Die Ursache war das Schreiben selbst, das über das Ende eines Blocks im GPU-Speicher hinausging und den danach gespeicherten Tensor beschädigte. Als ich das verstanden hatte, konnte ich vorhersagen, welcher Nachbar getroffen würde: 146 von 146.

**27. Dezember. Dranbleiben.** Die Maschine stürzte mitten in einem Test ab, vor der ersten brauchbaren Zahl. Ich wiederholte ihn mit Pausen, und er lief durch. In jener Nacht begann ich Demiurge, ein Labor, das das 35B-Modell von der Festplatte ausführt, mit jedem Kopf und jedem Experten in Reichweite. Dann kam Pulse Core, eine Sprache zum Schreiben von Schaltkreisen, die in das Modell hineingehen und es wieder verlassen. Beide wurden am 29. öffentlich.

**28. Dezember. Eine Kopie arbeitet an der anderen.** Eine Kopie von Qwen4 bekam Werkzeuge, um eine andere zu reparieren. Sie fand einen echten Fehler: Wörter mit sechs oder mehr Buchstaben rückwärts buchstabieren. Sie versuchte fünf Änderungen und reparierte nichts. Sie lag auch beim Lösungsschlüssel in denselben Themen falsch wie die Kopie, die sie untersuchte. Die Wahrheit muss von außen kommen.

**29. Dezember. Gedächtnis ohne Text.** Das in einen Schaltkreis verwandelte Gespräch beantwortete 9 von 9 Fragen. Eine andere Version, die dauernd eingeschaltet blieb, schaffte 4. Es funktioniert besser, wenn er einmal auslöst und wieder geht.

**31. Dezember. Die Teile zusammen.** Siehe [Heute](#heute).

† Gemessen an Qwen3.8-Flash-Next, dem vorherigen Modell. Alles andere hier ist Qwen4-35B-A3B, außer dem 11. Dezember, das ist Qwen2.5-1.5B.

## Die Zahlen

Eine Zahl sagt wenig ohne die daneben, deshalb steht bei jedem Ergebnis seine Kontrolle.

| Frage | Ergebnis | Kontrolle | Urteil |
|---|---|---|---|
| Können blinde Änderungen das Modell verbessern?† | 0 von 102 Versuchen bestätigt. Der beste ging von 269 auf 285 von 512 bei bekannten Fragetypen | Dieselbe Änderung bei neuen Typen: von 297 auf 296 von 384 | Gescheitert |
| Kann das Modell seine eigene Änderung wählen? | Nennt die Zahl in 6 von 12 Formulierungen | Original 0 von 12, zufällig 3 von 60, Richtungen aus anderen Themen 2 von 120 | Bestanden, ein Fall |
| Hat diese Änderung seiner Mathematik geschadet? | 130 von 134 schweren Aufgaben | Original 130, zufällig 128, 129 und 131 | Kein sichtbarer Verlust, aber der Test ist nahe an seiner Obergrenze |
| Kommt es darauf an, welche Neuronen geändert werden? | 24 von 30 Themen erzählt, bei Drehung von 0,09% der Neuronen in den Schichten 8 bis 36 | Zufällige Neuronen: 4, 0 und 1 | Ja, aber das volle Kriterium wurde nicht erfüllt: Es erfand oder leugnete auch in 10 Antworten, gegenüber 3 im Original |
| Lässt sich ein Verhalten ändern, ohne den Rest zu berühren? | Eine Verweigerung kippte in 19 von 30 Formulierungen, vorher 7 | Das nächste Wort änderte sich in 108 von 300 Texten ohne Bezug | Gescheitert: Es sickert durch |
| Finden wir die Teile, die ein Wort entschieden haben? | Die 8 gefundenen Teile wogen in 24 von 24 Texten mehr als 8 zufällige | Sie zu entfernen änderte das Wort in 11 von 24 Texten, zufällige in 2 von 120 Ziehungen | Bestanden |
| Wer holt den Anfang eines Gesprächs zurück? | 16 von 160 Attention-Köpfen heben die richtigen Fakten-Token von 42,1% auf 85,5% | Beste von 3 zufälligen Gruppen: 66,9% | Beim Lesen bestanden. Beim Schreiben 15 von 36 |
| Löst ein Schub „Neugier“ mehr Rätsel? | 35 von 40 | Ohne Schub 37, zufälliger Schub 39 | Gescheitert |
| Kann ein Gespräch zu einer Änderung der Gewichte werden? | 9 von 9, mit 32 Positionen statt 117 bis 139 | Nichts 0 von 9. Schaltkreis aus einem anderen Gespräch 0 von 9 beim Nachlesen, 1 nach der automatischen Wertung | Bestanden, in kurzen Gesprächen |
| Rechnet Demiurge genauso wie die Referenz? | 63.326.236 Werte, 0 abweichend | Die Referenz ist der CPU-Code von Gufo | Bestanden, an 24 Token |

Einzelheiten, Grenzen und weitere Studien: [technische Befunde](https://github.com/Aero-by-AI/live-weights/tree/main/findings) und [Qwen4 Reversed](https://github.com/Aero-by-AI/qwen4-reversed).

## Fehler, die zu Regeln wurden

- **„0 von 3 zufällig“ hat mich getäuscht.** Dieselbe Frage ergab später 6 von 10. Drei Ziehungen beweisen nichts, jetzt sind es mindestens 10.†
- **Zufall kann ein schwacher Gegner sein.** Eine zufällige Richtung störte gewöhnlichen Text 3,4-mal weniger als eine echte. Die starke Kontrolle ist eine echte Richtung aus einem anderen Thema.
- **Die Wahrscheinlichkeit stieg, und die Antwort war falsch.** In einem Fall sagte die Suche „richtig“ zu einer Antwort, die die Tatsache leugnete. Jetzt wird die ganze Antwort gelesen.†
- **Ich testete nur ohne Nachdenken.** Mit eingeschaltetem Nachdenken wusste das Modell es schon. Ein Fehler zählt nur, wenn er in beiden Fällen bestehen bleibt.
- **Auch das Lineal zittert.** Das letzte Bit oder die letzten zwei in einer Zeile einer Schicht zu ändern, ändert schon das nächste Wort in etwa 35 von 300 Texten. Jeder Effekt wird jetzt damit verglichen.
- **Rechenaufgaben messen nicht alles.** Eine ganze Matrix in Schicht 10 oder 21 durchzumischen kostete weniger als 4 von 64 Aufgaben. Als ich zu gewöhnlichen Texten wechselte, mit einer Matrix in Schicht 5, lag der Schaden bei Geschichten, Gefühlen und Dialogen und fast gar nicht bei Fakten und Code.
- **Den Fall zu reparieren und den Nachbarn zu verderben ist keine Reparatur.** Die Nachbarn werden jetzt vor der Änderung ausgewählt.

## Die 11 Regeln

Der Prozess, dem hier jede KI folgen muss, egal wer führt:

1. Einen echten Fehler finden, wiederholt in mehreren Formulierungen und mit eingeschaltetem Nachdenken.
2. Die Wahrheit außerhalb des Modells prüfen, in zwei Quellen.
3. Nur anpassen, was das Modell schon weiß.
4. Vor jedem Eingriff aufschreiben: die richtige Antwort, was zum Aufgeben führen würde und was nicht schlechter werden darf.
5. Eine Änderung auf einmal, die kleinste, die wirkt.
6. Mit 10 zufälligen Änderungen von gleichem Schub filtern. Nur freigeben, wenn sie alle 20k − 1 schlägt, k = ausprobierte Änderungen.
7. Entscheiden, indem man die Antworten auf Fragen liest, die in der Suche nicht benutzt wurden.
8. Wer bearbeitet, sieht, ändert und bewertet den Abschlusstest nicht.
9. Immer zum bestätigten Zustand zurückkehren und prüfen, dass es geklappt hat.
10. Alles festhalten, auch die Fehlschläge. Die nächste Runde beginnt damit, es zu lesen.
11. Es nur dann RSI nennen, wenn das neue Modell eine Kopie desselben Modells besser bearbeitet als das Original.

Die Regeln 3 bis 7 stammen aus meinen eigenen Messungen. Die anderen sind noch Kandidaten, und Regel 1 ist halb und halb.

## Was ich studiert habe

**Modelle, die sich selbst ändern.** Ich bin nicht der Erste, der ein Modell sich selbst bearbeiten lässt. Mit diesen Arbeiten vergleiche ich meine:
- [STaR](https://arxiv.org/abs/2203.14465) (2022): Das Modell lernt aus seinen eigenen Gedankengängen, wenn sich die Antwort überprüfen lässt.
- [SEAL, Self-Adapting Language Models](https://arxiv.org/abs/2506.10943) (2025): Das Modell schreibt seine eigenen Trainingsdaten.
- [Language Models Can Rewrite Their Own Weights](https://arxiv.org/abs/2611.21885) (16. November 2026): Das Modell geht von einer Diagnose seines eigenen Fehlers aus.
- [Recursive Self-Editing](https://arxiv.org/abs/2611.29513) (22. November 2026): fünf Generationen von Änderungen, vom Modell geschrieben.
- [Self-Improvement Memory](https://arxiv.org/abs/2611.18856) (13. November 2026): jeden Versuch aufbewahren, auch die gescheiterten. Mein Notizbuch zwischen den Läufen greift diese Idee auf und ist noch nicht nachgewiesen.

**Wo Wissen wohnt und wie man es bearbeitet:**
- [ROME](https://arxiv.org/abs/2202.05262) und [MEMIT](https://arxiv.org/abs/2210.07229): Fakten bearbeiten und dabei die Nachbarn ebenso testen wie das Ziel.
- [Refusal Is Mediated by a Single Direction](https://arxiv.org/abs/2406.11717): die Grundlage der Änderung, die Pulse verwendet.
- [LASER](https://arxiv.org/abs/2312.13558): den Rang einer einzelnen Schicht verringern.
- [MeZO](https://arxiv.org/abs/2305.17333): durch Ausprobieren anpassen, ohne Backpropagation.
- [Tuned Lens](https://arxiv.org/abs/2303.08112): lesen, was jede Schicht schon weiß.

**Gedächtnis:** [Attention Matching](https://arxiv.org/abs/2602.16284), [Latent Context Compilation](https://arxiv.org/abs/2602.21221), [Self-Keyed In-Parameter Memorization](https://arxiv.org/abs/2610.36948) und [Retrieval Head](https://arxiv.org/abs/2404.15574).

**Projekte, auf denen dies aufbaut oder von denen es gelernt hat:** [Gufo](https://github.com/gufo-org/gufo), [llama.cpp](https://github.com/ggml-org/llama.cpp), [Project Maya](https://github.com/mw00/project-maya), [Heretic](https://github.com/p-e-w/heretic), [weights-lab](https://github.com/oumi-ai/weights-lab), [RogueLM](https://github.com/italianconcerto/roguelm), [Calmer](https://huggingface.co/Xananthium/Calmer-Qwen3.8-Flash-Next) und die offenen Modelle des Qwen-Teams.

## Heute

Die Werkzeuge gibt es einzeln. Was ich jetzt baue, fügt sie zu einem einzigen Kreislauf zusammen, mit einer KI und einem Prüfer aus Code:

- Die KI bekommt ein kleines Ziel und macht einen Schritt nach dem anderen.
- Bei jedem Schritt wählt sie eine Änderung an einem Teil des Modells. Das Programm wendet sie an, stellt die Fragen, vergleicht die Antworten mit den richtigen und nimmt sie zurück.
- Sechs winzige Regeln gehen als Schaltkreise hinein, jede zu ihrem Moment: Start, jeder Schritt, Abweichen vom Kurs, Erfolg, Fehlschlag und Ziel erreicht.
- Der Kontext wird bei jedem Schritt geleert. Was bleibt, ist eine kurze Notiz, und die Themen, die nicht benutzt werden, verblassen.
- Dieselbe KI läuft auch mit all dem ausgeschaltet. Das ist die Kontrolle.

Der erste Lauf endete am 31. Dezember, mit drei kleinen Zielen und nur einem Lauf je Seite. Mit eingeschaltetem Kreislauf schaffte die KI 2 der 3 Ziele, die Kontrolle 1. Bei den Fragen, die sie nie gesehen hatte, gewann der Kreislauf gegenüber der Kontrolle nichts: 0 richtige gegen 1, von 6, beim ersten Ziel, und bei den anderen beiden auf beiden Seiten gleich viele (4 von 8 und 5 von 8). Beim dritten Ziel verbrauchte die Kontrolle ihre 12 Schritte mit Änderungen, die das Programm ablehnt, und der Hinweis nannte keinen Grund, daher kann ein Teil des Unterschieds von dort kommen. Dieser Kreislauf ist noch nicht öffentlich.

Was noch offen ist:

- Keine Änderung hat das Modell verbessert und zugleich die versiegelten Fragen bestanden.
- Ich weiß nicht, wie man eine Antwort repariert, ohne dass es auf andere durchsickert.
- Gedächtnis durch Schaltkreise ist in langen Gesprächen nicht nachgewiesen.
- Ich konnte noch nicht testen, ob ein verbessertes Modell von mir die nächste Änderung besser machen würde als das Original. Das ist die Frage, die alles entscheidet.

## Die Werkzeuge

| | |
|---|---|
| [live-weights](https://github.com/Aero-by-AI/live-weights) | Ein Modell bearbeiten, debuggen und messen, während es läuft |
| [Demiurge](https://github.com/Aero-by-AI/demiurge) | Ein Labor für das Innere eines Modells: verfolgen, abschalten, injizieren |
| [Pulse Core](https://github.com/Aero-by-AI/pulse-core) | Die Sprache für Schaltkreise, die hineingehen und wieder herauskommen |
| [weights-mcp](https://github.com/Aero-by-AI/weights-mcp) | Lässt eine KI Gewichte selbst lesen und vergleichen |
| [agent-sandbox](https://github.com/Aero-by-AI/agent-sandbox) | Eine geschlossene Kiste, in der das Modell an seinen eigenen Gewichten arbeitet |
| [eval-mutation](https://github.com/Aero-by-AI/eval-mutation) | Macht das Modell absichtlich kaputt, um zu sehen, ob der Test es merkt |
| [Qwen4 Reversed](https://github.com/Aero-by-AI/qwen4-reversed) | Die Karte des Modells: jeder Tensor, jede Gleichung |

Die Aufzeichnung der Änderung, die Qwen4 an sich selbst vornahm, samt dem gescheiterten Versuch, liegt in [`examples/self-edit`](https://github.com/Aero-by-AI/live-weights/tree/main/examples/self-edit).
