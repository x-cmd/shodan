# Was Shodan misst und was diese Seite daraus macht

## Der Unterschied zwischen Shodan und einer Suchmaschine

Eine Websuchmaschine fragt, was auf Seiten steht. Shodan fragt, was läuft. Shodan verbindet sich mit Hosts und sieht sich an, was sie exponieren: offene Ports, das Banner, das jeder Dienst sendet, das TLS-Zertifikat, die HTTP-Header, den Betriebssystem-Fingerprint. Es gibt keinen Index von Seiten, sondern einen Index von Hosts und den Diensten, die auf ihnen laufen.

Deshalb sind die Ergebnisse um **Facetten** herum organisiert statt um Schlüsselwörter. Eine Facette ist eine Dimension, nach der sich eine Ergebnismenge aufschlüsseln lässt, und Shodan stellt 39 davon bereit:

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

Lesen Sie das als Schema für das Internet. Wo sich Dinge befinden (`country`, `city`, `asn`, `org`, `isp`), was auf ihnen läuft (`port`, `product`, `version`, `cpe`), worauf sie aufbauen (`os`), was sie ausliefern (`http.title`, `http.status`, `http.waf`), welche Kryptografie sie verwenden (`ssl.jarm`, `ssl.ja3s`, `ssl.cert.*`, `ssl.version`), welche Schlüssel sie wiederverwenden (`ssh.fingerprint`) und was an ihnen nicht stimmt (`vuln`).

## Die Lücke, die diese Seite schließt

Eine Aufschlüsselung nach Facetten kommt als JSON an, und über JSON, das in ein GitHub-Issue, eine Chatnachricht oder einen Blogbeitrag gekippt wird, scrollen die Leute hinweg. Eine Zahl in einer Tabelle ist besser. Ein Bild ist noch besser, denn oft ist die Form einer Verteilung der eigentliche Befund, und JSON verbirgt die Form.

Deshalb rendert diese Website sie. Nicht als Screenshots, sondern als Diagramme, deren Daten abfragbar bleiben, denn ein Diagramm ist hier eine URL mit ausgeschriebenen Parametern.

Auf diese letzte Eigenschaft kommt es an. Wenn sich die URL bearbeiten lässt, lässt sich auch die Abfrage bearbeiten. Ändern Sie `product:nginx` in `org:yourcompany` oder `net:10.0.0.0/8`, und aus derselben Vorlage wird ein Bild Ihrer eigenen Angriffsfläche. Shodan-Nutzer können das selbst tun, mit der Facettentabelle am Ende dieser Seite als Speisekarte.

## So lesen Sie den Rest dieser Website

**Exposure** behandelt, welcher Teil des Internets einen bestimmten Dienst betreibt, wie sich das verändert hat und wo es sich konzentriert. **Vulnerabilities** behandelt, welche bekannten Schwachstellen noch erreichbar sind und welche davon gezielt ausgenutzt werden. **Fingerprints** behandelt, was die TLS- und SSH-Schichten verraten, ein Zertifikat hingegen nicht.

## Umfang und Ehrlichkeit

Alle Zahlen auf dieser Seite wurden am **2026-10-29** über die API von Shodan abgefragt und werden sich mit der Zeit verschieben. Shodan zählt, was es gescannt hat. Die Abdeckung ist also eine Eigenschaft der Scanner-Flotte und ihrer Vantage Points und keine Vollerhebung des Internets. Lesen Sie die Werte als Größenordnungen und Verhältnisse, nicht als exakte Summen.

Wo eine Zahl eine bestimmte Verzerrung aufweist, sagt die Seite das: IPv4-Zuteilungszahlen zählen Zuteilungen, nicht Adressen, und Aufschlüsselungen nach Ländern zeigen, wo gehostet wird, nicht, wo die Software genutzt wird.

> CLI: `x shodan` — siehe [x-cmd.com/mod/shodan](https://x-cmd.com/mod/shodan) Daten: [api.shodan.io](https://api.shodan.io) · [internetdb.shodan.io](https://internetdb.shodan.io), ohne Schlüssel Die Facettenliste ist live: `x shodan trend facets`
