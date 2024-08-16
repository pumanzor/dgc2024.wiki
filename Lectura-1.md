## Intro

- Que es Seguridad? es dificil definirlo en una sola frase pero quizas podemos obtener distintos puntos de vista dentro de esta lectura y llegar a un consenso.
* Muchos sistemas están conectados a Internet entonces podemos pensar que vamos a tener algun tipo de adversario. Por lo tanto, es posible que el diseño de muchos sistemas se deba abordar la seguridad, es decir, ¿seguira funcionando el sistema cuando haya un adversario o me esten atacando?


ok pensemos en seguridad , eso implica una objetivo (asegurar activos p.ej) vs algun adversario-> el cual quiere acceder a nuestros archivos para eliminarlos, hacer que nada funcione, robarlos para luego solictar rescate y digamos que seguridad es detenerlo

en general pensar en seguridad es romperlo o dividirlo en 3 partes


* **Politica:** que es lo que esta permitido o no y vendria siendo la meta que queremos lograr, dar algunos ejemplos, solo esta permitido el puerto 443, solo algunos usuarios pueden acceder a ciertos archivos, no esta permitido el puerto 445, 139 por default cuando se crea una nueva maquina virtual, una politica tambien deberia permitir que los datos sean confidenciales (que ALM den los ej), integros (ej)  y que esten siempre disponibles (ej.)

-- **Objetivos comunes de la política: confidencialidad, integridad, disponibilidad**

PERO creo que esto no es suficiente si no sabemos que esta pensado el adversario o el bad guy , para ello debe pensar en

* **Modelo de amenaza:** suposiciones sobre lo que podría hacer el atacante.ej. pueden adivinar contraseñas, puede acceder sin autorizacion a mis archivos (desde adentro o desde Internet) ,que mas?

* **Mecanismo:** medios que su tu sistema proporciona para ayudar a mantener la política o cumplirla. p.ej. cuentas de usuario, contraseñas, permisos de archivos, cifrado. etc

** Objetivo resultante: no hay forma de que el adversario dentro del modelo de amenaza viole la política.**


## Por qué la seguridad es difícil, es un objetivo negativo.

1. Necesidad de garantizar la política, asumiendo el modelo de amenaza. 
2. Es difícil pensar en todas las formas posibles en las que un atacante podría entrar.
3. Los modelos de amenazas realistas son abiertos 
4. Contraste: es fácil comprobar si se cumple un objetivo positivo, Alicia puede acceder al archivo.
5. El eslabón más débil importa.
6. Proceso iterativo: diseño, actualización del modelo de amenazas según sea necesario, etc.


**¿De qué sirve si no podemos lograr una seguridad perfecta?**

Amplieemos los límites de cada sistema para ver cuándo falla.

1. Es probable que cada sistema tenga algún punto de ruptura que conduzca a un compromiso.
2. No significa necesariamente que el sistema no sea útil: depende del contexto.
3. Es importante comprender lo que un sistema puede hacer y lo que no puede hacer.

En realidad, se debe gestionar el riesgo de seguridad versus el beneficio.

* Sistemas más seguros significan menos riesgo (o consecuencia) de algunos compromisos.
* Un sistema inseguro puede requerir una auditoría manual para comprobar si hay ataques, etc.
* Un mayor coste del ataque significa que se disuadirá a más adversarios

Una mayor seguridad a menudo hace que las nuevas funciones sean prácticas y seguras. Supongamos que quieres ejecutar alguna aplicación en su sistema. Las grandes empresas a veces prohíben a los usuarios instalar software que no haya sido aprobado en materia de seguridad.

De manera similar, las VPN hacen que sea práctico mitigar el riesgo de permitir que los empleados se conecten a una red corporativa desde cualquier lugar de Internet.

## Lo que sale mal 

**1. problemas con la política. Recuperacion de claves de un email**


