# CISA Known Exploited Vulnerabilities

## Czym naprawdę jest lista KEV

Katalog Known Exploited Vulnerabilities prowadzony przez CISA to nie baza podatności ani ranking ich krytyczności. To nakaz łatania. Wpis oznacza: mamy dowody, że ta luka jest aktywnie wykorzystywana, i amerykańskie agencje federalne muszą ją załatać przed tym terminem.

Obecność na liście mówi o wykorzystywaniu, a nie o tym, jak poważny jest błąd. Niektóre wpisy mają CVSS 4.0, inne to dług techniczny, który dało się wykorzystać dopiero wtedy, gdy załatano całą resztę. Katalog liczy 1762 wpisy.

## Według dostawców

```text
https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs"><img src="https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs" width="780" alt="cisa-known-exploited-vulnera"></a>

## Według dostawców, z podziałem na ransomware

```text
https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs
```

<a href="https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs"><img src="https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs" width="780" alt="cisa-known-exploited-vulnera"></a>

361 z 1762 wpisów ma `knownRansomwareCampaignUse = Known`.

## Jak czytać pierwszy wykres

Microsoft dominuje z 390 wpisami, choć to pierwsze miejsce jest trochę na wyrost. Microsoft dostarcza dziesiątki osobno wersjonowanych komponentów, każdy z własnym cyklem łatania, i każdy generuje własne CVE. Duży dostawca z szerokim portfolio produktów zawsze będzie na szczycie zestawienia liczonego per dostawca. Dalej są Cisco (101), Apple (95) i Adobe (83) – u całej trójki chodzi o appliance’y lub oprogramowanie na urządzeniach końcowych, gdzie klient nie kontroluje ścieżki aktualizacji.

## Jak czytać drugi wykres

Ciekawszy przekrój pokazuje nie to, kto ma najwięcej wpisów w KEV, ale na czyich lukach ktoś aktywnie zarabia.

Fortinet ma 14 wpisów i ponad połowa z nich jest powiązana z ransomware. SonicWall ma ich 13, z dużym udziałem ransomware. Ivanti ma 12, a większość jest powiązana z ransomware. Oracle ma 13.

To koncentratory VPN, firewalle i urządzenia brzegowe, czyli dokładnie ta klasa sprzętu, przez którą operatorzy ransomware dostają się do środka: wystawiona do internetu, przechowująca poświadczenia i często niezałatana, bo ścieżka aktualizacji prowadzi przez umowę serwisową.

Sedno tkwi więc w zestawieniu obu wykresów. Obecność w KEV mówi, czy produkt jest atakowany. Kolumna ransomware mówi, jak te ataki są monetyzowane. W przypadku urządzeń brzegowych jedno i drugie zlewa się w to samo, a w przypadku oprogramowania konsumenckiego to dwie zupełnie różne rzeczy.

Produkt obecny w pierwszej kolumnie, ale nie w drugiej, jest atakowany dla uzyskania dostępu, w celach szpiegowskich lub na potrzeby botnetów. Produkt obecny w obu jest atakowany dla pieniędzy.

## Dlaczego warto poświęcić temu osobną stronę

Katalog KEV jest publiczny, darmowy, codziennie aktualizowany i – dla większości ludzi – kompletnie nieczytelny. To CSV z 12 kolumnami. Cała rzecz w tym, żeby zamienić go w obraz: lista nakazów regulacyjnych, której nikt nie czyta, staje się wykresem, na podstawie którego zespół sieciowy może podjąć działania już na spotkaniu.

Ten sam wykres sprawdzi się w zarządzaniu podatnościami w dowolnej organizacji, jeśli rozpiszesz swój backlog łatek na te same dwie kolumny.

## Zastrzeżenia

Katalog KEV obejmuje zakres amerykańskiej administracji federalnej. Jego zawartość odzwierciedla to, o czym informowane są agencje USA, i nie jest globalnym spisem przypadków wykorzystywania luk. „Powiązane z ransomware” oznacza, że CISA przypisała lukę do takiej kampanii, co nie znaczy, że to jedyny sposób jej wykorzystywania. A liczby dla poszczególnych dostawców odzwierciedlają raczej rozległość ich oferty produktowej niż poziom bezpieczeństwa.

> Odtworzenie: `x kev ls`, które pobiera plik `known_exploited_vulnerabilities.csv` bezpośrednio z CISA. Katalog ma 12 kolumn, w tym `knownRansomwareCampaignUse`, `dueDate`, `requiredAction` i `cwes`.
