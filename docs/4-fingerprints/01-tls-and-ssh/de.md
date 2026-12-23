# TLS- und SSH-Fingerprints

## Das Problem mit Zertifikaten

Ein TLS-Zertifikat sagt Ihnen, wer sich ausweist. Es sagt Ihnen nicht, was die Verbindung terminiert. Das sind zwei verschiedene Fragen, und im heutigen Internet haben sie häufig verschiedene Antworten.

Ein Host, der eine Website über ein CDN ausliefert, präsentiert das Zertifikat des CDN, ein vollkommen gültiges Zertifikat für die Domain, die Sie angefragt haben. Dahinter kann nginx stecken, Apache, eine Go-Anwendung, ein Python-Flask-Entwicklungsserver oder eine vier Jahre alte Appliance mit einem Standard-TLS-Stack. Das Zertifikat ist in all diesen Fällen identisch.

Um herauszufinden, was wirklich dahintersteckt, muss man den Handshake selbst fingerprinten.

## JARM: Fingerprinting des TLS-Stacks

```text
https://x-cmd.com/draw?type=hbar&labels=00000000000000000000000000000000000000000000000000000000000000%2C29d29d00029d29d00041d41d00041dcb3f8752a2d70d1dbf446fc46ab5df96%2C29d29d00029d29d21c29d29d29d29dab965d4179316d1f3a3c5dbe7d8829db%2C29d29d00029d29d00029d29d29d29da8f16e8f0a21d89b06fef5080cbd1b2a%2C29d29d00029d29d21c41d41d00041d0fc7ac8335432249e8becb757baaacec&values=9716808%2C4035455%2C2432295%2C2148551%2C1712644&title=TLS%20JARM%20fingerprint%20share%20%28port%3A443%29&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=00000000000000000000000000000000000000000000000000000000000000%2C29d29d00029d29d00041d41d00041dcb3f8752a2d70d1dbf446fc46ab5df96%2C29d29d00029d29d21c29d29d29d29dab965d4179316d1f3a3c5dbe7d8829db%2C29d29d00029d29d00029d29d29d29da8f16e8f0a21d89b06fef5080cbd1b2a%2C29d29d00029d29d21c41d41d00041d0fc7ac8335432249e8becb757baaacec&values=9716808%2C4035455%2C2432295%2C2148551%2C1712644&title=TLS%20JARM%20fingerprint%20share%20%28port%3A443%29&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=00000000000000000000000000000000000000000000000000000000000000%2C29d29d00029d29d00041d41d00041dcb3f8752a2d70d1dbf446fc46ab5df96%2C29d29d00029d29d21c29d29d29d29dab965d4179316d1f3a3c5dbe7d8829db%2C29d29d00029d29d00029d29d29d29da8f16e8f0a21d89b06fef5080cbd1b2a%2C29d29d00029d29d21c41d41d00041d0fc7ac8335432249e8becb757baaacec&values=9716808%2C4035455%2C2432295%2C2148551%2C1712644&title=TLS%20JARM%20fingerprint%20share%20%28port%3A443%29&unit=hosts" width="780" alt="tls-and-ssh-fingerprints"></a>

JARM ist ein aktiver Fingerprint. Dabei wird ein absichtlich fehlerhaftes TLS ClientHello gesendet und beobachtet, wie der Server reagiert. Das Antwortmuster – welche Cipher Suites in welcher Reihenfolge angeboten werden, welche Extensions auftauchen, wie Fehler formatiert sind – hängt von der TLS-Implementierung des Servers ab. Zwei Server mit unterschiedlichen Stacks liefern unterschiedliche JARM-Werte, selbst wenn sie identische Inhalte über identische Zertifikate ausliefern.

Die Verteilung zeigt, wie stark die Konzentration ist: Eine Handvoll Fingerprints deckt Millionen von Hosts ab. Jeder davon steht für eine eigene, in großem Maßstab eingesetzte TLS-Implementierung, und jede hat ihre eigenen Eigenheiten, Bugs und Gegenmaßnahmen.

In der Praxis können Sie damit zählen, wie viele echte Implementierungen hinter einem scheinbar einheitlichen Dienst stecken, ermitteln, welche Advisories für die jeweilige Implementierung gelten, und jeden Host markieren, dessen Fingerprint nicht zu seinem angeblichen Stack passt.

Es gibt eine verwandte Facette, `ssl.ja3s`, die stattdessen die Client-Seite fingerprintet. Das ist nützlich, um zu erkennen, welche Software sich mit Ihnen verbindet.

## SSH-Key-Fingerprints: Wie viele teilen sich einen Schlüssel?

```text
https://x-cmd.com/draw?type=hbar&labels=2f%3A1c%3A34%3Ac9%3A4c%3A56%3A12%3A6c%3Ace%3Af2%3A10%3Aee%3A0f%3A3e%3A41%3Afe%2Cd8%3A0e%3A4d%3Ad3%3Ad7%3A00%3Ad7%3Aaa%3A8f%3A69%3A9f%3Aec%3Aaf%3A90%3Ab3%3A16%2C78%3Ae3%3Ac6%3Ad0%3A2d%3A4c%3Af8%3A3e%3A87%3A8c%3Abf%3A34%3Ad6%3A72%3A6f%3A46%2C8b%3A75%3A88%3A08%3A41%3A78%3A11%3A5b%3A49%3A68%3A11%3A42%3A64%3A12%3A6d%3A49%2C3e%3A75%3A5f%3A41%3A69%3Ad1%3A67%3A42%3A5e%3Ad1%3A03%3Adb%3Ac8%3A04%3A90%3A84&values=142337%2C39179%2C34007%2C27799%2C21855&title=SSH%20keys%20reused%20across%20the%20internet%20%28port%3A22%29&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=2f%3A1c%3A34%3Ac9%3A4c%3A56%3A12%3A6c%3Ace%3Af2%3A10%3Aee%3A0f%3A3e%3A41%3Afe%2Cd8%3A0e%3A4d%3Ad3%3Ad7%3A00%3Ad7%3Aaa%3A8f%3A69%3A9f%3Aec%3Aaf%3A90%3Ab3%3A16%2C78%3Ae3%3Ac6%3Ad0%3A2d%3A4c%3Af8%3A3e%3A87%3A8c%3Abf%3A34%3Ad6%3A72%3A6f%3A46%2C8b%3A75%3A88%3A08%3A41%3A78%3A11%3A5b%3A49%3A68%3A11%3A42%3A64%3A12%3A6d%3A49%2C3e%3A75%3A5f%3A41%3A69%3Ad1%3A67%3A42%3A5e%3Ad1%3A03%3Adb%3Ac8%3A04%3A90%3A84&values=142337%2C39179%2C34007%2C27799%2C21855&title=SSH%20keys%20reused%20across%20the%20internet%20%28port%3A22%29&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=2f%3A1c%3A34%3Ac9%3A4c%3A56%3A12%3A6c%3Ace%3Af2%3A10%3Aee%3A0f%3A3e%3A41%3Afe%2Cd8%3A0e%3A4d%3Ad3%3Ad7%3A00%3Ad7%3Aaa%3A8f%3A69%3A9f%3Aec%3Aaf%3A90%3Ab3%3A16%2C78%3Ae3%3Ac6%3Ad0%3A2d%3A4c%3Af8%3A3e%3A87%3A8c%3Abf%3A34%3Ad6%3A72%3A6f%3A46%2C8b%3A75%3A88%3A08%3A41%3A78%3A11%3A5b%3A49%3A68%3A11%3A42%3A64%3A12%3A6d%3A49%2C3e%3A75%3A5f%3A41%3A69%3Ad1%3A67%3A42%3A5e%3Ad1%3A03%3Adb%3Ac8%3A04%3A90%3A84&values=142337%2C39179%2C34007%2C27799%2C21855&title=SSH%20keys%20reused%20across%20the%20internet%20%28port%3A22%29&unit=hosts" width="780" alt="tls-and-ssh-fingerprints"></a>

