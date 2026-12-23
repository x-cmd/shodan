# Portas, redes, sistemas operacionais

## A cauda longa das portas é uma impressão digital

Distribuições de portas costumam ser descartadas como algo sem graça, já que, claro, 80 e 443 dominam. O interessante está na cauda.

```text
https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

Atrás da 80 e da 443 há uma longa lista de portas HTTP alternativas: 888, 5000, 5001, 2052, 2082, 2083, 2086, 2087, 2095, 2096, 8080, 8443, 8880.

Essas escolhas não são aleatórias. As portas 8880 e 8443 são o padrão de painéis e stacks de proxy específicos. Uma porta HTTP fora do padrão na frente do nginx geralmente significa uma de três coisas: um painel de gerenciamento, um túnel ou proxy, ou uma tentativa deliberada de ficar longe das portas padrão. Em qualquer caso, o número da porta diz qual stack está rodando antes mesmo de você se conectar.

É por isso que vale a pena colocar as distribuições de portas em gráficos, em vez de apenas listá-las. Uma distribuição de portas é uma impressão digital das práticas de implantação de uma população, e essas práticas se traduzem diretamente em superfície de ataque.

## Quais redes carregam a exposição

```text
https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

```text
https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

A visão por ASN responde à outra metade da pergunta: não o que está exposto, mas quem está expondo.

O SMB na porta 445 é o caso que mais chama atenção. É a porta exposta de maiores consequências na internet, a espinha dorsal da maioria das campanhas de ransomware e de worms, e sua exposição se concentra fortemente em um pequeno número de grandes provedores de hospedagem. Esses mesmos provedores aparecem no topo de todos os relatórios de abuso. Trata-se de uma constatação sobre a cadeia de suprimentos, e não de uma coincidência.

A distribuição de ASNs do nginx é mais ampla e difusa, o que condiz com o que o nginx é: um servidor de uso geral, rodado por todo mundo.

## Quais sistemas operacionais existem por aí

```text
https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

Hosts HTTPS por sistema operacional. O Windows Server tem uma fatia menor do que talvez você esperasse, o que reflete a última década de conteinerização: a maior parte do que está exposto na 443 é Linux, e boa parte desse Linux é uma imagem de contêiner, e não um host.

## Por que essa combinação é útil para o inventário de ativos

Junte os três recortes e você obtém um quadro realmente difícil de conseguir de outra forma. O recorte por porta diz qual stack um host está rodando: um painel de gerenciamento, um proxy, um simples servidor web. O recorte por ASN diz com qual operador você está lidando. O recorte por sistema operacional diz com o que você está lidando tecnicamente.

O resultado interessante é o produto cruzado. Uma grande população de SMB exposto em um único ASN é uma história sobre os clientes daquele provedor. Uma população de porta 8880 espalhada por muitos ASNs é uma história sobre a configuração padrão de um painel de software. Ambas só são visíveis na interseção.

## Ressalvas

Portas e produtos são os observados pelo Shodan, e um serviço atrás de um proxy ou com uma configuração fora do padrão não será atribuído do jeito que você imaginaria. A faceta de porta retorna os cinco primeiros por contagem, e não a distribuição completa, portanto uma cauda longa além dos cinco primeiros fica invisível aqui. As contagens por ASN são dominadas por grandes provedores, e as exceções interessantes são justamente o que fica de fora.

> Para reproduzir: `x shodan host count -f port 'product:nginx'`, e o mesmo com `-f asn` e `-f os`. Observe que `-f` vem antes da consulta; veja x-cmd/x-cmd#515.
