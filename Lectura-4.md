## IAM

Las organizaciones clasifican y categorizan la información en función de su valor para sus actividades en curso, y si alguna de sus características de seguridad se ve comprometida, determinan cómo ese valor puede verse afectado.

A medida que las necesidades de seguridad de la información se alinean con las prioridades organizacionales, esto informa decisiones críticas sobre los controles de seguridad, que pueden ser de naturaleza administrativa, técnica u operativa.

Sin embargo, todos estos controles dependen de decisiones sobre la necesidad de saber: quién, dentro y fuera de la organización, debe poseer el conocimiento sobre lo que contiene un conjunto de datos en particular y, por extensión, quién requiere la capacidad de crear, modificar, mover, copiar o cambiar de otra manera la ubicación, estado o características de ese conjunto de datos.

Esto lleva a la siguiente tarea importante que enfrentan los profesionales de seguridad de la organización: crear y gestionar los procesos de gestión de identidades y accesos (IAM) que la organización necesita. Dichos sistemas IAM deben acomodar tanto a usuarios humanos como no
humanos, como software, hardware, dispositivos de Internet de las Cosas (IoT) y una creciente variedad de robots.

Existe cierta confusión en el mercado sobre qué terminología usar para este tema: gestión de identidades (IdM) o IAM. Algunas fuentes, como Gartner Research, han intentado definir IdM como enfocado en el proceso de emisión y gestión de identidades para controlar su acceso a los recursos del sistema, y reservar IAM para el problema más grande de cuestiones de identidad y acceso en sistemas en la nube y sistemas federados.

Los sistemas IAM consisten en procesos que crean y gestionan identidades, asocian privilegios con identidades y luego usan esa información para asegurar que ninguna identidad desconocida o no reconocida (humana o no humana) pueda acceder a los recursos del sistema o realizar cualquier operación sobre ellos.

Los sistemas IAM también deben realizar un seguimiento de todo lo relacionado con el ciclo de vida de una identidad y de sus intentos de acceder a los recursos. Esta "triple A" de autenticación, autorización y contabilidad (AAA), y las funciones centrales de gestión de identidades en el corazón de esto, han sido reconocidas durante mucho tiempo como la piedra angular de la seguridad, y se conoce por el
acrónimo IAAA. Sin esto, ninguno de los controles de seguridad sabría qué actividades permitir y cuáles prevenir.


# Control de Acceso Físico y Lógico a Activos 

**Objetivos**

Explicar las necesidades y los procesos para el acceso físico y lógico a los activos.

**Resumen**

Proveer un control positivo de los intentos de acceso (visualizar, modificar o mover) a los activos de una organización requiere un conjunto consistente y cohesivo de controles administrativos, físicos y lógicos (o técnicos). Por supuesto, todos los sistemas de control de acceso (AC) están impulsados por información: el inventario de activos de información, las políticas de clasificación y categorización, y
los resultados de las decisiones tomadas a lo largo del ciclo de vida del sistema de identidad y AC y los sistemas de información que ayuda a proteger.

La selección y uso de esos controles mencionados deben estar guiados por consideraciones de diseño basadas en los modelos de seguridad y modelos de AC empleados. Los controles administrativos, que dirigen las acciones de las personas, están basados en un contexto organizacional más amplio.

Como sus nombres sugieren, los controles físicos restringen o guían los movimientos y acciones de los usuarios; los controles lógicos permiten, restringen, guían o de otra manera influyen en el flujo de información a través del sistema. Algunos de esos flujos de información pueden haber sido desencadenados por acciones físicas de un usuario, como una pulsación de tecla, un clic de ratón o moverse dentro del rango de captura de un detector de movimiento u otro sensor. Otros flujos de información resultaron de las acciones de elementos de software, que presumiblemente fueron activados por un usuario.

Con el rápido crecimiento en el uso de robots semiautónomos y autopropulsados, es importante tener en cuenta que los usuarios en este contexto deben incluir tanto a humanos como no humanos. Veamos más de cerca el control de acceso físico y lógico en acción, como parte de un programa de seguridad de activos de información.

**Control de Acceso: Lo Básico**

Una variedad de definiciones de control de acceso se utilizan en toda la comunidad de seguridad de la información a nivel mundial. Un punto de partida útil se encuentra en la norma ISO/IEC 27000:2016(E), que define el control de acceso como un “medio para asegurar que el acceso a los
activos esté autorizado y restringido según los requisitos comerciales y de seguridad”.

Para obtener información adicional, consulte ISO/IEC 27000:2016(E) y otros documentos de la serie ISO/IEC 27000. El NIST define el control de acceso de diversas maneras; algunas (como NIST SP800-79-2) se enfocan más claramente en otorgar o denegar solicitudes para obtener o usar información u otros activos, mientras que otros controles (como NIST SP 800-192) se enfocan más en los medios para hacerlo. La declaración de propósito de la ISO proporciona un punto de partida para que las IAM organizaciones lo usen mientras desarrollan, implementan, gestionan y evalúan el rendimiento de tales sistemas como parte de sus programas de seguridad de la información.

Como nombre, el control de acceso deja algunas palabras clave implícitas en lugar de explícitas. Más explícitamente, el control de acceso podría llamarse control del acceso de sujetos a objetos en un sistema. 

**Objetos** son los activos de información o los recursos del sistema que son los bloques de construcción de los sistemas que debemos proteger. Pueden ser archivos, registros o campos dentro de una base de datos. Los recursos de hardware como áreas de memoria, tiempo de CPU,
espacio en disco o dispositivos de interfaz de red también son objetos, en términos de AC. Las áreas físicas de un edificio, documentos impresos e incluso los canales Wi-Fi proporcionados por los puntos de acceso inalámbrico de la organización pueden considerarse como objetos que necesitan protección. Los objetos también pueden ser otros sujetos.

**Sujetos** son cualquier persona, proceso, dispositivo u otra entidad que quiera acceder a
cualquiera de los objetos en el sistema.

**Acceso** se puede pensar en términos de base de datos, como operaciones de crear, leer, actualizar o eliminar (CRUD), o los diversos pasos en el modelo de ciclo de vida de seguridad, que agrega compartir, archivar y almacenar como acciones
explícitas.

Observe en esta figura que uno de los sujetos (presumiblemente un humano) está utilizando una computadora (que puede o no ser su propio activo) como intermediario para acceder a una base de datos en un servidor perteneciente a la organización. Esto destaca la complejidad de conocer al sujeto solicitante final. 

**El usuario **ejecuta una aplicación en su dispositivo, a la cual su sistema operativo (SO) anfitrión le asigna un conjunto de identificaciones de proceso (IDs).

**Uno de esos IDs de proceso**, para un hilo particular, realiza llamadas al sistema para solicitar una conexión a la base de datos remota en el servidor; esto involucra a otros IDs de proceso que realizan estos servicios en nombre del proceso solicitante.

**El servidor **recibe esa solicitud de conexión remota y las solicitudes de acceso a datos subsiguientes.

Para mantener la seguridad de los datos en el servidor, ese sistema de gestión de bases de datos necesita recibir un conjunto de credenciales que esencialmente digan: “El usuario con ID X, que ha sido reconocido y aprobado para acceder en su propio sistema, está solicitando acceso a estos registros y campos de datos, para que pueda realizar estas acciones CRUD. ¿Puedes aprobar?”


# Opciones de Administración de IAM

La información y la administración de la información son clave para la gestión de los sistemas de control de acceso (AC) de una organización. La información puede asociarse con sistemas de AC tanto lógicos como físicos. Ya sea un sistema de acceso lógico o físico, el control de ese sistema se mantiene en algún lugar como datos discretos o información, o ambos. La gestión de la información relacionada
con el acceso físico y lógico se lleva a cabo de tres maneras principales: centralizada, descentralizada e híbrida.
Centralizada. La administración centralizada significa que una función es responsable de configurar los ACs para que los usuarios puedan acceder a los datos y realizar actividades relevantes. A medida que cambian las necesidades de procesamiento de información de los usuarios, su acceso solo puede modificarse a través de la administración central, generalmente después de que las solicitudes hayan sido aprobadas mediante un procedimiento establecido y por la autoridad correspondiente.

Una ventaja de la administración centralizada es que se mantiene un control estricto sobre la información porque la capacidad de realizar cambios reside en unas pocas personas. La cuenta de cada usuario puede ser monitoreada centralmente, y cerrar el acceso de todos los usuarios puede lograrse fácilmente si ese individuo deja la organización. Los procedimientos y criterios consistentes yuniformes generalmente no son difíciles de hacer cumplir, ya que relativamente pocas personas supervisan el proceso.

Las implementaciones de AC centralizado requieren que todas las acciones de autenticación y autorización sean manejadas por el sistema de AC central. Desde una perspectiva, esto es una ventaja, ya que las actualizaciones de identidades y privilegios están disponibles inmediatamente para su uso en todos los nodos dentro de las redes de la organización. Esto también puede imponer demandas de
rendimiento sustanciales en ese sistema de AC.