Die Facette `ssh.fingerprint` zählt Hosts nach dem Public Key, den ihr SSH-Server anbietet. Wenn wenige Fingerprints die Verteilung dominieren, bedeutet das, dass sehr viele Hosts denselben Private Key verwenden.

Das ist aus zwei Gründen relevant. Es ist ein Sicherheitsproblem, denn eine einzige Kompromittierung, ein geleaktes Backup oder eine ausgemusterte Maschine, öffnet Tausende Hosts auf einmal, und diese Hosts werden für Angreifer wie Verteidiger ununterscheidbar. Es ist aber auch ein Werkzeug fürs Fingerprinting, denn ein Host, der einen weit verbreiteten Schlüssel anbietet, ist trivial zu identifizieren, und die gesamte Population lässt sich zählen und verfolgen.

## Warum beide Schnitte für die Asset-Inventarisierung zählen

Zusammen machen sie aus einer Liste von Hosts eine Liste von Implementierungen. Der TLS-Fingerprint sagt, welcher Stack die Verbindung terminiert, und der SSH-Fingerprint sagt, welchen Schlüssel der Host verwendet und zu welcher Population er damit gehört.

Zwei Hosts können von außen identisch aussehen – gleicher Port, gleiches Banner, gleiches Zertifikat – und sich trotzdem in beiden Punkten unterscheiden. Die meisten Asset-Inventare hören beim Zertifikat auf. Dies sind die nächsten beiden Fragen.

## Einschränkungen

Fingerprints identifizieren die Implementierung, nicht die Version, sodass ein gepatchter und ein ungepatchter Build desselben Stacks denselben Fingerprint haben. JARM-Werte hängen von der Bibliotheksversion und deren Konfiguration ab, und bei manchen Stacks lässt sich der Fingerprint per Konfiguration ändern. Und wie sich Fingerprints verteilen, hängt davon ab, welche Stacks beliebt sind, nicht davon, welche sicher sind.

> Zum Reproduzieren: `x shodan host count -f ssl.jarm 'port:443'` und `x shodan host count -f ssh.fingerprint 'port:22'`. Denken Sie daran, dass `-f` vor der Query steht, siehe x-cmd/x-cmd#515.
