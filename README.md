# dajdoniczke.pl

Statyczna strona (HTML + CSS + Bootstrap) fikcyjnego serwisu dla Krakowa, na którym można oddać roślinę albo ogłosić, że znalazło się ją przy śmietniku. Projekt na zajęcia z Technik WWW.

Autor: Bartosz Kołacz

## Struktura plików

```
dajdoniczke.pl/
├── index.html        strona główna
├── ogloszenia.html   lista ogłoszeń
├── dodaj.html        formularz dodawania ogłoszenia
├── poradnik.html     porady i FAQ
├── style.css         wszystkie style własne
├── img/              zdjęcia i loga (img/ogloszenia_img/ – zdjęcia do ogłoszeń)
├── files/            regulamin.pdf
└── mockups/          makiety (desktop i telefon)
```

## Technologie

- HTML5 z elementami semantycznymi (`header`, `nav`, `main`, `section`, `article`, `figure`, `footer`) i hierarchią nagłówków `h1`–`h3`
- CSS: Flexbox, Grid, zmienne w `:root` (paleta kolorów), media queries
- Bootstrap 5.3.3 (tylko CSS z CDN): siatka i pola formularza
- Fonty: Bricolage Grotesque (nagłówki), DM Sans (tekst)
- Dostępność: link „Przejdź do treści”, `alt` przy obrazach, `aria-current`, `aria-labelledby`, `:focus-visible`

## Co jest na każdej podstronie

### index.html – strona główna
- Hero w siatce Bootstrapa (`row`, `col-lg-6`), zdjęcie wypełnia wysokość tekstu (`position: absolute` + `object-fit: cover`)
- „Jak to działa?”: trzy karty w siatce Bootstrapa, unoszą się po najechaniu (`:hover` + `transition`)
- Opinie w CSS Grid (`auto-fit`), cudzysłowy dorysowane pseudoelementem `::before`
- „O nas” jako sekcja z `id`, do której prowadzą linki-kotwice (`#o-nas`) z płynnym przewijaniem (`scroll-behavior: smooth`)

### ogloszenia.html – ogłoszenia
- Karty w siatce Bootstrapa (1, 2 lub 3 kolumny zależnie od szerokości), równe wysokości dzięki Flexboxowi (przycisk zawsze na dole karty)
- Zdjęcia w stałym kadrze (`aspect-ratio: 4 / 3`)
- Plakietki typu ogłoszenia, pinezka dzielnicy dodana pseudoelementem `::before`
- Przycisk „Chcę ją!” pokazuje popup bez JavaScriptu: link do `#gotowe-N` + selektor `:target` + animacja `@keyframes`
- Filtry są tylko wizualne

### dodaj.html – formularz
- Formularz z klasami Bootstrapa (`form-control`, `form-select`, `form-check`) w układzie siatki
- Walidacja HTML5 bez JS: `required`, `type="email"`, `maxlength`
- Dostępność: `label` przy każdym polu, `fieldset` + `legend` dla przycisków radio, `aria-describedby` przy podpowiedzi
- Popup po wysłaniu formularza (`action="dodaj.html#sukces"` + `:target`)
- Zdjęcie obok formularza w układzie Grid, na mniejszych ekranach ukryte

### poradnik.html – poradnik
- Karty porad w siatce Bootstrapa na tle w kolorze sage
- Rozwijane FAQ na elementach `<details>` i `<summary>` (bez JS), znak `+` to pseudoelement `::after` obracany selektorem `details[open] summary::after`
- Dwa układy Grid: tekst + zdjęcie oraz FAQ + zdjęcie salonu

## Uruchomienie

Wystarczy otworzyć `index.html` w przeglądarce. Strona nie wymaga instalacji ani serwera.

## Zdjęcia oraz linki

Zdjęcia w sekcji "Ogłoszenia" są mojego autorstwa i przedstawiają posiadane przeze mnie rośliny :) 

Pozostałe zdjęcia użyte w projekcie pochodzą z internetu, nie roszczę sobie do nich żadnych praw autorskich. Zostały
one użyte jedynie w celach edukacyjnych. 

Link do facebookowej grupy Uwaga śmieciarka jedzie - Kraków, również jest przyadkowy i nie odnosi się w żaden
rzeczywisty sposób do grupy. Grupa ta była inspiracją do powstania strony. 
