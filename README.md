# Lab 05 - AREP
## Aplicación Spring Boot con Docker y Despliegue en EC2

### Descripción
Este laboratorio consiste en crear una aplicación web simple usando Spring Boot, containerizarla con Docker, publicar la imagen en DockerHub y desplegarla en una instancia de AWS EC2.

### Objetivos
- Crear una aplicación Spring Boot con un endpoint `/greeting`
- Containerizar la aplicación usando Docker
- Crear un archivo `docker-compose.yml` para facilitar el despliegue
- Publicar la imagen en DockerHub
- Desplegar la aplicación en una instancia de AWS EC2

### Estructura del Proyecto
```
├── src/
│   └── main/
│       └── java/
│           └── lab_05/
│               └── lab_05/
│                   ├── Lab05Application.java
│                   └── controllers/
│                       └── AppController.java
├── Dockerfile
├── docker-compose.yml
├── pom.xml
└── README.md
```

### Funcionalidad
La aplicación expone un endpoint simple:
- **GET** `/greeting`: Retorna un mensaje de saludo

### Tecnologías Utilizadas
- **Java** con Spring Boot
- **Maven** para gestión de dependencias
- **Docker** para containerización
- **Docker Compose** para orquestación
- **AWS EC2** para despliegue en la nube

### Instrucciones de Ejecución

#### Ejecución Local
```bash
mvn spring-boot:run
```

#### Construcción de la Imagen Docker
```bash
docker build -t lab05-app .
```

#### Ejecución con Docker Compose
```bash
docker-compose up
```

### Despliegue en DockerHub
1. Construir la imagen con tag apropiado
2. Hacer push a DockerHub
3. Verificar que la imagen esté disponible públicamente

### Despliegue en AWS EC2
1. Crear y configurar instancia EC2
2. Instalar Docker en la instancia
3. Descargar y ejecutar la imagen desde DockerHub
4. Configurar los puertos de seguridad necesarios

### Pruebas de Funcionamiento

#### Funcionamiento en EC2

![alt text](img/image.png)

### Autor
Desarrollado como parte del curso AREP (Arquitecturas Empresariales) por Tomas Panqueva