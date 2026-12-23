# Fingerprints de TLS e SSH

## O problema com os certificados

Um certificado TLS diz quem está se apresentando. Não diz o que está terminando a conexão. São perguntas diferentes e, na internet moderna, muitas vezes têm respostas diferentes.

Um host que serve um site por meio de uma CDN apresenta o certificado da CDN, um certificado perfeitamente válido para o domínio que você pediu. Por trás dele pode haver nginx, ou Apache, ou uma aplicação em Go, ou um servidor de desenvolvimento Python Flask, ou um appliance de quatro anos com uma stack TLS padrão. O certificado é idêntico em todos esses casos.

Para descobrir o que realmente está lá, é preciso fazer o fingerprinting do próprio handshake.

## JARM: fingerprinting da stack TLS

```text
https://x-cmd.com/draw?type=hbar&labels=00000000000000000000000000000000000000000000000000000000000000%2C29d29d00029d29d00041d41d00041dcb3f8752a2d70d1dbf446fc46ab5df96%2C29d29d00029d29d21c29d29d29d29dab965d4179316d1f3a3c5dbe7d8829db%2C29d29d00029d29d00029d29d29d29da8f16e8f0a21d89b06fef5080cbd1b2a%2C29d29d00029d29d21c41d41d00041d0fc7ac8335432249e8becb757baaacec&values=9716808%2C4035455%2C2432295%2C2148551%2C1712644&title=TLS%20JARM%20fingerprint%20share%20%28port%3A443%29&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=00000000000000000000000000000000000000000000000000000000000000%2C29d29d00029d29d00041d41d00041dcb3f8752a2d70d1dbf446fc46ab5df96%2C29d29d00029d29d21c29d29d29d29dab965d4179316d1f3a3c5dbe7d8829db%2C29d29d00029d29d00029d29d29d29da8f16e8f0a21d89b06fef5080cbd1b2a%2C29d29d00029d29d21c41d41d00041d0fc7ac8335432249e8becb757baaacec&values=9716808%2C4035455%2C2432295%2C2148551%2C1712644&title=TLS%20JARM%20fingerprint%20share%20%28port%3A443%29&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=00000000000000000000000000000000000000000000000000000000000000%2C29d29d00029d29d00041d41d00041dcb3f8752a2d70d1dbf446fc46ab5df96%2C29d29d00029d29d21c29d29d29d29dab965d4179316d1f3a3c5dbe7d8829db%2C29d29d00029d29d00029d29d29d29da8f16e8f0a21d89b06fef5080cbd1b2a%2C29d29d00029d29d21c41d41d00041d0fc7ac8335432249e8becb757baaacec&values=9716808%2C4035455%2C2432295%2C2148551%2C1712644&title=TLS%20JARM%20fingerprint%20share%20%28port%3A443%29&unit=hosts" width="780" alt="tls-and-ssh-fingerprints"></a>

O JARM é um fingerprint ativo. Ele funciona enviando um TLS ClientHello deliberadamente malformado e observando como o servidor reage. O padrão de resposta, quais cipher suites são oferecidas e em que ordem, quais extensões aparecem, como os erros são formatados, depende da implementação TLS do servidor. Dois servidores rodando stacks diferentes produzem valores JARM diferentes, mesmo quando servem conteúdo idêntico com certificados idênticos.

A distribuição mostra quão concentrado isso é: um punhado de fingerprints cobre milhões de hosts. Cada um é uma implementação TLS distinta implantada em escala, e cada um tem suas próprias peculiaridades, bugs e mitigações.

Na prática, isso permite contar quantas implementações reais existem por trás de um serviço aparentemente único, determinar quais advisories se aplicam a cada uma e sinalizar qualquer host cujo fingerprint não corresponda à stack que ele afirma usar.

Há uma faceta relacionada, `ssl.ja3s`, que faz o fingerprinting do lado do cliente, útil para identificar qual software está se conectando a você.

## Fingerprints de chaves SSH: quantos compartilham a mesma chave

```text
https://x-cmd.com/draw?type=hbar&labels=2f%3A1c%3A34%3Ac9%3A4c%3A56%3A12%3A6c%3Ace%3Af2%3A10%3Aee%3A0f%3A3e%3A41%3Afe%2Cd8%3A0e%3A4d%3Ad3%3Ad7%3A00%3Ad7%3Aaa%3A8f%3A69%3A9f%3Aec%3Aaf%3A90%3Ab3%3A16%2C78%3Ae3%3Ac6%3Ad0%3A2d%3A4c%3Af8%3A3e%3A87%3A8c%3Abf%3A34%3Ad6%3A72%3A6f%3A46%2C8b%3A75%3A88%3A08%3A41%3A78%3A11%3A5b%3A49%3A68%3A11%3A42%3A64%3A12%3A6d%3A49%2C3e%3A75%3A5f%3A41%3A69%3Ad1%3A67%3A42%3A5e%3Ad1%3A03%3Adb%3Ac8%3A04%3A90%3A84&values=142337%2C39179%2C34007%2C27799%2C21855&title=SSH%20keys%20reused%20across%20the%20internet%20%28port%3A22%29&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=2f%3A1c%3A34%3Ac9%3A4c%3A56%3A12%3A6c%3Ace%3Af2%3A10%3Aee%3A0f%3A3e%3A41%3Afe%2Cd8%3A0e%3A4d%3Ad3%3Ad7%3A00%3Ad7%3Aaa%3A8f%3A69%3A9f%3Aec%3Aaf%3A90%3Ab3%3A16%2C78%3Ae3%3Ac6%3Ad0%3A2d%3A4c%3Af8%3A3e%3A87%3A8c%3Abf%3A34%3Ad6%3A72%3A6f%3A46%2C8b%3A75%3A88%3A08%3A41%3A78%3A11%3A5b%3A49%3A68%3A11%3A42%3A64%3A12%3A6d%3A49%2C3e%3A75%3A5f%3A41%3A69%3Ad1%3A67%3A42%3A5e%3Ad1%3A03%3Adb%3Ac8%3A04%3A90%3A84&values=142337%2C39179%2C34007%2C27799%2C21855&title=SSH%20keys%20reused%20across%20the%20internet%20%28port%3A22%29&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=2f%3A1c%3A34%3Ac9%3A4c%3A56%3A12%3A6c%3Ace%3Af2%3A10%3Aee%3A0f%3A3e%3A41%3Afe%2Cd8%3A0e%3A4d%3Ad3%3Ad7%3A00%3Ad7%3Aaa%3A8f%3A69%3A9f%3Aec%3Aaf%3A90%3Ab3%3A16%2C78%3Ae3%3Ac6%3Ad0%3A2d%3A4c%3Af8%3A3e%3A87%3A8c%3Abf%3A34%3Ad6%3A72%3A6f%3A46%2C8b%3A75%3A88%3A08%3A41%3A78%3A11%3A5b%3A49%3A68%3A11%3A42%3A64%3A12%3A6d%3A49%2C3e%3A75%3A5f%3A41%3A69%3Ad1%3A67%3A42%3A5e%3Ad1%3A03%3Adb%3Ac8%3A04%3A90%3A84&values=142337%2C39179%2C34007%2C27799%2C21855&title=SSH%20keys%20reused%20across%20the%20internet%20%28port%3A22%29&unit=hosts" width="780" alt="tls-and-ssh-fingerprints"></a>

