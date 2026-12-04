# Karoq Auto – aplikacja Android Auto (Car App Library)

Funkcje: menu, nawigacja (wpisanie adresu -> przekazanie do Google Maps/Waze), przeglądarka zdjęć.

## Uruchomienie
1. Otwórz folder w Android Studio, poczekaj na sync Gradle.
2. Run configuration -> Launch Options: **Nothing** (aplikacja nie ma ekranu na telefonie). Zainstaluj na telefonie.
3. Telefon: Android Auto -> Ustawienia -> kilka razy tapnij "Wersja" -> Menu (⋮) -> Ustawienia dewelopera -> włącz **Nieznane źródła**.
4. Podłącz telefon kablem USB do Karoqa (SmartLink/Android Auto). Aplikacja pojawi się w launcherze Android Auto.
5. Zdjęcia wgraj do: Android/data/pl.karoq.auto/files/photos (kabel USB do PC).

## Uwagi
- Bez radia: testuj w Desktop Head Unit (DHU) z Android SDK.
- Zdjęcia: ograniczone szablonem PaneTemplate (jedno obrazek naraz). Przeglądaj tylko na postoju.
- Aplikacja z takimi funkcjami nie przejdzie recenzji Google Play; to wersja do własnego użytku.
