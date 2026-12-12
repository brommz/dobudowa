# Przegląd kodu (HTML / CSS / JS) i reguły bezpiecznej przebudowy widoków

## 1. Diagnoza aktualnego kodu (review)
- **HTML:** Struktura poprawnie dzieli aplikację na pasek górny z zakładkami (`1. Model 3D`, `2. Rzut Parteru 2D`, `3. Przekrój A-A`, `4. Przekrój B-B`), kontenery widoków oraz prawy panel z inspektorem, kamerami i warstwami. Ryzykiem przy rozbudowie jest dodawanie nowych kontrolek lub paneli bezpośrednio do HTML bez zachowania spójnego układu i identyfikatorów, na których opiera się JS.
- **CSS:** Układ opiera się na pozycjonowaniu stałym (`fixed`) i marginesach (`padding`) dopasowanych do szerokości panelu bocznego (`--panel-w`) oraz wysokości paska górnego. Zmiany rozmiarów paneli, nowych etykiet lub mniejszych ekranów mogą powodować przesłanianie rysunku 2D/3D, jeśli nie zachowa się obecnych marginesów i `z-index`.
- **JavaScript:**
  - `CONFIG` oraz `ELEC_ITEMS` stanowią centralne źródło danych dla wymiarów budynku, rzędnych jętek oraz punktów instalacyjnych.
  - Słabym punktem przy częstym dodawaniu, przesuwaniu lub usuwaniu elementów (gniazda, punkty świetlne, klimatyzator) jest powielanie warunków typu `if (it.kind === ...)` oraz ręczne rysowanie elementów w czterech osobnych miejscach (3D, rzut parteru, przekrój A-A, przekrój B-B). Każda nieostrożna edycja w jednym z tych miejsc grozi rozjechaniem się widoków lub zmianą stylu całego rysunku.

## 2. Nadrzędna zasada: utrzymanie widoków i stylu
- **Zakaz przebudowy istniejących widoków:** Widok `1. Model 3D`, `2. Rzut Parteru 2D`, `3. Przekrój A-A` oraz `4. Przekrój B-B` mają zachować swój układ, proporcje, kolorystykę, oznaczenia osi, rzędne, legendę, sterowanie myszą/klawiaturą oraz działanie panelu inspektora i warstw.
- **Zakres dozwolonych zmian instalacyjnych:** Przy standardowych poprawkach modyfikujemy wyłącznie **wykaz i parametry elementów instalacyjnych** (dodawanie nowych punktów np. klimatyzatora, gniazdek, punktów świetlnych, włączników czy tras; zmiana ich współrzędnych `x, y, z`, wysokości, obwodu lub opisu; usuwanie wybranych elementów).
- **Brak samowolnych zmian architektury i interfejsu:** Nie wolno zmieniać geometrii ścian, dachu, jętek, otworów, mebli, układu CSS ani logiki kamer i zakładek, jeśli nie wynika to bezpośrednio z polecenia użytkownika.

## 3. Reguły dla warstwy danych (JS — `CONFIG` i `ELEC_ITEMS`)
- **Jeden wpis = jeden element instalacyjny:** Każdy element (np. nowe gniazdo, oprawa świetlna, jednostka klimatyzacji) powinien być opisany w jednej strukturze danych z unikalnym `id`, kategorią (`cat`), typem (`kind`), nazwą (`title`), wysokością (`height`), obwodem (`circuit`), opisem (`desc`) oraz współrzędnymi `(x, y, z)`.
- **Dodawanie elementu:** Dopisujemy nowy obiekt do tablicy elementów instalacyjnych i — jeśli wprowadzamy zupełnie nowy typ (`kind`) lub kategorię (`cat`) — obsługujemy go wyłącznie w miejscach renderowania symboli i warstw, nie zmieniając reszty sceny ani rysunku.
- **Przesuwanie elementu:** Zmieniamy wyłącznie współrzędne `x`, `y`, `z` (oraz ewentualnie `height` lub `desc`), pozostawiając niezmienione pozostałe elementy i geometrię budynku.
- **Usuwanie elementu:** Usuwamy wskazany wpis z listy elementów instalacyjnych (oraz powiązane z nim wyłącznie jego własne trasy/podłączenia, jeśli takie istnieją), bez ruszania pozostałych punktów i warstw.

## 4. Reguły dla Modelu 3D (JS + Canvas 3D)
- **Stała baza geometrii:** Budynek, ściany, dach katedralny GK, jętek, meble oraz oświetlenie/cieniowanie sceny pozostają bez zmian przy operacjach na punktach instalacyjnych.
- **Dodawanie/przesuwanie/usuwanie w 3D:** Elementy instalacyjne i świetlne mają być generowane dynamicznie z listy elementów na podstawie ich `x, y, z`, `kind` oraz stanu warstw (`elec`, `light`, `labels`).
- **Zachowanie nawigacji i inspektora:** Kliknięcie elementu w 3D ma nadal aktualizować prawy panel inspektora, a kamery (`1–6`) oraz klawisz `R` muszą działać tak samo jak przed zmianą.

## 5. Reguły dla Rzutu Parteru 2D i Przekrojów A-A / B-B (JS + SVG)
- **Zachowanie rysunku architektonicznego:** Rzut parteru 2D oraz przekroje A-A i B-B zachowują swoje osie (`1, 2`, `A, B, C`), wymiary, strony świata (`NE, NW, SE, SW`), rzędne wysokościowe, meble, legendę oraz obsługę zoomu i przesuwania (`pan/zoom`).
- **Spójność symboli w 2D i przekrojach:** Symbole nowych, przesuwanych lub usuwanych elementów powinny być rysowane z tych samych danych co w widoku 3D, z zachowaniem klikalności (`data-mep` / `.cad-clickable`) podłączonej do inspektora.
- **Przekroje A-A i B-B:** Na przekrojach należy pilnować, aby dodawane lub przesuwane elementy (np. jednostki klimatyzacji, kinkiety, lampy, gniazda) trafiały na właściwą rzędną wysokości `y` i nie zasłaniały kluczowych opisów rzędnych ani jętek.

## 6. Reguły dla HTML i CSS przy kolejnych iteracjach
- **Nie łam układu siatki i paneli:** Zachowaj istniejące ID kontenerów (`view-3d`, `view-plan`, `view-sec-aa`, `view-sec-bb`, `plan-svg-host`, `secaa-svg-host`, `secbb-svg-host`, elementy inspektora i checkboxy warstw), aby skrypty nie traciły referencji.
- **Ostrożnie ze stylami:** Nowe style CSS dodawaj tylko wtedy, gdy są konieczne dla nowego typu elementu lub etykiety; nie modyfikuj globalnych wymiarów, marginesów kontenerów `.cad-pane` ani `.side-panel`, chyba że wymaga tego konkretna poprawka układu.
- **Weryfikacja po każdej zmianie:** Po każdej modyfikacji sprawdź cztery widoki (`Model 3D`, `Rzut Parteru 2D`, `Przekrój A-A`, `Przekrój B-B`), działanie kliknięcia w inspektorku oraz przełączniki warstw, aby upewnić się, że zmienił się tylko wskazany element.