Sora – Sistema de Gestión para Talleres de Confección

Sora es una API REST desarrollada para gestionar procesos relacionados con talleres de confección. Permite administrar talleres, telas, diseños, prendas, solicitudes de cotización y cotizaciones, centralizando la información y facilitando la comunicación entre los usuarios y los talleres.

Tecnologías utilizadas

Lenguaje: C#

Framework: ASP.NET Core 10

Base de datos: PostgreSQL

ORM: Entity Framework Core

Mediador: MediatR

Autenticación: JWT (JSON Web Token)

Documentación: Swagger / OpenAPI

Contenedores: Docker

Arquitectura

El proyecto utiliza una arquitectura organizada en capas para separar responsabilidades y facilitar el mantenimiento del código.

Sora-AppProject: capa de presentación, contiene los controladores y la configuración de la API.

Sora-AppProject.Application: contiene los casos de uso, comandos, consultas y DTO (Data Transfer Object).

Sora-AppProject.Domain: contiene los modelos, contratos de repositorios y reglas del dominio.

Sora-AppProject.Infrastructure: implementa los repositorios, acceso a datos y servicios externos.

Funcionalidades principales

Gestión de usuarios y autenticación.

Administración de talleres de confección.

Registro y gestión de telas.

Relación entre talleres y telas.

Gestión de diseños y materiales asociados.

Administración de prendas base.

Registro de solicitudes de cotización.

Gestión de tallas y cantidades solicitadas.

Creación, actualización, aceptación y rechazo de cotizaciones.

Seguridad

Autenticación mediante JWT.

Protección de endpoints según la configuración de autorización.

Gestión de contraseñas mediante BCrypt.

Instalación y ejecución

Requisitos previos

.NET SDK 10.

PostgreSQL.

Git.

Visual Studio o Visual Studio Code.

1. Clonar el repositorio

git clone https://github.com/Yoselinh/Sora-app-project.git
cd Sora-app-project

2. Configurar la base de datos

El proyecto incluye un archivo appsettings.example.json como referencia.

Configura tu cadena de conexión a PostgreSQL y los parámetros JWT en tu archivo de configuración local. No publiques contraseñas, claves secretas ni tokens en GitHub.

3. Restaurar dependencias

dotnet restore

4. Ejecutar el proyecto

dotnet run --project Sora-AppProject

5. Explorar la documentación

Una vez iniciada la API, puedes acceder a Swagger desde la dirección local que indique la consola de ejecución, agregando /swagger.

Mi participación

Durante el desarrollo del proyecto participé en la implementación del módulo de gestión de talleres y su relación con las telas.

Entre las tareas realizadas se encuentran:

Implementación de DTO para talleres y talleres-telas.

Desarrollo de interfaces e implementaciones de repositorios.

Integración del patrón Unit of Work.

Registro de dependencias mediante inyección de dependencias.

Implementación de operaciones para gestionar talleres y sus telas.
