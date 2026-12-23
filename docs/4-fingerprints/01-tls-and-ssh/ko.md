# TLS와 SSH 핑거프린트

## 인증서의 문제

TLS 인증서는 누가 자신을 내세우는지 알려 줍니다. 무엇이 연결을 종단하는지는 알려 주지 않습니다. 이 둘은 서로 다른 질문이며, 현대 인터넷에서는 답이 서로 다른 경우가 많습니다.

CDN을 통해 사이트를 제공하는 호스트는 CDN의 인증서, 즉 요청한 도메인에 대해 완벽하게 유효한 인증서를 제시합니다. 그 뒤에는 nginx가 있을 수도 있고, Apache, Go 애플리케이션, Python Flask 개발 서버, 또는 기본 TLS 스택을 그대로 쓰는 4년 된 어플라이언스가 있을 수도 있습니다. 이 모든 경우에 인증서는 똑같습니다.

실제로 무엇이 있는지 알아내려면 핸드셰이크 자체를 핑거프린팅해야 합니다.

## JARM: TLS 스택 핑거프린팅

```text
https://x-cmd.com/draw?type=hbar&labels=00000000000000000000000000000000000000000000000000000000000000%2C29d29d00029d29d00041d41d00041dcb3f8752a2d70d1dbf446fc46ab5df96%2C29d29d00029d29d21c29d29d29d29dab965d4179316d1f3a3c5dbe7d8829db%2C29d29d00029d29d00029d29d29d29da8f16e8f0a21d89b06fef5080cbd1b2a%2C29d29d00029d29d21c41d41d00041d0fc7ac8335432249e8becb757baaacec&values=9716808%2C4035455%2C2432295%2C2148551%2C1712644&title=TLS%20JARM%20fingerprint%20share%20%28port%3A443%29&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=00000000000000000000000000000000000000000000000000000000000000%2C29d29d00029d29d00041d41d00041dcb3f8752a2d70d1dbf446fc46ab5df96%2C29d29d00029d29d21c29d29d29d29dab965d4179316d1f3a3c5dbe7d8829db%2C29d29d00029d29d00029d29d29d29da8f16e8f0a21d89b06fef5080cbd1b2a%2C29d29d00029d29d21c41d41d00041d0fc7ac8335432249e8becb757baaacec&values=9716808%2C4035455%2C2432295%2C2148551%2C1712644&title=TLS%20JARM%20fingerprint%20share%20%28port%3A443%29&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=00000000000000000000000000000000000000000000000000000000000000%2C29d29d00029d29d00041d41d00041dcb3f8752a2d70d1dbf446fc46ab5df96%2C29d29d00029d29d21c29d29d29d29dab965d4179316d1f3a3c5dbe7d8829db%2C29d29d00029d29d00029d29d29d29da8f16e8f0a21d89b06fef5080cbd1b2a%2C29d29d00029d29d21c41d41d00041d0fc7ac8335432249e8becb757baaacec&values=9716808%2C4035455%2C2432295%2C2148551%2C1712644&title=TLS%20JARM%20fingerprint%20share%20%28port%3A443%29&unit=hosts" width="780" alt="tls-and-ssh-fingerprints"></a>

JARM은 능동 핑거프린트입니다. 의도적으로 잘못 구성한 TLS ClientHello를 보내고 서버의 반응을 관찰하는 방식으로 동작합니다. 어떤 cipher suite가 어떤 순서로 제시되는지, 어떤 확장이 나타나는지, 오류가 어떤 형식으로 구성되는지 같은 응답 패턴은 서버의 TLS 구현에 따라 결정됩니다. 서로 다른 스택을 실행하는 두 서버는 동일한 인증서로 동일한 콘텐츠를 제공하더라도 서로 다른 JARM 값을 생성합니다.

분포를 보면 얼마나 집중되어 있는지 알 수 있습니다. 소수의 핑거프린트가 수백만 개의 호스트를 차지합니다. 각각은 대규모로 배포된 별개의 TLS 구현이며, 저마다 고유한 특성과 버그, 완화 조치가 있습니다.

실무에서는 이를 통해 겉보기에 하나인 서비스 뒤에 실제 구현이 몇 개나 있는지 세고, 각 구현에 어떤 보안 권고가 해당하는지 파악하며, 핑거프린트가 표방하는 스택과 일치하지 않는 호스트를 표시할 수 있습니다.

관련 facet인 `ssl.ja3s`는 반대로 클라이언트 측을 핑거프린팅하며, 어떤 소프트웨어가 접속해 오는지 식별하는 데 유용합니다.

## SSH 키 핑거프린트: 몇 명이 하나의 키를 공유하는가

```text
https://x-cmd.com/draw?type=hbar&labels=2f%3A1c%3A34%3Ac9%3A4c%3A56%3A12%3A6c%3Ace%3Af2%3A10%3Aee%3A0f%3A3e%3A41%3Afe%2Cd8%3A0e%3A4d%3Ad3%3Ad7%3A00%3Ad7%3Aaa%3A8f%3A69%3A9f%3Aec%3Aaf%3A90%3Ab3%3A16%2C78%3Ae3%3Ac6%3Ad0%3A2d%3A4c%3Af8%3A3e%3A87%3A8c%3Abf%3A34%3Ad6%3A72%3A6f%3A46%2C8b%3A75%3A88%3A08%3A41%3A78%3A11%3A5b%3A49%3A68%3A11%3A42%3A64%3A12%3A6d%3A49%2C3e%3A75%3A5f%3A41%3A69%3Ad1%3A67%3A42%3A5e%3Ad1%3A03%3Adb%3Ac8%3A04%3A90%3A84&values=142337%2C39179%2C34007%2C27799%2C21855&title=SSH%20keys%20reused%20across%20the%20internet%20%28port%3A22%29&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=2f%3A1c%3A34%3Ac9%3A4c%3A56%3A12%3A6c%3Ace%3Af2%3A10%3Aee%3A0f%3A3e%3A41%3Afe%2Cd8%3A0e%3A4d%3Ad3%3Ad7%3A00%3Ad7%3Aaa%3A8f%3A69%3A9f%3Aec%3Aaf%3A90%3Ab3%3A16%2C78%3Ae3%3Ac6%3Ad0%3A2d%3A4c%3Af8%3A3e%3A87%3A8c%3Abf%3A34%3Ad6%3A72%3A6f%3A46%2C8b%3A75%3A88%3A08%3A41%3A78%3A11%3A5b%3A49%3A68%3A11%3A42%3A64%3A12%3A6d%3A49%2C3e%3A75%3A5f%3A41%3A69%3Ad1%3A67%3A42%3A5e%3Ad1%3A03%3Adb%3Ac8%3A04%3A90%3A84&values=142337%2C39179%2C34007%2C27799%2C21855&title=SSH%20keys%20reused%20across%20the%20internet%20%28port%3A22%29&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=2f%3A1c%3A34%3Ac9%3A4c%3A56%3A12%3A6c%3Ace%3Af2%3A10%3Aee%3A0f%3A3e%3A41%3Afe%2Cd8%3A0e%3A4d%3Ad3%3Ad7%3A00%3Ad7%3Aaa%3A8f%3A69%3A9f%3Aec%3Aaf%3A90%3Ab3%3A16%2C78%3Ae3%3Ac6%3Ad0%3A2d%3A4c%3Af8%3A3e%3A87%3A8c%3Abf%3A34%3Ad6%3A72%3A6f%3A46%2C8b%3A75%3A88%3A08%3A41%3A78%3A11%3A5b%3A49%3A68%3A11%3A42%3A64%3A12%3A6d%3A49%2C3e%3A75%3A5f%3A41%3A69%3Ad1%3A67%3A42%3A5e%3Ad1%3A03%3Adb%3Ac8%3A04%3A90%3A84&values=142337%2C39179%2C34007%2C27799%2C21855&title=SSH%20keys%20reused%20across%20the%20internet%20%28port%3A22%29&unit=hosts" width="780" alt="tls-and-ssh-fingerprints"></a>

