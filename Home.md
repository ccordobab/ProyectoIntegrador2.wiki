# SPRINT 0


##  Sección 1. Generalidades del proyecto

### Descripción del problema y su solución software

_Problematica_: La administración de conjuntos residenciales y propiedades horizontales sigue siendo un proceso manual y poco eficiente. Los administradores dependen de registros en papel o herramientas básicas como hojas de cálculo para gestionar tareas clave, lo que genera retrasos, errores y dificultad para acceder a la información en tiempo real. Problemas comunes incluyen:
* Falta de control sobre mantenimientos y actividades pendientes del conjunto.
* Gestión ineficiente del personal (horarios, permisos, incapacidades).
* Registro financiero manual.
* Inexistencia de envío de facturas mensual, generando retrasos en los pagos por parte de los propietarios.

_Solucion_: Se propone una aplicación web y móvil que digitaliza la administración de conjuntos residenciales. El software permitirá:
* Gestión de pendientes y mantenimiento, asegurando el cumplimiento de tareas clave.
* Control del personal, registrando horarios, permisos e incapacidades.
* Manejo financiero, con seguimiento de ingresos y gastos del conjunto.
* Automatización del envío de facturas por correo electrónico, facilitando la comunicación con los propietarios.

### Personas y roles del proyecto

* Danna Carolina Mendoza Burgos (dcmendozab@eafit.edu.co)
* Camilo Cordoba Bedoya (ccordobab@eafit.edu.co) 

### Público objetivo y contexto

_Usuarios del sistema:_
* Administrador del Conjunto: Persona encargada de la gestión del conjunto residencial.
* Propietarios de Apartamentos : Personas que representan en la junta a cada propiedad.
* Personal del Conjunto: Personas que trabajen en el conjunto residencial como Guardias, personas del mantenimiento, personal del aseo, jardineros, entre otros.


_Sistemas de Software y Hardware_

_Software :_

* Backend: Django REST Framework.
* Frontend: Flutter.
* Base de datos: MariaDB.


_Hardware :_

* Dispositivos móviles y computadoras: Para acceso de los administradores y propietarios.


### Descripción del proceso de interacción

_Administrador del conjunto:_
* Inicia sesión en la app con sus credenciales.
* Accede al panel de administración.
* Registra y consulta mantenimientos programados.
* Administra horarios y registros del personal.
* Ingresa ingresos y gastos en el sistema financiero.
* Genera y envía facturas a propietarios vía correo electrónico.
* Cierra sesión.

_Propietario del Apartamento:_
* Inicia sesión en la app con sus credenciales.
* Visualiza la factura mensual en su perfil.
* Descarga o recibe la factura por correo electrónico.
* Consulta reportes financieros del conjunto.
* Cierra sesión.

_Personal del conjunto :_
* Inicia sesión en la app.
* Consulta su horario de trabajo.
* Solicita permisos o reporta incapacidades.
* Recibe notificaciones sobre cambios en turnos o tareas.
* Cierra sesión.


### Glosario de términos


## Sección 2. Determinación de necesidades

### Requisitos funcionales

* Yo como administrador quiero poder registrar mantenimientos programados para asegurar que se realicen a tiempo.
* Yo como administrador quiero poder recibir notificaciones de mantenimientos pendientes para evitar retrasos en las reparaciones.
* Yo como administrador quiero poder asignar responsables a tareas de mantenimiento para llevar control de su cumplimiento.
* Yo como administrador quiero poder registrar horarios de trabajo del personal para organizar turnos de manera eficiente.
* Yo como administrador quiero poder aprobar permisos e incapacidades del personal para gestionar la disponibilidad del equipo.
* Yo como empleado quiero poder solicitar permisos e incapacidades para informar mi ausencia con anticipación.
* Yo como empleado quiero poder recibir notificaciones sobre cambios en mi turno para estar al tanto de mis responsabilidades.
* Yo como administrador quiero poder registrar ingresos y gastos del conjunto para llevar un control financiero actualizado.
* Yo como administrador quiero poder generar reportes financieros para analizar la salud económica del conjunto.
* Yo como administrador quiero poder generar facturas mensuales en PDF para enviarlas a los propietarios.
* Yo como administrador quiero poder enviar automáticamente las facturas por correo electrónico para facilitar la gestión de pagos.
* Yo como propietario quiero poder consultar y descargar mis facturas para estar al tanto de mis pagos pendientes.
* Yo como propietario quiero poder acceder al estado financiero del conjunto para conocer el manejo de los fondos comunes.
* Yo como propietario quiero poder recibir notificaciones cuando se emita una nueva factura para no olvidar los pagos.
* Yo como usuario quiero poder registrarme en el sistema con mis credenciales para acceder a mis funcionalidades según mi rol.
* Yo como administrador quiero poder asignar permisos a los usuarios para restringir el acceso a ciertos módulos según su rol.
* Yo como usuario quiero poder recuperar mi contraseña en caso de olvido para no perder acceso a la aplicación.


### Exploración de antecedentes

_CondoControl_
URL: https://www.condocontrol.com/es/
![image](https://github.com/user-attachments/assets/b66db86c-b749-4abb-8935-b1bfc5560118)

