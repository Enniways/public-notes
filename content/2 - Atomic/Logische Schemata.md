---
publish: true
created: 2026-11-01
modified: 2026-11-29T23:53:25.674Z
published: 2026-11-29T23:53:25.674Z
tags:
  - Semester/WiSe26_27
  - Philosophy/LogikArgumentation
---

> [!important] Definition
> Ersetzt man in einem Ausdruck **einen oder mehrere Ausdrücke durch Schemabuchstaben, so erhält man ein Schema**.  Dabei ist zu beachten, dass man nicht einen und  denselben Schemabuchstaben als Ersatz für verschiedene Ausdrücke verwenden darf.
> Ein *Argumentschema* ist ein Schema, das aus einem **Argument** gebildet wird. 
> Ein *Satzschema* ist ein Schema, das aus einem **Satz** gebildet wird.

Schematabuchstaben werden als Platzhalter für irrelevante Variablen benutzt.

Das ist ein Argumentschema und **kein Argument**
*P1* Jeder Wal kann schwimmen
*P2* a ist ein Wal
**K** Also: a kann schwimmen

## Schematabuchstaben-Konvention
Der Übersichtlichkeit halber verwenden wir bestimmte Konventionen in der Wahl der Schemabuchstaben: 
- Als Platzhalter für Sätze vezotero://select/library/items/KHK8LWJIrwenden wir die **Großbuchstaben „P“, „Q“, „R“, „S“, „T“**, und nur sie. 
- Als Platzhalter für *Namen* verwenden wir die **Kleinbuchstaben „a“, „b“, „c“, „d“, „e“**, und nur sie. Die gleichen Platzhalter wie für Namen verwenden wir für *namensähnliche* Ausdrücke (z.B. „Du“, „der  Typ da“, „die gerade Primzahl“, „der Präsident der USA“, ...)  → kennzeinung für einen bestimmten Gegenstand
- Für sog. *generelle Terme* verwenden wir die **griechischen Buchstaben „φ“, „ψ“, „χ“, „ξ“**, und nur sie.  (Beispiele sind „rund“, „(ein) blaues Buch“, „(ein) großer Topf“, „(ein) schwimmender Wal“, ...) 

Ggf. können wir durch Verwendung numerische Indizes weitere Schemabuchstaben erzeugen, z.B. „P2“  als Platzhalter für einen Sätze, „b291“ als Platzhalter für einen Namen, oder „φ12“ als Platzhalter für einen generellen Term.
## Schlüssigkeit in Schemata
Ein Argumentschema S ist schlüssig, wenn gilt, dass jede Einsetzung des Schema S schlüssig ist. Theoretisch sind nicht sie selbst schlüssig, aber sie werden in einem abgeleiteten Sinne so genannt.
## Einsetzen von Schemata
Man erhält eine *Einsetzung eines Schemas*, indem man **alle Schemabuchstaben** durch **geeignete Ausdrücke** ersetzt, wobei man einen Schemabuchstaben, der mehrfach vorkommt, überall durch denselben Ausdruck ersetzt.
## Schematabildung → [[Auflösungsgrad alternativer Formulierungen]]
- Die Beobachtung, dass das Argument eine Einsetzung vom Schema 1 ist, ist sehr viel informativer, als dass das Argument eine Einsetzung von Schema 4 ist.
- Jedes Argument mit genau zwei  Prämissen ist eine Einsetzung von Schema 4. 
- Nur weniger, und vor allem nur schlüssige Argumente sind Einsetzungen von Schema 1.

→ Auch ein schlüssiges Argument ist unter anderem auch eine Einsetzung von allerlei nicht-schlüssigen Argumentschemata.

*P1* Wenn Willi ein Wal ist, dann kann Willi schwimmen.
*P2* Willi ist ein Wal.
**K** Also: Willi kann schwimmen.

**Schema 1** 
*P1* Wenn a ein Wal ist, dann kann a schwimmen.
*P2* a ist ein Wal.
**K** Also: a kann schwimmen.

**Schema 4**  
*P1* P.
*P2* S. 
**K** Also: T.

> [!important] 
> Wenn wir aus einem schlüssigen Argument  ein Schema bilden, wollen wir zumeist nach Möglichkeit ein schlüssiges Schema bilden.
## [[Formalisierungen]]
## Fall von [[Leere Annahmenliste]]
Eine Zeile einer Ableitung mit leerer Annahmenliste entspricht der Behauptung, dass die Aussage der Zeile **rein aus Gründen der Logik wahr ist**.  

Jede anderen Zeile einer Ableitung entspricht dem Argumentschema, dessen Konklusion die Formel aus der Zeile ist, und dessen Annahmen die Formeln aus den Zeilen sind, die in der Annahmenliste der Zeile genannt sind.  Eine korrekte Ableitung erweist alle entsprechenden Behauptungen als korrekt und alle entsprechenden Argumentschemata als schlüssig.
