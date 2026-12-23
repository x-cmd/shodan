# Impressões digitais de TLS e SSH

## O problema dos certificados

Um certificado TLS diz-te quem se está a apresentar. Não te diz o que está a terminar a ligação. São perguntas diferentes e, na internet moderna, têm frequentemente respostas diferentes.

Um host que serve um site através de uma CDN apresenta o certificado da CDN, um certificado perfeitamente válido para o domínio que pediste. Por trás dele pode estar o nginx, o Apache, uma aplicação em Go, um servidor de desenvolvimento Flask em Python ou uma appliance com quatro anos e uma pilha TLS predefinida. O certificado é idêntico em todos esses casos.

Para descobrir o que está realmente lá, é preciso obter a impressão digital do próprio handshake.

## JARM: a impressão digital da pilha TLS

```text
https://x-cmd.com/draw?type=hbar&labels=00000000000000000000000000000000000000000000000000000000000000%2C29d29d00029d29d00041d41d00041dcb3f8752a2d70d1dbf446fc46ab5df96%2C29d29d00029d29d21c29d29d29d29dab965d4179316d1f3a3c5dbe7d8829db%2C29d29d00029d29d00029d29d29d29da8f16e8f0a21d89b06fef5080cbd1b2a%2C29d29d00029d29d21c41d41d00041d0fc7ac8335432249e8becb757baaacec&values=9716808%2C4035455%2C2432295%2C2148551%2C1712644&title=TLS%20JARM%20fingerprint%20share%20%28port%3A443%29&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=00000000000000000000000000000000000000000000000000000000000000%2C29d29d00029d29d00041d41d00041dcb3f8752a2d70d1dbf446fc46ab5df96%2C29d29d00029d29d21c29d29d29d29dab965d4179316d1f3a3c5dbe7d8829db%2C29d29d00029d29d00029d29d29d29da8f16e8f0a21d89b06fef5080cbd1b2a%2C29d29d00029d29d21c41d41d00041d0fc7ac8335432249e8becb757baaacec&values=9716808%2C4035455%2C2432295%2C2148551%2C1712644&title=TLS%20JARM%20fingerprint%20share%20%28port%3A443%29&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=00000000000000000000000000000000000000000000000000000000000000%2C29d29d00029d29d00041d41d00041dcb3f8752a2d70d1dbf446fc46ab5df96%2C29d29d00029d29d21c29d29d29d29dab965d4179316d1f3a3c5dbe7d8829db%2C29d29d00029d29d00029d29d29d29da8f16e8f0a21d89b06fef5080cbd1b2a%2C29d29d00029d29d21c41d41d00041d0fc7ac8335432249e8becb757baaacec&values=9716808%2C4035455%2C2432295%2C2148551%2C1712644&title=TLS%20JARM%20fingerprint%20share%20%28port%3A443%29&unit=hosts" width="780" alt="tls-and-ssh-fingerprints"></a>

O JARM é uma impressão digital ativa. Funciona enviando um ClientHello TLS deliberadamente malformado e observando a reação do servidor. O padrão de resposta (que conjuntos de cifras são oferecidos e por que ordem, que extensões aparecem, como são formatados os erros) depende da implementação TLS do servidor. Dois servidores com pilhas diferentes produzem valores JARM diferentes, mesmo quando servem conteúdo idêntico com certificados idênticos.

A distribuição mostra quão concentrado isto é: um punhado de impressões digitais abrange milhões de hosts. Cada uma é uma implementação TLS distinta instalada em grande escala, e cada uma tem as suas peculiaridades, os seus bugs e as suas mitigações.

Na prática, isto permite-te contar quantas implementações reais estão por trás de um serviço aparentemente único, perceber que avisos de segurança se aplicam a cada uma e assinalar qualquer host cuja impressão digital não corresponda à pilha que afirma ter.

Há uma faceta relacionada, `ssl.ja3s`, que em vez disso obtém a impressão digital do lado do cliente, útil para identificar que software se está a ligar a ti.

## Impressões digitais de chaves SSH: quantas pessoas partilham uma chave

```text
https://x-cmd.com/draw?type=hbar&labels=2f%3A1c%3A34%3Ac9%3A4c%3A56%3A12%3A6c%3Ace%3Af2%3A10%3Aee%3A0f%3A3e%3A41%3Afe%2Cd8%3A0e%3A4d%3Ad3%3Ad7%3A00%3Ad7%3Aaa%3A8f%3A69%3A9f%3Aec%3Aaf%3A90%3Ab3%3A16%2C78%3Ae3%3Ac6%3Ad0%3A2d%3A4c%3Af8%3A3e%3A87%3A8c%3Abf%3A34%3Ad6%3A72%3A6f%3A46%2C8b%3A75%3A88%3A08%3A41%3A78%3A11%3A5b%3A49%3A68%3A11%3A42%3A64%3A12%3A6d%3A49%2C3e%3A75%3A5f%3A41%3A69%3Ad1%3A67%3A42%3A5e%3Ad1%3A03%3Adb%3Ac8%3A04%3A90%3A84&values=142337%2C39179%2C34007%2C27799%2C21855&title=SSH%20keys%20reused%20across%20the%20internet%20%28port%3A22%29&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=2f%3A1c%3A34%3Ac9%3A4c%3A56%3A12%3A6c%3Ace%3Af2%3A10%3Aee%3A0f%3A3e%3A41%3Afe%2Cd8%3A0e%3A4d%3Ad3%3Ad7%3A00%3Ad7%3Aaa%3A8f%3A69%3A9f%3Aec%3Aaf%3A90%3Ab3%3A16%2C78%3Ae3%3Ac6%3Ad0%3A2d%3A4c%3Af8%3A3e%3A87%3A8c%3Abf%3A34%3Ad6%3A72%3A6f%3A46%2C8b%3A75%3A88%3A08%3A41%3A78%3A11%3A5b%3A49%3A68%3A11%3A42%3A64%3A12%3A6d%3A49%2C3e%3A75%3A5f%3A41%3A69%3Ad1%3A67%3A42%3A5e%3Ad1%3A03%3Adb%3Ac8%3A04%3A90%3A84&values=142337%2C39179%2C34007%2C27799%2C21855&title=SSH%20keys%20reused%20across%20the%20internet%20%28port%3A22%29&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=2f%3A1c%3A34%3Ac9%3A4c%3A56%3A12%3A6c%3Ace%3Af2%3A10%3Aee%3A0f%3A3e%3A41%3Afe%2Cd8%3A0e%3A4d%3Ad3%3Ad7%3A00%3Ad7%3Aaa%3A8f%3A69%3A9f%3Aec%3Aaf%3A90%3Ab3%3A16%2C78%3Ae3%3Ac6%3Ad0%3A2d%3A4c%3Af8%3A3e%3A87%3A8c%3Abf%3A34%3Ad6%3A72%3A6f%3A46%2C8b%3A75%3A88%3A08%3A41%3A78%3A11%3A5b%3A49%3A68%3A11%3A42%3A64%3A12%3A6d%3A49%2C3e%3A75%3A5f%3A41%3A69%3Ad1%3A67%3A42%3A5e%3Ad1%3A03%3Adb%3Ac8%3A04%3A90%3A84&values=142337%2C39179%2C34007%2C27799%2C21855&title=SSH%20keys%20reused%20across%20the%20internet%20%28port%3A22%29&unit=hosts" width="780" alt="tls-and-ssh-fingerprints"></a>

