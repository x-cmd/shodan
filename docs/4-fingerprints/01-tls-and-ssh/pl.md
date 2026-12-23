# Fingerprinty TLS i SSH

## Problem z certyfikatami

Certyfikat TLS mówi ci, kto się przedstawia. Nie mówi, co terminuje połączenie. To dwa różne pytania, a we współczesnym internecie odpowiedzi na nie często się różnią.

Host serwujący stronę przez CDN przedstawia certyfikat CDN, w pełni prawidłowy certyfikat dla domeny, o którą prosisz. Za nim może stać nginx, Apache, aplikacja w Go, deweloperski serwer Flask w Pythonie albo czteroletni appliance z domyślnym stosem TLS. We wszystkich tych przypadkach certyfikat jest identyczny.

Żeby się dowiedzieć, co naprawdę tam siedzi, trzeba zrobić fingerprint samego handshake'u.

## JARM: fingerprinting stosu TLS

```text
https://x-cmd.com/draw?type=hbar&labels=00000000000000000000000000000000000000000000000000000000000000%2C29d29d00029d29d00041d41d00041dcb3f8752a2d70d1dbf446fc46ab5df96%2C29d29d00029d29d21c29d29d29d29dab965d4179316d1f3a3c5dbe7d8829db%2C29d29d00029d29d00029d29d29d29da8f16e8f0a21d89b06fef5080cbd1b2a%2C29d29d00029d29d21c41d41d00041d0fc7ac8335432249e8becb757baaacec&values=9716808%2C4035455%2C2432295%2C2148551%2C1712644&title=TLS%20JARM%20fingerprint%20share%20%28port%3A443%29&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=00000000000000000000000000000000000000000000000000000000000000%2C29d29d00029d29d00041d41d00041dcb3f8752a2d70d1dbf446fc46ab5df96%2C29d29d00029d29d21c29d29d29d29dab965d4179316d1f3a3c5dbe7d8829db%2C29d29d00029d29d00029d29d29d29da8f16e8f0a21d89b06fef5080cbd1b2a%2C29d29d00029d29d21c41d41d00041d0fc7ac8335432249e8becb757baaacec&values=9716808%2C4035455%2C2432295%2C2148551%2C1712644&title=TLS%20JARM%20fingerprint%20share%20%28port%3A443%29&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=00000000000000000000000000000000000000000000000000000000000000%2C29d29d00029d29d00041d41d00041dcb3f8752a2d70d1dbf446fc46ab5df96%2C29d29d00029d29d21c29d29d29d29dab965d4179316d1f3a3c5dbe7d8829db%2C29d29d00029d29d00029d29d29d29da8f16e8f0a21d89b06fef5080cbd1b2a%2C29d29d00029d29d21c41d41d00041d0fc7ac8335432249e8becb757baaacec&values=9716808%2C4035455%2C2432295%2C2148551%2C1712644&title=TLS%20JARM%20fingerprint%20share%20%28port%3A443%29&unit=hosts" width="780" alt="tls-and-ssh-fingerprints"></a>

JARM to fingerprint aktywny. Działa tak, że wysyła celowo zniekształcony komunikat TLS ClientHello i obserwuje reakcję serwera. Wzorzec odpowiedzi, czyli które zestawy szyfrów są oferowane i w jakiej kolejności, jakie pojawiają się rozszerzenia i jak formatowane są błędy, zależy od implementacji TLS po stronie serwera. Dwa serwery z różnymi stosami dają różne wartości JARM, nawet gdy serwują identyczną treść z identycznymi certyfikatami.

Rozkład pokazuje, jak duża to koncentracja: garstka fingerprintów obejmuje miliony hostów. Każdy z nich to odrębna implementacja TLS wdrożona na masową skalę i każdy ma własne dziwactwa, błędy i mitygacje.

W praktyce pozwala to policzyć, ile faktycznych implementacji kryje się za jedną pozorną usługą, ustalić, które biuletyny bezpieczeństwa dotyczą każdej z nich, i oflagować każdy host, którego fingerprint nie pasuje do deklarowanego stosu.

Istnieje pokrewny facet, `ssl.ja3s`, który zamiast tego robi fingerprint strony klienta, co przydaje się do identyfikowania, jakie oprogramowanie się z tobą łączy.

## Fingerprinty kluczy SSH: ilu dzieli jeden klucz

```text
https://x-cmd.com/draw?type=hbar&labels=2f%3A1c%3A34%3Ac9%3A4c%3A56%3A12%3A6c%3Ace%3Af2%3A10%3Aee%3A0f%3A3e%3A41%3Afe%2Cd8%3A0e%3A4d%3Ad3%3Ad7%3A00%3Ad7%3Aaa%3A8f%3A69%3A9f%3Aec%3Aaf%3A90%3Ab3%3A16%2C78%3Ae3%3Ac6%3Ad0%3A2d%3A4c%3Af8%3A3e%3A87%3A8c%3Abf%3A34%3Ad6%3A72%3A6f%3A46%2C8b%3A75%3A88%3A08%3A41%3A78%3A11%3A5b%3A49%3A68%3A11%3A42%3A64%3A12%3A6d%3A49%2C3e%3A75%3A5f%3A41%3A69%3Ad1%3A67%3A42%3A5e%3Ad1%3A03%3Adb%3Ac8%3A04%3A90%3A84&values=142337%2C39179%2C34007%2C27799%2C21855&title=SSH%20keys%20reused%20across%20the%20internet%20%28port%3A22%29&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=2f%3A1c%3A34%3Ac9%3A4c%3A56%3A12%3A6c%3Ace%3Af2%3A10%3Aee%3A0f%3A3e%3A41%3Afe%2Cd8%3A0e%3A4d%3Ad3%3Ad7%3A00%3Ad7%3Aaa%3A8f%3A69%3A9f%3Aec%3Aaf%3A90%3Ab3%3A16%2C78%3Ae3%3Ac6%3Ad0%3A2d%3A4c%3Af8%3A3e%3A87%3A8c%3Abf%3A34%3Ad6%3A72%3A6f%3A46%2C8b%3A75%3A88%3A08%3A41%3A78%3A11%3A5b%3A49%3A68%3A11%3A42%3A64%3A12%3A6d%3A49%2C3e%3A75%3A5f%3A41%3A69%3Ad1%3A67%3A42%3A5e%3Ad1%3A03%3Adb%3Ac8%3A04%3A90%3A84&values=142337%2C39179%2C34007%2C27799%2C21855&title=SSH%20keys%20reused%20across%20the%20internet%20%28port%3A22%29&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=2f%3A1c%3A34%3Ac9%3A4c%3A56%3A12%3A6c%3Ace%3Af2%3A10%3Aee%3A0f%3A3e%3A41%3Afe%2Cd8%3A0e%3A4d%3Ad3%3Ad7%3A00%3Ad7%3Aaa%3A8f%3A69%3A9f%3Aec%3Aaf%3A90%3Ab3%3A16%2C78%3Ae3%3Ac6%3Ad0%3A2d%3A4c%3Af8%3A3e%3A87%3A8c%3Abf%3A34%3Ad6%3A72%3A6f%3A46%2C8b%3A75%3A88%3A08%3A41%3A78%3A11%3A5b%3A49%3A68%3A11%3A42%3A64%3A12%3A6d%3A49%2C3e%3A75%3A5f%3A41%3A69%3Ad1%3A67%3A42%3A5e%3Ad1%3A03%3Adb%3Ac8%3A04%3A90%3A84&values=142337%2C39179%2C34007%2C27799%2C21855&title=SSH%20keys%20reused%20across%20the%20internet%20%28port%3A22%29&unit=hosts" width="780" alt="tls-and-ssh-fingerprints"></a>

