# Kamerás kirakósegéd hiányzó puzzle-darabok kereséséhez

- Szerző: Farkas Tibor 
- Neptun: DOHOLH
- Témavezető: Sári Dávid
- Projektazonosító: 2026-SD-04

---

## A specifikáció összefoglalása

A projekt célja egy reszponzív webalkalmazás fejlesztése, amely fényképek alapján segít megtalálni egy részben összeállított kirakó egyetlen hiányzó belső darabját.

A rendszer lehetővé teszi projektek létrehozását és mentését, képek feltöltését, a puzzle-darabok felismerését, valamint a hiányzó hely kijelölését. A keresés során geometriai és képi jellemzők alapján rangsorolja a lehetséges darabokat és azok elforgatásait.

Az első változat 24–100 darabos, síkbeli kirakókra összpontosít. A végső darab kiválasztása és behelyezésének jóváhagyása minden esetben a felhasználó feladata.

## Fő felhasználói utak és követelmények

A rendszer három fő felhasználói folyamatra épül:

1. **Projekt létrehozása:** A felhasználó létrehoz vagy megnyit egy projektet, majd képeket készít vagy tölt fel a puzzle-darabokról. A rendszer elmenti a képeket és a projekt adatait.
2. **Darabok és hiányzó hely felismerése:** A rendszer megpróbálja elkülöníteni a darabokat a háttértől, meghatározza a kontúrjaikat, és lehetőséget biztosít azok kézi javítására.
3. **Megfelelő darab keresése:** A rendszer geometriai és képi illeszkedés alapján rangsorolja a jelölteket, megjeleníti a pontszámokat és a vizuális összehasonlítást. A felhasználó jóváhagyhatja vagy visszavonhatja a behelyezést.

A legfontosabb funkcionális követelmények a képfeltöltés, a szegmentálás, a kontúrszerkesztés, a geometriai kalibráció, a találatok rangsorolása és a projektállapot mentése.

## Kezdeti technikai javaslat
- Backend és frontendből állna

### Miért a backend végzi a képfeldolgozás nagy részét?
Szerintem a fő részét azért érdemes a backendben megvalósítani mert, azek a műveletek mint például a darabok szegmentálása, a kontúrok részletes elemzése, a geometriai illesztés és a jelöltek rangsorolása összetettebb számításokat igényelnek. Könnyebb egységesen kezelni ezeket a folyamatokat, használni a képfeldolgozó könyvtárakat, valamint elkülöníteni a feldolgozási logikát a felhasználói felülettől. Emellett a számítások nem függenek közvetlenül a felhasználó telefonjának vagy böngészőjének teljesítményétől.

Ez azonban nem jelenti azt, hogy minden képfeldolgozást a szerveren kell elvégezni. Az egyszerűbb műveletek, például a kép előnézete, alapvető szűrése vagy egy kezdeti kontúr felismerése a frontendben is megvalósítható. A frontend elsődleges feladata viszont a képek bevitele, a felismert kontúrok és találatok megjelenítése, valamint a felhasználói javítások kezelése lenne. Így a számításigényes és a rangsorolást meghatározó logika a backendben marad, míg a frontend a kényelmes és interaktív használatot biztosítja.

### Frontend React és TypeScript
Fő feladatai:
- Képek készítése és feltöltése mobiltelefonról.
- Projektek létrehozása és megnyitása.
- Eredeti képek és feldolgozott eredmények megjelenítése.
- A felismert kontúrok rárajzolása az eredeti képre.
- Kontúrpontok kézi módosítása, hozzáadása és törlése.
- A találatok és pontszámok megjelenítése.
- A behelyezések jóváhagyása és visszavonása.

A kontúrok szerkesztésénél a backend által visszaküldött koordinátákat a frontend az eredeti képre rajzolja. A felhasználó által végzett módosítások után a módosított koordináták visszakerülnek a backendhez.

Az Axios HTTP-kliensként szolgálna a React és az Axum backend közötti kommunikációhoz.

