 # AEE. Bitácora III. Conexiones Empresariales
Taller Técnico: Operación Escudo 


**Anatomía de Syslog:**
se utiliza para que dispositivos como routers, switches, firewalls, puntos de acceso Wi-Fi y servidores Linux generen sus propios registros.

Syslog tambien puede ser un gran obstaculo de tantos sistemas y proveedores.
Hay diferentes codigos: “Facility” y “Severity”.

Severity. son bastante sencillos: un único número entre 0 y 7 muestra el nivel de importancia de un mensaje. Ej: codigos numericos = 1, severidad Emergencia, Significado: El sistema es inutilizable.

En Facility.  Funcionan como claves de búsqueda. Además, estos códigos se expresan con valores numéricos de forma similar a los códigos Severity.

## Reto de Investigación 1

**¿Por qué es una negligencia grave que el archivo /var/log/auth.log tenga permisos de lectura para usuarios no privilegiados?**

Se trata de un fichero que almacena los eventos relacionados con mecanismos de autorización. Es importante ya que, aquel usuario no autorizado podria saber que nombres de usuarios existen.


**¿Qué información específica (como PIDs, nombres de usuario o direcciones IP) diferencia un intento fallido de conexión remota SSH de un simple fallo de contraseña de un usuario local frente a la pantalla?**

Este error ocurre cuando nos conectamos utilizando el protocolo ssh. Por ejemplo nuestro servidor con el puerto 1444 para shh.
ssh 123.45.67.89 -p 1444
se genera un error:
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
@ WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED! @


## Reto de Investigación 2

**¿qué ventajas vitales ofrece enviar y custodiar los logs en un servidor externo seguro en lugar de mantenerlos dispersos e indefensos en la propia máquina que podría ser vulnerada?**

La informacion la he sacado en dialnet: Marcos de referencia para gestión de registros de auditoría.

Encontramos ventajas de proteccion de trazabilidad, en las acciones de los usarios para el RGPD.

Soporte legal y NOrmativo, para la responsabilidad proactiva del RGPD debe tener registros integros y externos.

Mitigacion del "Modo Defectuoso" Local: Si un sistema es comprometido, el atacante tiene control total sobre el sistema de archivos local


## Fase Práctica

**Reto A: Auditoría de Accesos e Intrusiones**

1. Generación de ataques controlados

Abri la Maquina virtual de ubuntu server y lo hice con PowerShell.

ssh joaquin@localhost -p 2222 para entrar en mi ubuntu a traves de PowerShell

ssh administrador_falso@197.0.0.3 para probar 


**Referencias**

[1] InvGate, "¿Qué es Syslog? Definición, funcionamiento e importancia," InvGate Blog, 2023. [En línea]. Disponible en: https://blog.invgate.com/es/que-es-syslog

[2] Bluehosting, "Cómo solucionar el mensaje de error: La clave del equipo remoto ha cambiado al iniciar sesión vía SSH," Bluehosting Docs, 2024. [En línea]. Disponible en: https://docs.bluehosting.cl/troubleshooting/servidores/como-solucionar-el-mensaje-de-error-la-clave-del-equipo-remoto-ha-cambiado-al-iniciar-sesion-via-ssh.html

[3] J. A. Orozco-López, S. T. Paredes-Gualpa, y J. C. Eras-Agila, "Análisis de vulnerabilidades en infraestructuras de red: una revisión sistemática," Revista Científica Arbitrada Multidisciplinaria PENTACIENCIAS, vol. 4, no. 4, pp. 586-599, 2022. [En línea]. Disponible en: https://dialnet.unirioja.es/servlet/articulo?codigo=8590410