# O que o Shodan mede, e o que esta página faz com isso

## A diferença entre o Shodan e um buscador

Um buscador da web pergunta o que as páginas dizem. O Shodan pergunta o que está rodando. Ele se conecta aos hosts e olha o que eles expõem: portas abertas, o banner que cada serviço envia, o certificado TLS, os cabeçalhos HTTP, a impressão digital do sistema operacional. Não há um índice de páginas, há um índice de hosts e dos serviços que eles executam.

É por isso que os resultados são organizados em torno de **facets**, e não de palavras-chave. Um facet é uma dimensão pela qual você pode decompor um conjunto de resultados, e o Shodan expõe 39 deles:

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

Leia como um schema da internet. Onde as coisas estão (`country`, `city`, `asn`, `org`, `isp`), o que executam (`port`, `product`, `version`, `cpe`), sobre o que são construídas (`os`), o que servem (`http.title`, `http.status`, `http.waf`), que criptografia usam (`ssl.jarm`, `ssl.ja3s`, `ssl.cert.*`, `ssl.version`), que chaves reutilizam (`ssh.fingerprint`) e o que há de errado com elas (`vuln`).

## A lacuna que esta página preenche

Uma decomposição por facets chega em JSON, e JSON jogado numa issue do GitHub, numa mensagem de chat ou num post de blog é algo que as pessoas passam direto. Um número numa tabela é melhor. Uma imagem é melhor ainda, porque muitas vezes o formato de uma distribuição é a própria descoberta, e o JSON esconde o formato.

Por isso, este site renderiza essas decomposições. Não como capturas de tela: como gráficos cujos dados continuam consultáveis, porque um gráfico aqui é uma URL com os parâmetros escritos por extenso.

Essa última propriedade é a que importa. Se a URL é editável, a consulta é editável. Troque `product:nginx` por `org:yourcompany` ou `net:10.0.0.0/8` e o mesmo template vira uma imagem da sua própria superfície de ataque. Os usuários do Shodan podem fazer isso por conta própria, usando como cardápio a tabela de facets no fim desta página.

## Como ler o restante deste site

**Exposure** trata de quanto da internet executa um determinado serviço, como isso mudou e onde se concentra. **Vulnerabilities** trata de quais falhas conhecidas ainda estão acessíveis e quais delas estão sendo exploradas de propósito. **Fingerprints** trata do que as camadas TLS e SSH revelam e um certificado não revela.

## Escopo e honestidade

Todos os números aqui foram consultados em **2026-10-29** na API do Shodan e vão variar com o tempo. O Shodan conta o que ele escaneou, portanto sua cobertura é uma propriedade da sua frota de varredura e dos seus pontos de observação, e não um censo da internet. Leia as contagens como ordens de grandeza e como proporções, e não como totais precisos.

Quando um número tem um viés específico, a página avisa: contagens de alocação IPv4 são alocações, não endereços, e as divisões por país refletem onde está a hospedagem, e não onde o software é usado.

> CLI: `x shodan` — veja [x-cmd.com/mod/shodan](https://x-cmd.com/mod/shodan) Dados: [api.shodan.io](https://api.shodan.io) · [internetdb.shodan.io](https://internetdb.shodan.io), sem chave A lista de facets é atualizada ao vivo: `x shodan trend facets`