A faceta `ssh.fingerprint` conta hosts pela chave pública que o servidor SSH deles oferece. Quando um pequeno número de fingerprints domina a distribuição, isso significa que um grande número de hosts compartilha a mesma chave privada.

Isso importa por dois motivos. É um problema de segurança, porque um único comprometimento, um backup vazado ou uma máquina desativada, abre milhares de hosts de uma vez, e esses hosts se tornam indistinguíveis tanto para um atacante quanto para um defensor. É também uma ferramenta de fingerprinting, porque um host que oferece uma chave amplamente compartilhada é trivialmente identificável, e essa população pode ser contada e rastreada.

## Por que os dois recortes importam para o inventário de ativos

Juntos, eles transformam uma lista de hosts em uma lista de implementações. O fingerprint TLS diz qual stack está terminando a conexão, e o fingerprint SSH diz qual chave o host usa e, portanto, a qual população ele pertence.

Dois hosts podem parecer idênticos por fora, mesma porta, mesmo banner, mesmo certificado, e ainda assim diferir nesses dois aspectos. A maioria dos inventários de ativos para no certificado. Estas são as duas próximas perguntas.

## Ressalvas

Fingerprints identificam a implementação, não a versão, portanto um build com patch e um sem patch da mesma stack compartilham o mesmo fingerprint. Os valores JARM dependem da versão da biblioteca e de sua configuração, e algumas stacks permitem que a configuração altere o fingerprint. E as distribuições de fingerprints são moldadas por quais stacks são populares, e não por quais são seguras.

> Para reproduzir: `x shodan host count -f ssl.jarm 'port:443'` e `x shodan host count -f ssh.fingerprint 'port:22'`. Lembre-se de que o `-f` vem antes da consulta, veja x-cmd/x-cmd#515.
