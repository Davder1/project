---
project_outline: https://github.com/Davder1/project/blob/main/00-project/01-project-outline.md
---

<!-- @slide Címlap -->

<!-- @set-align center -->

<!-- @space -->

# Valós idejű procedurális terepgenerálás és a részletességi szintek kezelése

**Pernecker Dávid**

Neptun: YSFKEJ

Témavezető: Novák Péter

Projektazonosító: 2026-NP-03

<!-- @space -->

---
# A specifikáció összefoglalása

A projekt célja egy nagy kiterjedésű, procedurálisan generált terep valós idejű megjelenítésére alkalmas demonstrátor elkészítése Godot játékmotorban.

A terep kisebb blokkokra (chunkokra) oszlik, amelyek betöltése, frissítése és eltávolítása a kamera pozíciójához igazodik.

A rendszer saját részletességkezelést (LOD) alkalmaz, amely szabályozza az egyes blokkok geometriai részletességét.

A projekt során legalább két érdemben eltérő terepgenerálási módszert hasonlítok össze, különös tekintettel:
- A generálási és frissítési időre.
- A CPU- és memóriahasználatra.
- A megjelenített geometria méretére.
- A vizuális minőségre és a blokkok közötti folytonosságra.

A generálásnak fokozatosan vagy aszinkron módon kell történnie, hogy a kamera mozgása közben a rendszer folyamatosan reagáljon.

---

# Fő felhasználói utak és követelmények

### 1. Terep felfedezése

1. A felhasználó elindítja a demonstrátort.
2. A rendszer létrehozza a kamera környezetében szükséges terepblokkokat.
3. A felhasználó mozgatja a kamerát, miközben a rendszer betölti az új és eltávolítja a szükségtelen blokkokat.
4. A rendszer a kamera helyzetéhez igazítja a terep részletességét.
5. A felhasználó megfigyelheti a blokkok közötti átmeneteket és a terep megjelenítését.

### 2. Terepgenerálási módszerek összehasonlítása

1. A felhasználó kiválasztja a vizsgált generálási módszert.
2. Beállítja a mérési paramétereket.
3. Elindítja a terepgenerálást és a teljesítménymérést.
4. A mérést a másik módszerrel is megismétli.
5. Összehasonlítja a generálási időt, a memóriahasználatot, a teljesítményt és a vizuális eredményt.

### Fő követelmények

- Dinamikus, kameraalapú blokkkezelés.
- Determinisztikus terepgenerálás.
- Saját LOD-kiválasztási mechanizmus.
- A különböző részletességű blokkok közötti folytonosság biztosítása.
- Fokozatos vagy aszinkron generálás.
- Reprodukálható teljesítménymérések.

---

# Kezdeti technikai javaslat

### Technológiai háttér
- Godot játékmotor, GDScript.
- Magasságtérkép-alapú terepreprezentáció.
- Saját terepgenerálási, chunkkezelési és LOD-rendszer.

### Terepgenerálás
- Perlin Noise / FBM alapú generálás.
- Voronoi-alapú generálás.
- A két módszer összehasonlítása azonos környezetben.

### Chunkkezelés
- Azonos méretű, koordináták alapján azonosított blokkok.
- Dinamikus betöltés és eltávolítás a kamera pozíciója alapján.
- Determinisztikus generálás és illeszkedő blokkhatárok.

### LOD és feldolgozás
- Távolság-alapú részletességválasztás.
- A különböző részletességű blokkok közötti átmenetek kezelése.
- Fokozatos vagy aszinkron blokkfeldolgozás a megakadások csökkentésére.

---

# A 2. félév megvalósítási terve

### 1. Alapok és prototípus
- Godot projekt és fejlesztési környezet kialakítása.
- Egyszerű, procedurálisan generált terepblokk létrehozása.
- Mozgatható kamera megvalósítása.

### 2. Terepgenerálási módszerek
- Perlin Noise / FBM alapú generálás megvalósítása.
- Voronoi-alapú generálás megvalósítása.
- A két módszer egységes kimeneti formátumának kialakítása.

### 3. Dinamikus chunkkezelés
- A terep felosztása koordináták alapján azonosított blokkokra.
- Blokkok dinamikus betöltése és eltávolítása.
- A reprodukálható generálás biztosítása.

### 4. LOD-rendszer
- Saját részletességválasztási mechanizmus kialakítása.
- Különböző részletességű blokkok közötti átmenetek kezelése.
- A látható rések és hirtelen változások vizsgálata.

### 5. Aszinkron feldolgozás
- Fokozatos vagy háttérszálas generálás megvalósítása.
- A blokkbetöltés és a képkockaidő vizsgálata.

### 6. Tesztelés és összehasonlítás
- Azonos körülmények közötti teljesítménymérések.
- Generálási idő, CPU-költség, memóriahasználat és geometriai méret összehasonlítása.
- Vizuális eredmények és a blokkhatárok értékelése.
- Eredmények dokumentálása.

---

# Nyitott kockázatok és következő lépések

## Nyitott kockázatok

- **Chunkhatárok folytonossága:** a különböző generálási módszerek és részletességi szintek találkozásánál illeszkedési problémák jelentkezhetnek.
- **Voronoi-alapú generálás:** a pontok és cellák kezelését úgy kell kialakítani, hogy a szomszédos chunkok határain is folytonos maradjon a terep.
- **Teljesítmény:** a részletes terep és a sok aktív chunk jelentős számítási és memóriaigényt okozhat.
- **Aszinkron feldolgozás:** a háttérben történő generálás és a megjelenítés összehangolása külön figyelmet igényel.

## Következő lépések

1. A két terepgenerálási módszer részletesebb megismerése és véglegesítése.
2. Egy-egy alapvető terepchunk elkészítése mindkét módszerrel.
3. A chunkkezelés és a determinisztikus generálás megvalósítása.
4. A teljesítménymérési szempontok és tesztelési környezet meghatározása.
