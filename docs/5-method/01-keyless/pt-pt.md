# O caminho sem chave

## Tudo o que está acima precisava de uma chave. Isto não.

A API principal do Shodan exige uma conta e uma chave de API. Existe um segundo endpoint, `internetdb.shodan.io`, que devolve dados com o mesmo formato para um único host, sem chave, sem conta e sem negociar limites de pedidos:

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

Um curl por IP é toda a interface.

## Portas abertas por host, em dez hosts bem conhecidos

```text
https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports
```

<a href="https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports"><img src="https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports" width="780" alt="the-keyless-path"></a>

## Frequência das portas nos mesmos dez hosts

```text
https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts
```

<a href="https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts"><img src="https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts" width="780" alt="the-keyless-path"></a>

## O que a amostra mostra

Dois hosts, o `104.16.0.1` da Cloudflare com 13 portas e o `162.159.1.1` com 12, têm o conjunto completo de portas HTTP alternativas: 2052, 2082, 2083, 2086, 2087, 2095, 2096, 8080, 8443, 8880. São as portas de Spectrum e de proxy da Cloudflare, e são precisamente as que nunca vêm à baila quando se discute que portas abrir.

No outro extremo, o `8.8.8.8` e o `13.107.42.14` expõem duas portas cada um. A variação entre 2 e 13 portas diz menos sobre as organizações do que sobre os produtos que executam e até que ponto esses produtos foram personalizados.

## Quando usar cada um

Recorre ao internetdb quando te entregarem uma lista de endereços, uma lista de credenciais expostas, uma lista de alvos de phishing ou uma lista de resposta a incidentes, e quiseres fazer uma triagem rápida. É a primeira passagem mais rápida possível, porque não requer qualquer configuração. Também serve quando estás a escrever um script e queres uma verificação sem dependências, e quando queres uma resposta por host, sem agregação.

Recorre à API autenticada quando precisares de agregação, que é a razão de ser deste site. As distribuições por facetas exigem `/shodan/host/count` com uma consulta e um parâmetro facets. Também precisas dela para os 113 meses de tendências e para os endpoints de scanning, e quando precisares das contagens em vez de uma amostra.

## Um script para agregares tu mesmo

Como o endpoint é tão simples, o panorama completo de uma lista de IPs resume-se a cerca de quinze linhas:

```sh
for ip in $(cat ips.txt); do
  curl -s "https://internetdb.shodan.io/$ip"
done | jq -r '.ports[]?' | sort | uniq -c | sort -rn
```

Junta um pouco de agrupamento com jq e tens um histograma de portas para qualquer conjunto de endereços, a gama de um novo fornecedor, a infraestrutura de um cliente ou uma lista exposta, sem conta e em segundos.

## Ressalvas

O internetdb abrange um subconjunto do índice do Shodan. Está otimizado para os campos consultados com mais frequência e não disponibiliza facetas, tendências nem scanning. Um host que não conste do índice do Shodan devolve `{"detail":"Not Found"}`, o que significa que não temos nada sobre esse host, e não que o host esteja em baixo. São afirmações muito diferentes. E os dados são um instantâneo do momento em que o Shodan analisou esse host pela última vez, o que pode ter sido há meses.

> Para reproduzir: percorre qualquer lista de IPs em ciclo com `curl -s https://internetdb.shodan.io/<ip>` e agrega o array `ports`.
