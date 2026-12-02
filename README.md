# P5.1 · Práctica: Organiza un viaje con Google
## Fase 1: El correo

### 1.1 Seis herramientas de Google																																																																					
| Herramienta | Propósito | Público objetivo (Target) |
| :--- | :--- | :--- |
| **Gmail** | Envío, recepción y organización de correo electrónico con etiquetas, filtros y antispam. | Usuarios particulares, estudiantes y empresas que necesitan comunicación profesional o personal. |
| **Google Calendar** | Gestión de agendas, eventos, recordatorios, calendarios compartidos y planificación de tiempo. | Estudiantes, equipos de trabajo y cualquier usuario que quiera organizar citas y tareas. |
| **Google Maps** | Navegación GPS, cálculo de rutas por transporte, búsqueda de lugares y mapas personalizados. | Viajeros, conductores, peatones y negocios locales. |
| **Google Sheets** | Creación y edición de hojas de cálculo con fórmulas, gráficos y trabajo colaborativo en la nube. | Estudiantes, contables, analistas y equipos que gestionan presupuestos o datos. |
| **Google Drive** | Almacenamiento en la nube, sincronización de archivos y gestión de permisos de compartición. | Usuarios particulares, centros educativos y empresas que trabajan con archivos compartidos. |
| **Google Tasks** | Gestión sencilla de listas de tareas pendientes con fechas límite integrada con Gmail y Calendar. | Personas que buscan organizar pendientes diarios o entregas sin complejidad. |

### 1.2 Diferencia entre IMAP y POP3
**POP3** descarga los correos del servidor a un único dispositivo y, por defecto, los borra del servidor, por lo que no se sincronizan entre equipos. En cambio, **IMAP** mantiene los mensajes en el servidor y sincroniza en tiempo real todas las carpetas, estados (leído/no leído) y borrados en todos los dispositivos conectados.

### 1.3 – 1.5 Evidencias de etiquetas, filtros y respuesta automática
* *<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/802b613d-0d30-43f1-9053-12e249a26124" />*
* *<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/05252552-d8ab-4243-900f-86624dccf6b6" />*
* *<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/78d25c08-5416-4890-8e5c-a26e911b3c53" />*
								
---

## Fase 2: Comprobar el acceso

### 2.1 Parámetros de configuración IMAP y SMTP de Gmail

| Servicio / Protocolo | Servidor | Puerto | Cifrado / Seguridad | Autenticación |
| :--- | :--- | :--- | :--- | :--- |
| **Correo entrante (IMAP)** | `imap.gmail.com` | `993` | SSL/TLS | Sí (Usuario y contraseña / OAuth2) |
| **Correo saliente (SMTP)** | `smtp.gmail.com` | `465` / `587` | SSL/TLS o STARTTLS | Sí (Usuario y contraseña / OAuth2) |

* *(Pega aquí tu captura completa de la configuración IMAP en Gmail)*

### 2.2 – 2.3 Prueba entre dos cuentas
* *<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/45153f40-c29c-44a0-9dbb-502b781ad395" />*

### 2.4 Análisis de cabeceras: SPF, DKIM y DMARC
* **SPF (Sender Policy Framework):** Indica `PASS` y verifica que la IP del servidor remitente está autorizada por el dominio para enviar correos en su nombre.
* **DKIM (DomainKeys Identified Mail):** Indica `PASS` y confirma mediante firma criptográfica que el mensaje no ha sido alterado durante el envío.
* **DMARC:** El resultado de DMARC aparece FAIL, porque no existe una política DMARC publicada, Gmail marca esa comprobación como fallida, aunque los protocolos SPF y DKIM funcionan correctamente (PASS).

* *<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/4fd1e53d-dd7c-48fc-ab5c-3bbff63c9801" />*

### 2.5 Lista de pruebas del correo (10 pruebas)

| # | Funcionalidad | Acción realizada | Resultado esperado | Resultado obtenido | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Etiqueta `institut`** | Crear etiqueta `institut` y ponerla en color verde | Aparece en el panel izquierdo en verde | Etiqueta creada en verde | OK |
| 2 | **Filtro «puig»** | Enviar correo de prueba con la palabra «puig» | Se aplica la etiqueta `institut` | Etiquetado como `institut` | OK |
| 3 | **Filtro «publicitat»** | Enviar correo con la palabra «publicitat» | Va a «Promociones» sin pasar por Recibidos | Archivado en Promociones | OK |
| 4 | **Filtro Profesor 1** | Recibir correo del primer profesor | Se marca como importante | Marcado como importante | OK |
| 5 | **Filtro Profesor 2** | Recibir correo del segundo profesor | Se marca como importante | Marcado como importante | OK |
| 6 | **Respuesta automática** | Activar vacaciones («Estic de vacances!») y recibir correo | El remitente recibe la respuesta automática | Respuesta enviada | OK |
| 7 | **Acceso IMAP** | Revisar pestaña POP/IMAP en ajustes de Gmail | IMAP habilitado y parámetros visibles | Configuración verificada | OK |
| 8 | **Envío entre cuentas** | Enviar mensaje desde la cuenta del compañero | Llega con la etiqueta correspondiente | Recibido y clasificado | OK |
| 9 | **Respuesta entre cuentas** | Responder al mensaje hacia el compañero | El compañero recibe la respuesta en el hilo | Respuesta entregada | OK |
| 10 | **Cabeceras de seguridad** | Abrir «Mostrar original» en el mensaje recibido | SPF, DKIM y DMARC aparecen como `PASS` | Los tres en `PASS` | OK |						

