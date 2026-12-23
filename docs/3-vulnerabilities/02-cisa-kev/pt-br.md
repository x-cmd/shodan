# Vulnerabilidades Exploradas Conhecidas da CISA

## O que a lista KEV realmente é

O catálogo Known Exploited Vulnerabilities da CISA não é um banco de dados de vulnerabilidades nem uma lista de severidade. É uma ordem de correção. Uma entrada significa que temos evidências de que a falha está sendo explorada in the wild e que as agências federais dos EUA precisam corrigi-la até a data indicada.

Estar na lista diz algo sobre exploração, não sobre a gravidade do bug. Algumas entradas têm CVSS 4.0; outras são dívida técnica que só se tornou explorável porque todo o resto foi corrigido. O catálogo tem 1.762 entradas.

## Por fornecedor

```text
https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs"><img src="https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs" width="780" alt="cisa-known-exploited-vulnera"></a>

## Por fornecedor, com recorte por ransomware

```text
https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs
```

<a href="https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs"><img src="https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs" width="780" alt="cisa-known-exploited-vulnera"></a>

361 das 1.762 entradas trazem `knownRansomwareCampaignUse = Known`.

## Como ler o primeiro gráfico

A Microsoft domina com 390 entradas, e esse número a favorece na aparência de protagonismo mais do que deveria. A Microsoft distribui dezenas de componentes versionados separadamente, cada um com seu próprio ciclo de correções, e cada um gera sua própria CVE. Um grande fornecedor com um portfólio extenso de produtos sempre vai liderar uma contagem por fornecedor. Cisco (101), Apple (95) e Adobe (83) vêm em seguida, as três com appliances ou software de endpoint em que o cliente não controla o caminho de atualização.

## Como ler o segundo gráfico

O recorte mais interessante não é quem tem mais KEVs, mas quem está sendo ativamente monetizado.

A Fortinet tem 14 entradas, e mais da metade delas está ligada a ransomware. A SonicWall tem 13, com uma alta proporção de ransomware. A Ivanti tem 12, e a maioria está ligada a ransomware. A Oracle tem 13.

São concentradores VPN, firewalls e appliances de borda, exatamente a classe de dispositivo por onde os operadores de ransomware entram: expostos à internet, guardando credenciais e frequentemente sem correção, porque o caminho de atualização passa por um contrato de suporte.

Então o que importa é o par de informações. A presença no KEV diz se um produto está sendo explorado. A coluna de ransomware diz como essa exploração é monetizada. Nos appliances de borda, as duas coisas se fundem em uma só; no software de consumo, são completamente diferentes.

Um produto que aparece na primeira coluna, mas não na segunda, está sendo explorado para obter acesso, fazer espionagem ou alimentar botnets. Um produto que aparece nas duas está sendo explorado para ganhar dinheiro.

## Por que isso merece uma página própria

O catálogo KEV é público, gratuito, atualizado diariamente e, para a maioria das pessoas, completamente ilegível. É um CSV com 12 colunas. Transformá-lo em imagem é justamente o objetivo: uma lista de ordens regulatórias que ninguém lê vira um gráfico com base no qual uma equipe de redes pode agir em uma reunião.

O mesmo gráfico serve para a gestão de vulnerabilidades de qualquer organização, se você mapear seu backlog de correções nas mesmas duas colunas.

## Ressalvas

O escopo do catálogo KEV é o governo federal dos EUA. Seu conteúdo reflete aquilo de que as agências americanas são informadas, e não é um censo global de exploração. "Ligada a ransomware" significa que a CISA tem atribuição para essa campanha, o que não é o mesmo que ser essa a única forma de exploração. E as contagens por fornecedor refletem o tamanho do portfólio de produtos, não a postura de segurança.

> Para reproduzir: `x kev ls`, que baixa o `known_exploited_vulnerabilities.csv` diretamente da CISA. O catálogo tem 12 colunas, incluindo `knownRansomwareCampaignUse`, `dueDate`, `requiredAction` e `cwes`.
