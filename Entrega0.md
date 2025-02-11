# SPRINT 0

##  1. Generalidades del proyecto

### 1.1 Descripción del Problema y su Solución Software

#### **Descripción del Problema**
La administración de conjuntos residenciales y propiedades horizontales sigue siendo un proceso manual y poco eficiente. Los administradores dependen de registros en papel o herramientas básicas como hojas de cálculo para gestionar tareas clave, lo que genera retrasos, errores y dificultad para acceder a la información en tiempo real. Problemas comunes incluyen:
* Falta de control sobre mantenimientos y actividades pendientes del conjunto.
* Gestión ineficiente del personal (horarios, permisos, incapacidades).
* Registro financiero manual.
* Inexistencia de envío de facturas mensual, generando retrasos en los pagos por parte de los propietarios.

#### **Solución Software Propuesta**
Se propone una aplicación web y móvil que digitaliza la administración de conjuntos residenciales. El software permitirá:
* Gestión de pendientes y mantenimiento, asegurando el cumplimiento de tareas clave.
* Control del personal, registrando horarios, permisos e incapacidades.
* Manejo financiero, con seguimiento de ingresos y gastos del conjunto.
* Automatización del envío de facturas por correo electrónico, facilitando la comunicación con los propietarios.

### 1.2 Personas y Roles del Proyecto

A continuación, se presenta la distribución de roles y responsabilidades del equipo de desarrollo, siguiendo la metodología **Scrum**.

| Nombre                 | Correo Institucional        | Rol en el Equipo            | Descripción del Rol |
|------------------------|---------------------------|-----------------------------|---------------------|
| **[Camilo Cordoba Bedoya]**        | [ccordobab@eafit.edu.co]   | **Scrum Master**            | Facilita el proceso ágil, elimina impedimentos y asegura el cumplimiento de Scrum. |
|                        |                           | **Desarrollador Backend**   | Encargado de la lógica del negocio, base de datos y servicios del sistema. |
|                        |                           | **Administrador de Repositorio** | Responsable del control de versiones y buenas prácticas en el código. |
| **[Danna Carolina Mendoza Burgos]**      | [dcmendozab@eafit.edu.co]   | **Arquitecto de Software**  | Diseña la estructura del software y define la arquitectura tecnológica del sistema. |
|                        |                           | **Desarrollador Frontend**  | Diseña y desarrolla la interfaz de usuario del sistema. |
|                        |                           | **QA Tester**               | Asegura la calidad del software mediante pruebas y validaciones. |
| **Product Owner**      | [product.owner@ejemplo.com] | **Product Owner**           | Define y prioriza las características del producto basándose en las necesidades del usuario. |

#### **Explicación de la Distribución**
Dado que el equipo es pequeño (solo dos integrantes), cada persona asume múltiples roles para abarcar todas las responsabilidades necesarias en un proyecto **Scrum**. Se ha agregado un **Product Owner** como una entidad separada para enfocarse en la definición del producto, mientras que el equipo técnico se encarga del desarrollo y la arquitectura del sistema.  

Esta estructura permite que el equipo mantenga un flujo de trabajo organizado y alineado con las metodologías ágiles.


### 1.3 Público Objetivo y Contexto

#### **Público Objetivo**
El sistema está diseñado para facilitar la gestión de conjuntos residenciales y propiedades horizontales. A continuación, se describen los principales actores que interactuarán con la plataforma:

| **Rol**                     | **Descripción** |
|-----------------------------|----------------|
| **Administrador del Conjunto** | Persona encargada de la gestión del conjunto residencial. Se encarga de la administración financiera, gestión de reservas, manejo de quejas y comunicación con los residentes. |
| **Propietarios de Apartamentos** | Dueños de los apartamentos en el conjunto. Pueden acceder al sistema para realizar pagos, hacer reservas, presentar quejas y participar en decisiones comunitarias. |
| **Personal del Conjunto** | Empleados encargados del mantenimiento y seguridad del conjunto, como guardias, personal de aseo, jardineros, entre otros. Utilizan el sistema para recibir notificaciones y reportes de mantenimiento. |
| **Residentes (Inquilinos)** | Personas que viven en el conjunto sin ser propietarios. Pueden interactuar con el sistema para recibir notificaciones, hacer reservas y presentar solicitudes. |