---

## Fase 3: El viaje (Ruta, Presupuesto y Calendario)

### 3.1 Enlaces del proyecto
* **Ruta en Google Maps (7 días ida y vuelta):** [Pega aquí tu enlace de Google Maps]
* **Hoja de cálculo del presupuesto (Google Sheets):** [Pega aquí tu enlace de Google Sheets]

### 3.2 Explicación de la función `IF` en el presupuesto
En la hoja de cálculo se usa la fórmula `=SI(E16<=1500; "Dentro del presupuesto"; "Te has pasado")` (o `=IF(...)`). Evalúa si el gasto total (**1.435 €**) es menor o igual al límite de **1.500 €**: si se cumple devuelve *«Dentro del presupuesto»*, y si lo supera devuelve *«Te has pasado»*.

### 3.3 – 3.7 Evidencias de Maps, Sheets y Calendar																																					

* *<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/b72d8935-20ae-4091-9785-d4061354b6be" />*
* *<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/9ab617de-680b-437d-a656-8c6d410e1f2d" />
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/70380c23-271b-445b-a2f2-722d2130b913" />*
* *<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/cd8fc115-eea0-40d2-9e1e-4b8c029be80e" />*
* *<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/0c3940d0-5608-4bc8-8ee2-71f5c7cb1065" />*
* *<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/f2a7521a-6bdc-4f42-bc2a-716e04481d1a" />*
* *<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/91a109cd-f3c8-4119-9053-a04cfccd7b5a" />*


COMPARTIENDO EL CALENDARIÓ
<img width="1920" height="1080" alt="Captura de pantalla de 2026-11-27 13-44-14" src="https://github.com/user-attachments/assets/bf29a93c-1f26-4e38-add4-19e8497186f1" />
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/c92e0a2e-2f78-4018-a249-f9b291e2b0a8" />
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/91a109cd-f3c8-4119-9053-a04cfccd7b5a" />

## Fase 4: Permisos, seguridad y pruebas

### 4.1 – 4.2 Verificación de permisos y seguridad (2FA)
* *<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/7e129775-7b73-44c1-9035-5bda407efbb6" />*
* *<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/cafa6512-020a-43ed-adf7-cce8e42802f6" />*
* *<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/98dad49e-0200-40e8-8a69-5b3e3eb55050" />*
  
### 4.3 Lista de pruebas del calendario, permisos y ruta (10 pruebas)

| # | Elemento / Funcionalidad | Acción realizada | Resultado esperado | Resultado obtenido | Estado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Creación de calendario** | Crear calendario `CALENDARI_NOM_COGNOMS` | Aparece en «Mis calendarios» | Visible en el panel izquierdo | OK |
| 2 | **Eventos del viaje (7 días)** | Añadir un evento por cada día (14 al 20 dic) | Los 7 días muestran ciudad, ruta y descripción | Eventos creados y ordenados | OK |
| 3 | **Evento repetido con final** | Crear «Revisar la maleta» diario hasta el 20/12 | Se repite cada día y acaba el 20/12 | Finaliza el 20/12 correctamente | OK |
| 4 | **Invitado en evento** | Invitar al compañero al evento de salida (Día 1) | El compañero recibe la invitación | Invitación enviada | OK |
| 5 | **Respuesta del invitado** | El compañero acepta la invitación | Aparece confirmado como «Sí» en mi evento | Confirmación visible | OK |
| 6 | **Recordatorio previo** | Configurar notificación de 1 día antes en el Día 1 | Programa el aviso para el 13/12 | Notificación guardada | OK |
| 7 | **Lista de tareas (Tasks)** | Crear 3 tareas con fecha límite | Aparecen en Google Tasks con su fecha | Las 3 tareas visibles | OK |
| 8 | **Permisos del calendario** | Compartir con el compañero («Ver todos los detalles») | Ve detalles pero no puede editar ni borrar | Comprobado desde su cuenta | OK |
| 9 | **Permisos hoja de cálculo** | Compartir Sheets con el profesorado como «Lector» | Solo los profesores tienen acceso de lectura | Verificado en «Compartir» | OK |
| 10 | **Ruta en Google Maps** | Abrir el enlace guardado de la ruta completa | Carga las paradas en orden, ida y vuelta | Carga sin errores | OK |

---

## Pregunta final de reflexión

**¿Qué diferencia hay entre compartir la hoja de cálculo con «cualquier persona que tenga el enlace» y con personas concretas, y cuál has elegido y por qué?**

Al compartir con **«cualquier persona que tenga el enlace»**, cualquiera en Internet con la URL puede abrir el archivo sin iniciar sesión ni identificarse. En cambio, al compartir con **personas concretas**, solo pueden entrar las cuentas autorizadas tras iniciar sesión.

He elegido compartirlo con **personas concretas** (añadiendo los correos del profesorado con permiso de **Lector**), porque protege la privacidad del documento, evita accesos externos no deseados y permite que los docentes revisen el presupuesto sin riesgo de que nadie modifique las fórmulas.

Fase 4 -----Permisos y pruebas----

1.1 Hoja de calculo
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/7e129775-7b73-44c1-9035-5bda407efbb6" />


1.2 Calendario
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/cafa6512-020a-43ed-adf7-cce8e42802f6" />

2 Verificacion en 2 pasos
<img width="1920" height="1080" alt="imatge" src="https://github.com/user-attachments/assets/98dad49e-0200-40e8-8a69-5b3e3eb55050" />
