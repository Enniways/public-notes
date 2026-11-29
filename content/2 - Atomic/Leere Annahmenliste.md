---
publish: true
created: 2026-11-26
modified: 2026-11-29T23:52:56.916Z
published: 2026-11-29T23:52:56.916Z
tags:
  - Semester/WiSe26_27
  - Philosophy/LogikArgumentation
---

Die Konditionalisierungs-Regel weist eine  Besonderheit auf, die sie von allen vorigen Regeln unterscheidet.
- Bei der Bildung der Annahmenliste der  neu erzeugten Zeile wird ein Eintrag gestrichen.
- Das kann auch zu einer leeren Annahmenliste führen.
- Taucht eine Formel als Aussage in einer Zeile mit leerer Annahmenliste auf, ist sie ohne echte Prämissen beweisbar – sie hat **logische Gültigkeit.**

| Annahmenliste | Zeilennummer | Formel      | Verwendete Schlussregel |
| ------------- | ------------ | ----------- | ----------------------- |
| 1             | (1)          | P           | A                       |
| 1             | (2)          | P v Q       | A                       |
|               | (3)          | P → (P v Q) | 1,2 K                   |
