# ポート、ネットワーク、OS

## ポートのロングテールはフィンガープリントになる

ポート分布は退屈なものとして片付けられがちです。80 と 443 が大半を占めるのは当たり前だからです。面白いのはテールの部分です。

```text
https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

80 と 443 の後ろには、代替 HTTP ポートが長く並んでいます。888、5000、5001、2052、2082、2083、2086、2087、2095、2096、8080、8443、8880 です。

これらは適当に選ばれた番号ではありません。ポート 8880 と 8443 は、特定の管理パネルやプロキシスタックのデフォルトです。nginx の手前に非標準の HTTP ポートがある場合、たいていは管理パネル、トンネルまたはプロキシ、あるいはデフォルトポートを意図的に避けようとしている、の 3 つのいずれかです。いずれにせよ、接続する前からポート番号がどんなスタックが動いているかを教えてくれます。

だからこそ、ポート分布は一覧にするだけでなく、グラフ化する価値があります。ポート分布は、ある集団のデプロイ慣行を示すフィンガープリントであり、デプロイ慣行はアタックサーフェスに直結します。

## どのネットワークが露出を抱えているのか

```text
https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

```text
https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

ASN 別の集計は、問いのもう半分に答えます。何が露出しているかではなく、誰が露出させているかです。

際立っているのはポート 445 の SMB です。インターネット上で露出しているポートの中で最も深刻な影響をもたらすもので、ほとんどのランサムウェアやワームのキャンペーンを支える土台ですが、その露出は少数の大手ホスティングプロバイダーに大きく集中しています。そして同じプロバイダーが、あらゆる abuse レポートの上位に登場します。これは偶然ではなく、サプライチェーンに関する所見です。

nginx の ASN 分布はより広く分散しており、誰もが動かしている汎用サーバーという nginx の性格に合致しています。

## 世の中ではどんな OS が動いているのか

```text
https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

OS 別の HTTPS ホストです。Windows Server のシェアは予想より小さいかもしれません。これは過去 10 年のコンテナ化を反映しています。443 で露出しているものの大半は Linux であり、その Linux の多くはホストではなくコンテナイメージです。

## この組み合わせが資産インベントリに役立つ理由

3 つの切り口を合わせると、他の方法ではなかなか得られない全体像が見えてきます。ポートの切り口は、ホストがどのスタックを動かしているかを教えてくれます。管理パネルなのか、プロキシなのか、素の Web サーバーなのか。ASN の切り口は、相手がどの事業者なのかを教えてくれます。OS の切り口は、技術的に何を相手にしているのかを教えてくれます。

面白いのは、これらを掛け合わせた結果です。1 つの ASN に SMB の露出が大量に集まっていれば、それはそのプロバイダーの顧客に関する話です。多数の ASN にまたがってポート 8880 が大量に見つかれば、それはあるソフトウェアパネルのデフォルト設定に関する話です。どちらも、切り口が交差するところでしか見えません。

## 注意点

ポートと製品は Shodan が観測したものであり、プロキシの背後にあるサービスや非標準の構成のサービスは、想像どおりには分類されません。ポートのファセットが返すのは分布全体ではなく件数の上位 5 件なので、上位 5 件より先のロングテールはここでは見えません。ASN の件数は大手プロバイダーが大部分を占めており、切り捨てられるのはまさに興味深い例外の部分です。

> 再現方法：`x shodan host count -f port 'product:nginx'`、および `-f asn` と `-f os` で同様に実行します。`-f` はクエリの前に置く点に注意してください。x-cmd/x-cmd#515 を参照してください。
