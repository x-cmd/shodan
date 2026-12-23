# Qué mide Shodan y qué hace esta página con ello

## La diferencia entre Shodan y un buscador

Un buscador web pregunta qué dicen las páginas. Shodan pregunta qué se está ejecutando. Se conecta a los hosts y mira lo que exponen: puertos abiertos, el banner que envía cada servicio, el certificado TLS, las cabeceras HTTP, el fingerprint del sistema operativo. No hay un índice de páginas, hay un índice de hosts y de los servicios que ejecutan.

Por eso sus resultados se organizan en torno a **facets** en lugar de palabras clave. Un facet es una dimensión por la que puedes desglosar un conjunto de resultados, y Shodan ofrece 39:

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

Léelo como un esquema de internet. Dónde están las cosas (`country`, `city`, `asn`, `org`, `isp`), qué ejecutan (`port`, `product`, `version`, `cpe`), sobre qué están construidas (`os`), qué sirven (`http.title`, `http.status`, `http.waf`), qué criptografía usan (`ssl.jarm`, `ssl.ja3s`, `ssl.cert.*`, `ssl.version`), qué claves reutilizan (`ssh.fingerprint`) y qué fallos tienen (`vuln`).

## El hueco que cubre esta página

Un desglose por facets llega en JSON, y un JSON pegado en una issue de GitHub, un mensaje de chat o una entrada de blog es algo que la gente pasa de largo. Un número en una tabla es mejor. Una imagen es mejor todavía, porque la forma de una distribución suele ser el hallazgo, y el JSON oculta la forma.

Así que este sitio los representa gráficamente. No como capturas de pantalla, sino como gráficos cuyos datos siguen siendo consultables, porque aquí un gráfico es una URL con los parámetros escritos a la vista.

Esa última propiedad es la que importa. Si la URL se puede editar, la consulta se puede editar. Cambia `product:nginx` por `org:yourcompany` o `net:10.0.0.0/8` y la misma plantilla se convierte en una imagen de tu propia superficie de ataque. Los usuarios de Shodan pueden hacerlo por sí mismos, con la tabla de facets que hay al final de esta página como menú.

## Cómo leer el resto de este sitio

**Exposure** trata de qué parte de internet ejecuta un servicio determinado, cómo ha cambiado esa cifra y dónde se concentra. **Vulnerabilities** trata de qué fallos conocidos siguen siendo alcanzables y cuáles de ellos se están explotando deliberadamente. **Fingerprints** trata de lo que revelan las capas TLS y SSH y que un certificado no muestra.

## Alcance y honestidad

Todas las cifras de este sitio se consultaron el **2026-10-29** contra la API de Shodan y variarán con el tiempo. Shodan cuenta lo que ha escaneado, así que su cobertura depende de su flota de escaneo y de sus puntos de observación: no es un censo de internet. Lee los recuentos como órdenes de magnitud y como proporciones, no como totales exactos.

Cuando un número tiene un sesgo concreto, la página lo dice: los recuentos de asignación de IPv4 son asignaciones y no direcciones, y los desgloses por país reflejan dónde está el alojamiento y no dónde se usa el software.

> CLI: `x shodan` — consulta [x-cmd.com/mod/shodan](https://x-cmd.com/mod/shodan) Datos: [api.shodan.io](https://api.shodan.io) · [internetdb.shodan.io](https://internetdb.shodan.io), sin clave La lista de facets está disponible en vivo: `x shodan trend facets`
