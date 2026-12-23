# La vía sin clave

## Todo lo anterior necesitaba una clave. Esto no.

La API principal de Shodan exige una cuenta y una API key. Existe un segundo endpoint, `internetdb.shodan.io`, que devuelve datos con la misma estructura para un único host, sin clave, sin cuenta y sin tener que negociar límites de peticiones:

```sh
curl -s https://internetdb.shodan.io/1.1.1.1
```

```json
{"cpes":["cpe:/a:cloudflare:cloudflare"],
 "hostnames":["one.one.one.one","wtby.wlc.theeyecaregroup.com"],
 "ip":"1.1.1.1",
 "ports":[53,69,80,443,2053,2082,2087,2096,8080,8443,8880],
 "tags":["pqc"],
 "vulns":[]}
```

Un curl por IP: esa es toda la interfaz.

## Puertos abiertos por host en diez hosts conocidos

```text
https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports
```

<a href="https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports"><img src="https://x-cmd.com/draw?type=hbar&labels=104.16.0.1%2C162.159.1.1%2C1.1.1.1%2C208.67.222.222%2C9.9.9.9%2C140.82.121.4%2C8.8.8.8%2C151.101.1.140%2C13.107.42.14%2C185.199.108.153&values=13%2C12%2C11%2C4%2C3%2C3%2C2%2C2%2C2%2C2&title=Shodan%20InternetDB%3A%20open%20ports%20per%20host&unit=ports" width="780" alt="the-keyless-path"></a>

## Frecuencia de puertos en esos mismos diez hosts

```text
https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts
```

<a href="https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts"><img src="https://x-cmd.com/draw?type=bar&labels=443%2C80%2C53%2C2082%2C2087%2C2096%2C8080%2C8443%2C2052%2C2053%2C2083%2C2086%2C2095%2C8880%2C22%2C5353%2C69%2C853&values=10%2C8%2C5%2C3%2C3%2C3%2C3%2C3%2C2%2C2%2C2%2C2%2C2%2C2%2C1%2C1%2C1%2C1&title=Shodan%20InternetDB%3A%20port%20frequency%20across%2010%20hosts&unit=hosts" width="780" alt="the-keyless-path"></a>

## Qué muestra la muestra

Dos hosts, `104.16.0.1` de Cloudflare, con 13 puertos, y `162.159.1.1`, con 12, tienen el juego completo de puertos HTTP alternativos: 2052, 2082, 2083, 2086, 2087, 2095, 2096, 8080, 8443, 8880. Son los puertos de Spectrum y de proxy de Cloudflare, y son justo los que nunca salen cuando se habla de qué puertos abrir.

En el otro extremo, `8.8.8.8` y `13.107.42.14` exponen dos puertos cada uno. La horquilla de 2 a 13 puertos dice menos de las organizaciones que de los productos que ejecutan y de hasta qué punto se han personalizado.

## Cuándo usar cada una

Recurre a internetdb cuando te hayan pasado una lista de direcciones, una lista de credenciales filtradas, una lista de objetivos de phishing o una de respuesta a incidentes, y quieras hacer un triaje rápido. Es la primera pasada más rápida posible porque no requiere ninguna configuración. También sirve cuando estás escribiendo un script y quieres una comprobación sin dependencias, y cuando quieres una respuesta por host, sin agregación.

Recurre a la API autenticada cuando necesites agregación, que es la razón de ser de este sitio. Los desgloses por facetas requieren `/shodan/host/count` con una consulta y un parámetro facets. También la necesitas para los 113 meses de tendencias y para los endpoints de escaneo, y cuando lo que quieres son los recuentos y no una muestra.

## Un script para agregarlo por tu cuenta

Como el endpoint es tan sencillo, la foto completa de una lista de IP ocupa unas quince líneas:

```sh
for ip in $(cat ips.txt); do
  curl -s "https://internetdb.shodan.io/$ip"
done | jq -r '.ports[]?' | sort | uniq -c | sort -rn
```

Añade un poco de agrupación con jq y tendrás un histograma de puertos para cualquier conjunto de direcciones, el rango de un nuevo proveedor, la infraestructura de un cliente o una lista filtrada, sin cuenta y en cuestión de segundos.

## Advertencias

internetdb cubre un subconjunto del índice de Shodan. Está optimizado para los campos que más se consultan y no ofrece facetas, tendencias ni escaneo. Un host que no aparece en el índice de Shodan devuelve `{"detail":"Not Found"}`, lo que significa que no tenemos nada sobre ese host, no que el host esté caído. Son afirmaciones muy distintas. Además, los datos son una instantánea del momento en que Shodan escaneó ese host por última vez, que puede haber sido hace meses.

> Para reproducirlo: recorre cualquier lista de IP con `curl -s https://internetdb.shodan.io/<ip>` y agrega el array `ports`.
