# Puertos, redes, sistemas operativos

## La larga cola de puertos es una huella digital

Las distribuciones de puertos suelen descartarse por aburridas, porque, claro, dominan el 80 y el 443. Lo interesante está en la cola.

```text
https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=80%2C443%2C888%2C5000%2C5001&values=11430376%2C10007657%2C465184%2C453353%2C435349&title=Internet-exposed%20nginx%20by%20port&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

Detrás del 80 y del 443 hay una larga lista de puertos HTTP alternativos: 888, 5000, 5001, 2052, 2082, 2083, 2086, 2087, 2095, 2096, 8080, 8443, 8880.

No son elecciones al azar. El puerto 8880 y el 8443 son los predeterminados de determinados paneles y stacks de proxy. Un puerto HTTP no estándar delante de nginx suele significar una de tres cosas: un panel de administración, un túnel o proxy, o un intento deliberado de evitar los puertos predeterminados. En cualquier caso, el número de puerto te dice qué stack se está ejecutando antes de que te conectes a él.

Por eso merece la pena representar gráficamente las distribuciones de puertos en lugar de limitarse a listarlas. Una distribución de puertos es una huella digital de las prácticas de despliegue de una población, y las prácticas de despliegue se traducen directamente en superficie de ataque.

## Qué redes concentran la exposición

```text
https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=as54994%2Cas16509%2Cas37963%2Cas14061%2Cas4837&values=17186485%2C2988458%2C2160738%2C1412087%2C1329742&title=Internet-exposed%20nginx%20by%20ASN&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

```text
https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=as17557%2Cas139341%2Cas16276%2Cas40509%2Cas396982&values=92909%2C45540%2C30744%2C27459%2C27345&title=Internet-exposed%20SMB%20%28port%3A445%29%20by%20ASN&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

La vista por ASN responde a la otra mitad de la pregunta: no qué está expuesto, sino quién lo expone.

El caso llamativo es SMB en el puerto 445. Es el puerto expuesto con más consecuencias de internet, la columna vertebral de la mayoría de las campañas de ransomware y gusanos, y su exposición se concentra con fuerza en un pequeño número de grandes proveedores de hosting. Esos mismos proveedores aparecen en los primeros puestos de todos los informes de abuso. Más que una coincidencia, es una observación sobre la cadena de suministro.

La distribución de nginx por ASN es más amplia y difusa, lo que concuerda con lo que es nginx: un servidor de propósito general que usa todo el mundo.

## Qué sistemas operativos hay ahí fuera

```text
https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=Ubuntu%2CWindows%2CLinux%203.x%2CWindows%207%20or%208%2CLinux%202.6.x&values=2077679%2C1149468%2C651459%2C435006%2C396956&title=OS%20of%20internet-exposed%20HTTPS%20hosts&unit=hosts" width="780" alt="ports-networks-operating-sys"></a>

Hosts HTTPS por sistema operativo. Windows Server tiene una cuota menor de lo que cabría esperar, lo que refleja la última década de contenerización: la mayor parte de lo que está expuesto en el 443 es Linux, y buena parte de ese Linux es una imagen de contenedor más que un host.

## Por qué esta combinación es útil para el inventario de activos

Junta los tres cortes y obtendrás una imagen que es realmente difícil de conseguir de otra manera. El corte por puerto te dice qué stack ejecuta un host: un panel de administración, un proxy, un servidor web sin más. El corte por ASN te dice con qué operador estás tratando. El corte por sistema operativo te dice a qué te enfrentas técnicamente.

El resultado interesante es el producto cruzado. Una gran población de SMB expuesto en un solo ASN es una historia sobre los clientes de ese proveedor. Una población del puerto 8880 repartida entre muchos ASN es una historia sobre la configuración predeterminada de un panel de software. Ambas solo se ven en la intersección.

## Salvedades

Los puertos y productos son los observados por Shodan, y un servicio detrás de un proxy o con una configuración no estándar no se atribuirá como cabría suponer. La faceta de puertos devuelve los cinco primeros por recuento, no la distribución completa, así que una larga cola más allá de esos cinco resulta invisible aquí. En los recuentos por ASN dominan los grandes proveedores, y las excepciones interesantes son justo lo que queda recortado.

> Para reproducirlo: `x shodan host count -f port 'product:nginx'`, y lo mismo con `-f asn` y `-f os`. Ten en cuenta que `-f` va antes de la consulta, consulta x-cmd/x-cmd#515.