Descentralizada. En contraste con la administración centralizada, la administración descentralizada o distribuida significa que el acceso a la información es controlado por los propietarios o creadores de los archivos, sean quienes sean o estén donde estén esos individuos.

Una ventaja de la administración descentralizada es que el control está en manos de las personas más responsables de la información, más familiarizadas con ella y mejor capaces de juzgar quién debería poder hacer qué en relación con ella. Una desventaja, sin embargo, es que puede no haber consistencia entre los creadores/propietarios sobre los procedimientos y criterios para otorgar acceso y capacidades
a los usuarios.

Otra desventaja es que cuando las solicitudes no se procesan centralmente, puede ser más difícil formar una vista general del acceso de todos los usuarios en el sistema en un momento dado. Diferentes propietarios de datos pueden implementar inadvertidamente combinaciones de acceso que introducen conflictos de intereses o no están en el mejor interés de la organización. También puede ser difícil IAM asegurar que el acceso se termine correctamente cuando un empleado se transfiere dentro o deja una organización.

Los sistemas de AC descentralizados o distribuidos pueden proporcionar mayores niveles de tolerancia a fallos, especialmente para arquitecturas empresariales grandes y dispersas geográficamente. También pueden proporcionar mejores tiempos de respuesta en comparación con los sistemas centralizados, ya que tienden a estar sirviendo a un número mucho menor de sistemas clientes (es decir, cualquier
sistema que solicite una acción de autenticación o autorización).

También puede tomar bastante tiempo, tal vez hasta 24 a 48 horas, para actualizar las bases de datos de AC en todos los servidores del sistema. Esta latencia puede permitir una ventana de oportunidad para que un atacante intente usar privilegios que la administración ha decidido revocar, pero que no todos los nodos en el sistema de AC han llevado a cabo.

Híbrida. En un enfoque híbrido, se ejerce control centralizado para cierta información y se permite control descentralizado para otra información. Una disposición típica es que la administración central sea responsable del acceso más amplio y básico, y los creadores/propietarios de archivos controlen los tipos de acceso o las habilidades de los usuarios para los archivos bajo su control.
Por ejemplo, cuando se contrata a un nuevo empleado en un departamento, un administrador central podría proporcionar al empleado permisos de acceso basados en el elemento funcional al que están asignados, la clasificación del trabajo y la tarea específica para la que fueron contratados.

El empleado podría tener acceso solo de lectura a una biblioteca de documentos de SharePoint de toda la organización y a archivos de informes de estado del proyecto, pero el mismo empleado podría tener privilegios de lectura y escritura en el informe semanal de actividades de su departamento. Además, si el empleado deja un proyecto, el gerente del proyecto puede cerrar fácilmente el acceso de ese
empleado a ese archivo.

# Control de Acceso como un Sistema

Los sistemas de AC se construyen utilizando las tres categorías de controles de seguridad. Los controles administrativos, que son las políticas, directivas, procedimientos, programas de capacitación y educación, estándares y requisitos de cumplimiento orientados a las personas, impulsan el diseño de flujos de trabajo y procesos para asegurar que se cumplan las necesidades de seguridad.
A partir de esta base de diseño, los profesionales de seguridad y sistemas eligen la combinación correcta de controles físicos y lógicos o técnicos. Esto puede verse en muchas de las publicaciones de NIST, ISO y otras sobre sistemas de AC que se refieren tanto a políticas y procedimientos como a dispositivos y sistemas de reglas implementados en software.

Los sistemas de AC físicos guían, previenen o permiten el movimiento de usuarios y dispositivos dentro de un espacio definido, como parte de un enfoque sistemático de la seguridad y la gestión de IAM riesgos. El ejemplo más simple de un sistema de AC físico es una puerta que se puede cerrar con llave, limitando a las personas a un lado de la puerta o al otro. Los controles de acceso lógico funcionan
dentro de los flujos de datos e información del propio sistema.

El proceso de inicio de sesión del usuario demuestra un control lógico en operación: toma los flujos de datos generados o desencadenados por acciones físicas realizadas por el usuario (por ejemplo, pulsaciones de teclas y movimientos del ratón) y procesa esos datos para determinar si se concede o deniega al usuario el permiso para avanzar lógicamente al siguiente paso impulsado por el software que
desea realizar.

Una tarjeta inteligente, un controlador de entrada física, proporciona un ejemplo de una combinación de controles físicos y lógicos. El dispositivo lector de tarjetas en la puerta no opera directamente las cerraduras o los mecanismos de liberación de la puerta; en su lugar, los datos leídos de la tarjeta, y tal vez otros datos ingresados por el usuario, se envían a través de una conexión de red a un servidor de
AC.

Ese servidor determina si se debe conceder este intento de acceso específico, basado en su base de reglas almacenada y otros parámetros. Luego, responde al controlador de entrada con los comandos para abrir la puerta, o para denegar la entrada y tal vez tomar otra acción. Como parte de su función de contabilidad, el servidor de AC registra el intento y sus decisiones resultantes; el controlador de entrada
toma nota en sus propios archivos de registro.

Antes de la selección e implementación del tipo de AC lógico, el propietario de los datos necesita clasificar y categorizar su información. Cada uno de estos procesos complementarios identifica el tipo de protección (en términos de CIANA+PS) que los diseñadores del sistema y los profesionales de seguridad necesitan proporcionar y hasta qué punto, para satisfacer las necesidades generales de gestión
de riesgos de información de la organización. Este paso debe ser el primero.

Las pequeñas y medianas empresas a menudo procrastinan cuando se trata de un enfoque basado en el riesgo para el control de acceso, pensando que agrega demasiado tiempo de análisis, esfuerzo y costo; esto no tiene por qué ser el caso.

# Control de acceso logico

Varias fuentes, como las que se encuentran en la hoja de ruta del Gobierno Federal de los EE. UU. para la Gestión de Identidad, Credenciales y Acceso (FICAM, por sus siglas en inglés), definen a un sistema de control de acceso como:
* Autorizar o denegar el uso para un usuario individual.
* Autorizar o permitir a un usuario individual.
* Se basan en que el usuario tenga una identidad registrada y aprobada por el sistema.
* Utilizan recursos de sistemas de información, como terminales, estaciones de trabajo, redes de
comunicaciones, aplicaciones o software del sistema o datos.
* Para el uso con este acceso, conceder instancias de los permisos registrados para esta identidad.


Estas definiciones corren el riesgo de difuminar dos tareas principales: la gestión de identidades y el control de acceso. Como muchos de nosotros sabemos por experiencia personal, aunque somos una persona única, tenemos muchas identidades digitales diferentes, algunas de las cuales pueden ser aceptadas para propósitos de autenticación por algunos sistemas pero no por otros. Esos sistemas luego asumen las tareas separadas pero vitales de autorizar nuestros intentos de acceder a los recursos.

Debido al volumen de usuarios remotos, muchos entornos de sistemas requieren un sistema de AC lógico mucho más complejo y matizado que el necesario para controlar el acceso físico. Como ilustra el ejemplo de entrada con tarjeta inteligente, ambos tipos de sistemas deben colaborar para lograr una seguridad general efectiva, pero es claramente más simple, en principio, restringir el movimiento físico y las acciones de las personas que controlar las muchas formas diferentes de acceso remoto, uso compartido de recursos y entornos de colaboración.

Muchos controles de acceso lógico están integrados en el sistema operativo o pueden diseñarse como características de plataformas de aplicaciones o utilidades importantes, como los sistemas de gestión de bases de datos (DBMS). Pueden implementarse con paquetes de seguridad adicionales instalados en el sistema operativo. Dichos paquetes están disponibles para varios sistemas, como PC y mainframes.

Además, los controles de acceso lógico pueden estar presentes en componentes especializados que regulan las comunicaciones entre computadoras y redes.


## Estrategia de Diseño de Identificación y Autenticación.

Explicar las elecciones de diseño y los aspectos de la estrategia de identificación y autenticación.

**Visión General**

El uso de la gestión de identidades durante las conexiones iniciales y la autenticación a través de múltiples sistemas refleja la dramática evolución, si no revolución, en la que los mercados, individuos y gobiernos han tenido que adaptarse a la identidad digital de diferentes maneras. Podemos ver tres eras principales en esta evolución:

1. **La primera era**, al comienzo de la era de internet, utilizó conceptos de identidad digital o en línea que coincidían estrechamente con las prácticas empresariales, gubernamentales y personales existentes en ese momento. Un individuo específico como persona tendría múltiples archivos de identidad, uno con cada empresa o agencia con la que tuviera tratos, y cada uno podría contener información diferente sobre esa persona o reflejar diferentes puntos en el tiempo en que se creó el archivo de identidad.
   