- Gmail password reset: send a verification link to a backup email address.-
- Google helpfully prints part of the backup email address.
- Apple password reset: need billing address, last 4 digits of credit card.
- Address can be easy, but how to get 4 digits of user's credit card
- Amazon: can add a credit card to an account, no password required.
- Amazon: will not print credit card numbers. But will print last 4 digits!

¿Cómo resolver?
Piense detenidamente en las implicaciones de las declaraciones de políticas.
Algunas herramientas de verificación de políticas pueden ayudar, pero necesitan una manera de especificar qué es lo malo.

**2. Qué sale mal : problemas con el modelo/suposiciones de amenazas**

- Ejemplo: factores humanos no contabilizados, ej.
- El usuario recibe un correo electrónico solicitando renovar su cuenta de correo electrónico, transferir dinero o...
- Ataques de phishing.El soporte técnico recibe una llamada de alguien convincente.

Ejemplo: suponiendo que su hardware sea confiable.
* Si la NSA es su adversario, resulta que no es una buena suposición.
* Los adversarios pueden conectarse a una red inalámbrica insegura detrás del firewall


Cada CISO sueña con la computadora invulnerable. Un método común para hacer a prueba de balas un sistema es desconectarlo del mundo exterior. Sin Internet. Sin inalámbricos. Sin módem. Luego rodeas la computadora con guardias y puertas. Esto se llama sistema con aislamiento de aire y se supone que es a prueba de hackeos.

En realidad, no lo es.

https://www.f5.com/labs/articles/cisotociso/attacking-air-gap-segregated-computers

En 2010, se descubrió que el malware Stuxnet había saltado un aislamiento de aire y comprometió casi una quinta parte de las centrífugas nucleares de Irán, causando retrasos significativos. El malware Stuxnet fue posteriormente atribuido a los Estados Unidos e Israel trabajando juntos para debilitar el programa nuclear iraní. De hecho, hackear sistemas con aislamiento de aire es el ámbito del atacante avanzado.

Si bien los sistemas con aislamiento de aire se utilizan en agencias militares seguras e industrias relacionadas, también se pueden encontrar en otros lugares. Cualquier sistema crítico que no pueda ser contaminado o espiado a menudo está aislado de aire. Esto incluye equipos médicos que sostienen la vida, almacenes críticos de propiedad intelectual altamente valiosa y los sistemas de Control y Adquisición de Datos Supervisorios (SCADA) que controlan los sistemas de agua y energía. Las criptomonedas como Bitcoin y Ethereum también utilizan sistemas de almacenamiento aislados de aire llamados billeteras frías para almacenar de forma segura la clave privada que puede desbloquear la moneda.

Penetrando una brecha de aire

Entonces, ¿cómo logra un atacante entrar en una computadora sin conexiones con el mundo exterior? Una forma es hacer lo que los atacantes solían hacer en los viejos tiempos: poner el malware en un disquete. Pasé una buena parte de mi carrera temprana limpiando el virus Stoned de los sistemas del laboratorio informático del campus. Ya no tenemos unidades de disquete, gracias a Dios. Sin embargo, tenemos el equivalente moderno: la unidad de memoria USB. Stuxnet utilizó malware entregado por USB para llevar su carga útil a las centrífugas con aislamiento de aire. Esta técnica parece ser un truco común en el repertorio de la CIA para atacar sistemas con aislamiento de aire. El Proyecto Sauron, otro malware avanzado, se esconde en una unidad USB para llegar a objetivos con aislamiento de aire.

Otra forma de comprometer un sistema con aislamiento de aire es "pre-penetrarlo" antes de que termine en la brecha de aire sabotear su cadena de suministro. No es inusual que un atacante avanzado estudie a su víctima y determine su infraestructura técnica. Luego, el atacante puede ir tras los objetivos más fáciles: los proveedores, para ocultar trampas en el hardware o software. Hay varios casos conocidos de atacantes que esconden malware o puertas traseras secretas en bibliotecas de software que luego se incorporan a aplicaciones de producción. También hemos visto a atacantes avanzados dirigirse a grandes proveedores de servicios para llegar a sus clientes. Incluso los proveedores de antivirus no son inmunes a ser cooptados para ser utilizados en ataques contra los sistemas de sus clientes. Algunas de las sorpresas más desagradables pueden provenir de un atacante que coloca malware en el firmware de la computadora misma y permanece oculto hasta que llegue el momento adecuado.

