# Fossil Rush

![Fossil Rush](media/cover.jpg)

Gra przeglądarkowa o kopaniu skamieniałości. Wiercisz kapsułą coraz głębiej, sprzedajesz rudy, a z kości dinozaurów
składasz szkielety do własnego muzeum. Muzeum zarabia, nawet kiedy nie grasz.

Gra jest na CrazyGames od listopada 2026. **[Zagraj tutaj](https://www.crazygames.com/game/fossil-rush)**, działa w
przeglądarce, także na telefonie.

<p align="center"><img src="media/gameplay.gif" alt="Rozgrywka" width="600"></p>

![Kadry z gry](media/kadry.jpg)

Kod jest w prywatnym repozytorium. Chętnie pokażę go na rozmowie.

## Skąd ten projekt

Chciałem sprawdzić, czy da się zrobić i wydać prawdziwą grę, w której kod pisze AI. Kod pisał Claude Code. Ja wymyśliłem
grę, rozpisałem ją na etapy, ustaliłem, jak agenci mają pracować, testowałem każdą wersję i decydowałem, co trafia do
graczy.

Pierwszą wersję, w którą dało się grać, miałem po trzech dniach. Po trzech tygodniach CrazyGames zaprosiło grę do
pełnego wydania. Teraz na portalu jest wersja 1.5 z drugim światem i układem pod telefon trzymany pionowo.

TypeScript, Phaser 4, Vite, testy w Vitest i Playwright, analityka w ByteBrew, SDK CrazyGames.

## Jak to wyglądało w praktyce

Każda większa funkcja miała swoją gałąź i osobny folder, więc kilku agentów mogło pracować naraz i sobie nie
przeszkadzać.

Szybko się okazało, że agent potrafi kilka razy popełnić ten sam błąd. Więc każdą taką rzecz zapisywałem w pliku
z zasadami, który agent czyta na starcie. Na przykład: gra nigdy nie obsługuje klawisza Escape, bo na CrazyGames on
wychodzi z pełnego ekranu. Albo: mała poprawka to szybkie testy tego, czego dotyka, a nie pełny zestaw na 50 minut.

Zanim nowa wersja wychodziła do graczy, przechodziła testy, przegląd kodu przez drugi model (Codex) i na końcu mój
własny test na podglądzie. Dopiero gdy napisałem „scal”, szła na portal.

Każdą decyzję zapisywaliśmy w jednym pliku razem z powodem. Moich jest tam 129. Do tego około 40 tysięcy linii
TypeScriptu, 95 plików z testami i 68 pull requestów.

## Co pokazały dane

Pierwszy tydzień na portalu wyglądał dobrze na pierwszy rzut oka. Trzy czwarte ludzi grało dłużej niż minutę, a wersja
na komputer dostała 12/15 w ocenie CrazyGames. Tylko że następnego dnia wracało niecałe 3% graczy. Po tygodniu nikt.

W lejku z analityki zobaczyłem, skąd to się bierze. Wszystkie powody, żeby wrócić (muzeum zarabiające pod twoją
nieobecność, dzienne stanowisko, ekspedycje), odblokowywały się dopiero z muzeum. A do muzeum docierało 42% nowych
graczy, w symulacji dopiero po około ośmiu minutach.

Kolejne trzy aktualizacje poszły właśnie w to. Ekspedycje ruszają od razu z otwarciem muzeum, pierwsze pięć minut
przebudowałem tak, żeby szybciej do niego prowadziły, a doszedł tygodniowy sezon z nagrodami. Agent zaproponował też
giełdę rud z cenami zmieniającymi się codziennie. Odrzuciłem to, bo ludzie czekaliby na lepszą cenę, zamiast grać.

| | 3–9 listopada | 21–24 listopada |
| --- | --- | --- |
| Wraca następnego dnia (komputer) | 2,97% | 10,8% |
| Wraca następnego dnia (telefon) | 1,80% | 6,3% |
| Średnia sesja (komputer) | 9 min 49 s | 22 min 32 s |

Dla porównania: najlepsze gry tego typu na CrazyGames mają około 7,4% powrotów następnego dnia.

To nie był test A/B, a po pełnym wydaniu portal zaczął pokazywać grę większej liczbie osób. Nie twierdzę więc, że cały
wzrost to zasługa zmian. Wiem tyle, że kierunek był dobry. Od wersji 1.4 zbieram zdarzenia z podziałem na wersje gry,
żeby następnym razem dało się to sprawdzić porządnie.

## Gdzie AI się myliło

AI pisze szybko i pewnym tonem, także wtedy, kiedy nie ma racji. Kilka sytuacji, które zapamiętałem:

- W dokumencie projektu było 0,3 sekundy na rozkopanie jednego kafla. Brzmiało rozsądnie. Boty w symulacji pokazały,
  że całe zejście trwa wtedy 19 sekund, a chodziło mi o minutę do dwóch. Po zmianie na 0,8 s wyszła równa minuta.
- W wersji 1.4.4, która była już u graczy, podpowiedź „Upgrade your fuel tank” leżała na przycisku reklamy. Kto kliknął
  podpowiedź, włączał reklamę. Złapał to nocny test, poprawka weszła w 1.5.
- Nagrody liczone ze średniego dochodu robiły się coraz mniejsze, im dłużej ktoś grał. Zauważyłem to, grając. Teraz
  każda nagroda jest procentem majątku gracza i problem zniknął.
- Na symulowanym słabym telefonie gracz przez 4,6 sekundy patrzył na pusty brązowy ekran. Po przebudowie ładowania
  widzi grę po sekundzie.

Od agentów wymagam, żeby w raporcie pisały też, czego nie sprawdziły. Wolę przeczytać „na prawdziwym portalu tego nie
testowałem”, niż się potem zdziwić.

## CrazyGames

Portal sprawdza każdą wersję ręcznie i odsyła uwagi: ramka wokół gry, za częsty zapis danych, tytuł na okładce w
miejscu, gdzie portal wstawia swoją etykietę. Takie rzeczy poprawiałem w następnej wersji i od razu dopisywałem do zasad,
żeby nie wróciły. Okładkę, którą widać wyżej, wybrałem testem A/B.

## Co zrobiłbym inaczej

Analitykę zdarzeń dodałbym od pierwszego wydania. Przez pierwsze tygodnie miałem tylko ogólne liczby z portalu i
musiałem trochę zgadywać, w którym miejscu ludzie odpadają.

---

Inne projekty: [portfolio stron i aplikacji webowych](https://maciej-zysk.github.io/portfolio/).