### Backend Rust és Axum
A backend Rust nyelven, az Axum keretrendszer segítségével valósulna meg.

Az Axum egy Tokio alapú HTTP routing és request handling keretrendszer. A Tower ecosystemjére épít, ezért annak szolgáltatás és middleware megoldásait is használni lehet.

Az Axum fő feladata a frontend és a szerver közötti kommunikáció biztosítása lenne. Például:
- Képfájlok fogadása multipart formátumban.
- Projektadatok fogadása és visszaküldése JSON formátumban.
- A képfeldolgozás elindítása.
- A felismert kontúrok és azok koordinátáinak visszaküldése.
- A keresési eredmények és a darabok elforgatási adatai JSON formátumban történő továbbítása.
- A projektek és a jóváhagyott behelyezések állapotának kezelése.

Például egy kontúr a következő JSON struktúrában küldhető vissza a böngészőnek:

```
{
  "piece_id": 1,
  "contour": [
    [120, 80],
    [130, 75],
    [145, 90],
    [150, 110]
  ]
}
```

A frontend ezt az eredeti képre rajzolhatja, majd szerkeszthetővé teheti.

### Képfeldolgozás OpenCV Rust környezetben
A képfeldolgozáshoz az OpenCV könyvtár Rust bindingját használnám.

Az OpenCV eredetileg C++ nyelven készült, a Rust `opencv` crate pedig hozzáférést biztosít a könyvtár funkcióihoz. A binding lehetővé teszi, hogy Rust kódból használjam az OpenCV C++ implementációját.

A Rust használatának egyik előnye a Cargo csomagkezelő és build rendszer, amely kényelmesebbé teszi a függőségek kezelését. Ugyanakkor fontos, hogy az OpenCV natív könyvtárát továbbra is telepíteni vagy buildelni kell, és a Rust bindingnak kapcsolódnia kell ehhez. A Rust tehát nem szünteti meg az OpenCV C++ függőségét, de a projekt többi részét egységes Rust környezetben lehet fejleszteni.

A Python szintén lehetséges alternatíva lenne. A Python OpenCV modulja, a `cv2`, nagyrészt natív C++ kódot hív meg, ezért maga a képfeldolgozás nem feltétlenül lassú. A Rust mellett elsősorban az egységes backend-technológia, a típusbiztonság és a Cargo által biztosított fejlesztési környezet miatt döntenék.

## A képfeldolgozás tervezett folyamata
**1. Kép előfeldolgozása**
A feldolgozás első lépéseként a képet megfelelő formátumra alakítanám, majd zajszűrést alkalmaznék.
- Median filter: zajok csökkentésére.
- Szürkeárnyalatos átalakítás: a fényerő alapján történő feldolgozás megkönnyítésére.
- Otsu féle thresholding: automatikus küszöbérték meghatározására és a kép előtérre, illetve háttérre bontására.
Az Otsu módszer a kép intenzitáseloszlása alapján választ küszöbértéket, amely segítségével bináris maszk hozható létre. Ez a method akkor failelhet elméletben ha mintás vagy egyenetlen megvilágítású a háttér, illetve hasonló fényerősségű darabok és háttér esetén hibás szegmentálást eredményezhet. Ezért érdemes lehet adaptív thresholdingot vagy színalapú szegmentálást is megvizsgálni alternatívaként

**2. Puzzle-darabok szegmentálása**
A binarizált képen a háttér és az előtér elkülönül. Ezután a connected components algoritmussal megkereshetők az egymással összefüggő képpontcsoportok.
Ha a darabok nem érnek össze, az egyes komponensek külön darabként azonosíthatók. Ha több darab összeér, akkor azt vagy ellehet "dobni"/nem megjeleníteni a felhasználónak a végén a rangsorolt piecek között. Egyszerű komponenskereséssel már nem feltétlenül választhatók szét.