#### **Sistemas de Software y Hardware Interactuantes**
El sistema interactuará con diferentes plataformas y dispositivos para garantizar su funcionamiento óptimo:

##### **Software**
- **Backend:** Desarrollado en **Dart**
- **Frontend:** Aplicación móvil desarrollada con **Flutter**, proporcionando una interfaz moderna y responsiva.
- **Base de Datos:** Uso de **Hive**, una base de datos ligera y rápida para almacenamiento local sin necesidad de un servidor SQL.
- **Sistema de Pagos Electrónicos:** Integración con **PSE** para permitir pagos electrónicos directos desde cuentas bancarias.

##### **Hardware**
- **Dispositivos Móviles:** Smartphones y tablets utilizados por residentes y personal del conjunto.
- **Computadoras de Administración:** Equipos utilizados por el administrador del conjunto.

##### **Diagrama de Contexto**

![Imagen de WhatsApp 2025-02-10 a las 22 11 21_380a0757](https://github.com/user-attachments/assets/0b087d55-b163-487e-a989-50b1b751b424)

### 1.4 Descripción del Proceso de Interacción

El siguiente proceso describe cómo cada tipo de usuario interactúa con el **Sistema de Gestión Residencial**.

---

#### **Administrador del Conjunto**
1. Inicia sesión en la app con sus credenciales.
2. Accede al **panel de administración**.
3. Registra y consulta **mantenimientos programados**.
4. Administra **horarios y registros del personal**.
5. Ingresa **ingresos y gastos** en el sistema financiero.
6. **Genera y envía facturas** a propietarios vía correo electrónico.
7. Consulta y aprueba **solicitudes de reservas de áreas comunes**.
8. Revisa y gestiona **quejas y reclamos** de residentes.
9. Envía **notificaciones y avisos** a la comunidad.
10. Cierra sesión.

---

#### **Propietario del Apartamento**
1. Inicia sesión en la app con sus credenciales.
2. **Visualiza la factura mensual** en su perfil.
3. Descarga o recibe la factura por **correo electrónico**.
4. Realiza **pagos a través de PSE**.
5. Consulta **reportes financieros** del conjunto.
6. **Solicita mantenimiento** para su apartamento.
7. **Reserva áreas comunes** como salones o parques.
8. Presenta **quejas o sugerencias** a la administración.
9. Cierra sesión.

---

#### **Personal del Conjunto**
1. Inicia sesión en la app con sus credenciales.
2. Consulta su **horario de trabajo** y tareas asignadas.
3. **Solicita permisos o reporta incapacidades**.
4. Recibe **notificaciones sobre cambios en turnos o tareas**.
5. **Registra el estado de mantenimiento** de áreas comunes.
6. **Reporta incidentes o problemas** en el conjunto.
7. Cierra sesión.
---

### 1.5 Glosario de términos

Este glosario define los términos clave utilizados en el desarrollo del **Sistema de Gestión Residencial**.

#### A

- **Administrador del Conjunto**: Persona encargada de gestionar el conjunto residencial, incluyendo la administración financiera, gestión de personal, mantenimiento y comunicación con los residentes.
- **Área Común**: Espacios compartidos dentro del conjunto residencial, como salones sociales, gimnasios, parques y piscinas.

#### B

- **Backend**: Parte del sistema que maneja la lógica de negocio, la base de datos y la comunicación con el frontend.

#### C

- **Conjunto Residencial**: Comunidad de viviendas bajo una administración común, que comparte reglas, costos y espacios comunes.
- **Credenciales de Usuario**: Información de autenticación que permite a los usuarios acceder al sistema, generalmente compuesta por un correo electrónico y una contraseña.

#### F

- **Factura Electrónica**: Documento digital que registra una transacción económica, en este caso, el pago de cuotas de mantenimiento por parte de los propietarios.

#### H

- **Hive**: Base de datos NoSQL utilizada en el sistema para almacenar información de manera eficiente y rápida.

#### M

- **Mantenimiento Programado**: Actividad planificada para garantizar el buen estado de las instalaciones y servicios dentro del conjunto residencial.

#### N

- **Notificación**: Mensaje o alerta enviada a los usuarios del sistema para informar sobre eventos importantes, como pagos pendientes o actualizaciones de normativas.

#### P

- **PSE (Pagos Seguros en Línea)**: Plataforma que permite realizar pagos electrónicos de forma segura desde cuentas bancarias.
- **Personal del Conjunto**: Empleados encargados del mantenimiento, seguridad y limpieza del conjunto residencial.
- **Propiedad Horizontal**: Régimen legal bajo el cual se rigen conjuntos residenciales, definiendo derechos y deberes de los propietarios y administradores.
- **Propietario del Apartamento**: Dueño de una vivienda dentro del conjunto residencial, con derecho a participar en la toma de decisiones administrativas.

#### R

- **Reserva de Área Común**: Proceso mediante el cual los residentes pueden agendar el uso de espacios compartidos dentro del conjunto.
- **Residente**: Persona que habita en el conjunto residencial, ya sea propietario o inquilino.

#### S

- **Scrum**: Metodología ágil utilizada en el desarrollo del sistema, basada en ciclos de trabajo iterativos y mejora continua.
- **Sistema de Gestión Residencial**: Plataforma digital diseñada para facilitar la administración de conjuntos residenciales, integrando pagos, reservas, mantenimiento y comunicación.

#### T

- **Turnos de Trabajo**: Horarios asignados al personal del conjunto para realizar sus funciones de mantenimiento, seguridad y limpieza.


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
* está más orientada a la administración eficiente y automatización de tareas específicas (facturación automática, control de mantenimientos y personal), en lugar de enfocarse en la seguridad y el acceso físico de las comunidades.


![image](https://github.com/user-attachments/assets/c9983ce8-f68c-4f9e-8193-909380a7a449)
![image](https://github.com/user-attachments/assets/3925a3ee-86f7-4ab0-ba2d-ff9f82ebc9e2)


_Tu Condominio_
URL: https://consultatucondominio.com/
* Esta aplicacion web se enfoca principalmente en la gestión financiera, permitiendo llevar el control de ingresos y gastos del conjunto, pero carece de un enfoque fuerte en la gestión del personal y mantenimiento. Nuestra aplicación automatizará la gestión del personal (horarios, permisos, incapacidades) y tendrá un seguimiento detallado del mantenimiento, algo con que Tu Condominio no cuenta.

![image](https://github.com/user-attachments/assets/c838009f-7670-4895-8f47-271686378151)


_PROPERIX_
URL: https://www.properix.com/
* Esta alternativa ofrece una solución integral para propiedades horizontales, pero su aplicación móvil está menos optimizada y muchas de sus funciones  funciones solo están disponibles en la versión web, nuestra aplicación tendrá una experiencia móvil mucho más optimizada usando Flutter, permitiendo a los administradores y propietarios acceder a todas las funciones desde sus teléfonos de manera fluida. Ademas nuestra solucion cuenta con funcionalidades dirigidas a la gestion del personal con las que properix carece.

![image](https://github.com/user-attachments/assets/e63eca48-80ac-44bd-973b-73652783a01c)



## Sección 3. User story mapping y Backlog del producto

## Story mapping
<img width="703" alt="image" src="https://github.com/user-attachments/assets/dc6e06be-c0d4-490a-adb5-add70aba4fce" />