Si los atacantes no pueden engañar a un técnico o usuario para que lleve una unidad USB infectada, siempre pueden recurrir a sobornar o coaccionar a un insider para que lo haga.

Exfiltración desde la brecha de aire

Suponiendo que la misión no sea destrucción (Stuxnet) o ransomware, entonces el verdadero truco es sacar los datos robados. Si el atacante usó una memoria USB para introducir el malware, puede usar el mismo método para sacarlo. La infame filtradora Chelsea Manning transportó físicamente gigabytes de archivos de video secretos en un CD fuera de una Instalación de Información Compartmentada Sensible (SCIF), la versión militar de un sistema con aislamiento de aire.

Un atacante no siempre puede contar con un insider o alguien más para llevar inconscientemente un USB con los datos fuera de una instalación. Pero hay muchas formas de enviar información a distancia. Cualquiera que haya estudiado formalmente ciencias de la computación probablemente haya oído hablar de la teoría de la información. La teoría de la información postula que cualquier cosa que puedas hacer variar se puede utilizar para transmitir información. Esto se llama "La diferencia que marca la diferencia". Si ambos lados de una conversación pueden interpretar el mensaje, muchas cosas pueden usarse como un medio de transmisión, desde puntos y rayas por radio hasta golpes contra una pared.

Sabemos que el malware controla la computadora con aislamiento de aire, por lo que puede codificar señales de la manera que el atacante elija. Luego, el atacante puede colocar un dispositivo receptor para hacer contacto a través de un canal que pueda propagarse a través de la brecha de aire. Aquí está el verdadero giro: ese dispositivo receptor puede ser nada más que un teléfono inteligente común que ejecute el software decodificador del atacante. Esto deja muchas posibilidades para la exfiltración.

El más simple es el que usamos los humanos: el sonido. Los altavoces de la computadora pueden producir fácilmente sonido a niveles inaudibles para el oído humano (18-24hz) que pueden ser decodificados por un teléfono celular hasta a 25 pies de distancia. ¿Sin altavoces en la computadora con aislamiento de aire? Los micrófonos también pueden funcionar como altavoces. ¿Sin altavoces ni micrófonos? El brazo actuador del disco duro puede ser golpeado para enviar señales de audio. ¿Discos de estado sólido sin partes móviles? Entonces los ventiladores de la computadora también producen ruido y pueden ser alterados por el malware para transmitir información.

Obviamente, una computadora con aislamiento de aire no tendrá una red Wi-Fi funcional, pero hay otras formas de generar una señal de radio. De hecho, las primeras computadoras personales eran conocidas por generar emisiones de radio superfluas debido a sus componentes eléctricos mal blindados. Los procesadores o incluso un cable USB largo pueden convertirse en un transmisor de radio que puede enviar señales en frecuencias

Los procesadores o incluso un cable USB largo pueden convertirse en un transmisor de radio que puede enviar señales en frecuencias de radio FM o de teléfono celular que incluso pueden penetrar el blindaje de radio Faraday.

El enchufe eléctrico al que está conectada la computadora también puede usarse como un canal encubierto. La técnica de enviar señales a través de líneas eléctricas fue en realidad un método común de automatización del hogar durante décadas. Incluso los paquetes de red normales pueden pasar por líneas eléctricas. En algún lugar de mi sótano, tengo un par de módems Ethernet sobre línea eléctrica (EOP/Powerline) que se utilizaron en la era anterior al Wi-Fi para redes domésticas.