Ilyen esetekre további módszerek vizsgálhatók:
- **Morfológiai műveletek:** Erosion, dilation, opening és closing. Ezekkel eltávolíthatók kisebb zajok, illetve javíthatók a maszkok megszakításai.
- **Watershed algoritmus:** Távolságtranszformáció segítségével elkülöníthetők az összeérő objektumok.
- **Neurális hálók (Kétlem hogy megvalósítom csak egy opció):** Mask R-CNN vagy YOLO-alapú szegmentálás is alkalmazható, ha a klasszikus módszerek nem biztosítanak megfelelő eredményt.

**3. Kontúrok kinyerése**
A szegmentálás után az OpenCV `findContours()` függvényével kinyerhetők a darabok külső kontúrjai.

A kontúrt nem rendezetlen pontok halmazaként, hanem egymást követő pontokból álló zárt görbeként kell kezelni. A pontok sorrendjének megőrzése azért fontos, mert így a rendszer képes az egymást követő kontúrszakaszokat külön oldalakként vizsgálni.

A darabokat négyzet alakú képkivágásban is el lehet helyezni. A négyzet méretét úgy kell meghatározni, hogy a darab bármely vizsgált elforgatás esetén teljes egészében a képen belül maradjon.

**4. A darab tájolásának és sarkainak meghatározása**
A geometriai összehasonlításhoz szükség van a darab fő tájolásának és a négy oldalának meghatározására.

A lehetséges módszerek:
- **Canny edge detection**
- **Hough Transform**
- **Harris Corner Detector**
- **PCA (Principal Component Analysis)** 
- **Minimum Area Rectangle (**`minAreaRect`**):
- **Convex Hull**

A különböző módszerek eredményeit össze kell hasonlítani. A négy sarok meghatározása kritikus lépés, mivel a későbbi oldalfelosztás és geometriai illesztés pontossága is függ tőle.

**5. A négy oldal elkülönítése**
A sarkok meghatározása után a zárt kontúr négy összefüggő görbeszakaszra osztható. Minden szakasz két szomszédos sarok között helyezkedik el, és a puzzle-darab egy oldalát reprezentálja.

Kezdeti megoldásként minden kontúrpontot ahhoz a sarokpárok által meghatározott egyeneshez lehet rendelni, amelytől a legkisebb távolságra van. Ez azonban hibás besorolást eredményezhet, ha egy oldal jelentősen kiáll vagy befelé ível.

A besorolás javítására maximális távolság threshold és a szomszédos, már besorolt kontúrpontok alapján történő kiegészítés alkalmazható.

Az oldalak görbületét is vizsgálni kell. A két sarok közötti egyeneshez képest mérhető, hogy az oldal kifelé vagy befelé ível e. Ez fontos az illesztésnél, mert egy kifelé ívelő részt egy megfelelően befelé ívelő oldalnak kell kiegészítenie.

### Perspektíva és méretarány korrekció
A különböző fényképek eltérő kameranézetből, távolságból és szögből készülhetnek. Emiatt ugyanaz a puzzle darab a különböző képeken eltérő méretűnek és alakúnak tűnhet.

Ennek kezelésére a képeket közös geometriai rendszerbe kell transzformálni.

**Perspektívakorrekció, Homográfia**
Amennyiben a fényképezés során a puzzle síkja nem párhuzamos a kamera képsíkjával, perspektivikus torzulás keletkezik. A homográfia segítségével a síkban elhelyezkedő pontok koordinátái korrigálhatók.

Ehhez legalább négy megfelelően meghatározott, nem egy egyenesre eső referencia-pont szükséges. A referencia lehet például egy ismert méretű jelölő, amely a puzzle darabokkal azonos síkban helyezkedik el.

Az OpenCV `getPerspectiveTransform()` vagy `findHomography()` függvényével kiszámítható a transzformáció, a `warpPerspective()` segítségével pedig előállítható a korrigált kép.

### Hiányzó hely felismerése
A rendszernek nemcsak a különálló puzzle darabokat kell felismernie, hanem a már részben kirakott puzzle ben található üres helyet is.

A hiányzó helyet a körülötte található kirakott darabok határolják. A rendszer a szomszédos darabok kontúrjaiból meghatározhatja az üres hely becsült határát.

