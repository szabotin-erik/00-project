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
 
## Programozásí nyelv opciok
<style scoped>
table {
  font-size: 16px;    
  line-height: 1.2;     
}
th, td {
  padding: 4px 8px;    
}
</style>
| Opcio | Előny | Hátrány | Mikor jó |
| --- | --- | --- | --- |
|  Python | Gyors fejlesztés | Lassabb, ha nagyon sok ágenst vagy nagyon gyors futás kell | tanuló ágensek, kutatás, prototípusok |
| JavaScript/TypeScript | Telepítés nélkül futatható, linkel megosztható, szép és interaktív szerkesztő | Az Rl eszköztár kicsi, LLM hívásokhoz back and kell | Ha a megjelenítés és az interaktívitás a fő szempont |
| C# + Unity | Profi grafika, beépített RL támogatás | Bonyolult megvalósítás 2D-s megjelenítéshez tulzás | Ha 3D-s megjelenításre lenne szükség vagy fizikára |


## Kezdeti technikai javaslat

## A 2. félév megvalósítási terve

## Nyitott kockázatok és következő lépések