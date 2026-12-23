# CISA Known Exploited Vulnerabilities

## Was die KEV-Liste eigentlich ist

Der Katalog Known Exploited Vulnerabilities der CISA ist weder eine Schwachstellendatenbank noch eine Rangliste nach Schweregrad. Er ist eine Patch-Anordnung. Ein Eintrag bedeutet: Wir haben Belege dafür, dass diese Lücke in freier Wildbahn ausgenutzt wird, und US-Bundesbehörden müssen sie bis zu diesem Datum patchen.

Auf der Liste zu stehen sagt etwas über die Ausnutzung aus, nicht darüber, wie schlimm der Bug ist. Manche Einträge haben CVSS 4.0; manche sind technische Schulden, die erst ausnutzbar wurden, weil alles andere gepatcht wurde. Der Katalog umfasst 1.762 Einträge.

## Nach Hersteller

```text
https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs"><img src="https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs" width="780" alt="cisa-known-exploited-vulnera"></a>

## Nach Hersteller, aufgeschlüsselt nach Ransomware

```text
https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs
```

<a href="https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs"><img src="https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs" width="780" alt="cisa-known-exploited-vulnera"></a>

361 der 1.762 Einträge tragen `knownRansomwareCampaignUse = Known`.

## Das erste Diagramm lesen

Microsoft dominiert mit 390 Einträgen, und diese Zahl schmeichelt dem Konzern. Microsoft liefert Dutzende separat versionierter Komponenten aus, jede mit eigenem Patch-Zyklus, und jede erzeugt ihre eigenen CVEs. Ein großer Hersteller mit breitem Produktportfolio wird bei einer Zählung pro Hersteller immer ganz oben stehen. Es folgen Cisco (101), Apple (95) und Adobe (83), bei allen dreien geht es um Appliances oder Endpoint-Software, bei denen der Kunde den Update-Pfad nicht selbst in der Hand hat.

## Das zweite Diagramm lesen

Interessanter als die Frage, wer die meisten KEVs hat, ist die Frage, bei wem aktiv Kasse gemacht wird.

Fortinet hat 14 Einträge, und mehr als die Hälfte davon steht in Verbindung mit Ransomware. SonicWall hat 13 mit hohem Ransomware-Anteil. Ivanti hat 12, und die Mehrheit ist mit Ransomware verknüpft. Oracle hat 13.

Das sind VPN-Konzentratoren, Firewalls und Edge-Appliances, also genau die Geräteklasse, über die Ransomware-Akteure eindringen: aus dem Internet erreichbar, mit Zugangsdaten bestückt und häufig ungepatcht, weil der Update-Pfad über einen Supportvertrag führt.

Entscheidend ist also die Kombination. Die KEV-Zugehörigkeit sagt Ihnen, ob ein Produkt ausgenutzt wird. Die Ransomware-Spalte sagt Ihnen, wie diese Ausnutzung zu Geld gemacht wird. Bei Edge-Appliances fällt beides in eins, bei Consumer-Software sind es zwei völlig verschiedene Dinge.

Ein Produkt in der ersten, aber nicht in der zweiten Spalte wird für Zugriff, Spionage oder Botnetze ausgenutzt. Ein Produkt in beiden wird für Geld ausgenutzt.

## Warum das eine eigene Seite wert ist

Der KEV-Katalog ist öffentlich, kostenlos, täglich aktualisiert und für die meisten Menschen völlig unlesbar. Er ist eine CSV-Datei mit 12 Spalten. Ihn als Bild darzustellen, ist der ganze Sinn der Sache: Aus einer behördlichen Anordnungsliste, die niemand liest, wird ein Diagramm, auf dessen Grundlage ein Netzwerkteam in einem Meeting handeln kann.

Dasselbe Diagramm funktioniert auch für das Schwachstellenmanagement jeder Organisation, wenn Sie Ihren Patch-Rückstand auf dieselben zwei Spalten abbilden.

## Einschränkungen

Der Geltungsbereich des KEV-Katalogs ist die US-Bundesebene. Sein Inhalt spiegelt wider, was US-Behörden mitgeteilt wird, und ist keine weltweite Erhebung der Ausnutzung. „Mit Ransomware verknüpft“ bedeutet, dass die CISA eine Zuordnung zu einer solchen Kampagne hat, was nicht heißt, dass dies die einzige Art der Ausnutzung ist. Und die Herstellerzahlen spiegeln eher die Größe der Produktpalette als die Sicherheitslage wider.

> Zum Reproduzieren: `x kev ls`, das die Datei `known_exploited_vulnerabilities.csv` der CISA direkt abruft. Der Katalog hat 12 Spalten, darunter `knownRansomwareCampaignUse`, `dueDate`, `requiredAction` und `cwes`.
