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
- **Üzenet felépítése:** feladó, cimzet, üzenet azonosító, max ugrásszám, tartalom

---

**Kötelező elemek:**
- *Szimmulácios környezet:* Pálya generálás, robotok, akadályok, céll mező, mozgatható dobozok, kommunikációs csatorna
- *Naplófile:* Megtett út, eltelt idő, jutalamk/büntető pontok, feladat sikeressége

---
 
## Programozásí nyelv opciok

| Opcio | Előny | Hátrány | Mikor jó |
| --- | --- | --- | --- |
|  Python | Gyors fejlesztés, MI eszköztár | Lassabb, ha nagyon sok ágenst vagy nagyon gyors futás kell | tanuló ágensek, kutatás, prototípusok |

---

- **JavaScript/TypeScript:**  Telepítés nélkül futatható, linkel megosztható, szép és interaktív szerkesztő | Az RL eszköztár kicsi, LLM hívásokhoz backand kell | Ha a megjelenítés és az interaktívitás a fő szempont 
- **C# + Unity:**  Profi grafika, beépített RL támogatás | Bonyolult megvalósítás 2D-s megjelenítéshez tulzás | Ha 3D-s megjelenításre lenne szükség vagy fizikára 
- *LLM (Large Language Model, nagy nyelvi modell)
- *RL (Reinforcement Learning, megerősítéses tanulás)

---

## Kezdeti technikai javaslat
- **Szimmuláció mag:** Phyton, PettingZoo szabványra épül - pályagenerálás, Szimuláció futatása, naplózás
- **Megjelenítés:** 
- *Pygame* valós idejű, Pálya konfigurálás
- *Böngésző WebSocket* nem valós idejű, de megosztható
- **Naplózás:** *Összegző fájl* A végén: sikeresség,megtett út, jutalom/büntetés, elküldött/kézbesített/továbbított üzenetek

---

## A 2. félév megvalósítási terve
- **Cél:** Müködőképes prototípus készítése 
- **Kockázat/eldöntendő:** RL vagy LLM 

---
## Nyitott kockázatok és következő lépések