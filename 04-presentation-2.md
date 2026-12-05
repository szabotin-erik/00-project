---
project_outline: "[[00-project/01-project-outline]]"
---
# Többrobotos autonóm feladatmegoldás vizsgálata szimulált környezetben

| Szerző: | Szabotin Erik |
| --- | --- |
| Neptun: | V4XBUU |
| Témavezető: | Storcz Tamás |
| Projektazonosító: | 2026-ST-03 |

---

## A specifikáció összefoglalása

**Cél:** Reprodukálható 2D-s szimulációs kőrnyezet kialakitása, amelyben MI ágensek egy vagy többrobotos feladatmegoldása, kommunikácioja vizsgálható. 
**Folyamat:** Többrobotos *kollaboratív* feladatmegoldás - a robotoknak dobozokat kell a cél mezőbe jutattniuk (húzás, tolás) össze dolgozva az akadályok kikerülésével emberi beavatkozás nélkül.

 ---

**Kommunikáció modellje:**
- A robotok hatokörön belül *minden* robotnak elküldik az üzenetet
- A kapott üzenetre csak az a robot reagál amelyiknek szól (címzett)
- Ha a címzett hatokörön kívűl van üzenet *továbbítása*
- Az üzenetek és a csatorna naplózótt

---

**Kötelező elemek:**
- *Szimmulácios környezet:* Pálya generálás, robotok, akadályok, céll mező, mozgatható dobozok, kommunikációs csatorna
- *Naplófile:* Megtett út, eltelt idő, jutalamk/büntető pontok, feladat sikeressége

---
 
## Fő felhasználói utak és követelmények

## Kezdeti technikai javaslat

## A 2. félév megvalósítási terve

## Nyitott kockázatok és következő lépések