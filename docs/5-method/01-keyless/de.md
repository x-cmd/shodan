# Der Weg ohne Schlüssel

## Alles bisher brauchte einen Schlüssel. Das hier nicht.

Die Haupt-API von Shodan setzt ein Konto und einen API-Schlüssel voraus. Es gibt einen zweiten Endpunkt, `internetdb.shodan.io`, der für einen einzelnen Host Daten in derselben Form liefert – ohne Schlüssel, ohne Konto und ohne Verhandlungen über Rate-Limits:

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

Ein curl pro IP ist die gesamte Schnittstelle.

## Offene Ports pro Host bei zehn bekannten Hosts

```text
https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports
```

<a href="https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports"><img src="https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports" width="780" alt="the-keyless-path"></a>

## Häufigkeit der Ports über dieselben zehn Hosts

```text
https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts
```

<a href="https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts"><img src="https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts" width="780" alt="the-keyless-path"></a>

## Was die Stichprobe zeigt

Zwei Hosts, Cloudflares `104.16.0.1` mit 13 Ports und `162.159.1.1` mit 12, weisen den vollständigen Satz alternativer HTTP-Ports auf: 2052, 2082, 2083, 2086, 2087, 2095, 2096, 8080, 8443, 8880. Das sind die Spectrum- und Proxy-Ports von Cloudflare, und es sind genau die Ports, die nie zur Sprache kommen, wenn man darüber redet, welche Ports geöffnet werden sollen.

Am anderen Ende geben `8.8.8.8` und `13.107.42.14` jeweils zwei Ports preis. Die Spanne von 2 bis 13 Ports sagt weniger über die Organisationen aus als über die Produkte, die sie betreiben, und darüber, wie stark diese Produkte angepasst wurden.

## Wann man was verwendet

Greifen Sie zu internetdb, wenn man Ihnen eine Liste von Adressen in die Hand gedrückt hat, eine Liste geleakter Zugangsdaten, eine Liste von Phishing-Zielen oder eine Liste aus der Incident Response, und Sie eine schnelle Triage brauchen. Es ist der schnellstmögliche erste Durchgang, weil überhaupt keine Einrichtung nötig ist. Es eignet sich auch, wenn Sie ein Skript schreiben und eine Prüfung ohne Abhängigkeiten wollen, und wenn Sie eine Antwort pro Host ohne Aggregation möchten.

Greifen Sie zur authentifizierten API, wenn Sie Aggregation brauchen, denn genau darum geht es auf dieser Website. Aufschlüsselungen nach Facetten erfordern `/shodan/host/count` mit einer Abfrage und einem Parameter facets. Sie brauchen die API außerdem für die Trends über 113 Monate und für die Scan-Endpunkte, und wenn Sie die Gesamtzahlen statt einer Stichprobe benötigen.

## Ein Skript, um selbst zu aggregieren

Weil der Endpunkt so einfach ist, passt das Gesamtbild einer IP-Liste in etwa fünfzehn Zeilen:

```sh
for ip in $(cat ips.txt); do
  curl -s "https://internetdb.shodan.io/$ip"
done | jq -r '.ports[]?' | sort | uniq -c | sort -rn
```

Ergänzen Sie ein wenig Gruppierung mit jq, und Sie haben ein Port-Histogramm für eine beliebige Menge von Adressen, den Adressbereich eines neuen Anbieters, den Bestand eines Kunden oder eine geleakte Liste – ohne Konto und in Sekunden.

## Einschränkungen

internetdb deckt nur eine Teilmenge des Shodan-Index ab. Es ist auf die am häufigsten abgefragten Felder optimiert und bietet weder Facetten noch Trends noch Scans. Ein Host, der nicht im Shodan-Index auftaucht, liefert `{"detail":"Not Found"}` zurück. Das bedeutet, dass wir nichts zu diesem Host haben, und nicht, dass der Host nicht erreichbar ist. Das sind zwei sehr verschiedene Aussagen. Und die Daten sind eine Momentaufnahme vom letzten Scan dieses Hosts durch Shodan, der Monate zurückliegen kann.

> Zum Nachvollziehen: Iterieren Sie mit `curl -s https://internetdb.shodan.io/<ip>` über eine beliebige IP-Liste und aggregieren Sie das Array `ports`.
