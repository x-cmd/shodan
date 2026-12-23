# 露出はどこにあるのか

## 2つの異なる問い

「この製品はここに配備されているのか」と「不正利用はここから来ているのか」は、同じ問いのように聞こえます。しかし両者は別の問いで、答えも異なります。このページで両方を示すのはそのためです。

製品の地理は、あるソフトウェアを動かしているサーバーが物理的にどこにあるかを示します。これは市場構造、つまり誰が、どこで、どれほどの密度でホスティングしているかに関する事実です。不正利用の地理は、危険なプロトコルを動かしているホストが実際にどこに存在するかを示します。こちらは再販と不正利用、つまり悪用されるトラフィックをどのネットワークが運び、どの事業者がそのホスティングを引き受けているかに関する事実です。

## 製品の地理：国別の nginx

```text
https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

観測可能な nginx ホストは5690万台で、分布は大きく偏っています。米国、中国、香港の3つだけで非常に大きな割合を占めています。

中でも香港は際立っており、肩をすくめて済ませず、説明を加える価値があります。小さな地域が不釣り合いに多くの露出サーバーを抱えているのは、香港のユーザーにまつわる偶然ではなく、香港のホスティング市場にまつわる事実です。小型で安価な、頻繁に構成されるサーバーが極めて高い密度で存在し、その多くは運用者がインストールしたソフトウェアを何であれそのまま動かしています。これは「防弾ホスティング」の議論と同じ構図で、数字もそれと整合します。

## 不正利用の地理：telnet と RDP

```text
https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

```text
https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

telnet の露出は絶対数ではごくわずかで115万ホスト、RDP は約240万です。どちらも侵害事例の報告に繰り返し登場するポートであり、分布の仕方はどちらも nginx とは異なります。分布を決めるのは、人々がどこでそのプロトコルを使うかではなく、最終的にどのネットワークがそれを運ぶことになるかです。

運用上の帰結は明快です。ブロックリストを書くなら必要なのは不正利用の地理で、市場規模の見積もりや配備の計画なら製品の地理です。一方を使ってもう一方に答えるのは、よくある、そして高くつく間違いです。

## Shodan の国データから分かること、分からないこと

`country` は IP のジオロケーションであり、クラウドや CDN のレンジの場合は、運用者の所在地ではなく割り当ての所在地になります。Cloudflare のレンジは1つの国で登録され、全世界にサービスを提供します。件数は Shodan で観測できる範囲のものなので、スキャンのカバレッジが密な国は過大に表れます。そして、どちらの切り口もサービスを利用する人々については何も教えてくれません。もっとも、それを知りたい場面はまずありません。

> 再現するには `x shodan host count -f country 'product:nginx'` を実行します。引数の順序に注意してください。`-f` はクエリの前に置きます。この順序指定は現行モジュールのバグで、x-cmd/x-cmd#515 で追跡されています。
