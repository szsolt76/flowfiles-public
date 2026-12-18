# Változások

## 1.0 (2026-12-18)
- A mappafülek bezárás gombja a program színeit követi a piros X helyett: halvány X, fölé állva kiemelőszínű
  X kerek háttérrel. Már nem áll a fül szélén, kicsit beljebb került.

## 0.9.9 (2026-12-18)
- **Új ablakstílus** (a FlowConnect megoldása): saját fejléc, benne a Flow**Files** név és a verzió
  kiemelőszínű kapszulában, mellette halványan az aktuális hely. Lágy ablakárnyék, lekerekített sarkok,
  húzással mozgatás, dupla kattintással teljes méret, jobb kattintással ablakmenü. A párbeszédablakok is
  ilyen keretet kapnak.
- **Beállítások → Megjelenés → Ablak**: a saját fejléc ki is kapcsolható. Az árnyék mérete, erőssége, eltolása
  és színe (a téma színe, kiemelőszín = ragyogás, fekete, fehér…) is állítható, vannak kész beállítások (Finom,
  Lebegő, Ragyogás, Éles, Nincs). Beállítható a sarkok lekerekítése és az animáció hossza. Az **ablakgombok
  stílusa mintákból** választható (Windows, Kerek, Színes pöttyök, Kiemelőszínes, Minimál). Minden változás
  azonnal látszik, a Mégse visszaállítja az eredetit.
- **Támogatás és licenc** (Súgó menü, Beállítások → Adatok): a FlowFiles továbbra is ingyenes és teljes értékű.
  Revoluton támogathatod (QR-kód), cserébe támogatói kulcsot kapsz. A kulcsot be lehet illeszteni, vagy .lic
  fájlból betölteni. Támogatói kulccsal ♥ jelzés jelenik meg a fejlécben és a Névjegyben. A kulcs ellenőrzése
  offline történik (Licence Manager, Ed25519).
- **Automatikus frissítés**: a program induláskor és naponta megnézi, van-e új verzió
  (github.com/szsolt76/flowfiles-public). Ha van, a háttérben letölti, és a menüsor alatti sávban egy
  gombbal telepíti és újraindul. Windowson az .msi települ, Debianon a .deb (a rendszer jelszót kér). Kézzel:
  Súgó → Frissítések keresése. Kikapcsolni a Beállítások → Általános → Frissítések alatt lehet.

## 0.9.5 (2026-12-15)
- A **fülek megjegyzése kilépéskor**: helyi és távoli mappák, tömörített állományok, és az, hogy melyik volt az
  aktív. A távoli fül csak akkor kapcsolódik, amikor átváltasz rá. Kérhető csak a helyi fülek megjegyzése, vagy
  ki is kapcsolható.
- Ha kapcsolódás közben fület váltottál, a kapcsolat abba a fülbe nyílt meg. Most abba kerül, ahonnan indítottad.
- **Új logó** a zs-phone ikon stílusában (színátmenetes háttér, hullámok, fehér két panel).
- A név kétféle betűvel: a „Flow” kisebb és vékonyabb, a „Files” nagyobb és vastagabb. A **flowsoft.hu** link a
  készítő alatt jelenik meg.

## 0.9.4 (2026-11-27)
- A felugró ablakokban **látszik, melyik gombon van a fókusz** (billentyűzetes fókusznál keret).
- A **nyilakkal lehet lépkedni** a gombok, jelölőnégyzetek és színkártyák között.

## 0.9.3 (2026-11-27)
- Javítva: másoláskor az Enter csak bezárta az ablakot, ha a kurzor egy mezőben állt. Most minden saját
  ablakban a fő gombot nyomja meg.

## 0.9.2 (2026-11-27)
- **Ugyanaz a mappa mindkét panelen**: új gomb a panelek eszközsorában, illetve Ctrl+Shift+U.
- **Másolás és áthelyezés új néven** (egy elemnél „Név a célon” mező; azonos mappába „(másolat)” javaslat).

## 0.9.1 (2026-11-27)
- Jól látható aktív mappafül. Az **elválasztó vonalak** színe és vastagsága állítható, ki is kapcsolhatók,
  és kérhető vonal a sorok között is.

## 0.9 (2026-11-26)
- **Shift-es kijelölés**.
- **Új megtekintő** (F3): keresés, CSV-táblázat szűréssel és rendezéssel, formázott JSON / XML / Markdown,
  hexa nézet, kép.
- **Saját szerkesztő** (F4): szintaxiskiemelés, keresés és csere, a kódolás és a sorvég megtartása. Választható
  helyette külső program is.

## 0.8 (2026-11-26)
- Fájltulajdonságok, attribútumok és dátumok módosítása.
- Drag & drop a programon belül és kívül.
- Rejtett fájlok megjelenítése, kijelölés- és kurzorszínek, animációk.

## 0.5 (2026-11-22)
- Tömörített állományok (zip, tar, 7z) megnyitása és létrehozása. Átrendezhető kedvencek, kijelölőszínek.

## 0.2.1 (2026-11-22)
- A kedvencek ★ gombja a panelek eszközsorába került.

## 0.2.0 (2026-11-22)
- Megjelenés-beállítások, kis és nagy ikon nézet előnézettel, a menüsor elrejthető.

## 0.1.0 (2026-11-22)
- Első kiadás: kétpaneles fájlkezelő FTP, FTPS és SFTP támogatással, Windowsra (.msi) és Debianra (.deb).