2. **La segunda era de cambio** comenzó cuando las redes sociales en línea se hicieron generalizadas, y otras empresas en línea permitieron a los clientes iniciar sesión en sus sistemas utilizando una de sus identidades de redes sociales en línea (OSM). En poco tiempo, los servicios de identificación de Facebook, LinkedIn, Google, Apple y Microsoft se convirtieron en líderes del mercado y proporcionaban relaciones de confianza transitiva de esta manera.

3. **La tercera era de cambio** despegó entre 2015 y 2020. Había una corriente subterránea existente de sentido comercial y del mercado, pero los individuos querían soberanía de datos. Querían poseer los datos sobre sus hábitos en línea, acciones, decisiones y transacciones, en lugar de que fueran propiedad de los colosales operadores de redes sociales en línea. Nuevas tecnologías como blockchain ofrecieron el potencial de utilizar identidades digitales soberanas, y se propusieron y atrajeron gran interés una variedad de esquemas de identidad y credenciales. La COVID-19 trajo un crecimiento explosivo del trabajo desde casa, las compras en línea, la telemedicina y, desafortunadamente, nuevos casos increíblemente ingeniosos de fraude cibernético.

Varios países, desde Estonia hasta Canadá, han hecho avances significativos hacia la implementación de identificaciones digitales para sus ciudadanos. La UE ha lanzado varias iniciativas para mejorar y agilizar los servicios de identificación digital y el comercio electrónico. Ninguna de estas fuerzas de cambio, por supuesto, ha llevado a los mercados a un nuevo conjunto de estándares y prácticas ampliamente adoptado. Los sistemas en línea de hoy en día dependen de tecnologías y conceptos desarrollados y madurados durante 10 a 15 años para gestionar identidades y su autenticación en una ecología multi-organizacional. El cambio puede estar en camino; hasta que llegue, examinemos con más detalle cómo funcionan estas tecnologías actuales. Claves para estas tecnologías, como el inicio de sesión único (SSO) y la gestión de identidad federada (FIM), son el uso del almacén de identidades y su papel en la creación y uso de credenciales.

**El Almacén de Identidades**

A lo largo de los años, un número creciente de sistemas ha hecho que mantener almacenes de identidades separados sea costoso y propenso a errores. Por lo tanto, las organizaciones comenzaron a buscar mecanismos para simplificar el mantenimiento de credenciales para reducir la carga de los usuarios de gestionar múltiples credenciales y para estandarizar los servicios de identidad en sus diversos entornos.

Los primeros sistemas de federación confiaban en servicios de scripting para pasar credenciales entre un almacén de identidades central y diferentes sistemas. El scripting era relativamente sencillo de implementar, pero era débil en su capacidad para escalar y vulnerable a la interceptación de credenciales y la posterior suplantación. Se han desarrollado varios enfoques técnicos diferentes para abordar las demandas competidoras de identidad, autenticación y autorización. Este proceso refleja la evolución de los protocolos y estándares de comunicación, el aumento de las capacidades de los sistemas y la creciente dependencia de los sistemas de información para mantener la identidad organizacional.

Algunos ejemplos bien conocidos de estos repositorios son Kerberos, Remote Authentication Dial-in User Service (RADIUS), Lightweight Directory Access Protocol (LDAP), Open Authorization (OAuth)/OAuth2.0, Security Assertion Markup Language (SAML), OpenID, OpenID Connect, FIDO (FIDO U2F, FIDO UAF, FIDO2) y Web Authentication (WebAuthn).

**Sistemas de Gestión de Credenciales**

Una credencial es la vinculación entre un autenticador y un identificador (usuario/servicio/sistema). El Sistema de Gestión de Credenciales (CMS) es una forma establecida de emitir y gestionar credenciales basadas en software. El software CMS puede ser parte de los sistemas de infraestructura de clave pública (PKI) y puede usarse para emitir identidades de autenticación de dos factores (2FA). Las credenciales pueden ser recopiladas y gestionadas por un proveedor de servicios de credenciales (CSP). Los ejemplos de credenciales incluyen, entre otros, tarjetas inteligentes, claves criptográficas privadas/públicas y certificados digitales.

En 2009, el gobierno federal de los EE. UU. se dio cuenta de que se necesitaba un marco para la gestión de identidades para las agencias federales para asegurar el cumplimiento en todo el sector federal. Publicaron la arquitectura FICAM, que proporcionaba reglas comunes de Gestión de Acceso de Credenciales de Identidad (ICAM) para construir una arquitectura sólida de credenciales en las agencias federales. La Hoja de Ruta y Guía de Implementación de FICAM Versión 2.0 tiene el siguiente proceso de inscripción en cinco pasos:

1. **Patrocinio**: Una entidad autorizada patrocina a los solicitantes para una credencial con un CSP.
2. **Inscripción**: El solicitante patrocinado se inscribe para las credenciales. Este paso incluiría la verificación de identidad, que podría incluir la captura de datos biográficos y biométricos.
3. **Producción de Credenciales**: Las credenciales se producen como tarjetas inteligentes, claves criptográficas privadas/públicas o certificados digitales.
4. **Emisión**: El solicitante recibe la credencial.
5. **Gestión del Ciclo de Vida de la Credencial**: Las credenciales se mantienen a través de actividades que incluyen revocación, reemisión, reinscripción, expiración, suspensión o reinstalación.

Esta arquitectura y guía pueden utilizarse como referencia sobre cómo un CMS puede implementarse en varias organizaciones.

Aunque FICAM proporciona pautas útiles, fue actualizada por última vez en diciembre de 2011. A finales de 2020, el director de información del gobierno de EE. UU. y la Administración de Servicios Generales comenzaron un esfuerzo de migración, actualización y reestructuración conocido como la Hoja de Ruta y Guías de Programas de Identidad Federal Administrada. Los profesionales de la seguridad que manejan procesos federales de gestión de identidades y credenciales pueden encontrar útil esta arquitectura FICAM en evolución. Otros sistemas más actuales como las Directrices de Identidad Digital del NIST (Publicación Especial 800-63) y el Anexo 9 de la ISO 27001 (Control de Acceso) también pueden ser útiles.

En 2018, el NIST emitió la SP 800-63, que proporciona una visión más actualizada de la gestión de credenciales. Su modelo de identidad digital, ilustra el uso de la PKI para proporcionar servicios de autenticación de identidad basados en certificados.

Piense en este modelo como la implementación en tiempo real del ciclo de vida de la identidad. El flujo en este modelo comienza con un usuario, en el rol de solicitante, ingresando a un proceso de inscripción y verificación de identidad con un CSP, como Google, Facebook, LinkedIn, Outlook Live, o incluso un CSP interno patrocinado por la organización. La siguiente acción del usuario es como reclamante, en la que intenta acceder a un servicio como potencial suscriptor, lo que lo lleva a interactuar con el verificador para autenticar sus credenciales con el CSP. Esto eleva al usuario como reclamante al rol de suscriptor. Todo esto resulta en que la parte confiable (RP), la que realizará el trabajo real de la sesión con el usuario como suscriptor, tenga la seguridad necesaria para llevar a cabo la sesión como autenticada.

# Autenticacion

Puede definirse como la verificación de una reclamación de identidad por parte de un usuario, proceso o dispositivo, a menudo como un requisito previo para otorgarle acceso a recursos dentro de un sistema. Esto puede hacerse una vez o muchas veces durante una sesión particular, jornada laboral u otro período de actividad que consista en múltiples pasos y tareas.

Por ejemplo:

- Un empleado conduce su coche privado hasta las instalaciones de la organización, pero primero debe mostrar su tarjeta de identificación a un guardia de seguridad en la puerta de entrada.
- El empleado luego entra al edificio a través de una entrada para empleados y usa su tarjeta de identificación para pasar por un punto de control físico como un torniquete o un recepcionista.
- El empleado usa su tarjeta de identificación para desbloquear su estación de trabajo e iniciar sesión en el sistema.
- El empleado se conecta a su correo electrónico, a la plataforma de aplicaciones que usará la mayor parte del día y a otros recursos.

A medida que avanza el día, el empleado intenta acceder a numerosos archivos, bases de datos u otros recursos. Cada uno de estos intentos—desde el desafío del guardia de seguridad al pasar (y detenerse, se presume, en la puerta), hasta los intentos de acceder a un archivo particular—son oportunidades para autenticar a ese usuario. Más específicamente, cada intento puede usarse para validar lo siguiente:

- El ID de usuario que se utiliza para obtener acceso está en el archivo y coincide sin error.
- El ID de usuario y la persona que lo usa o lo presenta están correctamente asociados entre sí.
- El ID o las credenciales asociadas no están suspendidas.

El paso de autenticación no implica tomar ninguna acción para aprobar o desaprobar la acción solicitada por el usuario. Más bien, el paso de autorización aplica privilegios definidos para solicitar permiso para actuar.

