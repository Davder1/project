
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

<!-- @slide A specifikáció összefoglalása -->

# A specifikáció összefoglalása (1/3)

 - A projekt célja egy nagy kiterjedésű, procedurálisan generált terep valós idejű megjelenítésére alkalmas technikai demonstrátor elkészítése Godot játékmotorban.

 - A világ kisebb egységekre, úgynevezett chunkokra oszlik. Ezek betöltése, frissítése és eltávolítása a kamera pozíciója alapján, dinamikusan történik, így a rendszernek nem szükséges a teljes terepet egyszerre memóriában tartania.

---

<!-- @slide A specifikáció összefoglalása – LOD és összehasonlítás -->

# A specifikáció összefoglalása (2/3)

 - A terep megjelenítéséhez saját részletességkezelő (LOD) rendszer készül, amely a kamera távolságától függően szabályozza az egyes chunkok geometriai részletességét.

 - A projekt egyik fő célja két érdemben eltérő terepgenerálási módszer megvalósítása és összehasonlítása.

**Az értékelés fő szempontjai:**

- Generálási és frissítési idő.
- CPU- és memóriahasználat.
- A létrehozott geometria mérete.
- Vizuális minőség és a szomszédos chunkok közötti folytonosság.

---

<!-- @slide A specifikáció összefoglalása – Feldolgozás -->

# A specifikáció összefoglalása (3/3)

A generálásnak fokozatosan vagy aszinkron módon kell történnie annak érdekében, hogy a kamera mozgása közben a rendszer folyamatosan reagáljon, és a terep betöltése ne okozzon jelentős megakadást.

---

<!-- @slide Fő felhasználói utak és követelmények – A demonstrátor használata -->

# Fő felhasználói utak és követelmények (1/3)

### A demonstrátor használata (1/2)

1. A felhasználó elindítja a demonstrátort, és kiválasztja a vizsgált terepgenerálási módszert.
2. A rendszer létrehozza a kamera környezetében szükséges terepblokkokat (chunkokat).
3. A felhasználó mozgatja a kamerát, miközben a rendszer dinamikusan betölti az új és eltávolítja a szükségtelen blokkokat.
4. A rendszer a kamera távolsága alapján szabályozza az egyes blokkok geometriai részletességét.

---

<!-- @slide Fő felhasználói utak és követelmények – A demonstrátor használata -->

# Fő felhasználói utak és követelmények (2/3)

### A demonstrátor használata (2/2)

5. A felhasználó megfigyelheti a terep megjelenítését, valamint a különböző részletességű blokkok közötti átmeneteket.
6. A rendszer rögzíti a generáláshoz és a megjelenítéshez kapcsolódó teljesítményadatokat.
7. A felhasználó másik generálási módszert választ, majd azonos feltételek mellett megismétli a folyamatot.
8. A két módszer eredményei összehasonlíthatók a generálási idő, a CPU- és memóriahasználat, a geometria mérete és a vizuális minőség alapján.

---

<!-- @slide Fő felhasználói utak és követelmények – Fő követelmények -->

# Fő felhasználói utak és követelmények (3/3)

### Fő követelmények

- Dinamikus, kamera-alapú chunkkezelés.
- Determinisztikus terepgenerálás, azonos beállítások és koordináták esetén reprodukálható eredménnyel.
- Saját LOD-kiválasztási mechanizmus.
- A különböző részletességű szomszédos chunkok közötti folytonosság kezelése.
- Fokozatos vagy aszinkron generálás.
- Reprodukálható, azonos feltételek mellett elvégezhető teljesítménymérések.

---

<!-- @slide Kezdeti technikai javaslat – Technológiai háttér -->

# Kezdeti technikai javaslat (1/4)

### Technológiai háttér

- Godot Engine és GDScript használata.
- A Godot 3D megjelenítési és geometriai eszközei megfelelő alapot biztosítanak a saját tereprendszer kialakításához.
- Ingyenes, nyílt forráskódú motor, beépített teljesítménymérési és hibakeresési lehetőségekkel.
- Magasságtérkép-alapú (heightmap) terepreprezentáció.
- Saját terepgenerálási, chunkkezelési és LOD-rendszer.

---

<!-- @slide Kezdeti technikai javaslat – Terepgenerálás -->

# Kezdeti technikai javaslat (2/4)

### Terepgenerálás

- **Perlin Noise / FBM:** folytonos zajfüggvények kombinálása természetes, több léptékű terepformák előállításához.
- **Voronoi:** térbeli pontok és a hozzájuk tartozó cellák alapján kialakított, eltérő jellegű terepmintázatok előállítása.
- A két módszer összehasonlítása azonos terepreprezentáció és tesztelési feltételek mellett.
- A generálási idő, erőforrásigény és vizuális minőség vizsgálata.

---

