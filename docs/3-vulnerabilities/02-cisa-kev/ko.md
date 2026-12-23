# CISA Known Exploited Vulnerabilities

## KEV 목록의 실체

CISA의 Known Exploited Vulnerabilities 카탈로그는 취약점 데이터베이스도, 심각도 순위표도 아닙니다. 패치 명령입니다. 항목 하나가 올라왔다는 것은 실제 환경에서 악용되고 있다는 증거가 있으며, 미국 연방 기관은 정해진 날짜까지 반드시 패치해야 한다는 뜻입니다.

목록에 올랐다는 사실은 악용 여부를 말해 줄 뿐, 버그가 얼마나 심각한지를 말해 주지는 않습니다. 어떤 항목은 CVSS 4.0이고, 어떤 항목은 다른 것들이 모두 패치되고 나서야 비로소 악용할 수 있게 된 기술 부채입니다. 카탈로그에는 1,762개 항목이 있습니다.

## 벤더별

```text
https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs"><img src="https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs" width="780" alt="cisa-known-exploited-vulnera"></a>

## 벤더별, 랜섬웨어 여부로 구분

```text
https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs
```

<a href="https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs"><img src="https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs" width="780" alt="cisa-known-exploited-vulnera"></a>

1,762개 항목 중 361개에 `knownRansomwareCampaignUse = Known`이 표시되어 있습니다.

## 첫 번째 차트 읽기

Microsoft가 390개 항목으로 압도적이지만, 이 숫자는 실상보다 부풀려 보이는 면이 있습니다. Microsoft는 버전이 따로 관리되는 컴포넌트를 수십 개 출시하고, 각각 자체 패치 주기가 있으며, 각각에서 별도의 CVE가 나옵니다. 제품 범위가 넓은 대형 벤더는 벤더별 건수에서 언제나 1위를 차지하기 마련입니다. 그 뒤를 Cisco(101), Apple(95), Adobe(83)가 잇는데, 세 곳 모두 고객이 업데이트 경로를 통제할 수 없는 어플라이언스나 엔드포인트 소프트웨어입니다.

## 두 번째 차트 읽기

더 흥미로운 관점은 누가 KEV를 가장 많이 보유했느냐가 아니라, 누가 실제로 돈벌이에 이용되고 있느냐입니다.

Fortinet은 14개 항목 중 절반 이상이 랜섬웨어와 연관되어 있습니다. SonicWall은 13개 항목에 랜섬웨어 비중이 높습니다. Ivanti는 12개 항목이며 그중 대다수가 랜섬웨어와 연관되어 있습니다. Oracle은 13개입니다.

이들은 VPN 집선 장비, 방화벽, 엣지 어플라이언스로, 랜섬웨어 운영자가 침투 경로로 삼는 바로 그 부류의 장비입니다. 인터넷에 노출되어 있고, 자격 증명을 보유하며, 업데이트 경로가 지원 계약을 거쳐야 해서 패치되지 않은 채 방치되는 일이 잦습니다.

그러니 핵심은 두 정보를 짝지어 보는 데 있습니다. KEV 등재 여부는 제품이 악용되고 있는지를 알려 줍니다. 랜섬웨어 열은 그 악용이 어떻게 돈벌이로 이어지는지를 알려 줍니다. 엣지 어플라이언스에서는 이 둘이 사실상 같은 것이 되고, 소비자용 소프트웨어에서는 전혀 다른 것이 됩니다.

첫 번째 열에는 있지만 두 번째 열에는 없는 제품은 접근 권한 확보, 첩보 활동, 봇넷을 목적으로 악용되고 있는 것입니다. 양쪽에 모두 있는 제품은 돈을 노린 악용 대상입니다.

## 따로 한 페이지를 할애할 가치가 있는 이유

KEV 카탈로그는 공개되어 있고 무료이며 매일 갱신되지만, 대부분의 사람에게는 도무지 읽을 수가 없는 자료입니다. 열이 12개인 CSV이기 때문입니다. 이를 그림으로 보여 주는 것이 바로 핵심입니다. 아무도 읽지 않는 규제 명령 목록이, 네트워크 팀이 회의 자리에서 바로 조치를 결정할 수 있는 차트가 됩니다.

패치 백로그를 같은 두 열에 대응시키면, 어느 조직이든 자체 취약점 관리에 같은 차트를 활용할 수 있습니다.

## 주의 사항

KEV 카탈로그의 적용 범위는 미국 연방입니다. 그 내용은 미국 기관에 통지되는 사항을 반영한 것이며, 전 세계 악용 사례를 전수 조사한 것이 아닙니다. "랜섬웨어 연관"은 CISA가 해당 캠페인에 대한 귀속 근거를 확보했다는 뜻이지, 그것이 유일한 악용 방식이라는 뜻은 아닙니다. 또한 벤더별 건수는 보안 태세가 아니라 제품 범위의 넓이를 반영합니다.

> 재현 방법: `x kev ls`를 실행하면 CISA의 `known_exploited_vulnerabilities.csv`를 직접 가져옵니다. 카탈로그에는 `knownRansomwareCampaignUse`, `dueDate`, `requiredAction`, `cwes`를 포함한 12개 열이 있습니다.
