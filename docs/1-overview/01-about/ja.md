# Shodan が測定しているものと、このページでの扱い方

## Shodan と検索エンジンの違い

Web の検索エンジンが調べるのは、ページに何が書いてあるかです。Shodan が調べるのは、何が動いているかです。ホストに接続し、開いているポート、各サービスが返すバナー、TLS 証明書、HTTP ヘッダー、OS のフィンガープリントといった、外部に露出している情報を確認します。あるのはページのインデックスではなく、ホストとそこで稼働するサービスのインデックスです。

そのため、結果はキーワードではなく **ファセット** を軸に整理されます。ファセットとは結果セットを分解する切り口のことで、Shodan は 39 種類を提供しています。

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

これはインターネットのスキーマとして読めます。どこにあるのか（`country`、`city`、`asn`、`org`、`isp`）、何が動いているのか（`port`、`product`、`version`、`cpe`）、何の上に構築されているのか（`os`）、何を配信しているのか（`http.title`、`http.status`、`http.waf`）、どんな暗号を使っているのか（`ssl.jarm`、`ssl.ja3s`、`ssl.cert.*`、`ssl.version`）、どの鍵を使い回しているのか（`ssh.fingerprint`）、そして何に問題があるのか（`vuln`）です。

## このページが埋める隙間

ファセットの内訳は JSON で返ってきます。そして GitHub の issue やチャットのメッセージ、ブログ記事に JSON を貼っても、読み飛ばされるだけです。数値は表にしたほうが伝わります。図にすればさらに伝わります。分布の形そのものが発見であることは多いのに、JSON ではその形が見えないからです。

そこで、このサイトではそれを描画します。スクリーンショットではなく、データを後から問い合わせ直せるチャートとしてです。ここでのチャートは、パラメーターがそのまま書き出された URL だからです。

重要なのは、この最後の性質です。URL を編集できるなら、クエリも編集できます。`product:nginx` を `org:yourcompany` や `net:10.0.0.0/8` に変えれば、同じテンプレートが自組織のアタックサーフェスを示す図になります。これは Shodan のユーザー自身でもできることで、このページ末尾のファセット表がそのメニューになります。

## このサイトの読み方

**Exposure** では、あるサービスがインターネット上でどれだけ稼働しているか、それがどう変化してきたか、どこに集中しているかを扱います。**Vulnerabilities** では、既知の脆弱性のうちどれが今も到達可能な状態にあり、そのうちどれが実際に悪用されているかを扱います。**Fingerprints** では、証明書からは分からず、TLS と SSH のレイヤーから見えてくることを扱います。

## 対象範囲と注意点

ここに掲載した数値はすべて **2026-10-29** に Shodan の API で取得したもので、今後変動します。Shodan が数えるのはスキャンできたものです。したがってそのカバー範囲は、インターネットの全数調査ではなく、Shodan のスキャン基盤と観測点に左右されます。件数は正確な合計値としてではなく、桁の規模や比率として読んでください。

数値に特有の偏りがある場合は、本ページにその旨を記載しています。IPv4 の割り当て数はアドレス数ではなく割り当ての件数であり、国別の内訳はソフトウェアが使われている場所ではなく、ホスティングされている場所を反映しています。

> CLI: `x shodan` — [x-cmd.com/mod/shodan](https://x-cmd.com/mod/shodan) を参照 データ: [api.shodan.io](https://api.shodan.io) · [internetdb.shodan.io](https://internetdb.shodan.io)、キー不要 ファセット一覧は最新の状態を取得できます: `x shodan trend facets`
