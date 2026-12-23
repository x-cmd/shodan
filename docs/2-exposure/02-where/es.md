# Dónde está la exposición

## Dos preguntas distintas

«¿Está desplegado aquí este producto?» y «¿viene de aquí el abuso?» parecen la misma pregunta. No lo son, y tienen respuestas distintas, por eso esta página muestra las dos.

La geografía de producto indica dónde están físicamente los servidores que ejecutan un software, lo cual es un dato sobre la estructura del mercado: quién aloja, dónde y con qué densidad. La geografía del abuso indica dónde viven realmente los hosts que ejecutan un protocolo peligroso, lo cual es un dato sobre la reventa y el abuso: qué redes transportan el tráfico del que se abusa y qué proveedores están dispuestos a alojarlo.

## Geografía de producto: nginx por país

```text
https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=US%2CCN%2CHK%2CJP%2CDE&values=15196466%2C9905515%2C3917034%2C3172078%2C2862913&title=Internet-exposed%20nginx%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

56,9 millones de hosts nginx observables y una distribución muy concentrada: solo Estados Unidos, China y Hong Kong acumulan una proporción muy grande.

Hong Kong es el caso que destaca y merece una explicación, no un encogimiento de hombros. Que un territorio pequeño tenga un número desproporcionado de servidores expuestos no es una casualidad relacionada con los usuarios de Hong Kong, es un dato sobre su mercado de hosting: una enorme densidad de servidores pequeños, baratos y configurados con frecuencia, muchos de ellos ejecutando el software que su operador haya instalado. Tiene la misma forma que la conversación sobre el «hosting a prueba de balas», y las cifras son coherentes con ello.

## Geografía del abuso: telnet y RDP

```text
https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=CN%2CBR%2CUS%2CKR%2CJP&values=408643%2C134908%2C64871%2C39415%2C37486&title=Internet-exposed%20telnet%20%28port%3A23%29%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

```text
https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts
```

<a href="https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts"><img src="https://x-cmd.com/draw?type=hbar&labels=CN%2CUS%2CSG%2CDE%2CGB&values=789547%2C426853%2C202957%2C132330%2C92599&title=Internet-exposed%20RDP%20%28port%3A3389%29%20by%20country&unit=hosts" width="780" alt="where-the-exposure-is"></a>

La exposición de telnet es diminuta en términos absolutos, 1,15 millones de hosts, y la de RDP ronda los 2,4 millones. Ambos son puertos que aparecen una y otra vez en los informes sobre brechas, y ambos se distribuyen de forma distinta a nginx: no según dónde usa la gente el protocolo, sino según qué redes acaban transportándolo.

La consecuencia operativa es directa. Si estás redactando una lista de bloqueo, te interesa la geografía del abuso; si estás dimensionando un mercado o planificando un despliegue, te interesa la geografía de producto. Usar una para responder a la otra es un error común y caro.

## Qué pueden y qué no pueden decirte los datos por país de Shodan

`country` es la geolocalización de la IP, que en los rangos de nube y CDN es la ubicación de la asignación y no la del operador. Un rango de Cloudflare está registrado en un país y da servicio a todo el mundo. Los recuentos son los observables por Shodan, así que los países con una cobertura de escaneo densa están sobrerrepresentados. Y ninguno de los dos cortes te dice nada sobre las personas que usan el servicio, que de todos modos casi nunca es lo que quieres saber.

> Para reproducirlo: `x shodan host count -f country 'product:nginx'`, y fíjate en el orden de los argumentos: `-f` va antes de la consulta. Ese orden es un bug del módulo actual, registrado en x-cmd/x-cmd#515.
