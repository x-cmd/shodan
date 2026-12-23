# Wo die Exposition liegt

## Zwei verschiedene Fragen

„Ist dieses Produkt hier im Einsatz?“ und „Kommt der Missbrauch von hier?“ klingen wie dieselbe Frage. Sie sind es nicht, und sie haben unterschiedliche Antworten – deshalb zeigt diese Seite beides.

Die Produktgeografie sagt, wo die Server, auf denen eine Software läuft, physisch stehen. Das ist eine Aussage über die Marktstruktur: wer hostet, wo und in welcher Dichte. Die Missbrauchsgeografie sagt, wo die Hosts, die ein gefährliches Protokoll betreiben, tatsächlich angesiedelt sind. Das ist eine Aussage über Weiterverkauf und Missbrauch: welche Netze den Traffic transportieren, der missbraucht wird, und welche Provider bereit sind, ihn zu hosten.

## Produktgeografie: nginx nach Ländern

```text
https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

56,9 Millionen beobachtbare nginx-Hosts und eine stark konzentrierte Verteilung: Allein die Vereinigten Staaten, China und Hongkong halten einen sehr großen Anteil.

Hongkong sticht heraus und verdient eine Erklärung statt eines Achselzuckens. Dass ein kleines Territorium eine unverhältnismäßig große Zahl exponierter Server beherbergt, ist kein Zufall, der etwas mit Hongkongs Nutzern zu tun hätte, sondern eine Tatsache über Hongkongs Hosting-Markt: eine enorme Dichte kleiner, billiger, häufig selbst konfigurierter Server, von denen viele genau die Software betreiben, die ihr Betreiber eben installiert hat. Das ist dasselbe Muster wie in der Debatte um „Bulletproof Hosting“, und die Zahlen passen dazu.

## Missbrauchsgeografie: telnet und RDP

```text
https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

```text
https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

Die Exposition von Telnet ist in absoluten Zahlen winzig, 1,15 Millionen Hosts, und RDP liegt bei rund 2,4 Millionen. Beides sind Ports, die in Berichten über Sicherheitsvorfälle immer wieder auftauchen, und beide sind anders verteilt als nginx: nicht danach, wo Menschen das Protokoll nutzen, sondern danach, in welchen Netzen es am Ende landet.

Die praktische Konsequenz liegt auf der Hand. Wenn Sie eine Blocklist schreiben, brauchen Sie die Missbrauchsgeografie; wenn Sie einen Markt abschätzen oder ein Deployment planen, brauchen Sie die Produktgeografie. Die eine Frage mit den Daten zur anderen zu beantworten, ist ein häufiger und teurer Fehler.

## Was Shodans Länderdaten aussagen können und was nicht

`country` ist die Geolokalisierung der IP, die bei Cloud- und CDN-Bereichen den Standort der Zuteilung angibt und nicht den des Betreibers. Ein Cloudflare-Bereich ist in einem Land registriert und bedient die ganze Welt. Die Zahlen geben wieder, was Shodan beobachten kann, sodass Länder mit dichter Scan-Abdeckung überrepräsentiert sind. Und keiner der beiden Schnitte verrät Ihnen etwas über die Menschen, die den Dienst nutzen – was Sie ohnehin fast nie wissen wollen.

> Zum Reproduzieren: `x shodan host count -f country 'product:nginx'`, und beachten Sie die Reihenfolge der Argumente: `-f` steht vor der Abfrage. Diese Reihenfolge ist ein Bug im aktuellen Modul, erfasst unter x-cmd/x-cmd#515.