<!-- @slide Kezdeti technikai javaslat – Chunkkezelés -->

# Kezdeti technikai javaslat (3/4)

### Chunkkezelés

- A világ azonos méretű, koordináták alapján azonosított chunkokra osztása.
- Dinamikus betöltés és eltávolítás a kamera pozíciója alapján.
- Determinisztikus generálás és összehangolt chunkhatárok.

---

<!-- @slide Kezdeti technikai javaslat – LOD és feldolgozás -->

# Kezdeti technikai javaslat (4/4)

### LOD és feldolgozás

- Saját, kezdetben távolságalapú LOD-kiválasztási mechanizmus.
- A különböző részletességű szomszédos chunkok közötti átmenetek kezelése.
- Fokozatos vagy aszinkron feldolgozás a megakadások csökkentésére.

---

<!-- @slide A 2. félév megvalósítási terve – 1. -->

# A 2. félév megvalósítási terve (1/4)

### 1. Alapok és prototípus

- A Godot projekt és a fejlesztési környezet kialakítása.
- Egy egyszerű, procedurálisan generált terepchunk létrehozása.
- A terep bejárását lehetővé tevő mozgatható kamera megvalósítása.

### 2. Terepgenerálási módszerek

- Perlin Noise / FBM alapú terepgenerálás megvalósítása.
- Voronoi-alapú terepgenerálás megvalósítása.
- Egységes magasságtérkép-alapú kimeneti formátum kialakítása.
- A két módszer elsődleges vizuális és teljesítménybeli vizsgálata.

---

<!-- @slide A 2. félév megvalósítási terve – 2. -->

# A 2. félév megvalósítási terve (2/4)

### 3. Dinamikus chunkkezelés

- A terep koordináták alapján azonosított chunkokra osztása.
- A szükséges chunkok dinamikus betöltése és a feleslegesek eltávolítása.
- A chunkok determinisztikus újragenerálásának biztosítása.
- A szomszédos chunkok határainak összehangolása.

### 4. LOD-rendszer

- Saját részletességválasztási mechanizmus kialakítása.
- A chunkok részletességének szabályozása a kamera távolsága alapján.
- A különböző részletességű szomszédos chunkok közötti átmenetek kezelése.
- A látható rések és a hirtelen részletességváltozások vizsgálata.

---

<!-- @slide A 2. félév megvalósítási terve – 3. -->

# A 2. félév megvalósítási terve (3/4)

### 5. Fokozatos és aszinkron feldolgozás

- A chunkok fokozatos feldolgozásának megvalósítása.
- A háttérszálas generálás lehetőségének vizsgálata.
- A blokkbetöltés és a feldolgozás képkockaidőre gyakorolt hatásának mérése.

---

# A 2. félév megvalósítási terve (4/4)

### 6. Tesztelés és összehasonlítás

- A két generálási módszer tesztelése azonos körülmények között.
- Generálási idő, CPU-használat, memóriahasználat és geometriai méret összehasonlítása.
- A képkockaidő és a vizuális eredmények értékelése.
- A chunkhatárok és a különböző LOD-szintek közötti átmenetek vizsgálata.
- A mérési eredmények dokumentálása.

---

<!-- @slide Nyitott kockázatok és következő lépések – Nyitott kockázatok -->

# Nyitott kockázatok és következő lépések (1/3)

## Nyitott kockázatok (1/2)

- **Chunkhatárok folytonossága:** biztosítani kell, hogy a szomszédos chunkok között ne keletkezzenek látható eltérések vagy rések.
- **LOD-átmenetek:** a különböző geometriai részletességű chunkok találkozásánál illeszkedési problémák jelentkezhetnek.
- **Voronoi-alapú generálás:** a pontok és cellák kezelését úgy kell kialakítani, hogy a chunkhatárokon is folytonos terep jöjjön létre.

---

<!-- @slide Nyitott kockázatok és következő lépések – Nyitott kockázatok -->

# Nyitott kockázatok és következő lépések (2/3)

## Nyitott kockázatok (2/2)

- **Teljesítmény:** a sok aktív chunk és a részletes geometria jelentős számítási és memóriaigényt okozhat.
- **Aszinkron feldolgozás:** a háttérben végzett számítások és a megjelenítés összehangolása külön figyelmet igényel.

---

<!-- @slide Nyitott kockázatok és következő lépések – Következő lépések -->

# Nyitott kockázatok és következő lépések (3/3)

## Következő lépések

1. A Perlin Noise / FBM és a Voronoi-alapú generálás részletesebb megismerése.
2. Egy-egy alapvető terepchunk elkészítése mindkét módszerrel.
3. A chunkkezelés és a determinisztikus generálás megvalósítása.
4. A saját LOD-rendszer és a chunkok közötti átmenetek kialakítása.
5. A teljesítménymérési környezet és a vizsgálati szempontok véglegesítése.
