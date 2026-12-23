# 포트, 네트워크, 운영체제

## 포트 롱테일은 핑거프린트입니다

포트 분포는 흔히 지루한 것으로 치부됩니다. 당연히 80과 443이 압도적이니까요. 흥미로운 부분은 꼬리입니다.

```text
https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

80과 443 뒤에는 888, 5000, 5001, 2052, 2082, 2083, 2086, 2087, 2095, 2096, 8080, 8443, 8880 같은 대체 HTTP 포트가 길게 늘어서 있습니다.

아무렇게나 고른 포트가 아닙니다. 포트 8880과 8443은 특정 패널과 프록시 스택의 기본값입니다. nginx 앞단의 비표준 HTTP 포트는 대개 셋 중 하나를 뜻합니다. 관리 패널이거나, 터널 또는 프록시이거나, 기본 포트를 일부러 피하려는 시도입니다. 어느 쪽이든 접속해 보기도 전에 포트 번호가 어떤 스택이 돌아가는지 알려 줍니다.

그래서 포트 분포는 목록으로 나열하기보다 차트로 그려 볼 가치가 있습니다. 포트 분포는 해당 모집단의 배포 관행을 보여 주는 핑거프린트이며, 배포 관행은 공격 표면과 직결됩니다.

## 어느 네트워크가 노출을 안고 있는가

```text
https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

```text
https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

ASN 관점은 질문의 나머지 절반에 답합니다. 무엇이 노출되어 있는가가 아니라 누가 노출하고 있는가입니다.

눈에 띄는 것은 포트 445의 SMB입니다. 인터넷에 노출된 포트 가운데 파급력이 가장 크고 대부분의 랜섬웨어 및 웜 공격 캠페인의 근간이 되는데, 그 노출은 소수의 대형 호스팅 사업자에 심하게 집중되어 있습니다. 바로 그 사업자들이 모든 abuse 보고서의 상위에 등장합니다. 이는 우연이 아니라 공급망 차원에서 읽어야 할 관찰 결과입니다.

nginx의 ASN 분포는 더 넓게 퍼져 있는데, 누구나 운영하는 범용 서버라는 nginx의 성격과 맞아떨어집니다.

## 어떤 운영체제가 돌아가고 있는가

```text
https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

OS별 HTTPS 호스트입니다. Windows Server의 점유율은 예상보다 작을 수 있는데, 이는 지난 10년간의 컨테이너화를 반영합니다. 443에 노출된 것 대부분은 Linux이며, 그 Linux의 상당수는 호스트가 아니라 컨테이너 이미지입니다.

## 이 조합이 자산 인벤토리에 유용한 이유

세 가지 단면을 함께 놓고 보면 다른 방법으로는 정말 얻기 어려운 그림이 나옵니다. 포트 단면은 호스트가 어떤 스택을 돌리는지 알려 줍니다. 관리 패널인지, 프록시인지, 평범한 웹 서버인지 말입니다. ASN 단면은 상대하는 운영 주체가 누구인지 알려 줍니다. OS 단면은 기술적으로 무엇을 상대하고 있는지 알려 줍니다.

흥미로운 결과는 이들의 교차곱에서 나옵니다. 한 ASN에 SMB 노출이 대량으로 몰려 있다면 그 사업자의 고객들에 관한 이야기입니다. 여러 ASN에 걸쳐 포트 8880이 대량으로 나타난다면 어떤 소프트웨어 패널의 기본 설정에 관한 이야기입니다. 둘 다 교차 지점에서만 보입니다.

## 주의 사항

포트와 제품 정보는 Shodan이 관측한 것이며, 프록시 뒤에 있거나 비표준 구성을 쓰는 서비스는 예상과 다르게 분류될 수 있습니다. 포트 facet은 전체 분포가 아니라 개수 기준 상위 5개만 반환하므로, 상위 5개를 벗어난 롱테일은 여기서 보이지 않습니다. ASN 집계는 대형 사업자가 지배하는데, 정작 흥미로운 예외들이 바로 잘려 나가는 부분입니다.

> 재현 방법: `x shodan host count -f port 'product:nginx'`를 실행하고, `-f asn`과 `-f os`로도 똑같이 실행합니다. `-f`는 쿼리 앞에 와야 합니다. x-cmd/x-cmd#515를 참조하세요.
