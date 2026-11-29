---
publish: true
created: 2026-11-26
modified: 2026-11-29T23:52:50.910Z
published: 2026-11-29T23:52:50.910Z
tags:
  - Semester/WiSe26_27
  - Philosophy/LogikArgumentation
---

Gegeben, es wurde **mithilfe der Annahme A eine Aussage K abgeleitet** (so dass die Zeilennummer von A in der Annahmenliste von K vorkommt). Dann darf man das Konditional der Form „A → K“ ableiten.
- **Annahmenliste**: die Annahmenliste von K, ohne die Zeilennummer von A.
- **Kenntlichmachung**: „*K*“ – davor: die Nummer der Zeile von A, Komma, die Nummer der Zeile von K.

| Annahmenliste | Zeilennummer | Formel | Verwendete Schlussregel |
| ------------- | ------------ | ------ | ----------------------- |
| 1             | (1)          | P→Q    | A                       |
| 2             | (2)          | ¬Q     | A*                      |
| 1,2           | (3)          | ¬P     | 1,2 MTT                 |
| 1             | (4)          | ¬Q→¬P  | 2,3 K                   |
## [[Notwendige Bedingung vs Bikonditional]]