Muchas de estas técnicas de exfiltración han sido demostradas en laboratorio por Mordechai Guri, un investigador académico especializado en exfiltración de sistemas con aislamiento de aire. Si estás interesado en cómo se puede filtrar información de sistemas con aislamiento de aire, mantén un ojo en su página de investigación sobre Aislamiento de Aire en la Universidad Ben-Gurion del Negev, en Israel.

Defendiendo la Brecha de Aire

¿Cómo lidiar con este problema? Ser consciente de las amenazas específicas y cómo funcionan es el primer paso. Los defensores deben ser conscientes de que los teléfonos inteligentes ordinarios pueden convertirse en herramientas de espionaje. Prohibir los móviles en cualquier lugar cercano a los sistemas con aislamiento de aire parece ser una política prudente. Considera también la multitud de "dispositivos inteligentes" que podrían ser comprometidos y convertidos en receptores de canales encubiertos.

Protegerse contra los vectores de ataque conocidos también es una buena idea. Si es necesario usar unidades de memoria USB, deben ser escrutadas muy minuciosamente primero. También es una buena idea auditar la cadena de suministro. Siempre existirá la posibilidad de insiders maliciosos, por lo que es importante registrar y revisar sus acciones, buscando comportamientos sospechosos.

Finalmente, los defensores siempre deben recordar el principio de asumir la brecha. Los atacantes avanzados que apuntan a sistemas con aislamiento de aire pueden tener capacidades superiores, por lo que es prudente esperar que en algún momento logren ingresar. Suponiendo que lo lograron, ¿cómo puedes diseñar tus sistemas y tus procesos de respuesta? Es mejor esperar lo peor que lidiar con una sorpresa desagradable.

Ten en cuenta que muchas de estas técnicas defensivas son útiles ya sea que uses sistemas con aislamiento de aire o no. Son todas buenas ideas para cualquier organización que busque defenderse contra ciberataques.

## como lo resolvemos?


---
# Introduccion a la seguridad en sistemas

## Intro

Esto se refiere a varios significados de "seguridad del sistema":

* Seguridad de la totalidad de lo que se está protegiendo.
* Seguridad del sistema operativo.
* Seguridad del host.

# System security -- components

* Política (especificación)
  Enfoque en las propiedades de seguridad a considerar. Qué está permitido y qué no lo está.

* Mecanismo (implementación)
  El mecanismo hace cumplir la política. Incluye controles procedimentales, no solo técnicos. Por ejemplo, quién puede entrar a la habitación donde se guardan las cintas de respaldo. Cómo se establecen las nuevas cuentas. Prevención/detección/respuesta/recuperación.

* Aseguramiento (corrección)

  Verificación de que el mecanismo implementa la política.


## Security policy

Declaración formal de reglas y prácticas que especifican lo que un sistema u organización protegerá y cómo lo hará. Es útil también especificar el modelo de amenazas.

### Mechanisms for enforcing policy

La precisión de un mecanismo mide qué tan cerca se ajusta el mecanismo a la política. Por ejemplo, un mecanismo excesivamente restrictivo puede prevenir cosas que están permitidas por la política. Es difícil (en general) desarrollar un mecanismo "máximamente preciso" para una política dada arbitrariamente. 

Es imposible (en general) determinar si un mecanismo dado implementa una política dada. Esto empeora por el hecho de que la política a menudo se especifica informalmente desde el principio.

### Assurance/evaluation

* El grado de confianza en la capacidad de llevar a cabo la política. Incluye tanto el diseño como la implementación.

* Evaluación Examinar la computadora/sistema con respecto a ciertos criterios. Pruebas, análisis formal.

## Security Principles

### General principles

* Artículo seminal de Saltzer y Schroeder (1975) Enlazado desde la página principal del curso
* Ocho principios subyacentes en el diseño e implementación de mecanismos de seguridad
* Estos son lineamientos, no reglas rígidas
* No exhaustivo

## Principio 1