A faceta `ssh.fingerprint` conta os hosts pela chave pública que o respetivo servidor SSH apresenta. Quando um pequeno número de impressões digitais domina a distribuição, há um grande número de hosts a partilhar a mesma chave privada.

Isto importa por duas razões. É um problema de segurança, porque um único comprometimento, uma cópia de segurança exposta ou uma máquina desativada, abre milhares de hosts de uma só vez, e esses hosts tornam-se indistinguíveis tanto para um atacante como para quem os defende. É também uma ferramenta de identificação, porque um host que apresenta uma chave amplamente partilhada é trivialmente identificável e é possível contar e acompanhar essa população.

## Porque é que os dois cortes importam para o inventário de ativos

Em conjunto, transformam uma lista de hosts numa lista de implementações. A impressão digital TLS indica que pilha está a terminar a ligação, e a impressão digital SSH indica que chave o host usa e, portanto, a que população pertence.

Dois hosts podem parecer idênticos vistos de fora, com a mesma porta, o mesmo banner e o mesmo certificado, e ainda assim diferir nestes dois aspetos. A maioria dos inventários de ativos fica-se pelo certificado. Estas são as duas perguntas seguintes.

## Ressalvas

As impressões digitais identificam a implementação, não a versão, pelo que uma compilação corrigida e uma não corrigida da mesma pilha partilham a impressão digital. Os valores JARM dependem da versão da biblioteca e da sua configuração, e algumas pilhas permitem que a configuração altere a impressão digital. E as distribuições de impressões digitais são moldadas pela popularidade das pilhas e não pela sua segurança.

> Para reproduzir: `x shodan host count -f ssl.jarm 'port:443'` e `x shodan host count -f ssh.fingerprint 'port:22'`. Lembra-te de que `-f` vem antes da consulta, ver x-cmd/x-cmd#515.
