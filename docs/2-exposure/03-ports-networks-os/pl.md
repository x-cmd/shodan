# Porty, sieci, systemy operacyjne

## Długi ogon portów to odcisk palca

Rozkłady portów zwykle zbywa się jako nudne, bo przecież wiadomo, że dominują 80 i 443. Ciekawy jest ogon.

```text
https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

Za portami 80 i 443 ciągnie się długa lista alternatywnych portów HTTP: 888, 5000, 5001, 2052, 2082, 2083, 2086, 2087, 2095, 2096, 8080, 8443, 8880.

To nie są przypadkowe wybory. Porty 8880 i 8443 to domyślne ustawienia konkretnych paneli i stosów proxy. Niestandardowy port HTTP przed nginx oznacza zwykle jedną z trzech rzeczy: panel zarządzania, tunel lub proxy albo świadomą próbę trzymania się z dala od portów domyślnych. Tak czy inaczej numer portu mówi ci, jaki stos tam działa, zanim się z nim połączysz.

Dlatego rozkłady portów warto pokazywać na wykresie, a nie tylko wyliczać. Rozkład portów to odcisk palca praktyk wdrożeniowych danej populacji, a praktyki wdrożeniowe przekładają się bezpośrednio na powierzchnię ataku.

## Które sieci odpowiadają za ekspozycję

```text
https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

```text
https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

Widok według ASN odpowiada na drugą połowę pytania: nie co jest wystawione, lecz kto to wystawia.

Uderzający jest SMB na porcie 445. To wystawiony port o najpoważniejszych konsekwencjach w całym internecie, kręgosłup większości kampanii ransomware i robaków, a jego ekspozycja mocno koncentruje się u niewielkiej liczby dużych dostawców hostingu. Ci sami dostawcy widnieją na czele każdego raportu o nadużyciach. To nie zbieg okoliczności, lecz obserwacja dotycząca łańcucha dostaw.

Rozkład nginx według ASN jest szerszy i bardziej rozproszony, co pasuje do tego, czym jest nginx: serwerem ogólnego przeznaczenia, który uruchamia każdy.

## Jakie systemy operacyjne można tam spotkać

```text
https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

Hosty HTTPS według systemu operacyjnego. Windows Server ma mniejszy udział, niż można by się spodziewać, co odzwierciedla ostatnią dekadę konteneryzacji: większość tego, co wystawione na 443, to Linux, a spora część tego Linuxa to obraz kontenera, a nie host.

## Dlaczego to połączenie przydaje się w inwentaryzacji zasobów

Złóż te trzy przekroje razem, a otrzymasz obraz, który naprawdę trudno uzyskać w inny sposób. Przekrój według portów mówi ci, jaki stos działa na hoście: panel zarządzania, proxy czy zwykły serwer WWW. Przekrój według ASN mówi, z jakim operatorem masz do czynienia. Przekrój według systemu operacyjnego mówi, z czym masz do czynienia od strony technicznej.

Ciekawy wynik daje iloczyn kartezjański. Duża populacja wystawionego SMB w jednym ASN to opowieść o klientach tego dostawcy. Populacja portu 8880 w wielu ASN to opowieść o domyślnej konfiguracji jakiegoś programowego panelu. Jedno i drugie widać dopiero na przecięciu.

## Zastrzeżenia

Porty i produkty to obserwacje Shodan, a usługa za proxy albo z niestandardową konfiguracją nie zostanie przypisana tak, jak można by zgadywać. Fasetka portów zwraca pięć najliczniejszych pozycji, a nie pełny rozkład, więc długiego ogona poza pierwszą piątką tu nie widać. W liczbach dla ASN dominują duzi dostawcy, a ciekawe wyjątki to akurat to, co zostaje obcięte.

> Odtworzenie: `x shodan host count -f port 'product:nginx'`, i tak samo z `-f asn` oraz `-f os`. Zwróć uwagę, że `-f` stoi przed zapytaniem, zob. x-cmd/x-cmd#515.