* "Principio de privilegio mínimo"

 Un sujeto debería recibir solo los privilegios que necesita para llevar a cabo su tarea. Por ejemplo, permitir el acceso solo a la información que necesita.

 Por ejemplo, permitir solo la comunicación necesaria.

 La función de un sujeto (no su identidad) debería determinar esto. Es decir, si un sujeto necesita algunos privilegios para completar una tarea específica, debería renunciar a esos privilegios una vez completada la tarea.

 Si los privilegios reducidos son suficientes para una tarea determinada, el sujeto debería solicitar solo esos privilegios.

### En la practica..

 Hay un límite para cuánta granularidad puede manejar un sistema. A menudo, los sistemas no están diseñados con la granularidad necesaria.
 Por ejemplo, "añadir" puede no ser distinto de "escribir". Por ejemplo, en UNIX, no hay nada entre el usuario y el root.
 Cualquiera que pueda hacer archivos de respaldo también puede eliminar esos archivos.

## Principio 2

* "Principio de valores predeterminados a prueba de fallos"

 A menos que a un sujeto se le dé acceso explícito a un objeto, se le debe denegar el acceso.

 Es decir, el valor predeterminado es sin acceso.
   
 En general, en caso de ambigüedad, el sistema debería optar por el caso más restrictivo.

## Principio 3

* "Economía de Mecanismo"
   Los mecanismos de seguridad deben ser lo más simples posible... ¡Esto se aplica tanto a la política como al mecanismo!

 Menor probabilidad de error

 Puede simplificar el proceso de garantía
   
 Ofrecer demasiada funcionalidad puede ser peligroso; Por ejemplo, el protocolo de "finger": ¿limitar la cantidad de información que puede devolverse o permitir una cantidad arbitraria? 

 Ataque de denegación de servicio al devolver un flujo infinito de caracteres 

 Por ejemplo, los macros en Excel, Word. Por ejemplo, PostScript puede ejecutar código arbitrario.

## Principio 4

* "Principio de Mediación Completa"

 Todos los accesos a objetos deben ser verificados para asegurar que estén permitidos.

 El sistema operativo debe mediar cualquier solicitud para leer un objeto, ¡incluso en la segunda solicitud por el mismo sujeto!

 No se deben cachear los resultados de autorización.
   
 No confiar en la autenticación/autorización realizada por otro módulo.

 Defectos de tiempo de verificación a tiempo de uso...

 Buenos ejemplos: la reautenticación (en sitios web o sistemas) al realizar tareas sensibles.

**Insecure example…**

 En UNIX, cuando un proceso intenta leer un archivo, el sistema verifica los derechos de acceso. Si se permite, le da al proceso un descriptor de archivo. El descriptor de archivo se presenta al sistema operativo para el acceso.
¡Si los permisos son revocados posteriormente, el proceso aún tiene un descriptor de archivo válido!

   **Mediación insuficiente.**

## Principio 5

* "Diseño Abierto"
 No "seguridad a través de la oscuridad"
 La seguridad de un sistema no debería depender del secreto de su implementación.
 Por supuesto, ¡las claves secretas no violan este principio!

## Principio 6

* "Separación de Privilegios"

 (Tanto como sea factible...) un sistema no debería otorgar permisos basados en una única condición.

 Por ejemplo, se puede requerir que más de un administrador de sistemas emita un comando crítico, o que más de un cajero emita una tarjeta de cajero automático.

## Principio 7

* "Principio del Mecanismo Menos Común"
 Minimizar los mecanismos en los que todos los usuarios dependen.
 ¡Minimizar el efecto de una falla de seguridad!
 Los mecanismos compartidos son una vía potencial de información, y por lo tanto pueden ser utilizados para comprometer la seguridad.
 Los mecanismos compartidos también exponen el sistema a posibles ataques de denegación de servicio (DoS).

## Principio 8

* "Aceptabilidad Psicológica"
 Los mecanismos de seguridad no deben dificultar el acceso al recurso.
 ¡Si los mecanismos son demasiado engorrosos, serán eludidos!
 Incluso si se utilizan, pueden ser usados incorrectamente.


Aqui dejo un paper IEEE que cuestiona algunos principios y deja una inquietud acerca del futuro con las nuevas tecnologias de programacio

