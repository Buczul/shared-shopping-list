# shared-shopping-list
Projekt z aplikacji mobilnych

### Wymagania funkcjonalne

- Po utworzeniu pokoju system nadaje twórcy członkostwo i rolę administratora oraz generuje jeden wspólny kod dołączania do tego pokoju.
- System umożliwia kolejnym użytkownikom dołączenie do pokoju za pomocą tego samego kodu. Dołączenie użytkownika zachowuje ważność kodu dla następnych osób.
- Użytkownik może wpisać nazwę produktu, wybrać podpowiedź lub podyktować nazwę za pomocą mikrofonu na ekranie listy. Przed dodaniem może poprawić i zatwierdzić rozpoznany tekst.
- Po zeskanowaniu kodu aplikacja wyszukuje produkt we własnej bazie. Jeśli znajdzie wpis, wykorzystuje zapisaną nazwę.
- Gdy kodu brakuje w bazie, system pyta zewnętrzne API. Wykorzystuje otrzymaną nazwę albo, przy braku wyniku lub niedostępności usługi, umożliwia użytkownikowi podanie nazwy i zapisanie jej wraz z kodem w bazie aplikacji.
- System musi umożliwiać dodanie wielu produktów jednocześnie, poprzez wykorzystanie algorytmów sztucznej inteligencji (AI) do rozpoznania tekstu z wczytanego zdjęcia odręcznej, papierowej listy lub z opakowania fizycznego produktu.
- System musi automatycznie kategoryzować nowo dodawane produkty i wyświetlać listę zakupów pogrupowaną według alejek/kategorii.
- System synchronizuje dodane i wykreślone pozycje pomiędzy połączonymi z siecią urządzeniami członków pokoju.
- System musi umożliwiać użytkownikowi usunięcie (wykreślenie) produktu z listy zakupów za pomocą jednego kliknięcia po włożeniu go do koszyka.
- Bez połączenia użytkownik może przeglądać ostatnio zapisaną listę i wykreślać produkty. Po odzyskaniu połączenia system automatycznie synchronizuje wykreślenia.
- System musi umożliwiać użytkownikowi dobrowolne opuszczenie przypisanego wirtualnego pokoju, co skutkuje utratą dostępu do współdzielonej listy.
- System musi umożliwiać administratorowi pokoju usunięcie dowolnego przypisanego do niego użytkownika.

**Projektowany system będzie umożliwiał:**
- Tworzenie wirtualnych pokoi (grup) dla domowników.
- Dołączanie do współdzielonej przestrzeni za pomocą krótkiego kodu dostępu.
- Dobrowolne opuszczanie wirtualnego pokoju przez użytkownika.
- Zarządzanie członkami grupy (usuwanie przypisanych użytkowników z pokoju) przez administratora.
- Dodawanie produktu przez wpisanie lub podyktowanie nazwy, wybór z podpowiedzi albo zeskanowanie kodu kreskowego.
- Automatyczne rozpoznawanie i dodawanie produktów na podstawie zdjęć fizycznych opakowań lub odręcznych, papierowych list zakupów z wykorzystaniem sztucznej inteligencji (AI).
- Automatyczne kategoryzowanie dodawanych produktów w celu uporządkowania listy.
- Odhaczanie (usuwanie) kupionych produktów jednym kliknięciem.
- Synchronizację chmurową listy zakupów pomiędzy urządzeniami domowników w czasie rzeczywistym.
- Przeglądanie ostatnio zapisanej listy i wykreślanie produktów offline oraz automatyczną synchronizację wykreśleń po odzyskaniu połączenia.
- Identyfikację kodów za pomocą własnej bazy i zewnętrznego API oraz zapis danych podanych przez domownika, gdy oba wyszukania nie pozwolą ustalić produktu.

**Projektowany system nie będzie obejmował:**
- Modułu finansowego służącego do rozliczania wydatków pomiędzy domownikami.
- Obsługi płatności mobilnych oraz integracji z zewnętrznymi systemami bankowymi.
- Automatycznego zamawiania produktów bezpośrednio ze sklepów internetowych (e-commerce).
- Śledzenia geolokalizacji użytkownika oraz nawigacji wewnątrz alejek sklepowych (np. z wykorzystaniem technologii beacon).
- Agregowania i wyświetlania gazetek promocyjnych z zewnętrznych sieci handlowych.
