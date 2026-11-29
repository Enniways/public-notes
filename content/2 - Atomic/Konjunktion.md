---
publish: true
created: 2026-11-11
modified: 2026-11-29T23:52:53.787Z
published: 2026-11-29T23:52:53.787Z
tags:
  - Semester/WiSe26_27
  - Philosophy/LogikArgumentation
---

**Logischer Junktor „und“ → &**

(1) Ralf saß am Rabenstein und er half sich allein. 
(2) P und Q.
(3) P & Q

Wo das Wort „und“ als satzbildender Satzoperator  (Junktor) verwendet wird, ersetzen wir es bei der Schemabildung durch das Et-Zeichen: „&“. 
- Ein Satzschema der Form „*P & Q*“ nennen wir **Konjunktion**.
- Ebenso nennen wir das natürlich-sprachliche Gegenstück,  also einen Satz der Form „*P und Q*“, eine **Konjunktion**.
- Die beiden in einer Konjunktion verbundenen Sätze bzw. Satzschemata nennen wir die Konjunkte dieser Konjunktion.
## Im [[Satzkalkül]]
### Konjunktor-Einführungsregel
Sei A die Aussage einer Zeile, und sei B die Aussage einer Zeile. Dann darf man die Konjunktion von A und B ableiten.
- Die Annahmenliste ist die **Zusammenlegung der Annahmenlisten der Zeilen von A und B.**
- Die Anwendung der Regel wird am rechten Rand durch ein *„&E“* kenntlich gemacht.
- Davor: die Zeilennummer vom ersten Konjunkt, ein Komma, die Zeilennummer vom zweiten Konjunkt.

| Annahmenliste | Zeilennummer | Formel | Verwendete Schlussregel |
| ------------- | ------------ | ------ | ----------------------- |
| 1             | (1)          | P      | A                       |
| 2             | (2)          | Q      | A                       |
| 1,2           | (3)          | P&Q    | 1,2&E                   |
#### Edgecase: Konjunktion mit sich selbst funktioniert

| Annahmenliste | Zeilennummer | Formel | Verwendete Schlussregel |
| ------------- | ------------ | ------ | ----------------------- |
| 1             | (1)          | P      | A                       |
| 1             | (2)          | P&P    | 1,1&E                   |
### Konjunktor-Beseitigungsregel
Angenommen, eine Zeile enthält als Formel eine Konjunktion. Dann darf man eines der Konjunkte ableiten.
- Die Annahmenliste der Zeile **gleicht der Annahmenliste der Zeile mit der Konjunktion.**
- Die Anwendung der Regel wird am rechten Rand durch ein *„&B“* kenntlich gemacht.
- Vor dem „&B“ steht die Nummer der Zeile mit der Konjunktion

| Annahmenliste | Zeilennummer | Formel | Verwendete Schlussregel |
| ------------- | ------------ | ------ | ----------------------- |
| 1             | (1)          | P→Q    | A                       |
| 1             | (2)          | Q      | 1&B                     |
#### Es können nur Top Level Konjunkte genommen werden

| Annahmenliste | Zeilennummer | Formel    | Verwendete Schlussregel |
| ------------- | ------------ | --------- | ----------------------- |
| 1             | (1)          | (P&Q) & R | A                       |
| 1             | (2)          | P&Q       | 1&B                     |
| 1             | (3)          | Q         | 2&B                     |