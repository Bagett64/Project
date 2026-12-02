---
title: "Emergens viselkedés vizsgálata multi-agent szimulációval"
project_outline: "[[00-project/01-project-outline]]"
---

<!-- @slide Címoldal -->
<!-- @slide-theme slate blue slate -->

# Emergens viselkedés vizsgálata multi-agent szimulációval

<!-- @gap 3 -->

<!-- @set-align center -->

Szerző: **Horváth Ákos**  
Neptun: **ED9MVQ**  
Témavezető: **Oláh Gábor**  
Projektazonosító: **2026-OG-05**  

---

<!-- @slide A specifikáció összefoglalása -->
<!-- @slide-theme slate blue slate -->

## A specifikáció összefoglalása

<!-- @set-align left -->
<!-- @set-width 80% -->

* **Cél:** verziókezelt multi-agent szimulációs alkalmazás egyszerű, paraméterezhető szabályokkal működő ágensekkel
* **Emergens jelenségek:** csoportosulások, mozgási minták, globális struktúrák
* **Megfigyelhető és mérhető:** a jelenségek metrikákkal számszerűsíthetők
* **Kiindulási modell:** Boids (madárraj)
* **Összehasonlítás:** Vicsek-modell és ragadozó–préda (Wa-Tor) modell

---

<!-- @slide Fő megkötések -->
<!-- @slide-theme slate blue slate -->

## A specifikáció fő megkötései

<!-- @set-align left -->
<!-- @set-width 80% -->

* A szimulációs logika **elkülönül** a megjelenítéstől
* **Nagyszámú ágens** kezelése
* **Automatizált tesztek** a fontosabb szabályokhoz

---

<!-- @slide Fő felhasználói utak és követelmények -->
<!-- @layout AA/BC/BC/BC -->
<!-- @slide-theme slate blue slate -->

## Fő felhasználói utak és követelmények

***

<!-- @set-align left -->
<!-- @set-scale 90% -->

### Felhasználói utak

1. Modell kiválasztása (Boids / Vicsek / Wa-Tor)
2. Paraméterek beállítása
3. Futtatás: **real-time** vagy **batch**
4. Megfigyelés a megjelenítőben
5. Mérés és összehasonlítás

***

<!-- @set-align left -->
<!-- @set-scale 90% -->

### Követelmények

* Paraméterezhető ágensszabályok
* Választható futtatási mód
* Emergens viselkedés mérőszámai
* Szimuláció és megjelenítés szétválasztása
* Skálázhatóság nagy ágensszámra
* Tesztek a kulcsszabályokra
* Localhoston futtatható

---

<!-- @slide Kezdeti technikai javaslat -->
<!-- @slide-theme slate blue slate -->

## Kezdeti technikai javaslat

<!-- @set-align left -->
<!-- @set-scale 85% -->

<!-- @float left 42% 4 -->

```mermaid
flowchart TD
  A["Java szimulációs motor"] --> B["Interfész"]
  B --> C["TypeScript + PixiJS megjelenítő"]
  A --> D["Batch futtatás és metrikák"]
```

* **Backend:** Java
* **Frontend:** TypeScript + PixiJS, webes felület
* **Tesztek:** egységtesztek a szabályokra
* **Futtatás:** localhost

---

<!-- @slide A 2. félév megvalósítási terve -->
<!-- @slide-theme slate blue slate -->

## A 2. félév megvalósítási terve

<!-- @set-align left -->
<!-- @set-width 80% -->

1. **Alapok:** repóstruktúra, szimulációs mag, Boids szabályok és tesztek
2. **Megjelenítés:** PixiJS frontend, real-time mód
3. **Batch mód és metrikák**
4. **További modellek:** Vicsek, majd ragadozó–préda (Wa-Tor)
5. **Összehasonlítás és finomítás:** teljesítmény, paraméterkísérletek
6. **Lezárás:** dokumentáció, végső tesztek, bemutató

---

<!-- @slide Nyitott kockázatok és következő lépések -->
<!-- @layout AA/BC/BC/BC -->
<!-- @slide-theme slate blue slate -->

## Nyitott kockázatok és következő lépések

***

<!-- @set-align left -->
<!-- @set-scale 90% -->

### Kockázatok

* Teljesítmény nagy ágensszámnál
* Real-time és batch mód közös motorral

***

<!-- @set-align left -->
<!-- @set-scale 90% -->

### Következő lépések

* A specifikáció véglegesítése a témavezetővel
* Repóstruktúra és szimulációs mag kialakítása
* Boids szabályok és az első tesztek
