# Co mierzy Shodan i co robi z tym ta strona

## Różnica między Shodanem a wyszukiwarką

Wyszukiwarka internetowa pyta, co mówią strony. Shodan pyta, co działa. Łączy się z hostami i patrzy, co wystawiają na świat: otwarte porty, banner wysyłany przez każdą usługę, certyfikat TLS, nagłówki HTTP, fingerprint systemu operacyjnego. Nie ma tu indeksu stron, jest indeks hostów i usług, które na nich działają.

Dlatego wyniki są zorganizowane wokół **facetów**, a nie słów kluczowych. Facet to wymiar, według którego możesz rozbić zbiór wyników, a Shodan udostępnia ich 39:

```
asn  city  country  cpe  domain  has_screenshot  hash
http.component  http.component_category  http.favicon.hash  http.html_hash
http.robots_hash  http.status  http.title  http.waf
ip  isp  mongodb.database.name  org  os  port  product
redis.key  region  rsync.module  screenshot.label
ssh.fingerprint  ssl.alpn  ssl.cert.fingerprint  ssl.cert.issuer.cn
ssl.cert.serial  ssl.cert.subject.cn  ssl.ja3s  ssl.jarm  ssl.version
state  tag  version  vuln
```

Czytaj to jak schemat internetu. Gdzie coś jest (`country`, `city`, `asn`, `org`, `isp`), co na tym działa (`port`, `product`, `version`, `cpe`), na czym jest zbudowane (`os`), co serwuje (`http.title`, `http.status`, `http.waf`), jakiej kryptografii używa (`ssl.jarm`, `ssl.ja3s`, `ssl.cert.*`, `ssl.version`), jakie klucze są używane wielokrotnie (`ssh.fingerprint`) i co jest z tym nie tak (`vuln`).

## Luka, którą wypełnia ta strona

Rozbicie na facety przychodzi jako JSON, a JSON wrzucony do issue na GitHubie, na czat albo do wpisu na blogu to coś, co ludzie po prostu przewijają. Liczba w tabeli jest lepsza. Obrazek jest jeszcze lepszy, bo to często kształt rozkładu jest właściwym odkryciem, a JSON ten kształt ukrywa.

Dlatego ta witryna je renderuje. Nie jako zrzuty ekranu, lecz jako wykresy, których dane nadal można odpytywać, bo wykres to tutaj URL z wypisanymi parametrami.

Właśnie ta ostatnia cecha jest kluczowa. Skoro można edytować URL, można edytować zapytanie. Zmień `product:nginx` na `org:yourcompany` albo `net:10.0.0.0/8`, a ten sam szablon stanie się obrazem twojej własnej powierzchni ataku. Użytkownicy Shodana mogą to zrobić sami, a za menu służy im tabela facetów na dole tej strony.

## Jak czytać resztę tej witryny

**Ekspozycja** pokazuje, jaka część internetu ma uruchomioną daną usługę, jak to się zmieniało i gdzie się koncentruje. **Podatności** pokazują, które znane luki są nadal osiągalne i które z nich są celowo wykorzystywane. **Fingerprinty** pokazują to, co warstwy TLS i SSH ujawniają, a czego certyfikat nie zdradza.

## Zakres i uczciwość

Wszystkie dane na tej stronie pobrano z API Shodana **2026-10-29** i z czasem będą się zmieniać. Shodan liczy to, co zeskanował, więc jego pokrycie wynika z właściwości floty skanującej i punktów obserwacyjnych, a nie ze spisu całego internetu. Traktuj te liczby jako rzędy wielkości i proporcje, a nie jako dokładne sumy.

Tam, gdzie liczba jest obciążona konkretnym błędem, strona to zaznacza: liczby dotyczące IPv4 to liczby alokacji, a nie adresów, a rozbicia według krajów pokazują, gdzie znajduje się hosting, a nie gdzie używa się oprogramowania.

> CLI: `x shodan` — zobacz [x-cmd.com/mod/shodan](https://x-cmd.com/mod/shodan) Dane: [api.shodan.io](https://api.shodan.io) · [internetdb.shodan.io](https://internetdb.shodan.io), bez klucza Lista facetów jest dostępna na żywo: `x shodan trend facets`
