## Estructura y Operación de Kerberos

[RFC4120](https://datatracker.ietf.org/doc/html/rfc4120)

La definición completa de lo que proporciona Kerberos es un servicio seguro de autenticación mutua de un solo inicio de sesión, confiable y de terceros. ¿Qué significa eso? Desglosaremos esa definición en sus partes y describiremos rápidamente cada una.

**Seguro**

Kerberos es seguro ya que nunca transmite contraseñas por la red en claro. Kerberos es único en su uso de tickets, mensajes criptográficos con límite de tiempo que prueban la identidad de un usuario a un servidor dado sin enviar contraseñas por la red ni almacenar contraseñas en el disco duro local del usuario.

**Inicio de sesión único S.S.O.**

Inicio de sesión único significa que los usuarios finales solo necesitan iniciar sesión una vez para acceder a todos los recursos de la red que soportan Kerberos. Una vez que un usuario se ha autenticado en Kerberos al inicio de su sesión de inicio, sus credenciales se pasan de manera transparente a todos los demás recursos a los que accede durante el día.

**Tercero de confianza**

Tercero de confianza se refiere al hecho de que Kerberos funciona a través de un servidor de autenticación centralizado en el que todos los sistemas de la red confían inherentemente. Todas las solicitudes de autenticación se enrutan a través del servidor centralizado de Kerberos.

**Autenticación mutua**

La autenticación mutua asegura que no solo la persona detrás del teclado es quien dice ser, sino que también prueba que el servidor con el que está comunicándose es quien dice ser. La autenticación mutua protege la confidencialidad de la información sensible al asegurar que el servicio con el que el usuario está comunicándose es genuino.

Kerberos fue nombrado en honor al perro de tres cabezas debido a los tres actores diferentes en el protocolo:

- **Cliente:** La entidad que busca proporcionar su identidad.
- **Servidor de Aplicaciones (AP):** El servicio al que el cliente o usuario desea acceder.
- **Centro de Distribución de Claves (KDC):** Una tercera parte confiable que emite los tickets.

El soporte para Kerberos se encuentra en casi todos los sistemas operativos, incluyendo Apple OSX/iOS y muchas distribuciones de UNIX y Linux. Sin embargo, Microsoft Active Directory es la implementación de Kerberos más ampliamente utilizada. Está basada en el Servicio de Autenticación de Red Kerberos (V5).

Microsoft amplió la especificación del protocolo base, agregando una serie de extensiones para implementar características específicas de Active Directory y los sistemas operativos de Windows Server.

En Active Directory, cada controlador de dominio actúa como un KDC y proporciona dos servicios principales:

- **Servicio de Autenticación (AS):** Autentica a los clientes y les emite tickets.
- **Servicio de Concesión de Tickets (TGS):** Acepta clientes autenticados y les emite tickets para acceder a otros recursos.

Los tickets utilizan tecnología de cifrado simétrico. Ciertas contraseñas de usuario se utilizan para cifrar y firmar tickets específicos, pero la raíz de la seguridad de Kerberos es una clave conocida solo por la tercera parte confiable que emite los tickets.


# El Protocolo Needham-Schroeder

Roger Needham y Michael Schroeder del Centro de Investigación Xerox Palo Alto publicaron un artículo en diciembre de 1978 describiendo su marco para diseñar un sistema seguro de autenticación de red. El artículo, titulado "Using Encryption for Authentication in Large Networks of Computers" (Usando la Cifrado para la Autenticación en Redes Grandes de Computadoras), describía dos protocolos diferentes que podrían implementarse para proporcionar un servicio de autenticación seguro y confiable para una red distribuida de computadoras. El primer protocolo descrito en el artículo utiliza cifrado de clave privada, y es este protocolo el que forma la base del protocolo de autenticación de red Kerberos.

Needham y Schroeder delinearon varias suposiciones alrededor de las cuales diseñaron su protocolo. Una suposición, la capacidad de un atacante malicioso para capturar paquetes en tránsito en la red, modificarlos y enviar paquetes de su propio diseño, fue descrita por los autores como una "visión extrema", pero ahora se considera un requisito rutinario para cualquier protocolo de red seguro. Diseñar un protocolo que sea resistente a estos tipos de ataques es difícil, y señalaré las decisiones de diseño específicas que se tomaron para frustrarlos a medida que discuta el protocolo.

Sin embargo, otras suposiciones hechas por los autores no se mantuvieron tan bien en la práctica como en el papel. La suposición de que las claves secretas de los usuarios no están fácilmente disponibles a través de una búsqueda exhaustiva no se ha mantenido en los entornos hostiles en los que opera Kerberos. No importa cuánta educación se proporcione a los usuarios, los usuarios continuarán eligiendo contraseñas débiles. El protocolo Needham y Schroeder, y consecuentemente el protocolo básico de Kerberos, no proporciona protección contra un ataque de fuerza bruta o de diccionario fuera de línea contra la clave secreta de un usuario, como veremos en el Capítulo 6.

El protocolo Needham-Schroeder define tres participantes en el intercambio de protocolo: una máquina cliente, un servidor al que el cliente desea acceder y un servidor de autenticación. El cliente es cualquier máquina que solicita autenticación; generalmente, es el escritorio personal de un usuario. El servidor es cualquier servidor de aplicaciones, por ejemplo, un servidor de correo, que proporciona un servicio al que el cliente desea contactar. Finalmente, el servidor de autenticación es un servidor dedicado que tiene una copia de las claves de cifrado para todos los usuarios y servidores en la red (el "tercero de confianza"). Esto debería sonar familiar; estos son los mismos tres actores involucrados en el protocolo Kerberos.

El concepto detrás del protocolo Needham-Schroeder no es autenticar al usuario directamente enviando una contraseña o un equivalente de contraseña (como un hash de la contraseña) al servidor de autenticación. En cambio, el protocolo Needham-Schroeder proporciona un mecanismo para distribuir de manera segura una clave de cifrado de corta duración a dos partes (un cliente y un servidor) para que su comunicación pueda asegurarse con la clave de cifrado. La verificación de la identidad de cada extremo resulta ser un efecto secundario de este proceso de intercambio de claves. Veremos lo que esto significa a medida que discutamos cómo funciona el protocolo.

El protocolo comienza con el cliente contactando al servidor de autenticación. El cliente envía al servidor de autenticación un mensaje que contiene su propia identidad y la identidad del servidor de aplicaciones al que desea contactar. Además, el cliente incluye un nonce, o un valor aleatorio, con su solicitud. Veremos por qué este valor aleatorio es importante en un momento.


# Proceso de Autenticación Kerberos

Cada paso del proceso de autenticación de Kerberos emplea criptografía para proteger los paquetes de ser alterados o leídos, y proporciona autenticación mutua. Un cliente solicita un ticket para un usuario del KDC (Centro de Distribución de Claves), utilizando la contraseña del usuario para cifrar la solicitud. Si el KDC puede descifrar la solicitud con la contraseña del usuario que tiene almacenada, sabe que el cliente ha proporcionado la contraseña correcta para el usuario. El KDC crea un ticket de concesión de tickets (TGT) para el usuario, lo cifra con la contraseña del usuario y lo devuelve al cliente. Si el cliente puede descifrar ese ticket con la contraseña del usuario, sabe que el KDC es legítimo.

Un cliente solicita un ticket para un servicio al KDC presentando su TGT y una solicitud de servicio de concesión de tickets (TGS) que incluye el nombre principal del servicio al que le gustaría acceder. El KDC crea un ticket de servicio (TGS) que se cifra con el hash de la contraseña del servicio (clave secreta del TGS), cifra el ticket y el mensaje de autenticador con la clave de sesión compartida del servicio de concesión de tickets, y finalmente envía el TGS de vuelta al cliente.

Un cliente solicita acceso a un servidor de aplicaciones (servicio) presentando el ticket de servicio que obtuvo del KDC al servidor de aplicaciones, el cual descifra el mensaje utilizando su propio hash de contraseña. Si descifra con éxito el TGS, el servidor de aplicaciones concede acceso al cliente.


1. KRB_AS_REQ: Request TGT from Authentication Service (AS)

    The client’s request includes the user’s User Principal Name (UPN) and a timestamp. It is encrypted using the user’s password hash.

2- KRB_AS_REP: TGT Received from Authentication Service

    The KDC uses the UPN to look up the client in its database and uses the user’s password hash to attempt to decrypt the message.

* AS generates a TGT containing the client ID, client network address, timestamp, lifetime and a session key (SK1).

* If the KDC successfully decrypts the TGT request and if the timestamp is within the KDC’s configured time skew, the authentication is successful.

* A TGT and a TGS session key are sent back to the client. The TGS session key is used to encrypt subsequent requests.

3. KRB_TGS_REQ: Present TGT and TGS request

    The client presents its TGT along with a request that includes the SPN for the service it wants to access.  The TGS request is encrypted with the TGS session key.

4. KRB_TGS_REP: Receive TGS from KDC

    The KDC attempt to validate the TGT; if successful, it generates a TGS that contains information about the requestor, such as their SID and group memberships, and is encrypted with the service’s password hash.

* The TGS and the service session keys are encrypted with the TGS session key and sent back to the client.

5. KRB_AP_REQ: Present TGS to Application Server for Authorization

    The client sends the TGS that it received from the KDC to the application server, along with an authenticator message that is encrypted with the service session key.

6. KRB_AP_REP: Grant Client Access to the Service

    The client receives the message and decrypts it with the service session key.

* The Application Server extracts the Privilege Attribute Certificate (PAC) from the service ticket to verify its contents with a domain controller.

Validation of the ticket and PAC happens only when the TGT is older than 20 minutes

***

## Kerberos Unix

**keytab**

Además de almacenar cuentas de usuario y sus contraseñas, los servidores Kerberos (KDCs) almacenan cuentas y claves (similares a contraseñas) para los sistemas. Esas cuentas y claves se utilizan como parte del proceso de autenticación para verificar qué usuario se está conectando a un servicio de red. Estas cuentas generalmente se denominan "principales de servicio".

Cada servicio de red al que un usuario pueda autenticarse necesita tener un principal de servicio con una clave correspondiente. El servicio de red debe tener una copia de esa clave en el sistema para poder verificar la identidad del usuario. Esa clave se almacena en un archivo especialmente formateado llamado keytab. Un archivo keytab puede almacenar múltiples claves, ya sea varias claves para el mismo principal de servicio o incluso claves para varios principales de servicio diferentes. En un sistema UNIX, puedes ver el contenido de un keytab con el comando klist -k.

Las aplicaciones que necesitan autenticarse a los servicios de red de manera automatizada también necesitan tener principales de servicio y claves en un keytab. Por ejemplo, cualquier proceso que escriba en un directorio protegido en AFS necesita tener un principal de servicio que pueda usar para autenticarse en AFS.

Debido a la forma en que funciona Kerberos, un servicio de red necesita tener una clave separada para cada tipo de cifrado que admita. Actualmente, admitimos cifrado AES de 256 bits (el más fuerte y moderno, pero aún no universalmente soportado), triple-DES y, por compatibilidad heredada (que será eliminada progresivamente), DES. La mayoría de los principales de servicio tendrán, por lo tanto, tres claves, una para cada tipo de cifrado. Kerberos selecciona automáticamente la clave más fuerte admitida tanto por el cliente como por el servidor, por lo que normalmente no es necesario preocuparse por este detalle de implementación.

En resumen, un principal de servicio es una cuenta, una identidad, almacenada en Kerberos para una aplicación en particular. Ese principal de servicio tiene una o más claves, similares a contraseñas. Esas claves se almacenan en el servidor donde se ejecuta el servicio en un archivo llamado keytab, que puedes ver con el comando klist -k