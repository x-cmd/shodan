# O que o Shodan mede, e o que esta página faz com isso

## A diferença entre o Shodan e um motor de busca

Um motor de busca na Web pergunta o que dizem as páginas. O Shodan pergunta o que está a correr. Liga-se aos anfitriões e observa o que expõem: as portas abertas, o banner que cada serviço envia, o certificado TLS, os cabeçalhos HTTP, a impressão digital do sistema operativo. Não há um índice de páginas, há um índice de anfitriões e dos serviços que executam.

É por isso que os resultados se organizam em torno de **facetas** e não de palavras-chave. Uma faceta é uma dimensão segundo a qual se pode decompor um conjunto de resultados, e o Shodan expõe 39:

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

Leia-o como um esquema da Internet. Onde estão as coisas (`country`, `city`, `asn`, `org`, `isp`), o que executam (`port`, `product`, `version`, `cpe`), sobre o que assentam (`os`), o que servem (`http.title`, `http.status`, `http.waf`), que criptografia usam (`ssl.jarm`, `ssl.ja3s`, `ssl.cert.*`, `ssl.version`), que chaves reutilizam (`ssh.fingerprint`) e o que têm de errado (`vuln`).

## A lacuna que esta página preenche

Uma decomposição por facetas chega em JSON, e JSON despejado numa issue do GitHub, numa mensagem de chat ou num artigo de blogue é algo que as pessoas passam à frente. Um número numa tabela é melhor. Uma imagem é ainda melhor, porque a forma de uma distribuição é muitas vezes a própria descoberta, e o JSON esconde a forma.

Por isso, este site desenha-as. Não como capturas de ecrã: como gráficos cujos dados continuam a poder ser consultados, porque aqui um gráfico é um URL com os parâmetros escritos por extenso.

Essa última propriedade é a que importa. Se o URL é editável, a consulta é editável. Mude `product:nginx` para `org:yourcompany` ou `net:10.0.0.0/8` e o mesmo modelo transforma-se num retrato da sua própria superfície de ataque. Os utilizadores do Shodan podem fazê-lo por si mesmos, usando como menu a tabela de facetas no fundo desta página.

## Como ler o resto deste site

**Exposição** aborda que parte da Internet executa um dado serviço, como isso mudou e onde se concentra. **Vulnerabilidades** aborda que falhas conhecidas continuam acessíveis e quais delas estão a ser exploradas deliberadamente. **Impressões digitais** aborda o que as camadas TLS e SSH revelam e um certificado não.

## Âmbito e honestidade

Todos os valores aqui apresentados foram consultados em **2026-10-29** na API do Shodan e vão variar com o tempo. O Shodan conta o que analisou, pelo que a sua cobertura é uma característica da sua frota de varrimento e dos seus pontos de observação, e não um recenseamento da Internet. Leia as contagens como ordens de grandeza e como rácios, e não como totais exatos.

Quando um número tem um enviesamento específico, a página assinala-o: as contagens de atribuição de IPv4 são atribuições e não endereços, e as decomposições por país refletem onde está o alojamento e não onde o software é usado.

> CLI: `x shodan` — ver [x-cmd.com/mod/shodan](https://x-cmd.com/mod/shodan) Dados: [api.shodan.io](https://api.shodan.io) · [internetdb.shodan.io](https://internetdb.shodan.io), sem chave A lista de facetas é obtida em tempo real: `x shodan trend facets`
