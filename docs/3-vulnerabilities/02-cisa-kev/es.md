# Vulnerabilidades explotadas conocidas de CISA

## Qué es en realidad la lista KEV

El catálogo Known Exploited Vulnerabilities de CISA no es una base de datos de vulnerabilidades ni una lista de gravedad. Es una orden de parcheo. Una entrada significa que tenemos pruebas de que esto se está explotando activamente y las agencias federales de EE. UU. deben parchearlo antes de esta fecha.

Estar en la lista dice algo sobre la explotación, no sobre lo grave que es el fallo. Algunas entradas tienen un CVSS 4.0; otras son deuda técnica que solo pasó a ser explotable porque todo lo demás ya estaba parcheado. El catálogo tiene 1.762 entradas.

## Por fabricante

```text
https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs
```

<a href="https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs"><img src="https://x-cmd.com/draw?type=hbar&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&values=390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&title=CISA%20KEV%20catalog%20by%20vendor%20(n%3D1762)&unit=CVEs" width="780" alt="cisa-known-exploited-vulnera"></a>

## Por fabricante, desglosado por ransomware

```text
https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs
```

<a href="https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs"><img src="https://x-cmd.com/draw?type=hbar&t=xcmd-issue&labels=Microsoft%2CCisco%2CApple%2CAdobe%2CGoogle%2COracle%2CApache%2CIvanti%2CLinux%2CFortinet%2CCitrix%2CD-Link&series=All%3A390%2C101%2C95%2C83%2C76%2C46%2C41%2C36%2C32%2C32%2C27%2C26&series=Ransomware%3A117%2C14%2C13%2C12%2C11%2C9%2C8%2C8%2C7%2C6%2C6%2C5&title=CISA%20KEV%3A%20all%20vs%20ransomware-linked%20by%20vendor&unit=CVEs" width="780" alt="cisa-known-exploited-vulnera"></a>

361 de las 1.762 entradas tienen `knownRansomwareCampaignUse = Known`.

## Cómo leer el primer gráfico

Microsoft domina con 390 entradas, y esa cifra le da un protagonismo engañoso. Microsoft distribuye decenas de componentes versionados por separado, cada uno con su propio ciclo de parches, y cada uno genera su propio CVE. Un gran fabricante con un amplio catálogo de productos siempre encabezará un recuento por fabricante. Le siguen Cisco (101), Apple (95) y Adobe (83), los tres con appliances o software de endpoint en los que el cliente no controla la vía de actualización.

## Cómo leer el segundo gráfico

El corte más interesante no es quién tiene más KEV, sino a quién se le está sacando partido económico activamente.

Fortinet tiene 14 entradas y más de la mitad están vinculadas a ransomware. SonicWall tiene 13, con una alta proporción de ransomware. Ivanti tiene 12, y la mayoría están vinculadas a ransomware. Oracle tiene 13.

Se trata de concentradores VPN, firewalls y appliances de perímetro, justo el tipo de dispositivo por el que entran los operadores de ransomware: expuestos a internet, depositarios de credenciales y a menudo sin parchear porque la vía de actualización pasa por un contrato de soporte.

Así que la clave está en la combinación. Figurar en KEV te dice si un producto se está explotando. La columna de ransomware te dice cómo se monetiza esa explotación. En los appliances de perímetro ambas cosas se funden en una sola, y en el software de consumo son completamente distintas.

Un producto que aparece en la primera columna pero no en la segunda se está explotando para obtener acceso, espiar o montar botnets. Un producto que aparece en ambas se está explotando por dinero.

## Por qué merece una página propia

El catálogo KEV es público, gratuito, se actualiza a diario y, para la mayoría de la gente, es completamente ilegible. Es un CSV con 12 columnas. Convertirlo en una imagen es precisamente la gracia: una lista de órdenes regulatorias que nadie lee pasa a ser un gráfico con el que un equipo de redes puede tomar decisiones en una reunión.

El mismo gráfico sirve para la gestión de vulnerabilidades de cualquier organización, si distribuyes tu backlog de parches en esas mismas dos columnas.

## Advertencias

El catálogo KEV tiene alcance federal estadounidense. Su contenido refleja aquello de lo que se informa a las agencias de EE. UU. y no es un censo mundial de la explotación. «Vinculada a ransomware» significa que CISA ha atribuido esa campaña, lo cual no equivale a que sea la única forma en que se explota. Y los recuentos por fabricante reflejan la amplitud de su catálogo de productos más que su postura de seguridad.

> Para reproducirlo: `x kev ls`, que descarga directamente el `known_exploited_vulnerabilities.csv` de CISA. El catálogo tiene 12 columnas, entre ellas `knownRansomwareCampaignUse`, `dueDate`, `requiredAction` y `cwes`.
