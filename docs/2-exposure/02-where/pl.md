# Gdzie leży ekspozycja

## Dwa różne pytania

„Czy ten produkt jest tu wdrożony?” i „czy nadużycia idą stąd?” brzmią jak to samo pytanie. Nie są nim i mają różne odpowiedzi, dlatego ta strona pokazuje obie.

Geografia produktu mówi, gdzie fizycznie stoją serwery, na których działa dane oprogramowanie, a to fakt o strukturze rynku: kto hostuje, gdzie i w jakim zagęszczeniu. Geografia nadużyć mówi, gdzie faktycznie żyją hosty z uruchomionym niebezpiecznym protokołem, a to fakt o odsprzedaży i nadużyciach: które sieci przenoszą nadużywany ruch i którzy dostawcy są gotowi go hostować.

## Geografia produktu: nginx według krajów

```text
https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

56,9 miliona widocznych hostów nginx i mocno skoncentrowany rozkład: same Stany Zjednoczone, Chiny i Hongkong mają bardzo duży udział.

Hongkong się wyróżnia i zasługuje na wyjaśnienie, a nie na wzruszenie ramionami. Małe terytorium z nieproporcjonalnie dużą liczbą wystawionych serwerów to nie przypadek związany z użytkownikami z Hongkongu, tylko fakt o tamtejszym rynku hostingowym: ogromne zagęszczenie małych, tanich i często rekonfigurowanych serwerów, z których na wielu działa to, co akurat zainstalował operator. To ten sam obraz, który przewija się w rozmowach o „bulletproof hostingu”, i liczby są z nim spójne.

## Geografia nadużyć: telnet i RDP

```text
https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

```text
https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

Ekspozycja telnetu jest w liczbach bezwzględnych znikoma, to 1,15 miliona hostów, a RDP to około 2,4 miliona. Oba porty wielokrotnie pojawiają się w opisach włamań i oba mają inny rozkład niż nginx: decyduje o nim nie to, gdzie ludzie używają protokołu, lecz to, przez które sieci ostatecznie on przechodzi.

Konsekwencja operacyjna jest bezpośrednia. Jeśli piszesz blocklistę, potrzebujesz geografii nadużyć; jeśli szacujesz wielkość rynku albo planujesz wdrożenie, potrzebujesz geografii produktu. Odpowiadanie na jedno pytanie danymi od drugiego to częsty i kosztowny błąd.

## Co dane Shodana o krajach mogą ci powiedzieć, a czego nie

`country` to geolokalizacja adresu IP, która w przypadku zakresów chmurowych i CDN oznacza lokalizację przydziału, a nie operatora. Zakres Cloudflare jest zarejestrowany w jednym kraju, a obsługuje cały świat. Liczby obejmują to, co widzi Shodan, więc kraje z gęstym pokryciem skanowaniem są nadreprezentowane. I żadne z tych zestawień nie mówi nic o ludziach korzystających z usługi, a tego i tak prawie nigdy nie chcesz wiedzieć.

> Aby odtworzyć: `x shodan host count -f country 'product:nginx'`, i zwróć uwagę na kolejność argumentów: `-f` występuje przed zapytaniem. Taka kolejność to błąd w obecnym module, śledzony w x-cmd/x-cmd#515.
