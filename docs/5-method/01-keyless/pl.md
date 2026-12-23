# Ścieżka bez klucza

## Wszystko powyżej wymagało klucza. To nie.

Główne API Shodana wymaga konta i klucza API. Istnieje drugi endpoint, `internetdb.shodan.io`, który zwraca dane o tym samym kształcie dla pojedynczego hosta bez klucza, bez konta i bez targowania się o limity zapytań:

```sh
curl -s https://internetdb.shodan.io/1.1.1.1
```

```json
{"cpes":["cpe:/a:cloudflare:cloudflare"],
 "hostnames":["one.one.one.one","wtby.wlc.theeyecaregroup.com"],
 "ip":"1.1.1.1",
 "ports":[53,69,80,443,2053,2082,2087,2096,8080,8443,8880],
 "tags":["pqc"],
 "vulns":[]}
```

Cały interfejs to jeden curl na każdy adres IP.

## Otwarte porty na hostach, na przykładzie dziesięciu dobrze znanych

```text
https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports
```

<a href="https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports"><img src="https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports" width="780" alt="the-keyless-path"></a>

## Częstość portów na tych samych dziesięciu hostach

```text
https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts
```

<a href="https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts"><img src="https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts" width="780" alt="the-keyless-path"></a>

## Co pokazuje ta próbka

Dwa hosty, należące do Cloudflare `104.16.0.1` z 13 portami i `162.159.1.1` z 12, mają pełny zestaw alternatywnych portów HTTP: 2052, 2082, 2083, 2086, 2087, 2095, 2096, 8080, 8443, 8880. To porty Spectrum i proxy Cloudflare, i to właśnie te, które nigdy nie pojawiają się w rozmowie o tym, które porty otworzyć.

Na drugim końcu `8.8.8.8` i `13.107.42.14` wystawiają po dwa porty. Rozrzut od 2 do 13 portów mówi mniej o organizacjach niż o produktach, które u nich działają, i o tym, jak daleko te produkty zostały dostosowane.

## Kiedy używać którego

Sięgnij po internetdb, gdy dostajesz listę adresów, listę wyciekłych poświadczeń, listę celów phishingu albo listę z reagowania na incydent i chcesz szybkiego triage'u. To najszybszy możliwy pierwszy przebieg, bo nie wymaga żadnej konfiguracji. Sprawdza się też, gdy piszesz skrypt i chcesz sprawdzenia bez zależności oraz gdy potrzebujesz odpowiedzi dla każdego hosta z osobna, bez agregacji.

Sięgnij po uwierzytelnione API, gdy potrzebujesz agregacji, o którą w tym serwisie przecież chodzi. Podziały na facety wymagają `/shodan/host/count` z zapytaniem i parametrem facets. Potrzebujesz go także do 113 miesięcy trendów i do endpointów skanowania oraz wtedy, gdy potrzebujesz liczebności, a nie próbki.

## Skrypt do samodzielnej agregacji

Ponieważ endpoint jest tak prosty, pełny obraz listy adresów IP to około piętnastu linii:

```sh
for ip in $(cat ips.txt); do
  curl -s "https://internetdb.shodan.io/$ip"
done | jq -r '.ports[]?' | sort | uniq -c | sort -rn
```

Dodaj odrobinę grupowania w jq, a otrzymasz histogram portów dla dowolnego zestawu adresów: zakresu nowego dostawcy, infrastruktury klienta, wyciekłej listy, bez konta i w kilka sekund.

## Zastrzeżenia

internetdb obejmuje podzbiór indeksu Shodana. Jest zoptymalizowany pod najczęściej odpytywane pola i nie udostępnia facetów, trendów ani skanowania. Host, którego nie ma w indeksie Shodana, zwraca `{"detail":"Not Found"}`, co oznacza, że nic o nim nie mamy, a nie że host nie działa. To zupełnie różne stwierdzenia. Do tego dane są migawką z chwili, gdy Shodan ostatnio skanował tego hosta, a to mogło być wiele miesięcy temu.

> Jak to odtworzyć: przejdź pętlą po dowolnej liście adresów IP poleceniem `curl -s https://internetdb.shodan.io/<ip>` i zagreguj tablicę `ports`.