[IEEE 8 princ. Saltzer](https://github.com/pumanzor/ssec2024/wiki/Una-mirada-contempor%C3%A1nea-a-los-principios-de-dise%C3%B1o-de-Saltzer-y-Schroeder-de-1975)

# Access Control

## Multi-user vs. single-user systems

* Dos tipos de sistemas multiusuario:

 Conciencia explícita de otros usuarios (piensa en sistemas de archivos Unix).
 Usuarios sin conocimiento mutuo (piensa en la computación en la nube).
 En ambos casos, los archivos y aplicaciones de los usuarios deben estar protegidos contra el acceso ilegal por parte de otros usuarios.

* Sistema de usuario único

 Computadora de escritorio
 Todavía no deseamos que una aplicación acceda ilegalmente a los datos o la memoria perteneciente a otra aplicación.

La computación "clásica" se basaba en sistemas multiusuario (sistemas de tiempo compartido).

Hubo un cambio gradual hacia sistemas de usuario único (PCs domésticas), aunque los sistemas multiusuario aún se utilizaban en empresas y el gobierno.

Recientemente, el impulso está volviendo hacia sistemas multiusuario (computación en la nube).

Determinar quién tiene acceso a archivos específicos u otros recursos del sistema.


![](https://github.com/pumanzor/netsec/blob/master/imgs/sujobj1.png)

# Authentication vs. authorization

* Autenticación

 Determinar la identidad de un usuario
 
 También puede implicar la verificación de la dirección IP, la máquina, la hora, etc.
 
 Determinar si un usuario tiene permiso para acceder al sistema en absoluto
 
 Se utiliza para auditoría, no solo para autorización

* Autorización (control de acceso)

 Suponiendo que se conoce la identidad del usuario, determinar si alguna acción específica está permitida.

### Design considerations

Where to implement access control?

![](https://github.com/pumanzor/netsec/blob/master/imgs/designc1.png)


### Algunos términos:

Entidades protegidas: "objetos" O

Objetos activos: "sujetos" S (es decir, usuarios/procesos). Tenga en cuenta que los sujetos también pueden ser objetos. Normalmente, cada sujeto está asociado con algún principal/propietario.

Sujetos/objetos pueden ser:

* Usuarios
* Archivos
* Procesos
* Recursos del sistema (servidores, impresoras, etc.)


## Access control matrix

 Matriz indexada por todos los sujetos y objetos

 Caracteriza los derechos de cada sujeto con respecto a cada objeto

 Formalmente: conjunto de objetos O y sujetos S, conjunto de derechos posibles

 Matriz A con etiquetas de sujetos en las filas y etiquetas de objetos en las columnas

 La entrada (s, o) contiene los derechos para s sobre o Ejemplos: leer/escribir/ejecutar, etc.

![](https://github.com/pumanzor/netsec/blob/master/imgs/matrixos1.png)



2. Protocolos de seguridad

3. Despliegue de sistemas operativos, contenedores y VMs

4. Bases de datos y seguridad

***
### Referencias Tecnicas

[Arquitectura de seguridad Google](https://cloud.google.com/docs/security/infrastructure/design?hl=es-419)

[OWASP Top Ten](https://owasp.org/www-project-top-ten/)

[Guideline for a healthy information system in 42 measures](https://cyber.gouv.fr/en/publications/guideline-healthy-information-system-42-measures)

[Instalacion Kerberos v5](https://uit.stanford.edu/service/kerberos)

[Abusing MS Kerberos](https://www.blackhat.com/docs/us-14/materials/us-14-Duckwall-Abusing-Microsoft-Kerberos-Sorry-You-Guys-Don't-Get-It.pdf)

[Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)

[A Detailed Look at RFC 8446 ](https://blog.cloudflare.com/rfc-8446-aka-tls-1-3/)

[Seguridad en DNS](https://github.com/pumanzor/ssec2024/blob/main/files/dns_sec.md)
***