# Huellas TLS y SSH

## El problema de los certificados

Un certificado TLS te dice quién se presenta. No te dice qué está terminando la conexión. Son preguntas distintas y, en la internet actual, a menudo tienen respuestas distintas.

Un host que sirve un sitio a través de una CDN presenta el certificado de la CDN, un certificado perfectamente válido para el dominio que has pedido. Detrás puede haber nginx, o Apache, o una aplicación en Go, o un servidor de desarrollo de Python Flask, o un appliance de hace cuatro años con una pila TLS por defecto. El certificado es idéntico en todos esos casos.

Para averiguar qué hay realmente ahí hay que tomar la huella del propio handshake.

## JARM: la huella de la pila TLS

```text
https://x-cmd.com/draw?type=hbar&labels=00000000000000000000000000000000000000000000000000000000000000%2C29d29d00029d29d00041d41d00041dcb3f8752a2d70d1dbf446fc46ab5df96%2C29d29d00029d29d21c29d29d29d29dab965d4179316d1f3a3c5dbe7d8829db%2C29d29d00029d29d00029d29d29d29da8f16e8f0a21d89b06fef5080cbd1b2a%2C29d29d00029d29d21c41d41d00041d0fc7ac8335432249e8becb757baaacec&values=9716808%2C4035455%2C2432295%2C2148551%2C1712644&title=TLS%20JARM%20fingerprint%20share%20%28port%3A443%29&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=00000000000000000000000000000000000000000000000000000000000000%2C29d29d00029d29d00041d41d00041dcb3f8752a2d70d1dbf446fc46ab5df96%2C29d29d00029d29d21c29d29d29d29dab965d4179316d1f3a3c5dbe7d8829db%2C29d29d00029d29d00029d29d29d29da8f16e8f0a21d89b06fef5080cbd1b2a%2C29d29d00029d29d21c41d41d00041d0fc7ac8335432249e8becb757baaacec&values=9716808%2C4035455%2C2432295%2C2148551%2C1712644&title=TLS%20JARM%20fingerprint%20share%20%28port%3A443%29&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=00000000000000000000000000000000000000000000000000000000000000%2C29d29d00029d29d00041d41d00041dcb3f8752a2d70d1dbf446fc46ab5df96%2C29d29d00029d29d21c29d29d29d29dab965d4179316d1f3a3c5dbe7d8829db%2C29d29d00029d29d00029d29d29d29da8f16e8f0a21d89b06fef5080cbd1b2a%2C29d29d00029d29d21c41d41d00041d0fc7ac8335432249e8becb757baaacec&values=9716808%2C4035455%2C2432295%2C2148551%2C1712644&title=TLS%20JARM%20fingerprint%20share%20%28port%3A443%29&unit=hosts" width="780" alt="tls-and-ssh-fingerprints"></a>

JARM es una huella activa. Funciona enviando un ClientHello de TLS deliberadamente malformado y observando cómo reacciona el servidor. El patrón de respuesta, es decir, qué suites de cifrado se ofrecen y en qué orden, qué extensiones aparecen y cómo se formatean los errores, depende de la implementación TLS del servidor. Dos servidores con pilas distintas producen valores JARM distintos incluso cuando sirven contenido idéntico con certificados idénticos.

La distribución muestra hasta qué punto está concentrado: un puñado de huellas abarca millones de hosts. Cada una es una implementación TLS distinta desplegada a gran escala, y cada una tiene sus propias rarezas, fallos y mitigaciones.

En la práctica, esto te permite contar cuántas implementaciones reales hay detrás de un servicio aparentemente único, determinar qué avisos de seguridad afectan a cada una y marcar cualquier host cuya huella no coincida con la pila que dice usar.

Hay una faceta relacionada, `ssl.ja3s`, que en cambio toma la huella del lado del cliente, útil para identificar qué software se está conectando contigo.

## Huellas de claves SSH: cuánta gente comparte una misma clave

```text
https://x-cmd.com/draw?type=hbar&labels=2f%3A1c%3A34%3Ac9%3A4c%3A56%3A12%3A6c%3Ace%3Af2%3A10%3Aee%3A0f%3A3e%3A41%3Afe%2Cd8%3A0e%3A4d%3Ad3%3Ad7%3A00%3Ad7%3Aaa%3A8f%3A69%3A9f%3Aec%3Aaf%3A90%3Ab3%3A16%2C78%3Ae3%3Ac6%3Ad0%3A2d%3A4c%3Af8%3A3e%3A87%3A8c%3Abf%3A34%3Ad6%3A72%3A6f%3A46%2C8b%3A75%3A88%3A08%3A41%3A78%3A11%3A5b%3A49%3A68%3A11%3A42%3A64%3A12%3A6d%3A49%2C3e%3A75%3A5f%3A41%3A69%3Ad1%3A67%3A42%3A5e%3Ad1%3A03%3Adb%3Ac8%3A04%3A90%3A84&values=142337%2C39179%2C34007%2C27799%2C21855&title=SSH%20keys%20reused%20across%20the%20internet%20%28port%3A22%29&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=2f%3A1c%3A34%3Ac9%3A4c%3A56%3A12%3A6c%3Ace%3Af2%3A10%3Aee%3A0f%3A3e%3A41%3Afe%2Cd8%3A0e%3A4d%3Ad3%3Ad7%3A00%3Ad7%3Aaa%3A8f%3A69%3A9f%3Aec%3Aaf%3A90%3Ab3%3A16%2C78%3Ae3%3Ac6%3Ad0%3A2d%3A4c%3Af8%3A3e%3A87%3A8c%3Abf%3A34%3Ad6%3A72%3A6f%3A46%2C8b%3A75%3A88%3A08%3A41%3A78%3A11%3A5b%3A49%3A68%3A11%3A42%3A64%3A12%3A6d%3A49%2C3e%3A75%3A5f%3A41%3A69%3Ad1%3A67%3A42%3A5e%3Ad1%3A03%3Adb%3Ac8%3A04%3A90%3A84&values=142337%2C39179%2C34007%2C27799%2C21855&title=SSH%20keys%20reused%20across%20the%20internet%20%28port%3A22%29&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=2f%3A1c%3A34%3Ac9%3A4c%3A56%3A12%3A6c%3Ace%3Af2%3A10%3Aee%3A0f%3A3e%3A41%3Afe%2Cd8%3A0e%3A4d%3Ad3%3Ad7%3A00%3Ad7%3Aaa%3A8f%3A69%3A9f%3Aec%3Aaf%3A90%3Ab3%3A16%2C78%3Ae3%3Ac6%3Ad0%3A2d%3A4c%3Af8%3A3e%3A87%3A8c%3Abf%3A34%3Ad6%3A72%3A6f%3A46%2C8b%3A75%3A88%3A08%3A41%3A78%3A11%3A5b%3A49%3A68%3A11%3A42%3A64%3A12%3A6d%3A49%2C3e%3A75%3A5f%3A41%3A69%3Ad1%3A67%3A42%3A5e%3Ad1%3A03%3Adb%3Ac8%3A04%3A90%3A84&values=142337%2C39179%2C34007%2C27799%2C21855&title=SSH%20keys%20reused%20across%20the%20internet%20%28port%3A22%29&unit=hosts" width="780" alt="tls-and-ssh-fingerprints"></a>

