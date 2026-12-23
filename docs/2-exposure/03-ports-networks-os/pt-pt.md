# Portas, redes, sistemas operativos

## A cauda longa das portas é uma impressão digital

As distribuições de portas são geralmente descartadas como aborrecidas, já que, claro, a 80 e a 443 dominam. O interessante está na cauda.

```text
https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

Atrás da 80 e da 443 há uma longa lista de portas HTTP alternativas: 888, 5000, 5001, 2052, 2082, 2083, 2086, 2087, 2095, 2096, 8080, 8443, 8880.

Não são escolhas aleatórias. A porta 8880 e a porta 8443 são as predefinições de determinados painéis e stacks de proxy. Uma porta HTTP não padrão à frente do nginx significa normalmente uma de três coisas: um painel de gestão, um túnel ou proxy, ou uma tentativa deliberada de evitar as portas predefinidas. Em qualquer dos casos, o número da porta diz-te que stack está em execução antes de te ligares a ela.

É por isso que vale a pena representar as distribuições de portas em gráfico, em vez de apenas as listar. Uma distribuição de portas é uma impressão digital das práticas de implementação de uma população, e as práticas de implementação traduzem-se diretamente em superfície de ataque.

## Que redes concentram a exposição

```text
https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

```text
https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

A vista por ASN responde à outra metade da pergunta: não o que está exposto, mas quem o está a expor.

O caso do SMB na porta 445 é o mais impressionante. É a porta exposta com mais consequências em toda a internet, a espinha dorsal da maioria das campanhas de ransomware e de worms, e a sua exposição concentra-se fortemente num pequeno número de grandes fornecedores de alojamento. Esses mesmos fornecedores aparecem no topo de todos os relatórios de abuso. Isto não é uma coincidência, é uma observação sobre a cadeia de fornecimento.

A distribuição do nginx por ASN é mais ampla e dispersa, o que condiz com o que o nginx é: um servidor de uso geral que toda a gente executa.

## Que sistemas operativos andam por aí

```text
https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

Hosts HTTPS por SO. O Windows Server tem uma quota menor do que se poderia esperar, o que reflete a última década de contentorização: a maior parte do que está exposto na 443 é Linux, e muito desse Linux é uma imagem de contentor e não um host.

## Porque é que esta combinação é útil para o inventário de ativos

Junta os três cortes e obténs um retrato genuinamente difícil de conseguir de outra forma. O corte por porta diz-te que stack um host está a executar: um painel de gestão, um proxy, um simples servidor web. O corte por ASN diz-te com que operador estás a lidar. O corte por SO diz-te com o que estás a lidar em termos técnicos.

O resultado interessante é o produto cruzado. Uma grande população de exposição SMB num único ASN é uma história sobre os clientes desse fornecedor. Uma população na porta 8880 espalhada por muitos ASN é uma história sobre a configuração predefinida de um painel de software. Ambas só são visíveis na interseção.

## Ressalvas

As portas e os produtos são os observados pelo Shodan, e um serviço atrás de um proxy ou com uma configuração não padrão não será atribuído como imaginarias. A faceta de portas devolve as cinco principais por contagem e não a distribuição completa, pelo que uma cauda longa para além das cinco principais é aqui invisível. As contagens por ASN são dominadas pelos grandes fornecedores, e as exceções interessantes são exatamente o que fica cortado.

> Reproduzir: `x shodan host count -f port 'product:nginx'`, e o mesmo com `-f asn` e `-f os`. Repara que o `-f` vem antes da consulta, ver x-cmd/x-cmd#515.