Es importante mantener clara la distinción entre la verificación de identidad y la autenticación. La verificación de identidad es la decisión inicial de que la reclamación de identidad del usuario puede validarse mediante evidencia o atestación aceptable de un tercero. La autenticación es la decisión en tiempo real de que una identidad emitida por el sistema que reclama tener derechos de acceso a ese sistema puede verificarse como (a) una identidad válida emitida por el sistema, que está (b) siendo utilizada o presentada por el sujeto al que se le ha emitido.

## Autorizacion

Puede tener dos significados:

1. La decisión inicial de otorgar ciertos permisos a una identidad, con respecto a las acciones que pueden realizar en el futuro sobre objetos particulares.

2. La confirmación en tiempo real de que una solicitud para realizar una acción, por parte de un sujeto hacia un objeto determinado, está permitida por los privilegios definidos para ese sujeto, objeto y otros criterios.


**Self-service identity management: **Proporciona a los usuarios la capacidad de solicitar que se realicen varias modificaciones a su identidad y a los permisos asociados. Los usos rutinarios de esto pueden incluir:

- Cambiar una contraseña, frase de contraseña, número de identificación personal (PIN) u otro parámetro de desafío similar.
- Cambiar o actualizar una dirección física (residencial o laboral), números de teléfono u otros elementos relacionados.
- Solicitar acceso a recursos en un servidor, sistema, extranet o repositorio de documentos.
- Solicitar o intentar usar una aplicación o plataforma de aplicaciones que requiere que cada usuario cree y use una identidad separada para ella.

La forma más simple de ver estos casos es que todos involucran solicitudes de acceso. El usuario intenta acceder a servicios, que son objetos, para modificar valores registrados en otros objetos, como el almacén de identidades.

Al igual que cualquier intento de acceso a cualquier objeto, estos deben ser gestionados por permisos.


# Accounting

Accounting Es la función de gestión de identidades que lleva un registro de cada acción que involucra cada identidad definida en el sistema. Es la función que proporciona a los usuarios la fecha y hora de su último inicio de sesión exitoso o fallido, por ejemplo. La contabilidad proporciona la información detallada necesaria para respaldar la evaluación de seguridad, la revisión y la auditoría de un sistema. Al hacerlo, la función de contabilidad implementa la no repudio: establece la evidencia que impide que los usuarios intenten negar que no tomaron o intentaron realizar acciones particulares.

Como una función vital del almacén de identidades (u otras estructuras de datos en el corazón del sistema IAM), captura información sobre cada intento de acceder al sistema o sus recursos, y si esos intentos fueron exitosos y se concedió el acceso, o si se denegaron las bases para ello.

Estos datos juegan un papel importante en numerosas investigaciones, que van desde la solución de problemas de cuentas y acceso hasta el uso indebido de recursos. Pueden y deben considerarse una fuente de evidencia admisible en procedimientos legales y a menudo son el foco de solicitudes de descubrimiento digital. También es uno de los conjuntos de datos importantes utilizados como parte de la supervisión rutinaria de la seguridad de los sistemas. Por ejemplo, un usuario básico puede no tener permiso para instalar software, ya que no tiene ninguna función laboral que lo requiera. Los intentos pueden indicar un comportamiento inapropiado de su parte o la presencia de instaladores de malware que intentan ejecutar software no autorizado. Mientras que una herramienta de software permitido/bloqueado puede evitar que la instalación ocurra, la función de contabilidad en IAM debe registrar esto.

Los eventos desencadenantes son la ocurrencia de acciones que pueden requerir toma de decisiones humanas para resolver. Los ejemplos podrían incluir intentos de usuarios de ir más allá de los límites establecidos por los privilegios de acceso de su identidad (ya sea un fallo de autenticación o autorización). Estos desencadenantes podrían provocar alarmas en tiempo real o ser parte de los informes de estado rutinarios del sistema de accounting.

# Autenticación sin Contraseña

Muchas violaciones de seguridad son causadas por contraseñas débiles, reutilizadas y robadas. La autenticación sin contraseña implica verificar la identidad de un usuario con algo diferente a una contraseña. Mientras algunos argumentan los beneficios de la autenticación sin contraseña, el denominador común son los problemas que han plagado a las contraseñas, por ejemplo, que son fácilmente comprometidas, costosas y difíciles de gestionar, y ofrecen una mala experiencia de usuario. La autenticación sin contraseña puede tomar muchas formas dependiendo del caso de uso, incluyendo notificaciones push o autenticación biométrica como huellas digitales.

# Gestión de Sesiones

Las sesiones se crean, gestionan, soportan y luego se terminan mediante una variedad de protocolos que forman parte de la capa de sesión, o Capa 5, del modelo de red de 7 capas OSI. Algunos de estos protocolos interactúan con las funciones de gestión de identidades y control de acceso (AC) en los puntos finales, servidores u otros dispositivos reales o virtualizados, y con los IDs de usuario en cuyo nombre se ha creado y se está soportando la sesión.

Desde la perspectiva de IAM (Identity and Access Management), la gestión de sesiones autenticadas es el conjunto de actividades que se centran en garantizar que el sistema mantenga un camino de protección ininterrumpido para los recursos a lo largo de la sesión. Esto involucra a los sistemas IAM utilizados por todos los nodos involucrados en la sesión y, en la mayoría de los casos, se basará en certificados x.509. La amenaza número 2 del Top 10 del Proyecto de Seguridad de Aplicaciones Web Abiertas (OWASP) es la autenticación rota y la gestión de sesiones. El RFC 2965 proporciona un ejemplo de cómo mantener la gestión de sesiones con cookies. Cuando un usuario accede a un sitio web, las acciones e identidad del usuario se rastrean a través de varias solicitudes de ese sitio web. El estado de estas interacciones se mantiene en una cookie de sesión. La evidencia de este estado se mantiene vinculando todas las nuevas conexiones a lo largo de una sesión con la cookie. El manejo de cookies logra la no repudio, aprovechando efectivamente un rastro de auditoría de la actividad de la sesión.

Aunque comúnmente consideramos la gestión de sesiones como un requisito para gestionar y controlar el acceso a recursos en línea, como una cuenta bancaria, no se limita a esta área. La gestión de sesiones es el proceso de rastrear y asegurar múltiples solicitudes a cualquier servicio que provengan del mismo sujeto. Primero, se debe identificar al sujeto como un usuario legítimo. En segundo lugar, se rastrea información adicional, como cuándo (fecha y hora), de dónde proviene lógicamente el acceso (dirección IP o MAC), y dónde está físicamente el sujeto (qué puerta, torniquete). Por último, también se rastrea cuándo termina la sesión y qué acciones se tomaron durante la sesión.

La presentación de la autenticación proporciona la información como un identificador de sesión (ID de sesión). Los IDs de sesión son valores largos y aleatorios para que sea inviable adivinarlos, y solo se usan una vez, de ahí el término "nonce" o por qué los números solo pueden usarse una vez.

Con la mayoría de las transferencias bancarias, por ejemplo, se crea un número de 30 dígitos cuando se inicia una transferencia. Este valor puede usarse más tarde para verificar quién, cuándo y dónde comenzó la transferencia. De manera similar, cuando un usuario inicia sesión en un dominio de seguridad Kerberos, el ID del evento es 4768. Luego se solicita y genera un ticket de autenticación Kerberos, y los códigos de eventos asociados proporcionarán la función de auditoría necesaria después de la solicitud.

Una organización debe rastrear todos los IDs de sesión y estar preparada para terminar forzosamente las sesiones de usuarios o sistemas conectados cuando se alcanza un período de inactividad, como en la banca por internet, o cuando ocurren anomalías dentro de una sesión. Estas pueden ser un cambio repentino de fuente, como un cambio en la dirección IP de origen, múltiples inicios de sesión detectados, que ocurre cuando los usuarios comparten los detalles de su cuenta, o cuando un token de acceso de usuario se usa dos veces para iniciar sesión en un edificio sin un cierre de sesión previo.

Si bien la creación de un ID de sesión es automática y aleatoria, el uso de cookies presenta otro conjunto de problemas potenciales para la gestión de sesiones, ya que el ID de sesión a menudo se almacena dentro de la cookie. Si se puede capturar la cookie de sesión de un usuario o su transmisión se retrasa por un atacante, podría ser posible simplemente reproducir la cookie en un sistema, permitiendo así que el atacante inicie sesión con lo que son, esencialmente, credenciales robadas. Esto se conoce como repetición de sesión o simplemente un ataque de repetición.

## Implementación de Gestión de Identidad y Acceso (IAM)