Facet `ssh.fingerprint` zlicza hosty według klucza publicznego oferowanego przez ich serwer SSH. Jeśli w rozkładzie dominuje niewielka liczba fingerprintów, to znaczy, że duża liczba hostów dzieli ten sam klucz prywatny.

Ma to znaczenie z dwóch powodów. Po pierwsze to problem bezpieczeństwa, bo jedna kompromitacja, wyciek backupu albo wycofana z użytku maszyna otwiera tysiące hostów naraz, a hosty te stają się nierozróżnialne zarówno dla atakującego, jak i dla obrońcy. Po drugie to narzędzie do fingerprintingu, bo host oferujący szeroko współdzielony klucz można zidentyfikować w trywialny sposób, a całą populację da się policzyć i śledzić.

## Dlaczego oba przekroje są ważne w inwentaryzacji zasobów

Razem zamieniają listę hostów w listę implementacji. Fingerprint TLS mówi, jaki stos terminuje połączenie, a fingerprint SSH mówi, jakiego klucza używa host, a więc do której populacji należy.

Dwa hosty mogą z zewnątrz wyglądać identycznie, ten sam port, ten sam banner, ten sam certyfikat, i mimo to różnić się pod oboma tymi względami. Większość inwentaryzacji zasobów kończy się na certyfikacie. Oto dwa kolejne pytania.

## Zastrzeżenia

Fingerprinty identyfikują implementację, a nie wersję, więc załatany i niezałatany build tego samego stosu mają wspólny fingerprint. Wartości JARM zależą od wersji biblioteki i jej konfiguracji, a w niektórych stosach konfiguracją można zmienić fingerprint. Z kolei o kształcie rozkładu fingerprintów decyduje to, które stosy są popularne, a nie to, które są bezpieczne.

> Odtwórz: `x shodan host count -f ssl.jarm 'port:443'` i `x shodan host count -f ssh.fingerprint 'port:22'`. Pamiętaj, że `-f` podaje się przed zapytaniem, zobacz x-cmd/x-cmd#515.
