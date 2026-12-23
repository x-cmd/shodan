# Onde está a exposição

## Duas perguntas diferentes

«Este produto está implementado aqui?» e «o abuso vem daqui?» parecem ser a mesma pergunta. Não são, e têm respostas diferentes, razão pela qual esta página mostra ambas.

A geografia do produto diz onde estão fisicamente os servidores que executam um software, o que é um facto sobre a estrutura do mercado: quem aloja, onde e com que densidade. A geografia do abuso diz onde residem realmente os anfitriões que executam um protocolo perigoso, o que é um facto sobre revenda e abuso: que redes transportam o tráfego que é alvo de abuso e que fornecedores estão dispostos a alojá-lo.

## Geografia do produto: nginx por país

```text
https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

56,9 milhões de anfitriões nginx observáveis, e uma distribuição fortemente concentrada: só os Estados Unidos, a China e Hong Kong detêm uma fatia muito grande.

Hong Kong destaca-se e merece uma explicação, não um encolher de ombros. Um pequeno território com um número desproporcionado de servidores expostos não é uma coincidência sobre os utilizadores de Hong Kong, é um facto sobre o mercado de alojamento de Hong Kong: uma densidade enorme de servidores pequenos, baratos e reconfigurados com frequência, muitos deles a executar o software que o respetivo operador instalou. Tem a mesma forma que a conversa sobre o «alojamento à prova de bala», e os números são coerentes com isso.

## Geografia do abuso: telnet e RDP

```text
https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

```text
https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

A exposição do telnet é minúscula em termos absolutos, 1,15 milhões de anfitriões, e a do RDP ronda os 2,4 milhões. Ambos são portos que surgem repetidamente em relatórios de violações de segurança, e ambos se distribuem de forma diferente do nginx: não segundo os locais onde as pessoas usam o protocolo, mas segundo as redes que acabam por o transportar.

A consequência operacional é direta. Se está a escrever uma lista de bloqueio, quer a geografia do abuso; se está a dimensionar um mercado ou a planear uma implementação, quer a geografia do produto. Usar uma para responder à outra é um erro comum e caro.

## O que os dados de país do Shodan podem e não podem dizer-te

`country` é a geolocalização do IP, o que, para gamas de cloud e CDN, é a localização da atribuição e não a do operador. Uma gama da Cloudflare está registada num país e serve o mundo inteiro. As contagens são o que o Shodan consegue observar, pelo que os países com uma cobertura de análise densa estão sobrerrepresentados. E nenhum dos recortes te diz nada sobre as pessoas que usam o serviço, o que, de qualquer forma, quase nunca é o que queres saber.

> Reproduzir: `x shodan host count -f country 'product:nginx'`, e repara na ordem dos argumentos: `-f` vem antes da consulta. Essa ordem é um erro do módulo atual, registado em x-cmd/x-cmd#515.
