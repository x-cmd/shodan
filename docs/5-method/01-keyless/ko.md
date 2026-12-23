# 키 없이 가는 길

## 위의 내용은 모두 키가 필요했습니다. 이건 아닙니다.

Shodan의 메인 API를 쓰려면 계정과 API key가 필요합니다. 그런데 두 번째 엔드포인트인 `internetdb.shodan.io`가 있습니다. 키도, 계정도, rate limit 협상도 없이 단일 호스트에 대해 같은 형태의 데이터를 반환합니다.

```sh
curl -s https://internetdb.shodan.io/1.1.1.1
```

```json
{"cpes":["cpe:/a:cloudflare:cloudflare"],
 "hostnames":["one.one.one.one","wtby.wlc.theeyecaregroup.com"],
 "ip":"1.1.1.1",
 "ports":[53,69,80,443,2053,2082,2087,2096,8080,8443,8880],
 "tags":["pqc"],
 "vulns":[]}
```

IP당 curl 한 번, 인터페이스는 그게 전부입니다.

## 잘 알려진 호스트 10곳의 호스트별 오픈 포트

```text
https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports
```

<a href="https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports"><img src="https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports" width="780" alt="the-keyless-path"></a>

## 같은 호스트 10곳의 포트 빈도

```text
https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts
```

<a href="https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts"><img src="https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts" width="780" alt="the-keyless-path"></a>

## 샘플이 보여 주는 것

두 호스트, 즉 포트 13개가 열린 Cloudflare의 `104.16.0.1`과 12개가 열린 `162.159.1.1`에는 대체 HTTP 포트가 빠짐없이 모여 있습니다. 2052, 2082, 2083, 2086, 2087, 2095, 2096, 8080, 8443, 8880입니다. 이는 Cloudflare의 Spectrum 및 프록시 포트인데, 어떤 포트를 열지 논의할 때는 결코 거론되지 않는 바로 그 포트들입니다.

반대쪽 끝에 있는 `8.8.8.8`과 `13.107.42.14`는 각각 포트 2개만 노출합니다. 2개에서 13개에 이르는 편차는 해당 조직보다는 그 조직이 운영하는 제품과, 그 제품을 얼마나 커스터마이징했는지를 말해 줍니다.

## 언제 어느 것을 쓸까

주소 목록, 유출된 자격 증명 목록, 피싱 대상 목록, 침해 대응 목록을 넘겨받아 빠르게 트리아지하고 싶다면 internetdb를 쓰십시오. 설정이 전혀 필요 없으므로 가장 빠른 1차 점검 수단입니다. 스크립트를 작성하면서 의존성 없는 확인 방법이 필요할 때, 그리고 집계 없이 호스트별 답을 원할 때도 적합합니다.

집계가 필요하면 인증 API를 쓰십시오. 이 사이트의 핵심이 바로 집계입니다. facet별 분류에는 쿼리와 facets 파라미터를 지정한 `/shodan/host/count`가 필요합니다. 113개월 치 추세 데이터와 스캔 엔드포인트를 이용할 때, 그리고 샘플이 아니라 개수가 필요할 때도 인증 API가 있어야 합니다.

## 직접 집계하는 스크립트

엔드포인트가 워낙 단순해서, IP 목록의 전체 그림을 그리는 데는 15줄 정도면 됩니다.

```sh
for ip in $(cat ips.txt); do
  curl -s "https://internetdb.shodan.io/$ip"
done | jq -r '.ports[]?' | sort | uniq -c | sort -rn
```

여기에 jq 그룹화를 조금 더하면 새 벤더의 대역, 고객의 자산, 유출 목록 등 어떤 주소 집합이든 계정 없이 몇 초 만에 포트 히스토그램을 얻을 수 있습니다.

## 주의 사항

internetdb는 Shodan 인덱스의 일부만 다룹니다. 가장 자주 조회되는 필드에 최적화되어 있으며 facet, 추세, 스캔 기능은 제공하지 않습니다. Shodan 인덱스에 없는 호스트는 `{"detail":"Not Found"}`를 반환하는데, 이는 해당 호스트에 대한 정보가 없다는 뜻이지 호스트가 다운되었다는 뜻이 아닙니다. 둘은 전혀 다른 주장입니다. 또한 이 데이터는 Shodan이 그 호스트를 마지막으로 스캔한 시점의 스냅샷이므로 몇 달 전 것일 수 있습니다.

> 재현 방법: 임의의 IP 목록을 `curl -s https://internetdb.shodan.io/<ip>`로 순회하면서 `ports` 배열을 집계합니다.