La parte más difícil e importante de un proyecto de IAM es implementar la política creada. Hay varias formas de implementación. El primer paso para una implementación exitosa es comprender las necesidades, desafíos y deseos de su organización. Cada organización es diferente; algunas tienen una alta rotación de empleados, mientras que otras son más estables por naturaleza. Algunas basan la mayoría o todos sus sistemas en la nube, mientras que otras, más tradicionales, tienen la mayoría o todos sus sistemas internamente. El proyecto de IAM requiere una revisión meticulosa de los activos, necesidades empresariales y capacidades de una organización, ya que un sistema de IAM debe identificar, autenticar y autorizar a individuos, procesos, sistemas y dispositivos que utilizan los diferentes recursos de la organización.

La implementación de IAM es la implementación de los requisitos del ciclo de vida de la identidad y debe manejarse en consecuencia. Implementar un IAM no reduce la responsabilidad de la organización de garantizar que sus procesos se manejen como se desea y de mantener los controles relevantes para detectar y disminuir las posibilidades de incumplimiento.

# Modelo de Identidad ISO

ISO está desarrollando un marco para la gestión de identidades (ISO/IEC FDIS 24760-1). Su estándar elaborará trabajos previos, incluida la serie ISO 2700x que identifica el control de acceso (AC) como uno de sus requisitos principales. El estándar ISO 24760 incluirá referencias a la terminología, arquitectura y requisitos. Existen otros estándares ISO que abordan la gestión de identidades (IdM/IAM), incluyendo la serie ISO 29100 que trata sobre la privacidad, el ISO 29003 sobre Verificación y Prueba de Identidad, entre otros.

# Gestión de Identidad Federada (FIM)

Una federación de identidad se aplica cuando uno o más sistemas permiten a los usuarios iniciar sesión basándose en la autenticación contra uno de los sistemas que participan en la federación. Cuando diferentes organizaciones necesitan compartir información común, se buscan soluciones de FIM. Piense en empresas que utilizan plataformas de redes sociales como LinkedIn y Twitter pero tienen diferentes modelos de negocio, objetivos y misiones corporativas.

A pesar de sus diferentes estrategias y objetivos comerciales, comparten una base de clientes común. Los clientes comunes entre LinkedIn y Twitter pueden, en ocasiones, querer que la información que reside en la plataforma de un proveedor de servicios (SP) aparezca automáticamente y de manera sincronizada en la plataforma de otro SP.

Actualmente, FIM utiliza dos estándares ampliamente aceptados, SAML y OAuth, para proporcionar declaraciones legibles por humanos y procesables por máquinas sobre identidad, autenticación y autorización.

Cada uno utiliza tecnologías y enfoques diferentes para abordar las mismas necesidades fundamentales. Ambos están en uso generalizado en el mercado, y los marcos de implementación como OpenID Connect se basan en una u otra de estas arquitecturas. También existe una arquitectura de referencia promulgada por la organización Open Authentication, llamada OATH, que busca alejarse aún más de los servicios de identidad y autenticación propietarios. En un reciente foro digital KNOW Identity, varios de los panelistas expresaron que grandes jugadores del sistema como Microsoft y Apple ya no quieren monetizar la identidad como un servicio, sino que ven las oportunidades comerciales que crea la identidad digital omnipresente y confiable.

La gestión de identidades se trata de confianza. Un servidor de autenticación debe confiar en las credenciales proporcionadas por una entidad. Con todos los sistemas de gestión de identidades, se debe adoptar el concepto de confiar, pero verificar. La identificación es la afirmación de una identidad única, y la autenticación es la verificación de esa afirmación. Dentro de una red o dominio, estos dos procesos pueden ser llevados a cabo por Kerberos, que proporciona el proceso de tres pasos de autenticación, autorización y contabilidad.

Sin embargo, esta necesidad de verificar se vuelve más difícil cuando un conjunto de credenciales de una organización puede ser utilizado para acceder a servicios en una organización diferente: por ejemplo, usar tus credenciales de Facebook para iniciar sesión en LinkedIn. FIM habilita este proceso de creación de una relación de confianza entre diferentes dominios de seguridad. Estos dominios de confianza luego proporcionan acceso (verificación) utilizando identidades digitales comunes que constan de tres componentes: el cliente o principal, el SP o RP, y el proveedor de identidad (IdP).

El IdP es un servicio de intermediación. Su papel es proporcionar la afirmación de que el principal es quien o lo que dice ser. El SP mantiene un servidor de autorización y es responsable de la decisión final de aceptar o rechazar. El IdP también es conocido como un IdP residente (local o titular), lo que significa que su papel se limita a la afirmación de identidades dentro de su propio dominio de seguridad (confianza). Dentro del modelo FIM, cada organización o dominio de seguridad (confianza) se convertirá en un IdP federado, lo que significa que proporcionará la afirmación de la validez de las credenciales pertenecientes a un dominio de seguridad (confianza) diferente.

# Autenticación de Un Solo Factor versus Autenticación Multifactor (SFA y MFA)

La autenticación dentro de un sistema implica presentar evidencia de que una entidad identificada debe ser permitida a través de un punto de control. La evidencia estándar para ser permitido iniciar sesión en un sistema incluye tres factores primarios:

* Algo que sabes, como una contraseña, PIN o respuestas a preguntas de desafío.
* Algo que tienes, como un token o una tarjeta inteligente.
* Algo que eres o haces, como datos biométricos o una huella digital.

**Single-Factor Authentication SFA**, Implica que un usuario o entidad proporcione un tipo de evidencia para respaldar una afirmación o reclamo de acceso a un sistema. El factor podría estar relacionado con algo que la entidad sabe, tiene, es, o donde la entidad está ubicada. Un factor o tipo de evidencia puede tener múltiples metodologías. Por ejemplo, si una entidad proporciona una contraseña y un PIN, serían dos metodologías del mismo factor (algo que sabes); por lo tanto, estos dos elementos aún se considerarían un solo factor.

La Autenticación Multifactor (MFA) implica que una entidad proporcione más de un factor de prueba para autenticar su identidad. Un ejemplo sería proporcionar tanto una contraseña como un escaneo de iris. Cada factor de autenticación puede representar un obstáculo adicional para que un usuario no autorizado lo supere. A medida que aumentan los factores de autenticación, también aumentan las capas de defensa o Defensa en Profundidad (DiD). Los sistemas multifactor pueden aumentar la complejidad de la gestión de sistemas o disminuir o de alguna otra manera afectar la productividad del usuario que intenta acceder al sistema.

Las metodologías de autenticación en crecimiento incluyen la ubicación y el nodo. La autenticación de ubicación utiliza datos de geolocalización que permiten o no la autenticación desde o hacia ubicaciones globales específicas. Proveedores de servicios como Netflix y Amazon usan la autenticación de ubicación para proteger contra la fuga o el robo de contenido de propiedad intelectual. La autenticación de nodos permite que el reconocimiento del tipo de dispositivo se utilice como un medio de autenticación, y los ejemplos podrían incluir un teléfono inteligente específico, una computadora portátil o un escritorio.

Desde una perspectiva de riesgo, la Autenticación de Un Solo Factor (SFA), particularmente del tipo "lo que sabes", ha demostrado ser inadecuada. Los usuarios, al parecer, no pueden manejar políticas de contraseñas o frases de contraseña complejas y continuamente eligen contraseñas fáciles de recordar que también son fáciles de hackear. La autenticación de dos factores (2FA) es más segura, pero nuevamente, depende de la postura de riesgo y el contexto en el que opera cada organización para determinar si se justifica 2FA o una MFA más robusta.

2FA es ampliamente utilizado tanto por organizaciones como por el público que desea proteger datos sensibles, como sus cuentas de redes sociales y correo electrónico personal. El mecanismo de 2FA más utilizado es una contraseña de un solo uso enviada por mensaje de texto o generada por una aplicación de software.

# Tecnologías y Dispositivos de Control de Acceso

Existe una variedad de dispositivos (sistemas o componentes, si son lógicos) asociados con el control de acceso (AC) lógico y físico que incluyen, pero no se limitan a, tokens de acceso (hardware y software), llaves y tarjetas. El objetivo de utilizar dispositivos de AC es añadir una capa adicional de protección para el acceso a los datos. Los dispositivos pueden usarse junto con otros métodos de identificación, proporcionando autenticación multifactor (MFA).

**Access control Token. **

Access control token pueden tomar dos formas distintas y tener dos usos distintos para controlar el acceso a los recursos del sistema:

**Tokens de Seguridad Física:** Los tokens de seguridad física abordan la parte de “algo que tienes” en un desafío de autenticación multifactor (MFA). Muchos de los tokens en uso hoy en día utilizan varias tecnologías de hash criptográfico y números pseudorandom que generan un nuevo valor cada vez que el usuario activa el token. Estos tokens se activan presionando un botón, deslizando o insertando el token en un lector adecuado, o mediante otras tecnologías de comunicación de campo cercano que los escanean. Esto actúa como parte de un sistema criptográfico de una sola vez y requiere que el proveedor inicialice tanto el dispositivo del token (que puede estar empaquetado como un llavero, tarjeta inteligente u otro formato) como los datos en la cuenta del usuario en sus sistemas. Las aplicaciones de control de acceso también pueden instalarse en los teléfonos inteligentes u otros dispositivos de punto final de los usuarios, convirtiéndolos en tokens físicos algo más grandes pero a menudo más capaces.

