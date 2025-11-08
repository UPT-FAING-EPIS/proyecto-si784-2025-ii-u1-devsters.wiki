<img width="500" height="500" alt="logo devsters" src="https://github.com/user-attachments/assets/fc99b378-e69d-484f-9f07-2ae15e5c59ba" />
		Logo de mi Cliente

![C:\Users\EPIS\Documents\upt.png](Aspose.Words.abdfba41-f1a8-40f3-8009-9a95a4e01bc2.001.png)

**UNIVERSIDAD PRIVADA DE TACNA**

**FACULTAD DE INGENIERIA**


**Escuela Profesional de Ingeniería de Sistemas**


` `**Proyecto *{Nombre de Proyecto}***

Curso: *CALIDAD Y PRUEBAS DE SOFTWARE*


Docente: *MAG. PATRICK CUADROS QUIROGA*


Integrantes:
	
***VICTOR WILLIAMS CRUZ MAMANI	(2022073903)***

***JOAN CRISTIAN MEDINA QUISPE	(código universitario)***

***DIEGO FERNANDO CASTILLO MAMANI (código universitario)***



**Tacna – Perú**

***{2025}***

**

|CONTROL DE VERSIONES||||||
| :-: | :- | :- | :- | :- | :- |
|Versión|Hecha por|Revisada por|Aprobada por|Fecha|Motivo|
|1\.0|VCM|JMQ|PCQ|22/08/2025|Versión Original|












**Sistema *{Nombre del Sistema}***

**Documento de Visión**

**Versión *{1.0}***
**\


|CONTROL DE VERSIONES||||||
| :-: | :- | :- | :- | :- | :- |
|Versión|Hecha por|Revisada por|Aprobada por|Fecha|Motivo|
|1\.0|MPV|ELV|ARV|22/08/2025|Versión Original|

# Wiki del Proyecto Voluntariado UPT

## Documentación y Guías

### Guía de Instalación Rápida
1. Clonar el repositorio:
   ```bash
   git clone https://github.com/UPT-FAING-EPIS/proyecto-si784-2025-ii-u1-devsters.git
   ```
2. Configurar base de datos:
   - Importar `bd_voluntariado.sql`
   - Configurar `context.xml` con credenciales

3. Desplegar en Tomcat:
   - Copiar .war a webapps/
   - Iniciar servidor

### Estructura del Proyecto
```
proyecto/
├── src/
│   ├── conexion/
│   ├── entidad/
│   ├── negocio/
│   └── servlet/
├── web/
│   ├── administrador/
│   ├── coordinador/
│   └── estudiantes/
└── terraform/
    ├── main.tf
    └── variables.tf
```

### Guías por Rol
- **Estudiantes**: Registro, inscripción y certificados
- **Coordinadores**: Gestión de campañas y asistencia
- **Administradores**: Configuración y reportes

## Contribución
1. Fork del repositorio
2. Crear branch feature/nombre-funcion
3. Commit con mensaje descriptivo
4. Push y Pull Request

## Stack Tecnológico
- Frontend: JSP + Bootstrap 5
- Backend: Java Servlets + MySQL
- Infraestructura: Azure (F1) + Elastika
- CI/CD: GitHub Actions

# RoadMap de Versiones

## Versión 1.0 (MVP - Completada)
- Autenticación básica de usuarios
- CRUD de campañas de voluntariado
- Registro de inscripciones
- Control de asistencia manual
- Certificados básicos en PDF

## Versión 2.0 (Actual)
- Integración con Azure App Service F1
- Base de datos en Elastika (MariaDB)
- Control de asistencia por QR
- Reportes estadísticos
- Gestión de cupos y listas de espera
- Implementación de Terraform para infraestructura

## Versión 3.0 (En Planes)


