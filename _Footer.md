## 3.1	Interfaces de Usuario
El sistema contará con una interfaz gráfica de usuario (GUI) accesible mediante navegador web y dispositivos móviles. Su diseño será intuitivo, con navegación jerárquica y componentes visuales claros para facilitar la interacción de los distintos tipos de usuarios.



## 3.2	Interfaces de Hardware 
El sistema operará en hardware estándar, tanto en servidores como en dispositivos de usuario final.

Requisitos de hardware:

•	Servidor:
-	Procesador mínimo: 2.5 GHz
-	Memoria RAM: 8 GB o superior
-	Almacenamiento: 200 GB

•	Cliente (usuario):
-	Computador o dispositivo móvil con navegador moderno (Chrome, Edge, Firefox, Safari).
-	Conexión estable a Internet (mínimo 5 Mbps).

Interacciones:

•	Comunicación cliente-servidor mediante HTTP/HTTPS.
•	Sin requerimientos de hardware especializado (no se utilizan sensores ni periféricos médicos).

## 3.3	Interfaces de Software 
El sistema interactuará con otros componentes de software para el correcto funcionamiento y envío de notificaciones.

Componentes y conexiones:

•	Base de datos:
-	Sistema de gestión de base de datos relacional (MySQL o PostgreSQL).
-	Tablas principales: Usuarios, Médicos, Pacientes, Citas, Disponibilidad, Notificaciones.

•	Sistema de autenticación:
-	Módulo de seguridad basado en JWT o sesión cifrada.

•	Sistema de notificaciones externas:
-	Integración con API de mensajería (por ejemplo, Twilio, SendGrid o WhatsApp Business API).

•	Servidor web:
-	Compatible con frameworks como Django (Python) o Spring Boot (Java).

•	Protocolos:
-	RESTful API para la comunicación entre cliente y servidor.
-	JSON como formato estándar de intercambio de datos.

Datos compartidos:

•	Datos de usuario: nombre, identificación, rol, correo.
•	Datos de citas: fecha, hora, estado, médico asignado.
•	Mensajes del sistema: confirmaciones, recordatorios, alertas.

## 3.4	Interfaces de Comunicaciones 
Requisitos y protocolos:

•	Protocolo principal: HTTPS (TLS 1.2 o superior) para garantizar la seguridad de la información.

•	Envío de correos y mensajes automáticos:
-	SMTP seguro (puerto 587 o 465).
-	Soporte para servicios REST de mensajería externa.

•	Sincronización de datos:
-	Actualización automática en tiempo real mediante WebSockets o AJAX.

•	Cifrado y seguridad:
-	Autenticación por token.
-	Encriptación de datos sensibles en tránsito y almacenamiento.

•	Tasas de transferencia:
-	Mínimo 1 Mbps por sesión activa.