**Tokens de Acceso Lógico:** Los tokens de acceso lógico, que son paquetes de datos generados por un sistema de control de acceso para un ID de usuario autenticado, contienen información sobre esa identidad, los privilegios otorgados y otra información. Estos tokens se pasan a varios programas de aplicaciones o sistemas de servidores, o como parte de los handshakes que establecen sesiones a través de las redes de la organización. Casi invariablemente, estos contienen una fecha y hora de expiración, que puede ser tan breve como unos pocos minutos si las necesidades de seguridad lo dictan.

# Biométricos: ¿Quién Eres Tú?

Los dispositivos biométricos miden características fisiológicas de un usuario humano, como sus retinas, patrones capilares, la geometría de sus manos o rostros, sus huellas digitales o incluso una grabación de voz. Estas características biométricas proporcionan diferentes medidas de unicidad; entre miles de millones de personas, hay muy pocas con las mismas huellas digitales y un pequeño número de personas cuyos escaneos de retina serían casi idénticos. Cada tecnología de medición biométrica puede tener diferentes susceptibilidades a errores y sesgos en sus mediciones; por lo tanto, pocos sistemas de seguridad dependen de una técnica biométrica como un único factor de autenticación. Sin embargo, cuando se utilizan dentro de un sistema de autenticación multifactor (MFA), pueden reducir significativamente la vulnerabilidad de ese sistema a una intrusión.

La autenticación de acceso mediante biometría comienza haciendo mediciones de referencia de las características requeridas y almacenándolas como parte del perfil asociado con la identidad de ese usuario en el sistema. En la mayoría de los sistemas de identificación digital, estas lecturas se cifran mediante hash criptográfico para que luego puedan ser colocadas en una tarjeta inteligente u otro token de seguridad física.

### Registro, Comprobación y Establecimiento de la Identidad

El registro y la comprobación de una identidad son procesos que conectan una entidad o identidad de usuario a un sistema de control de acceso (AC) que crea una relación de confianza confirmada y verifica que la entidad es quien dice ser. El proceso de comprobar que una persona es quien dice ser (autenticación) puede ser desafiante y servir como una apertura para la suplantación. Si un usuario es válido, también existe la amenaza de que pueda ser un actor malicioso. Aquí radica el meollo de la preocupación: encontrar el equilibrio entre la necesidad de controlar el acceso a activos valiosos y la simplicidad de registrar y comprobar las credenciales del posible usuario del sistema.

Las Directrices de Identidad Digital del NIST SP 800-63-3 contienen las siguientes recomendaciones para apoyar, entre otros elementos, los requisitos de comprobación de identidad y registro:

### Niveles de Aseguramiento de Identidad (IAL)

El Nivel de Aseguramiento de Identidad (IAL) se refiere al proceso de comprobación de identidad. Es una categoría que transmite el grado de confianza de que la identidad reclamada por el solicitante es su verdadera identidad.

#### Niveles de Aseguramiento de Identidad:

- **IAL1**: Los atributos, si los hay, son autoafirmados o deben tratarse como autoafirmados.
- **IAL2**: Los atributos identificativos se verifican en persona o de forma remota, utilizando, como mínimo, los procedimientos indicados en SP 800-63A.
- **IAL3**: Se requiere comprobación de identidad en persona. Los atributos identificativos deben ser verificados por un representante autorizado del Proveedor de Servicios de Credenciales (CSP) mediante la revisión de documentación física, como se describe en SP 800-63A.

- **Niveles de Aseguramiento de Autenticador (AAL)**: El Nivel de Aseguramiento de Autenticador (AAL) se refiere al proceso de autenticación.

- **Niveles de Aseguramiento de Federación (FAL)**: El Nivel de Aseguramiento de Federación (FAL) se refiere a la fuerza de una afirmación en un entorno federado, utilizado para comunicar información de autenticación y atributos, si corresponde, a una Parte de Confianza (RP).


## Inicio de Sesión Único (SSO)

El SSO describe una experiencia de inicio de sesión unificada, desde el punto de vista del usuario final, al acceder a uno o más sistemas. A menudo se refiere como inicio de sesión reducido o gestión federada de identidades. La idea es que un usuario solo tenga que iniciar sesión en un único proveedor de autorización y, a partir de ahí, se le conceda acceso a todos los recursos para los cuales tiene privilegios, incluyendo activos de información, carpetas y sistemas.

Los sistemas SSO clásicos proporcionan un repositorio central de credenciales de usuario, como IDs de usuario y contraseñas, asociados con un conjunto de aplicaciones. Los usuarios lanzan varias aplicaciones a través del software cliente de SSO, que abre el programa de aplicación adecuado y envía las pulsaciones de teclas correspondientes a ese programa, simulando así que el usuario escribe su propio ID y contraseña. Sin embargo, hay algunas limitaciones, riesgos y desafíos al diseñar una arquitectura SSO:

- **Sistemas heredados**: Algunos sistemas heredados no son compatibles con los mecanismos de SSO y, en algunos casos, es difícil encontrar expertos que sepan cómo trabajar en tales sistemas.
- **Punto único de falla**: Algunos expertos en seguridad tienden a considerar el SSO como "poner todos tus huevos en una sola canasta". Si un atacante malintencionado obtiene acceso a un único conjunto de credenciales en una organización que ha implementado SSO, entonces el atacante ahora tiene acceso a todos los recursos asignados a ese usuario. Sin embargo, el riesgo puede mitigarse mediante el uso de mecanismos adicionales de control de acceso, como la autenticación de dos factores (2FA) y la limitación de acceso por tiempo/geolocalización. Además, el punto único de falla puede referirse a que la base de datos de SSO sea un activo deseable para cualquier atacante.
- **Sincronización de contraseñas**: Para que el mecanismo de SSO funcione correctamente, todo el sistema debe estar sincronizado para que cualquier cambio de contraseña se ejecute en todos los sistemas integrados.

La Figura siguiente muestra los conceptos básicos de un sistema SSO en operación. 

1. El usuario solicita un recurso de su aplicación deseada.
2. La aplicación redirige al usuario al Proveedor de Identidad (IdP) para su autenticación.
3. El usuario inicia sesión con sus credenciales (normalmente, usuario y contraseña).
4. El proveedor de identidad (IdP) envía una respuesta de inicio de sesión único a la aplicación cliente.
5. La aplicación otorga acceso al usuario.

