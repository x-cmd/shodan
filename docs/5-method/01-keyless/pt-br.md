# O caminho sem chave

## Tudo o que veio antes precisava de chave. Isto não.

A API principal do Shodan exige uma conta e uma chave de API. Existe um segundo endpoint, `internetdb.shodan.io`, que retorna o mesmo formato de dados para um único host sem chave, sem conta e sem negociação de rate limit:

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

Um curl por IP é a interface inteira.

## Portas abertas por host, em dez hosts bem conhecidos

```text
https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports
```

<a href="https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports"><img src="https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports" width="780" alt="the-keyless-path"></a>

## Frequência de portas nos mesmos dez hosts

```text
https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts
```

<a href="https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts"><img src="https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts" width="780" alt="the-keyless-path"></a>

## O que a amostra mostra

Dois hosts, o `104.16.0.1` da Cloudflare, com 13 portas, e o `162.159.1.1`, com 12, têm o conjunto completo de portas HTTP alternativas: 2052, 2082, 2083, 2086, 2087, 2095, 2096, 8080, 8443, 8880. São as portas de spectrum e proxy da Cloudflare, e são exatamente as portas que nunca aparecem numa conversa sobre quais portas abrir.

Na outra ponta, `8.8.8.8` e `13.107.42.14` expõem duas portas cada. A variação de 2 a 13 portas diz menos sobre as organizações do que sobre os produtos que elas rodam e o quanto esses produtos foram customizados.

## Quando usar cada um

Recorra ao internetdb quando você tiver recebido uma lista de endereços, uma lista de credenciais vazadas, uma lista de alvos de phishing, uma lista de resposta a incidentes, e quiser uma triagem rápida. É a primeira passada mais rápida possível, porque não precisa de configuração nenhuma. Também funciona quando você está escrevendo um script e quer uma verificação sem dependências, e quando quer uma resposta por host, sem agregação.

Recorra à API autenticada quando precisar de agregação, que é o propósito deste site. Os detalhamentos por facet precisam de `/shodan/host/count` com uma consulta e um parâmetro facets. Você também precisa dela para os 113 meses de tendências e para os endpoints de varredura, e quando precisar das contagens em vez de uma amostra.

## Um script para você mesmo agregar

Como o endpoint é tão simples, o panorama completo de uma lista de IPs cabe em umas quinze linhas:

```sh
for ip in $(cat ips.txt); do
  curl -s "https://internetdb.shodan.io/$ip"
done | jq -r '.ports[]?' | sort | uniq -c | sort -rn
```

Acrescente um pouco de agrupamento com jq e você tem um histograma de portas para qualquer conjunto de endereços, a faixa de um novo fornecedor, o parque de um cliente, uma lista vazada, sem conta e em segundos.

## Ressalvas

O internetdb cobre um subconjunto do índice do Shodan. Ele é otimizado para os campos consultados com mais frequência e não expõe facets, tendências nem varredura. Um host que não aparece no índice do Shodan retorna `{"detail":"Not Found"}`, o que significa que não temos nada sobre esse host, e não que o host está fora do ar. São afirmações muito diferentes. E os dados são um retrato de quando o Shodan varreu esse host pela última vez, o que pode ter sido há meses.

> Para reproduzir: percorra qualquer lista de IPs com `curl -s https://internetdb.shodan.io/<ip>` e agregue o array `ports`.
