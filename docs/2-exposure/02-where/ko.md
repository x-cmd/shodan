# 노출은 어디에 있는가

## 서로 다른 두 가지 질문

"이 제품이 여기에 배포되어 있는가?"와 "악용이 여기에서 발생하는가?"는 같은 질문처럼 들립니다. 그러나 같지 않고 답도 다르며, 그래서 이 페이지에서는 둘 다 보여 드립니다.

제품 지리는 특정 소프트웨어를 구동하는 서버가 물리적으로 어디에 있는지를 말하며, 이는 시장 구조에 관한 사실입니다. 누가, 어디에서, 어느 정도의 밀도로 호스팅하는가의 문제입니다. 악용 지리는 위험한 프로토콜을 구동하는 호스트가 실제로 어디에 자리 잡고 있는지를 말하며, 이는 재판매와 악용에 관한 사실입니다. 어느 네트워크가 악용되는 트래픽을 실어 나르는지, 어느 제공업체가 이를 기꺼이 호스팅하는지의 문제입니다.

## 제품 지리: 국가별 nginx

```text
https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

관측 가능한 nginx 호스트는 5,690만 대이며 분포는 심하게 편중되어 있습니다. 미국, 중국, 홍콩 세 곳만으로도 매우 큰 비중을 차지합니다.

그중에서도 홍콩은 단연 눈에 띄며, 어깨를 으쓱하고 넘길 것이 아니라 설명이 필요합니다. 작은 지역에 노출된 서버가 불균형하게 많은 것은 홍콩 사용자에 관한 우연이 아니라 홍콩 호스팅 시장에 관한 사실입니다. 작고 저렴하며 수시로 설정되는 서버가 엄청난 밀도로 몰려 있고, 그중 상당수는 운영자가 설치한 소프트웨어라면 무엇이든 그대로 구동합니다. 이는 "bulletproof hosting" 논의와 같은 양상이며, 수치도 이에 부합합니다.

## 악용 지리: telnet과 RDP

```text
https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

```text
https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

telnet 노출은 절대 수치로는 115만 대에 불과하며, RDP는 약 240만 대입니다. 둘 다 침해 사고 분석 보고서에 거듭 등장하는 포트이고, 둘 다 nginx와는 다르게 분포합니다. 사람들이 그 프로토콜을 어디에서 쓰는지가 아니라 어느 네트워크가 결국 그것을 실어 나르게 되는지에 따라 분포가 갈립니다.

운영상의 결론은 분명합니다. blocklist를 작성한다면 악용 지리가 필요하고, 시장 규모를 추산하거나 배포를 계획한다면 제품 지리가 필요합니다. 한쪽 데이터로 다른 쪽 질문에 답하는 것은 흔하면서도 대가가 큰 실수입니다.

## Shodan의 국가 데이터로 알 수 있는 것과 없는 것

`country`는 IP의 지리적 위치(geolocation)이며, 클라우드 및 CDN 대역의 경우에는 운영자의 위치가 아니라 할당 위치를 가리킵니다. Cloudflare 대역은 한 국가에 등록되어 있지만 전 세계에 서비스를 제공합니다. 이 집계는 Shodan에서 관측 가능한 수치이므로 스캔 커버리지가 촘촘한 국가가 과대 대표됩니다. 또한 어느 쪽 분류도 서비스를 이용하는 사람들에 대해서는 아무것도 알려 주지 않는데, 어차피 그것이 알고 싶은 경우는 거의 없습니다.

> 재현: `x shodan host count -f country 'product:nginx'`를 실행하되 인수 순서에 유의하십시오. `-f`는 쿼리 앞에 옵니다. 이 순서 제약은 현재 모듈의 버그이며 x-cmd/x-cmd#515에서 추적 중입니다.
