# CISA Known Exploited Vulnerabilities(悪用が確認された脆弱性カタログ)

## KEV リストの正体

CISA の Known Exploited Vulnerabilities カタログは、脆弱性データベースでも深刻度リストでもありません。パッチ適用命令です。掲載が意味するのは、「実環境で悪用されている証拠があり、米国連邦機関はこの期日までにパッチを適用しなければならない」ということです。

リストに載っているという事実が示すのは悪用の有無であって、バグがどれほど深刻かではありません。中には CVSS 4.0 のものもありますし、他がすべてパッチされた結果、ようやく悪用できるようになった技術的負債もあります。カタログの掲載件数は 1,762 件です。

## ベンダー別

```text
https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs"><img src="https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs" width="780" alt="cisa-known-exploited-vulnera"></a>

## ベンダー別(ランサムウェアの有無で分割)

```text
https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs
```

<a href="https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs"><img src="https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs" width="780" alt="cisa-known-exploited-vulnera"></a>

1,762 件のうち 361 件が `knownRansomwareCampaignUse = Known` となっています。

## 1 つ目のグラフの読み方

Microsoft が 390 件で圧倒的首位ですが、この数字は実態以上に大きく見えています。Microsoft は個別にバージョン管理されるコンポーネントを何十も出荷しており、それぞれに独自のパッチサイクルがあり、それぞれが独自の CVE を生みます。製品の裾野が広い大手ベンダーは、ベンダー別の件数では必ず上位に来ます。続くのは Cisco(101)、Apple(95)、Adobe(83)で、この 3 社の製品はいずれも、顧客が更新経路を自分で管理できないアプライアンスかエンドポイントソフトウェアです。

## 2 つ目のグラフの読み方

より興味深い切り口は、KEV が最も多いのは誰かではなく、今まさに金儲けに使われているのは誰か、です。

Fortinet は 14 件で、その半数以上がランサムウェアに関連しています。SonicWall は 13 件で、ランサムウェアの割合が高めです。Ivanti は 12 件で、過半数がランサムウェア関連です。Oracle は 13 件です。

これらは VPN コンセントレーター、ファイアウォール、エッジアプライアンスであり、まさにランサムウェア攻撃者が侵入口にする類の機器です。インターネットに面し、認証情報を抱え、更新経路がサポート契約を通るためにパッチが当たらないまま放置されがちです。

つまり、重要なのはこの 2 つを組み合わせて見ることです。KEV への掲載は、その製品が悪用されているかどうかを教えてくれます。ランサムウェアの列は、その悪用がどう金に換えられているかを教えてくれます。エッジアプライアンスでは両者は実質同じことになりますが、コンシューマー向けソフトウェアではまったく別物です。

1 つ目の列にあって 2 つ目にない製品は、アクセス権の獲得、諜報、ボットネットのために悪用されています。両方にある製品は、金のために悪用されています。

## これに 1 ページを割く価値がある理由

KEV カタログは公開されていて、無料で、毎日更新され、そしてほとんどの人にとってはまったく読めたものではありません。12 列の CSV です。これを図にすることこそが肝心なのです。誰も読まない規制当局の命令一覧が、ネットワークチームが会議の場で行動に移せるグラフに変わります。

自組織のパッチ未適用分を同じ 2 列に当てはめれば、どの組織の脆弱性管理にも同じグラフが使えます。

## 注意点

KEV カタログの対象は米国連邦政府の範囲です。内容は米国の機関に通知される情報を反映したもので、世界中の悪用状況を網羅した調査ではありません。「ランサムウェア関連」とは、CISA がそのキャンペーンについて帰属を特定しているという意味であり、それが唯一の悪用のされ方だということではありません。また、ベンダー別の件数はセキュリティ体制ではなく、製品の裾野の広さを反映しています。

> 再現方法: `x kev ls` を実行すると、CISA の `known_exploited_vulnerabilities.csv` を直接取得します。カタログには `knownRansomwareCampaignUse`、`dueDate`、`requiredAction`、`cwes` を含む 12 列があります。
