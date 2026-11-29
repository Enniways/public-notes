---
publish: true
created: 2026-11-11
modified: 2026-11-29T23:52:14.760Z
published: 2026-11-29T23:52:14.760Z
tags:
  - Semester/WiSe26_27
  - Philosophy/LogikArgumentation
---

**Logischer Junktor „oder“ → V**
## Einschließendes Oder (beides kann wahr sein)
Wir beschäftigen uns vorrangig mit dem einschließenden  „oder“, und interpretieren Verwendungen von „oder“ generell einschließend, solange eine wohlwollende Interpretation einer gegebenen Argumentation uns **nicht zu einer ausschließenden Lesart nötigt**.

(1) Hamburg liegt an der Elbe oder  Paris liegt am Nil. 
(2) P oder Q. 
(3) P ∨ Q.

- Wo das Wort „oder“ im einschließenden Sinne als  satzbildender Satzoperator (Junktor) verwendet wird, ersetzen wir es bei der Schemabildung durch den Haken: *„∨“* (gelesen auch „*vel*“).
- Ein Satzschema der Form *„P ∨ Q*“ nennen wir **Disjunktion**.
- Ebenso nennen wir das natürlich-sprachliche Gegenstück,  also einen Satz der Form „*P oder Q*“, eine **Disjunktion**.
- Die beiden in einer *Disjunktion verbundenen Sätze bzw. Satzschemata* nennen wir die **Disjunkte dieser Disjunktion**.

## Im [[Satzkalkül]]
### Disjunktor-Einführungs-Regel
Sei A die Aussage einer Zeile. Dann darf man die Disjunktion von A mit einem beliebigen weiteren Disjunkt ableiten.
- Die Annahmenliste der Zeile **gleicht der Annahmenliste der Zeile mit A**.
- Die Anwendung der Regel wird am rechten Rand durch ein *„∨E“* kenntlich gemacht.
- Vor dem „∨E“ steht die Nummer der Zeile mit A.

| Annahmenliste | Zeilennummer | Formel    | Verwendete Schlussregel |
| ------------- | ------------ | --------- | ----------------------- |
| 1             | (1)          | P&Q       | A                       |
| 1             | (2)          | (P&Q) v S | 1 VE                    |
### Disjunktor-Beseitigungs-Regel
Angenommen, eine Zeile enthält eine Disjunktion, und eine weitere Zeile enthält die Negation eines ihrer Disjunkte. Dann darf man das andere Disjunkt ableiten.
- Annahmenliste: die **Zusammenlegung der Annahmenlisten der beiden Zeilen.**
- Die Anwendung der Regel wird am rechten Rand durch ein *„∨B“* kenntlich gemacht.
- Davor: die Zeilennummer der Disjunktion, Komma, die Zeilennummer des negierten Disjunkts.

| Annahmenliste | Zeilennummer | Formel      | Verwendete Schlussregel |
| ------------- | ------------ | ----------- | ----------------------- |
| 1             | (1)          | P v (Q & R) | A                       |
| 2             | (2)          | ¬P          | A                       |
| 1,2           | (3)          | Q & R       | 1, 2 VB                 |
### Zweite Disjunktor-Beseitigungsregel
Gegeben sei: 
- (i) eine Zeile mit einer Disjunktion der Form „*D1 ∨ D2*“, 
- (ii) eine Zeile mit einem Konditional der Form „*D1 → K*“, und 
- (iii) eine Zeile mit einem Konditional der Form „*D2 → K*“. 
Dann dürfen wir K ableiten.
- **Annahmenliste**: die **Zusammenlegung der Annahmenlisten** der drei gegebenen Zeilen.
- **Kenntlichmachung**: *„∨B\*“* – davor, durch  Kommata getrennt: die Nummern der Zeilen der Disjunktion, und der Konditionale.

*P1* P ∨ Q 
*P2* P → R 
*P3* Q → R 
*K Also*: R

| Annahmenliste | Zeilennummer | Formel            | Verwendete Schlussregel |
| ------------- | ------------ | ----------------- | ----------------------- |
| 1             | (1)          | (P & Q) ∨ (P & R) | A                       |
| 2             | (2)          | P & Q             | A*                      |
| 2             | (3)          | P                 | 2&B                     |
|               | (4)          | (P & Q) → P       | 2, 3K                   |
| 5             | (5)          | P & R             | A*                      |
| 5             | (6)          | P                 | 5&B                     |
| 1             | (7)          | (P & R) → P       | 5,6K                    |
| 1             | (8)          | P                 | 1,4,7vB*                |