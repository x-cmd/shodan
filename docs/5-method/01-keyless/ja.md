# キー不要の方法

## ここまではすべてキーが必要でした。これは違います。

Shodan のメイン API には、アカウントと API キーが必要です。一方、`internetdb.shodan.io` という第二のエンドポイントがあり、単一ホストについて同じ形式のデータを返します。キーもアカウントもレート制限の交渉も不要です。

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

IP 1 つにつき curl 1 回。インターフェースはこれだけです。

## 有名な 10 ホストの、ホストごとの開放ポート

```text
https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports
```

<a href="https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports"><img src="https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports" width="780" alt="the-keyless-path"></a>

## 同じ 10 ホストにおけるポートの出現頻度

```text
https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts
```

<a href="https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts"><img src="https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts" width="780" alt="the-keyless-path"></a>

## サンプルからわかること

2 つのホスト、13 ポートを開放している Cloudflare の `104.16.0.1` と、12 ポートの `162.159.1.1` には、代替 HTTP ポートが一式そろっています。2052、2082、2083、2086、2087、2095、2096、8080、8443、8880 です。これらは Cloudflare の Spectrum やプロキシ用のポートで、どのポートを開けるべきかという話題にはまず上らない、まさにそういうポートです。

反対に、`8.8.8.8` と `13.107.42.14` が公開しているのはそれぞれ 2 ポートです。2 ポートから 13 ポートまでの開きが物語るのは、組織の違いというより、どんな製品を動かし、それをどこまでカスタマイズしているかの違いです。

## どちらをいつ使うか

アドレス一覧、漏洩した認証情報の一覧、フィッシングの標的一覧、インシデント対応で扱う一覧などを渡されて、手早くトリアージしたいときは、internetdb を使いましょう。セットアップがまったく要らないので、一次調査としてはこれ以上ない速さです。依存関係なしで確認できるスクリプトを書きたいときや、集計せずにホストごとの回答がほしいときにも役立ちます。

集計が必要なときは、認証付き API を使いましょう。このサイトの要点はまさにそこにあります。ファセット別の内訳を得るには、クエリと facets パラメータを指定して `/shodan/host/count` を呼び出す必要があります。113 か月分のトレンドやスキャン用エンドポイントを使う場合、そしてサンプルではなく件数が必要な場合も同様です。

## 自分で集計するスクリプト

エンドポイントが非常にシンプルなので、IP 一覧の全体像は 15 行ほどで把握できます。

```sh
for ip in $(cat ips.txt); do
  curl -s "https://internetdb.shodan.io/$ip"
done | jq -r '.ports[]?' | sort | uniq -c | sort -rn
```

jq で少しグループ化を加えれば、新しいベンダーのアドレス範囲、顧客の保有資産、漏洩した一覧など、どんなアドレス群でも、アカウントなしで数秒のうちにポートのヒストグラムが得られます。

## 注意点

internetdb がカバーするのは、Shodan のインデックスの一部です。問い合わせの多いフィールドに最適化されており、ファセット、トレンド、スキャンは提供していません。Shodan のインデックスにないホストには `{"detail":"Not Found"}` が返りますが、これは「そのホストについて情報がない」という意味であって、「ホストがダウンしている」という意味ではありません。この 2 つはまったく別の主張です。また、データは Shodan がそのホストを最後にスキャンした時点のスナップショットであり、数か月前のものである可能性もあります。

> 再現方法：任意の IP 一覧に対して `curl -s https://internetdb.shodan.io/<ip>` をループで実行し、`ports` 配列を集計します。