![SSO](https://github.com/pumanzor/ssec2024/blob/main/files/sso1.png)

# SAML vs OAuth 2.0 y OpenID Connect (OIDC)

Existen muchas diferencias entre SAML, OAuth y OIDC. SAML utiliza XML para pasar mensajes, mientras que OAuth y OIDC usan JSON. OAuth proporciona una experiencia más sencilla, mientras que SAML está orientado hacia la seguridad empresarial.

OAuth y OIDC utilizan extensamente la comunicación RESTful, por lo cual las aplicaciones móviles y web modernas encuentran que OAuth y OIDC ofrecen una mejor experiencia para el usuario. Por otro lado, SAML deja una cookie de sesión en un navegador que permite al usuario acceder a ciertas páginas web, lo cual es ideal para cargas de trabajo de corta duración.

OIDC es amigable para los desarrolladores y más simple de implementar, lo que amplía los casos de uso para los cuales puede ser implementado. Puede ser implementado desde cero bastante rápido, a través de bibliotecas disponibles gratuitamente en todos los lenguajes de programación comunes. SAML puede ser complejo de instalar y mantener, algo que solo las empresas de gran tamaño pueden manejar bien.

OpenID Connect es esencialmente una capa sobre el framework de OAuth. Por lo tanto, puede ofrecer una capa integrada de permisos que pide al usuario que acepte qué puede acceder el proveedor de servicios. Aunque SAML también es capaz de permitir el flujo de consentimiento, lo logra mediante codificación realizada por un desarrollador y no como parte de su protocolo.

Ambos protocolos de autenticación son buenos en lo que hacen. Como siempre, mucho depende de nuestros casos de uso específicos y del público objetivo.

# El Ciclo de Vida de la Identidad

Las identidades son etiquetas y constructos de datos que todos los sujetos y objetos en un sistema deben tener para proporcionar una manera clara e inequívoca de referirse a ellos. A nivel de hardware, una tarjeta de interfaz de red tiene una dirección de control de acceso de medios (MAC) y una CPU tiene un número de serie; ambos están grabados en su firmware, aunque existen formas de restablecerlos o falsificarlos. A medida que se instala el software, se le asigna una clave identificadora única o un identificador de referencia, lo cual se hace de manera diferente según el sistema operativo. A medida que se crean o generan instancias de un programa como procesos, a cada uno se le asigna un ID de proceso único.

Tradicionalmente, la Gestión de Identidades y Acceso (IAM) se ha centrado en la necesidad de proporcionar identidades a los usuarios humanos y luego asociar privilegios de acceso con una identidad para que se pueda llevar a cabo la aplicación de políticas de seguridad en tiempo de ejecución. Esto requiere un ciclo de aprovisionamiento, gestión y desactivación, como se muestra en la Figura 5.11. Este ciclo de vida de la identidad gira en torno a un almacén central de información sobre identidades y sus privilegios, que también lleva un registro de cómo se comporta cada una.

Es importante darse cuenta de que, si bien cada identidad comienza su ciclo de vida en la etapa de aprovisionamiento y termina cuando se desactiva y desaprovisiona, el flujo de actividades a lo largo de los días y meses variará. Un patrón de actividad inapropiada o sospechosa por parte de un usuario puede desencadenar revisiones frecuentes y urgentes para determinar si se requiere una acción correctiva, mientras que otro usuario puede no requerir revisión con tanta frecuencia. Algunos usuarios no cambiarán su rol o función tan frecuentemente, es decir, las tareas y responsabilidades que se les asignan dentro de la organización. Algunos usuarios pueden iniciar más cambios de identidad y privilegios por sí mismos que otros.

![Cycle](https://github.com/pumanzor/ssec2024/blob/main/files/identity_cicle.png)

## Implementar Sistemas de Autenticación

**Objetivos**

- Identificar los procesos de autenticación y autorización adecuados para ser implementados en el entorno de una organización.

**Visión General**

Los sistemas de control de acceso (AC) se han implementado de diversas maneras. Algunos comenzaron como diseños propietarios de proveedores, que luego se volvieron de código abierto o se licenciaron en soluciones de muchos proveedores diferentes. Otros comenzaron como implementaciones de código abierto basadas en estándares publicados. La clave del éxito de estos sistemas, y su permanencia en el mercado, ha sido su capacidad de adaptarse y mejorar para superar los cambios en el panorama de amenazas.

Estos sistemas pueden tomar diferentes enfoques, pero todos ofrecen las funciones básicas que esperamos (o deberíamos esperar) de un sistema integrado de gestión de identidades y AC. El control de acceso está intrínsecamente ligado al concepto de sesiones. Así que veamos las implementaciones de AC con la gestión de sesiones desde una perspectiva de IAM.

**Conceptos Iniciales**

Hoy en día, se utilizan varios métodos prominentes para la autenticación, que van desde obtener un simple par de nombre de usuario/contraseña hasta el uso de MFA y los métodos centralizados más complejos y modernos. Algunos de estos métodos, como RADIUS, pueden parecer sistemas heredados, pero aún están activos en el mercado. Las infraestructuras que se basan sustancialmente en Linux o Unix a menudo usan una combinación de Kerberos y LDAP. Las infraestructuras centradas en Microsoft casi invariablemente usan Active Directory de Microsoft. Todos estos productos y sistemas, en mayor o menor grado, son independientes de la plataforma y del sistema operativo, admitiendo casi cualquier dispositivo o sistema de red que pueda trabajar con sus respectivos protocolos. Casi todos ellos utilizan el Protocolo de Acceso al Directorio X.500, o variaciones del mismo.

**RADIUS**

RADIUS, o servicio de usuario de acceso remoto de autenticación dial-in, se originó a principios de la década de 1990 como un método de autenticación de clientes dial-up y ha sido muy utilizado en el soporte de acceso remoto clásico. Un servidor RADIUS, cuando es consultado por un cliente que suministra credenciales de inicio de sesión candidatas, puede responder con un mensaje de Aceptación de Acceso, Rechazo de Acceso o Desafío de Acceso. Con esta estructura ligera, RADIUS puede realizar autenticaciones rápidas y simples cuando es posible, o pasar a MFA e incluso a diálogos de desafío-respuesta cuando sea necesario. RADIUS también puede admitir extensiones, como el Protocolo de Autenticación Extensible (EAP) y sus muchas variaciones, y proporciona soporte para usuarios y dispositivos en itinerancia.

**TACACS**

El Sistema de Control de Acceso del Controlador de Acceso a Terminal (TACACS, pronunciado "tack-axe") surgió de las necesidades de red para automatizar la autenticación de usuarios remotos en el Departamento de Defensa. En 1984, comenzó a ser ampliamente utilizado en sistemas de servidores basados en Unix; Cisco Systems comenzó a admitirlo y en 1990 desarrolló una versión propietaria llamada TACACS Extendido (XTACACS). Ninguno de estos eran estándares abiertos. Aunque en gran medida han sido reemplazados por otros enfoques, es posible que aún se vean en uso en sistemas más antiguos. TACACS+ fue un protocolo completamente nuevo basado en algunos de los conceptos de TACACS. Desarrollado también por el Departamento de Defensa y luego mejorado, refinado y comercializado por Cisco Systems, TACACS+ divide la autenticación, autorización y contabilidad en funciones separadas. Esto proporciona a los administradores de sistemas un mayor grado de control y visibilidad sobre cada uno de estos procesos. Utiliza el Protocolo de Control de Transmisión (TCP) para proporcionar una conexión de mayor calidad y también proporciona encriptación de sus paquetes hacia y desde el servidor TACACS+. Puede definir políticas basadas en el tipo de usuario, rol, ubicación, tipo de dispositivo, hora del día u otros parámetros. Se integra bien con Active Directory de Microsoft o con sistemas LDAP, lo que significa que proporciona funcionalidades clave para las capacidades de SSO. TACACS+ también proporciona un mayor registro de comandos y funciones de gestión centralizada, lo que lo hace bien adecuado para que los administradores de sistemas lo utilicen para satisfacer las necesidades AAA de sus redes.

**LDAP**

El Protocolo Ligero de Acceso a Directorios (LDAP) es un servicio de directorio basado en el estándar del Protocolo de Acceso a Directorios X.500 desarrollado por el Sector de Normalización de las Telecomunicaciones de la Unión Internacional de Telecomunicaciones (ITU-T). Fue diseñado para aprovechar la suite de protocolos IP, que evolucionó después de la adopción del Protocolo de Acceso a Directorios X.500.

LDAP a menudo se compara con una guía telefónica antigua. Un servidor LDAP contiene información sobre usuarios en un árbol de directorios, y los clientes lo consultan para obtener detalles. Las grandes empresas mantienen servidores LDAP replicados en varios puntos de la empresa para facilitar una respuesta rápida.

Cada entrada en un árbol de directorios LDAP es una colección de información sobre un objeto, señalada por un identificador único llamado Nombre Distinguido (DN). El DN representa la ruta completa en el árbol hasta la entrada deseada. Un conjunto de componentes nombrados llamados atributos contiene los datos de esa entrada. Varias características de usuario suelen almacenarse en directorios LDAP, incluyendo números de teléfono y direcciones físicas, postales y de correo electrónico. LDAP también puede usarse para autenticar credenciales de usuario mediante un comando LDAP llamado bind. En el caso más simple, bind verifica la contraseña candidata ingresada contra el atributo de contraseña del usuario, recibiendo ya sea un código de éxito o el error de credenciales inválidas.

El omnipresente Active Directory de Microsoft, desarrollado para redes de dominio de Windows, utiliza las versiones 2 y 3 de LDAP. Active Directory es un servicio de directorio propietario. Un servidor que ejecuta Servicios de Dominio de Active Directory (AD DS), llamado controlador de dominio, autentica a los usuarios y autoriza acciones, verificando sus credenciales y definiendo sus derechos de acceso. AD DS proporciona almacenamiento estructurado de datos jerárquicos para usuarios, impresoras y servicios, así como soporte para localizar y trabajar con esos objetos.

En un campo de juego multinetwork o multienterprise más grande, los Servicios de Federación de Active Directory (AD FS) pueden permitir el intercambio de información entre socios comerciales de confianza. AD FS puede proporcionar SSO a socios federados al igual que otros sistemas FIM pueden hacerlo.


***

## Kerberos

El nombre Kerberos proviene de la mitología griega. Es el perro de tres cabezas que guardaba la entrada al Hades. El sistema de seguridad Kerberos protege una red utilizando tres elementos: autenticación, autorización y auditoría. Kerberos es esencialmente un protocolo de autenticación de red diseñado para proporcionar una fuerte autenticación para aplicaciones cliente/servidor mediante el uso de criptografía de clave secreta. Kerberos se basa en la interacción entre tres sistemas: el sistema solicitante (o principal), el servidor de destino final (donde reside la aplicación o recurso de información) y el Centro de Distribución de Claves (KDC). Un principal es cualquier entidad que interactúa con el servidor Kerberos, como una estación de trabajo de usuario, una aplicación o un servicio. El KDC cumple dos funciones durante la transacción de autenticación: como servidor de autenticación (AS) y como servidor de concesión de tickets (TGS).

Kerberos se basa en la encriptación simétrica y una clave secreta compartida entre los participantes, mientras que el KDC mantiene una base de datos de claves secretas para todos los principales en la red. Al actuar como AS, autentica a un principal a través de una clave secreta pre-intercambiada. Una vez que un principal está autenticado, el KDC opera como TGS, proporcionando un ticket, un fragmento de datos electrónicos validado por el TGS, al principal para establecer relaciones de confianza entre los principales en la red. Por ejemplo, un KDC mantiene las claves secretas para dos principales en una red, un servidor y una estación de trabajo, ambos confían en el KDC. Cuando un usuario en la estación de trabajo se autentica en el AS y recibe un ticket, ese ticket es aceptado por el servidor debido a la relación de confianza entre el servidor y el KDC.

El proceso de Kerberos puede verse en la Figura 5.12. Los principales (usuarios y computadoras) requieren una cuenta dentro del KDC. Estas cuentas se pre-registran con una clave secreta en el KDC, típicamente durante el registro. Cuando un usuario o computadora se agrega al reino Kerberos, se les proporciona la clave del reino, que es una clave utilizada para las comunicaciones iniciales de confianza. Los usuarios pueden cambiar esta clave más tarde mediante una actualización de contraseña, mientras que las claves de las computadoras permanecen constantes mientras la computadora esté conectada al reino. Si la computadora no se conecta durante 30 días (o más), se considera no confiable y debe ser eliminada manualmente del KDC y reintegrada. Durante la introducción en el reino, se crea una clave única para soportar futuras comunicaciones con el KDC, por ejemplo, cuando una estación de trabajo de Windows se une a un dominio, una estación de trabajo de Linux se une a un reino, o un usuario se une a un dominio. En el caso de un usuario, es común que Kerberos use un hash de la contraseña del usuario como la clave única del usuario.

Una vez que el usuario se incorpora al reino Kerberos, puede ser autenticado por el AS. En este punto, el sistema autentica al usuario desde su base de datos, el AS luego proporciona al usuario un ticket de autenticación (TGT) que se le envía de vuelta y se pasa ciegamente al TGS. La posesión del TGT indica que el cliente ha completado exitosamente la autenticación y tiene el derecho de solicitar un ticket de servicio o sesión (ST) en la red del KDC.

El TGT está encriptado con una clave compartida solo por el AS y el TGS, demostrando así que este es un TGT válido dentro del reino. Una vez que el TGS recibe el TGT (y lo desencripta exitosamente), el TGS crea un ST que nuevamente está encriptado pero con una clave diferente. Los ST son válidos por un período más largo, típicamente entre ocho y diez horas, después de lo cual expiran y el usuario debe re-autenticarse en el KDC. Sin embargo, una vez que se emite el TGT, no hay más uso de contraseñas u otros factores de inicio de sesión al interactuar con otros sistemas dentro de los reinos Kerberos.

Cuando un usuario o computadora requiere acceso a un recurso de red (como un servidor de aplicaciones), el recurso solicita una copia del ST. El ST está encriptado usando una clave conocida solo por el TGS y el recurso. Si y cuando el ST es desencriptado exitosamente por el recurso, entonces se concede el acceso.

Una vez que todo esto se completa, el cliente está autenticado para el recurso.

Los tickets se almacenan en la bandeja de Kerberos en las computadoras, que son áreas de memoria no paginables.

Kerberos proporciona un mecanismo seguro para identificar usuarios y computadoras dentro de un reino de seguridad Kerberos. No proporciona un mecanismo seguro para transmitir datos, lo cual requeriría la introducción y uso de IPSec o MACSec.

**Tickets de Kerberos**

Hay algunos puntos clave a recordar sobre los tickets de Kerberos:

1. El usuario se autentica una vez mediante un proceso de inicio de sesión tradicional y es verificado por encriptación de mensajes para solicitar y adquirir tickets de servicio. El usuario no tiene que re-autenticarse si el ST es válido.
2. Cuando el usuario se autentica en el AS, recibe un TGT. Esto por sí solo no permite el acceso. Esto es análogo a la posesión de un pasaporte, que certifica que el titular del pasaporte es un ciudadano legal de un país pero no otorga automáticamente la capacidad de entrar a otro país. Por lo tanto, cuando el usuario obtiene un TGT, solo le permite solicitar legítimamente acceso a un recurso, no significa automáticamente que recibe ese acceso.
3. El TGT permite al usuario solicitar un ST del TGS, autenticando al usuario a través de procesos de encriptación y construyendo un ST para que el usuario lo presente al sistema de recursos objetivo.
4. La posesión del ST significa que el usuario ha sido autenticado y se puede proporcionar acceso, asumiendo que el usuario pasa los criterios de autorización del servidor de aplicaciones.
5. Los procesos de Kerberos son extremadamente sensibles al tiempo y a menudo requieren el uso de demonios de Protocolo de Tiempo de Red (NTP) para asegurar que los tiempos estén sincronizados. El no mantener una infraestructura de tiempo sincronizada lleva a fallos de autenticación. Esto puede ser un vector atractivo para un ataque de denegación de servicio (DoS).

**Objetivo de Kerberos**

El objetivo principal de Kerberos es asegurar comunicaciones privadas entre sistemas a través de una red. Sin embargo, al gestionar las claves de encriptación, actúa para autenticar a cada uno de los principales en la comunicación basándose en la posesión de la clave secreta, que permite el acceso a la clave de sesión. Kerberos es una solución elegante y se utiliza en muchas plataformas como la base para procesos de autenticación amplios.

**Inconvenientes de Kerberos**

Ninguna solución es perfecta y existen algunos problemas relacionados con el uso de Kerberos. La seguridad de todo el sistema depende de una implementación cuidadosa; hacer cumplir tiempos de vida limitados para las credenciales de autenticación ayuda a minimizar las amenazas de credenciales repetidas. El KDC debe estar físicamente seguro y protegido, no permitiendo ninguna actividad no relacionada con Kerberos.

Más importante aún, el KDC puede ser un punto único de falla y, por lo tanto, debe estar respaldado por planes de respaldo y continuidad. No es raro que haya varios KDC en la arquitectura de Kerberos. Cada KDC comparte información principal, como claves, para soportar la infraestructura si uno de los sistemas falla. En entornos AD DS basados en Microsoft Windows, todos los controladores de dominio son KDCs, creando así una arquitectura donde no hay un punto único de falla debido a que un KDC sea desconectado o se vuelva inaccesible. La longitud de las claves (secretas y de sesión) es muy importante. Por ejemplo, si la clave es demasiado corta, es vulnerable a ataques de fuerza bruta. Si es demasiado larga, los sistemas pueden sobrecargarse al encriptar y desencriptar tickets y datos de red. Finalmente, el talón de Aquiles de Kerberos es que los procesos de encriptación se basan en última instancia en contraseñas. Por lo tanto, puede ser víctima de ataques tradicionales de adivinanza de contraseñas.

![KERBEROS](https://github.com/pumanzor/ssec2024/blob/main/files/kerberos1.png)

**Lenguaje de Marcado de Aserciones de Seguridad (SAML)**

SAML define un marco basado en XML para describir e intercambiar información de seguridad entre relaciones comerciales en línea. Esta información se mantiene en aserciones SAML que funcionan entre los límites de dominios de seguridad confiables. El estándar SAML sigue un conjunto prescrito de reglas para solicitar, crear, comunicar y usar aserciones SAML. SAML tiene tres roles:

- IdP (Proveedor de Identidad),
- SP/RP (Proveedor de Servicios/Parte Confiable), y
- Agente de Usuario.

SAML tiene cuatro componentes principales:

1. **Aserciones**: Define cómo los atributos SAML, los mensajes del protocolo de solicitud-respuesta de autenticación y autorización pueden intercambiarse entre sistemas utilizando protocolos y marcos de comunicación subyacentes comunes.
2. **Bindings**: Define cómo se llevan a cabo los intercambios de mensajes del protocolo y aserciones SAML con pares de solicitud-respuesta.
3. **Protocolos**: Define qué protocolos se utilizan, los cuales incluyen el Protocolo Simple de Acceso a Objetos (SOAP) y el Protocolo de Transferencia de Hipertexto (HTTP).
4. **Perfiles**: Define los casos de uso para un conjunto de aserciones, bindings y protocolos necesarios para abordar una necesidad funcional específica.

La Figura siguiente ilustra el soporte básico del proceso SAML para SSO (inicio de sesión único) en navegadores web como un caso de uso. Los números en el borde izquierdo de la figura muestran los pasos en secuencia.

![SAML](https://github.com/pumanzor/ssec2024/blob/main/files/saml.png)