`ssh.fingerprint` facet은 SSH 서버가 제시하는 공개 키를 기준으로 호스트를 집계합니다. 소수의 핑거프린트가 분포를 지배한다면 많은 호스트가 같은 개인 키를 공유한다는 뜻입니다.

이는 두 가지 이유에서 중요합니다. 우선 보안 문제입니다. 침해 한 번, 유출된 백업 하나, 폐기된 장비 한 대만으로도 수천 개의 호스트가 한꺼번에 뚫리고, 그 호스트들은 공격자에게도 방어자에게도 서로 구별되지 않게 됩니다. 또한 핑거프린팅 도구이기도 합니다. 널리 공유되는 키를 제시하는 호스트는 아주 쉽게 식별되며, 해당 호스트 집단의 수를 세고 추적할 수 있기 때문입니다.

## 자산 인벤토리에 두 관점이 모두 필요한 이유

이 둘을 함께 사용하면 호스트 목록이 구현 목록으로 바뀝니다. TLS 핑거프린트는 어떤 스택이 연결을 종단하는지 알려 주고, SSH 핑거프린트는 호스트가 어떤 키를 사용하는지, 따라서 어느 집단에 속하는지 알려 줍니다.

두 호스트는 포트, 배너, 인증서가 모두 같아 밖에서는 똑같아 보여도 이 두 가지 면에서는 다를 수 있습니다. 대부분의 자산 인벤토리는 인증서에서 멈춥니다. 이 두 가지가 그다음에 던져야 할 질문입니다.

## 주의 사항

핑거프린트는 버전이 아니라 구현을 식별하므로, 같은 스택의 패치된 빌드와 패치되지 않은 빌드는 핑거프린트가 같습니다. JARM 값은 라이브러리 버전과 설정에 따라 달라지며, 일부 스택은 설정으로 핑거프린트를 바꿀 수 있습니다. 또한 핑거프린트 분포는 어떤 스택이 안전한지가 아니라 어떤 스택이 인기 있는지에 따라 형성됩니다.

> 재현 방법: `x shodan host count -f ssl.jarm 'port:443'` 및 `x shodan host count -f ssh.fingerprint 'port:22'`. `-f`는 쿼리 앞에 와야 한다는 점에 유의하십시오. x-cmd/x-cmd#515를 참조하십시오.
