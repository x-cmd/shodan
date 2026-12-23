# Vulnerabilidades exploradas conhecidas da CISA

## O que é realmente a lista KEV

O catálogo Known Exploited Vulnerabilities da CISA não é uma base de dados de vulnerabilidades nem uma lista de gravidade. É uma ordem de correção. Uma entrada significa: temos provas de que isto está a ser explorado em ambiente real e as agências federais dos EUA têm de o corrigir até esta data.

Estar na lista é uma afirmação sobre a exploração, não sobre a gravidade da falha. Algumas entradas têm CVSS 4.0; outras são dívida técnica que só se tornou explorável porque tudo o resto foi corrigido. O catálogo tem 1762 entradas.

## Por fabricante

```text
https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs"><img src="https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs" width="780" alt="cisa-known-exploited-vulnera"></a>

## Por fabricante, com discriminação por ransomware

```text
https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs
```

<a href="https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs"><img src="https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs" width="780" alt="cisa-known-exploited-vulnera"></a>

Das 1762 entradas, 361 têm `knownRansomwareCampaignUse = Known`.

## Como ler o primeiro gráfico

A Microsoft domina com 390 entradas, e esse número lisonjeia-a. A Microsoft distribui dezenas de componentes com versões independentes, cada um com o seu próprio ciclo de correções, e cada um gera o seu próprio CVE. Um grande fabricante com uma grande superfície de produtos ficará sempre no topo de uma contagem por fabricante. Seguem-se a Cisco (101), a Apple (95) e a Adobe (83), as três com appliances ou software de endpoint em que o cliente não controla o percurso de atualização.

## Como ler o segundo gráfico

O recorte mais interessante não é quem tem mais KEV, mas quem está a ser ativamente rentabilizado.

A Fortinet tem 14 entradas e mais de metade está associada a ransomware. A SonicWall tem 13, com uma elevada percentagem de ransomware. A Ivanti tem 12, e a maioria está associada a ransomware. A Oracle tem 13.

São concentradores VPN, firewalls e appliances de perímetro, precisamente a classe de dispositivos por onde os operadores de ransomware entram: expostos à internet, detentores de credenciais e frequentemente sem correções porque o percurso de atualização depende de um contrato de suporte.

Por isso, o que interessa é o par. A presença na KEV diz-lhe se um produto está a ser explorado. A coluna de ransomware diz-lhe como essa exploração é rentabilizada. Nos appliances de perímetro, as duas reduzem-se à mesma coisa; no software de consumo, são completamente diferentes.

Um produto que está na primeira coluna, mas não na segunda, está a ser explorado para obter acesso, para espionagem ou para botnets. Um produto que está em ambas está a ser explorado para ganhar dinheiro.

## Porque é que isto merece uma página própria

O catálogo KEV é público, gratuito, atualizado diariamente e, para a maioria das pessoas, completamente ilegível. É um CSV com 12 colunas. Transformá-lo numa imagem é precisamente o objetivo: uma lista de ordens regulamentares que ninguém lê passa a ser um gráfico com base no qual uma equipa de redes pode agir numa reunião.

O mesmo gráfico serve para a gestão de vulnerabilidades de qualquer organização, se mapear o seu backlog de correções para as mesmas duas colunas.

## Ressalvas

O catálogo KEV tem âmbito federal dos EUA. O seu conteúdo reflete aquilo que é comunicado às agências norte-americanas e não é um censo global da exploração. «Associado a ransomware» significa que a CISA tem atribuição para essa campanha, o que não é o mesmo que ser essa a única forma de exploração. E as contagens por fabricante refletem a superfície de produtos e não a postura de segurança.

> Para reproduzir: `x kev ls`, que obtém o ficheiro `known_exploited_vulnerabilities.csv` diretamente da CISA. O catálogo tem 12 colunas, incluindo `knownRansomwareCampaignUse`, `dueDate`, `requiredAction` e `cwes`.
