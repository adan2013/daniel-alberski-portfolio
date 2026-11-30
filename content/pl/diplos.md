## Smart display na własne biurko

Diplos zaczął się od chęci wykorzystania moich starych telefonów. Chciałem mieć na biurku smart display dopasowany do własnych potrzeb, z wieloma funkcjami dostępnymi obok komputera. Telefon miał już ekran, łączność i wystarczającą moc obliczeniową. Potrzebował aplikacji oraz obudowy, które pozwoliłyby wykorzystać go w nowej roli.

Tak powstał Diplos — aplikacja na iOS i Androida z zestawem narzędzi, które można ułożyć we własnej kolejności i wyświetlać pojedynczo albo po dwa obok siebie. Poniższa grafika pochodzi z materiałów przygotowanych do Google Play i pokazuje przykładowy widok kalendarza oraz zegara.

[hero]

## Telefon jako część biurka

Obudowę zaprojektowałem od zera pod konkretny stary telefon, tak aby pasowała do stylu pokoju i biurka. Wydruk 3D pozwolił dopasować jej kształt do urządzenia i zapewnić stałe ładowanie przez USB bez widocznego przewodu. Gotowy zestaw stoi cały czas na moim biurku.

[media:1]

Na co dzień korzystam przede wszystkim z zegara, kalendarza, sterowania muzyką i obsługi mojego [systemu smart home](/projects/smart-home). Diplos łączy więc kolejny własny projekt z urządzeniami, których już używam. Aplikacja i obudowa powstawały z myślą o tym samym miejscu i sposobie korzystania.

## Długie działanie i ochrona ekranu OLED

Telefon ma przez wiele godzin wyświetlać zegar, kalendarz czy inne narzędzia, dlatego zadbałem o ograniczanie ryzyka wypalenia ekranu OLED. Po okresie bezczynności kolorowe tła płynnie przechodzą do czerni, treść przygasa, a jasność ekranu jest obniżana. Interfejs okresowo przesuwa się o kilka pikseli, żeby stałe elementy nie pozostawały dokładnie w tym samym miejscu. Użytkownik może dostosować te mechanizmy, a dotknięcie ekranu przywraca zwykły widok.

Ograniczyłem też zbędną pracę aplikacji przy długim działaniu. Aktualizacje widoków związane z upływem czasu uruchamiam tylko dla widocznych paneli i wstrzymuję po przejściu aplikacji w tło. Podgląd kamery zatrzymuje się po włączeniu ochrony ekranu, a osadzona strona internetowa jest domyślnie zwalniana po wygaszeniu. Dzięki temu nieużywane w danej chwili funkcje nie muszą stale obciążać starego telefonu.

## Od własnego zestawu do aplikacji dla innych

Miałem już doświadczenie w React Native z projektów komercyjnych, ale nie zajmowałem się w nich publikowaniem aplikacji. Przy Diplos postanowiłem poznać cały cykl: od pomysłu i pierwszej implementacji po przygotowanie produktu do samodzielnego wydania w sklepach.

To jednoosobowy projekt. Odpowiadam za koncepcję, interfejs, aplikację mobilną, backend, stronę produktu, obudowę i przygotowania do publikacji. Aplikację rozwijam w React Native, Expo i TypeScript. Część webowa korzysta z Next.js, a Supabase obsługuje konta i bazę danych. Funkcje wymagające bezpośredniej integracji z platformą uzupełniają własne moduły natywne w Swift i Kotlinie.

Zakres produktu obejmuje również integracje, synchronizację ustawień oraz obsługę zakupów. Rozwój Diplos pozwala mi poszerzać doświadczenie mobilne i wykorzystywać nowe technologie w projekcie DIY, z którego sam korzystam.

## Praca z AI i kontrola jakości

Mocno korzystam z AI, wspierając pracę zarówno gotowymi, jak i własnymi skillami. W projekcie mam skille do rozwoju, testowania i przygotowania wydania. Towarzyszą im regularne kontrole typów, lintowania, formatowania i nieużywanego kodu oraz weryfikacja przed wydaniem.

Testy obejmują trzy warstwy: logikę i backend sprawdzane w Vitest, interfejs w podglądzie webowym sprawdzany przez Playwright oraz natywne scenariusze end-to-end w Maestro na symulatorze iOS i emulatorze Androida. Dzięki temu mogę sprawdzać zarówno działanie poszczególnych części, jak i przebieg korzystania z aplikacji.

## Przygotowanie do premiery

Nowym obszarem nauki jest dla mnie proces wydawniczy: rejestracja i konfiguracja aplikacji w sklepach, formalności firmowe, przygotowanie polityk prywatności oraz przechodzenie przez review Google i Apple. To część pracy, którą we wcześniejszych projektach komercyjnych zajmowały się inne osoby, a tutaj prowadzę ją samodzielnie.

Diplos jest obecnie w beta testach z kilkudziesięcioma testerami. Przygotowuję aplikację do premiery w App Store i Google Play, a własny zestaw nadal służy mi na biurku. Projekt daje mi doświadczenie w rozwijaniu aplikacji od zera i prowadzeniu jej przez kolejne etapy aż do wydania.
