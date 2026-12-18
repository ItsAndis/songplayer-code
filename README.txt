BUILD (Windows):
1. Telepíts JDK 21-et (pl. Temurin 21).
2. Nyisd meg ezt a mappát IntelliJ IDEA-ban (File > Open) -> Gradle automatikusan importál,
   majd jobb oldalt: Gradle > Tasks > build > build.
   VAGY parancssorból, ha van Gradle telepítve:  gradle wrapper   utána:  gradlew build
3. A kész mod: build/libs/songplayer-1.4.1.jar  (a -sources.jar nem kell)
4. Másold a mods mappába a Fabric API mellé.

Ha a gradle.properties verziói hibát adnak, az 1.21.11-hez tartozó pontos
számokat a https://fabricmc.net/develop oldalon találod.

v1.4.1 újdonságok:
- Új kezelőfelület (K): lekerekített, sötétlila menü fülekkel (General / Lyrics / About),
  kapcsolókkal és csúszkákkal. A "Drag editor" gomb megnyitja az egeres mozgató/átméretező nézetet.
- Mod Menu integráció (opcionális): a mod listában a Configure gomb megnyitja a SongPlayer menüt.
- Dalszöveg ki/be: a K menüben vagy a H billentyűvel (Controls-ban átírható).
- A dalszöveg külön mozgatható és átméretezhető (menü csúszkák vagy a Drag editor).
- Dalszöveg-letöltés javítva (újrapróbálás hálózati hibánál, jobb keresés, Apple Music előadó-formátum).
- Éles borító: 512 px-es forrásból, a kirajzolt mérethez igazítva kerül a HUD-ra.
- Túl hosszú cím / előadó esetén a szöveg balra csúszik, a végén megáll, majd újrakezdődik.
- Hibakereséshez a latest.log-ban keresd a "[SongPlayer]" sorokat.
