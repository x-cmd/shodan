# Ports, Netze, Betriebssysteme

## Der Long Tail der Ports ist ein Fingerabdruck

Portverteilungen werden meist als langweilig abgetan, schließlich dominieren natürlich 80 und 443. Interessant ist der Long Tail.

```text
https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

Hinter 80 und 443 steht eine lange Liste alternativer HTTP-Ports: 888, 5000, 5001, 2052, 2082, 2083, 2086, 2087, 2095, 2096, 8080, 8443, 8880.

Das sind keine zufälligen Entscheidungen. Port 8880 und Port 8443 sind die Standardports bestimmter Panels und Proxy-Stacks. Ein nicht standardmäßiger HTTP-Port vor nginx bedeutet meist eines von drei Dingen: ein Management-Panel, einen Tunnel oder Proxy oder den bewussten Versuch, die Standardports zu meiden. In jedem Fall verrät die Portnummer, welcher Stack läuft, noch bevor Sie sich damit verbinden.

Deshalb lohnt es sich, Portverteilungen als Diagramm darzustellen, statt sie nur aufzulisten. Eine Portverteilung ist ein Fingerabdruck der Deployment-Praktiken einer Population, und Deployment-Praktiken lassen sich direkt auf die Angriffsfläche abbilden.

## Welche Netze die Exposition tragen

```text
https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

```text
https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

Die ASN-Sicht beantwortet die andere Hälfte der Frage: nicht, was exponiert ist, sondern wer es exponiert.

Besonders ins Auge fällt SMB auf Port 445. Es ist der folgenreichste exponierte Port im Internet und das Rückgrat der meisten Ransomware- und Wurmkampagnen, und seine Exposition konzentriert sich stark auf eine kleine Zahl großer Hosting-Provider. Dieselben Provider stehen an der Spitze jedes Abuse-Reports. Das ist kein Zufall, sondern eine Beobachtung zur Lieferkette.

Die ASN-Verteilung von nginx ist breiter und diffuser, was zu dem passt, was nginx ist: ein Allzweckserver, den jeder betreibt.

## Welche Betriebssysteme da draußen laufen

```text
https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

HTTPS-Hosts nach Betriebssystem. Windows Server hat einen kleineren Anteil, als man vielleicht erwarten würde. Darin spiegelt sich das letzte Jahrzehnt der Containerisierung wider: Das meiste, was auf 443 exponiert ist, ist Linux, und ein großer Teil dieses Linux ist ein Container-Image und kein Host.

## Warum diese Kombination für die Asset-Inventarisierung nützlich ist

Nimmt man die drei Schnitte zusammen, ergibt sich ein Bild, das auf anderem Weg wirklich schwer zu bekommen ist. Der Port-Schnitt zeigt, welchen Stack ein Host betreibt: ein Management-Panel, einen Proxy, einen schlichten Webserver. Der ASN-Schnitt zeigt, mit welchem Betreiber Sie es zu tun haben. Der Betriebssystem-Schnitt zeigt, womit Sie es technisch zu tun haben.

Das interessante Ergebnis ist das Kreuzprodukt. Eine große Population exponierter SMB-Dienste in einem einzigen ASN erzählt etwas über die Kunden dieses Providers. Eine Population mit Port 8880 über viele ASNs hinweg erzählt etwas über die Standardkonfiguration eines Software-Panels. Beides wird erst an der Schnittmenge sichtbar.

## Einschränkungen

Ports und Produkte beruhen auf Beobachtungen von Shodan, und ein Dienst hinter einem Proxy oder mit einer nicht standardmäßigen Konfiguration wird nicht so zugeordnet, wie man es vermuten würde. Die Port-Facette liefert nur die fünf häufigsten Werte statt der vollständigen Verteilung, sodass ein Long Tail jenseits der Top fünf hier unsichtbar bleibt. Die ASN-Zahlen werden von großen Providern dominiert, und gerade die interessanten Ausnahmen werden abgeschnitten.

> Reproduzieren: `x shodan host count -f port 'product:nginx'`, ebenso mit `-f asn` und `-f os`. Beachten Sie, dass `-f` vor der Abfrage steht, siehe x-cmd/x-cmd#515.