### Geometriai illesztés
A rendszernek minden szabad darabot több lehetséges elforgatásban is meg kell vizsgálnia. Az egyes elforgatásoknál össze kell hasonlítani a darab kontúrját a hiányzó hely határával.

A geometriai illeszkedés értékelésénél figyelembe vehető:
- A két kontúr közötti távolság.
- Az oldalak görbületének hasonlósága.
- A ki és befelé irányuló részek megfelelő párosítása.
- A darab és a célhely közötti méretbeli eltérés.

A geometriai összehasonlításhoz kezdeti módszerként a **Chamfer Distance** alkalmazható. Ez azt méri, hogy az egyik kontúr pontjai átlagosan milyen messze vannak a másik kontúr legközelebbi pontjától.

### Képi illeszkedés vizsgálata
A geometriai illeszkedés önmagában nem elegendő, mert több puzzle-darab alakja nagyon hasonló lehet. Ezért a rendszernek a szomszédos darabokkal való képi folytonosságot is vizsgálnia kell.

Ehhez a hiányzó hely körüli szomszédos darabok határ menti képpontjait kell összehasonlítani a vizsgált darab megfelelő oldalainak képpontjaival.

A vizsgálat során figyelembe vehető:
- A szomszédos színek hasonlósága.
- A képi élek folytatódása.
- A színátmenetek folytonossága.
- A mintázatok irányának és elhelyezkedésének egyezése.

### A végső pontszám és a jelöltek rangsorolása
A geometriai és képi illeszkedési eredmények alapján a rendszer minden darab elforgatás pároshoz külön pontszámot számít.

Kezdeti modellként például a következő súlyozott összeg vizsgálható:

**S_final = α · S_shape + β · S_image**

Ahol:
- `S_shape`: a geometriai illeszkedés pontszáma.
- `S_image`: a képi illeszkedés pontszáma.
- `α` és `β`: a két pontszám súlyozását meghatározó paraméterek.

A pontszámok azonos skálára hozása szükséges ahhoz, hogy megfelelően kombinálhatók legyenek. A súlyokat tesztelés és paraméterhangolás segítségével kell meghatározni.

Kezdeti kísérleti értékként megvizsgálható a 0,7-es geometriai és 0,3-as képi súlyozás, de ezt nem végleges értékként, hanem tesztelendő kiindulópontként kell kezelni.

## A 2. félév megvalósítási terve

1. **Képfeldolgozási prototípus:** A puzzle-darabok szegmentálása, maszkok és kontúrok előállítása.
2. **Geometriai illesztés:** A darabok alakjának összehasonlítása, elforgatások vizsgálata és az első rangsorolási algoritmus elkészítése.
3. **Képi illesztés:** A szomszédos darabok színeinek és képi jellemzőinek figyelembevétele a rangsorolásban.
4. **Kalibráció és felhasználói felület:** Perspektívakorrekció, kontúrok kézi javítása és a reszponzív frontend elkészítése.
5. **Projektkezelés és integráció:** Mentés, visszaállítás, keresési eredmények kezelése és a komponensek összekapcsolása.
6. **Tesztelés és kiértékelés:** Az algoritmus vizsgálata több különböző kirakón, ellenőrzött adatok alapján.

## Nyitott kockázatok és következő lépések
A legfontosabb technikai kockázatok a megbízható szegmentálás különböző fényviszonyok mellett, a hasonló alakú és mintázatú darabok megkülönböztetése, valamint a geometriai és képi pontszámok megfelelő kombinálása.

A kiértékelés során külön vizsgálom a kézzel ellenőrzött kontúrokon működő illesztési algoritmust és a teljes képfeldolgozási folyamatot. A fő mérőszámok a helyes első találat aránya, a helyes darab első öt találat közötti megjelenése, a nem létező megoldások felismerése és a keresési idő.

Következő lépésként egy egyszerű, ellenőrizhető prototípust készítek, amelyen először a szegmentálás és a geometriai illesztés működését vizsgálom.
