# Onde está a exposição

## Duas perguntas diferentes

"Este produto está implantado aqui?" e "o abuso está vindo daqui?" parecem a mesma pergunta. Não são, e têm respostas diferentes, e é por isso que esta página mostra as duas.

A geografia de produto diz onde estão fisicamente os servidores que rodam um determinado software, o que é um fato sobre a estrutura do mercado: quem hospeda, onde e com que densidade. A geografia de abuso diz onde de fato ficam os hosts que rodam um protocolo perigoso, o que é um fato sobre revenda e abuso: quais redes carregam o tráfego que sofre abuso e quais provedores se dispõem a hospedá-lo.

## Geografia de produto: nginx por país

```text
https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

São 56,9 milhões de hosts nginx observáveis, numa distribuição fortemente concentrada: só os Estados Unidos, a China e Hong Kong detêm uma fatia muito grande.

Hong Kong é o caso que salta aos olhos e merece uma explicação, não um dar de ombros. Um território pequeno com um número desproporcional de servidores expostos não é uma coincidência sobre os usuários de Hong Kong, é um fato sobre o mercado de hospedagem de Hong Kong: uma densidade enorme de servidores pequenos, baratos e reconfigurados com frequência, muitos rodando qualquer software que o operador tenha instalado. É o mesmo desenho da conversa sobre "bulletproof hosting", e os números são compatíveis com ela.

## Geografia de abuso: telnet e RDP

```text
https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

```text
https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

A exposição do telnet é minúscula em termos absolutos, 1,15 milhão de hosts, e a do RDP gira em torno de 2,4 milhões. Ambas são portas que aparecem repetidamente em relatos de invasões, e ambas se distribuem de forma diferente do nginx: não segundo onde as pessoas usam o protocolo, mas segundo quais redes acabam carregando-o.

A consequência operacional é direta. Se você está escrevendo uma blocklist, quer a geografia de abuso; se está dimensionando um mercado ou planejando uma implantação, quer a geografia de produto. Usar uma para responder à outra é um erro comum e caro.

## O que os dados de país do Shodan podem e não podem dizer

`country` é a geolocalização do IP, que, no caso de faixas de nuvem e CDN, é a localização da alocação, e não a do operador. Uma faixa da Cloudflare é registrada em um país e atende o mundo inteiro. As contagens são o que o Shodan consegue observar, então países com cobertura densa de varredura ficam super-representados. E nenhum dos dois recortes diz nada sobre as pessoas que usam o serviço, o que, de qualquer forma, quase nunca é o que você quer saber.

> Para reproduzir: `x shodan host count -f country 'product:nginx'`, e repare na ordem dos argumentos: `-f` vem antes da consulta. Essa ordem é um bug do módulo atual, registrado em x-cmd/x-cmd#515.
