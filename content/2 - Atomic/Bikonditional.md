---
publish: true
created: 2026-11-11
modified: 2026-11-29T23:52:11.182Z
published: 2026-11-29T23:52:11.182Z
tags:
  - Semester/WiSe26_27
  - Philosophy/LogikArgumentation
---

→ [[Konditional]]
Logischer Junktor „genau dann ... wenn ...“ 

(1) Donald ist genau dann ein Erpel, wenn Donald eine männliche Ente ist. 
(2) P genau dann, wenn Q. 
(3) P ↔ Q

- Wo die Verbindung **„genau dann ... wenn ...“** als satzbildender Satzoperator (Junktor) verwendet wird, ersetzen wir sie bei der Schemabildung durch den *Doppelpfeil: „↔“.* 
- Ein Satzschema der Form „*P ↔ Q*“ nennen wir **Bikonditional**,  und ebenso nennen wir das natürlich-sprachliche Gegenstück, also einen Satz der Form „P genau dann, wenn Q“. 
- Für die beiden in einem *Bikonditional verbundenen Sätze* bzw. Satzschemata haben wir keinen speziellen Ausdruck. Wir können einfach von der **linken** und der **rechten** **Seite** des Bikonditionals reden.
## [[Notwendige Bedingung vs Bikonditional]]
## Im [[Satzkalkül]]
### Bikonditional-Beseitigungsregel
Gegeben sei eine Zeile mit einer Aussage der Form „A↔B“. Dann darf man das Konditional der Form „A → B“ ableiten, oder auch das Konditional der Form „B → A“. 
- **Annahmenliste**: die **Annahmenliste der Zeile des Bikonditionals**.
- **Kenntlichmachung**: „ *↔B*“ – davor: die Nummer der Zeile mit dem Bikonditional.

| Annahmenliste | Zeilennummer | Formel             | Verwendete Schlussregel |
| ------------- | ------------ | ------------------ | ----------------------- |
| 1             | (1)          | (P & R)  ↔ (P v S) | A                       |
| 1             | (2)          | (P & R) → (P v S)  | 1 ↔B                    |

### Bikonditional-Einführungsregel
| Annahmenliste | Zeilennummer | Formel      | Verwendete Schlussregel |
| ------------- | ------------ | ----------- | ----------------------- |
| 1             | (1)          | (P & R) → S | A                       |
| 2             | (2)          | S → (P & R) | A                       |
| 1,2           | (3)          | (P & R) ↔ S | 1,2 ↔E                  |

Gegeben sei eine Zeile mit einem Konditional der Form „A → B“ sowie eine Zeile mit dem gegenläufigen Konditional „B → A“. Dann darf man das Bikonditional „A ↔ B“ ableiten. 
- Annahmenliste: die **Zusammenlegung der Annahmenlisten der Zeilen der Konditionale**.
- Kenntlichmachung: *„↔E“* – davor: die  Nummern der Zeilen mit den Konditionalen, durch ein Komma getrennt.