La faceta `ssh.fingerprint` cuenta los hosts según la clave pública que ofrece su servidor SSH. Que un número reducido de huellas domine la distribución significa que un gran número de hosts comparte la misma clave privada.

Esto importa por dos razones. Es un problema de seguridad, porque un solo compromiso, una copia de seguridad filtrada o una máquina retirada del servicio, abre miles de hosts a la vez, y esos hosts se vuelven indistinguibles tanto para un atacante como para un defensor. También es una herramienta de fingerprinting, porque un host que ofrece una clave ampliamente compartida es trivialmente identificable, y esa población se puede contar y rastrear.

## Por qué ambos cortes importan para el inventario de activos

Juntos convierten una lista de hosts en una lista de implementaciones. La huella TLS indica qué pila está terminando la conexión, y la huella SSH indica qué clave usa el host y, por tanto, a qué población pertenece.

Dos hosts pueden parecer idénticos desde fuera, mismo puerto, mismo banner, mismo certificado, y aun así diferir en estos dos aspectos. La mayoría de los inventarios de activos se quedan en el certificado. Estas son las dos preguntas siguientes.

## Salvedades

Las huellas identifican la implementación, no la versión, así que una compilación parcheada y otra sin parchear de la misma pila comparten huella. Los valores JARM dependen de la versión de la biblioteca y de su configuración, y algunas pilas permiten que la configuración cambie la huella. Y las distribuciones de huellas reflejan qué pilas son populares, no cuáles son seguras.

> Para reproducirlo: `x shodan host count -f ssl.jarm 'port:443'` y `x shodan host count -f ssh.fingerprint 'port:22'`. Recuerda que `-f` va antes de la consulta; consulta x-cmd/x-cmd#515.
