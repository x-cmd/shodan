# Shodan이 측정하는 것, 그리고 이 페이지가 그것으로 하는 일

## Shodan과 검색 엔진의 차이

웹 검색 엔진은 페이지에 무슨 말이 적혀 있는지를 묻습니다. Shodan은 무엇이 실행되고 있는지를 묻습니다. 호스트에 접속해 밖으로 노출된 것, 즉 열린 포트, 각 서비스가 보내는 배너, TLS 인증서, HTTP 헤더, 운영체제 핑거프린트를 살펴봅니다. 페이지의 색인은 없고, 호스트와 그 호스트가 실행하는 서비스의 색인이 있습니다.

그래서 검색 결과도 키워드가 아니라 **facet**을 중심으로 구성됩니다. facet은 결과 집합을 나눠 볼 수 있는 하나의 차원이며, Shodan은 39개를 제공합니다.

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

이것은 인터넷의 스키마라고 보면 됩니다. 어디에 있는지(`country`, `city`, `asn`, `org`, `isp`), 무엇을 실행하는지(`port`, `product`, `version`, `cpe`), 무엇을 기반으로 하는지(`os`), 무엇을 서비스하는지(`http.title`, `http.status`, `http.waf`), 어떤 암호 기술을 쓰는지(`ssl.jarm`, `ssl.ja3s`, `ssl.cert.*`, `ssl.version`), 어떤 키를 재사용하는지(`ssh.fingerprint`), 그리고 무엇이 문제인지(`vuln`)를 나타냅니다.

## 이 페이지가 메우는 빈틈

facet 분석 결과는 JSON으로 오는데, GitHub 이슈나 채팅 메시지, 블로그 글에 JSON을 던져 놓으면 사람들은 그냥 스크롤해 지나갑니다. 표에 담긴 숫자는 그보다 낫습니다. 그림은 더 낫습니다. 분포의 모양 자체가 발견인 경우가 많은데, JSON은 그 모양을 감추기 때문입니다.

그래서 이 사이트는 그 결과를 렌더링합니다. 스크린샷이 아니라, 데이터를 계속 쿼리할 수 있는 차트로 만듭니다. 여기서 차트는 파라미터가 그대로 적힌 URL이기 때문입니다.

중요한 것은 바로 이 마지막 속성입니다. URL을 편집할 수 있으면 쿼리도 편집할 수 있습니다. `product:nginx`를 `org:yourcompany`나 `net:10.0.0.0/8`로 바꾸면 같은 템플릿이 여러분의 공격 표면을 보여 주는 그림이 됩니다. Shodan 사용자라면 이 페이지 맨 아래의 facet 표를 메뉴 삼아 직접 해 볼 수 있습니다.

## 이 사이트의 나머지 부분을 읽는 법

**Exposure**는 인터넷에서 특정 서비스가 얼마나 많이 실행되고 있는지, 그것이 어떻게 변해 왔는지, 어디에 집중되어 있는지를 다룹니다. **Vulnerabilities**는 알려진 결함 중 어떤 것에 아직 접근이 가능한지, 그중 어떤 것이 의도적으로 악용되고 있는지를 다룹니다. **Fingerprints**는 인증서로는 알 수 없지만 TLS와 SSH 계층에서는 드러나는 것들을 다룹니다.

## 범위와 솔직한 한계

여기 실린 모든 수치는 **2026-10-29**에 Shodan API로 조회한 것이며, 시간이 지나면 달라집니다. Shodan은 자신이 스캔한 것을 셉니다. 따라서 커버리지는 인터넷 전수 조사가 아니라 Shodan의 스캔 인프라와 관측 지점에 따라 결정되는 속성입니다. 카운트는 정확한 총계가 아니라 자릿수 규모와 비율로 읽어야 합니다.

수치에 특정한 편향이 있는 경우에는 페이지에 명시합니다. IPv4 할당 수는 주소가 아니라 할당 건수이며, 국가별 분석은 소프트웨어가 사용되는 곳이 아니라 호스팅되는 곳을 반영합니다.

> CLI: `x shodan` — [x-cmd.com/mod/shodan](https://x-cmd.com/mod/shodan) 참조 데이터: [api.shodan.io](https://api.shodan.io) · [internetdb.shodan.io](https://internetdb.shodan.io), 키 불필요 facet 목록은 실시간으로 확인할 수 있습니다: `x shodan trend facets`
