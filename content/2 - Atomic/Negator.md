---
publish: true
created: 2026-11-11
modified: 2026-11-29T23:53:34.891Z
published: 2026-11-29T23:53:34.891Z
tags:
  - Semester/WiSe26_27
  - Philosophy/LogikArgumentation
---

**Logischer Junktor „es ist nicht der Fall, dass“ → ¬**
## Bildung
(1) Das Wiesel half Ralf. 
(2) Das Wiesel half Ralf nicht. 
(3) Es ist nicht der Fall, dass das Wiesel Ralf half. 
(4) Es trifft nicht zu, dass das Wiesel Ralf half.

- Das Wort „nicht“ kann verwendet werden, um die Verneinung eines Satzes zu bilden.
- In (2) z.B. dient es dazu, die Verneinung von (1) zu bilden.
- In dieser Verwendung kann das „nicht“ auch durch einen längeren, vorangestellten Ausdruck ersetzt  werden, wie z.B. „Es ist nicht der Fall, dass“ in (3), oder „Es trifft nicht zu, dass“ in (4).
- Diese sind deutlicher in ihrer Funktion als einstelliger Junktor erkennbar.
- Daher werden wir Verneinungen standardmäßig mittels „es ist nicht der Fall, dass“ formulieren.
## Ausdruck
(1) Es ist nicht der Fall, dass das Wiesel Ralf half. 
(2) Es ist nicht der Fall, dass P.
(3) ¬P

## Im [[Satzkalkül]]
### [[Reductio ad absurdum]]
### Doppelter-Negator-Beseitigungs-Regel
Angenommen, eine Zeile enthält als Formel die doppelte Negation der Formel A. Dann darf man A ableiten.
- Die Annahmenliste der Zeile **gleicht der Annahmenliste der Zeile mit der doppelten Negation.**
- Die Anwendung der Regel wird am rechten Rand durch ein *„DNB“* kenntlich gemacht.
- Vor dem „DNB“ steht die Nummer der Zeile mit der doppelten Negation.

| Annahmenliste | Zeilennummer | Formel  | Verwendete Schlussregel |
| ------------- | ------------ | ------- | ----------------------- |
| 1             | (1)          | ¬¬(Q→P) | A                       |
| 1             | (2)          | Q→P     | 1 DNB                   |
### Doppelter-Negator-Einführungs-Regel
Angenommen, eine Zeile enthält die Formel A. Dann darf man die doppelte Negation von A ableiten.
- Die Annahmenliste der Zeile **gleicht der Annahmenliste der Zeile mit der Formel A**.
- Die Anwendung der Regel wird am rechten Rand durch ein „*DNE*“ kenntlich gemacht.
- Vor dem „DNE“ steht die Nummer der Zeile mit der Formel A.

| Annahmenliste | Zeilennummer | Formel  | Verwendete Schlussregel |
| ------------- | ------------ | ------- | ----------------------- |
| 1             | (1)          | P&R     | A                       |
| 1             | (2)          | ¬¬(P&R) | 1 DNE                   |
