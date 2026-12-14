<p align="center">
  <img src="src/main/resources/static/assets/logoPetLink.jpg" alt="Logo de PetLink" width="96">
</p>

<h1 align="center">PetLink</h1>

<p align="center">
  Plataforma web de adopción de mascotas que conecta protectoras con personas que quieren adoptar.
</p>

<p align="center">
  <img alt="Java 25" src="https://img.shields.io/badge/Java-25-ED8B00?logo=openjdk&logoColor=white">
  <img alt="Spring Boot 3.5.8" src="https://img.shields.io/badge/Spring%20Boot-3.5.8-6DB33F?logo=springboot&logoColor=white">
  <img alt="Thymeleaf" src="https://img.shields.io/badge/Thymeleaf-plantillas-005F0F?logo=thymeleaf&logoColor=white">
  <img alt="Tailwind CSS 3.4" src="https://img.shields.io/badge/Tailwind%20CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-base%20de%20datos-4479A1?logo=mysql&logoColor=white">
  <img alt="MinIO" src="https://img.shields.io/badge/MinIO-im%C3%A1genes-C72E49?logo=minio&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-Dockerfile-2496ED?logo=docker&logoColor=white">
  <img alt="Jenkins" src="https://img.shields.io/badge/CI%2FCD-Jenkins-D24939?logo=jenkins&logoColor=white">
</p>

---

PetLink es un Trabajo de Fin de Grado. Las **protectoras** publican a sus animales con fotos, las **personas** los buscan con filtros y los adoptan desde la ficha, y un **administrador** aprueba a las protectoras y supervisa la plataforma. La aplicación es un monolito Spring Boot que genera el HTML en el servidor con Thymeleaf y Tailwind CSS.

## Capturas

Las capturas son de una instancia de demostración con datos ficticios (ver [Cómo se hicieron las capturas](#cómo-se-hicieron-las-capturas)).

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/capturas/01-portada.webp" alt="Portada con las mascotas agrupadas por especie" width="480"><br>
      <sub><b>Portada.</b> Mascotas disponibles agrupadas por especie, con filtros a la derecha.</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/capturas/02-filtros.webp" alt="Filtro por raza aplicado" width="480"><br>
      <sub><b>Filtros.</b> Nombre, raza y edad máxima; el contador indica cuántas coinciden.</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/capturas/03-ficha.webp" alt="Ficha de una mascota con carrusel de fotos" width="480"><br>
      <sub><b>Ficha de la mascota.</b> Carrusel de fotos, datos, descripción y contacto de la protectora.</sub>
    </td>
    <td align="center">
      <img src="docs/capturas/04-adopcion.webp" alt="Ventana de confirmación de adopción" width="480"><br>
      <sub><b>Adopción.</b> Ventana de confirmación antes de adoptar.</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/capturas/05-mis-adopciones.webp" alt="Listado Mis adopciones" width="480"><br>
      <sub><b>Mis adopciones.</b> Las mascotas que ha adoptado la persona conectada.</sub>
    </td>
    <td align="center">
      <img src="docs/capturas/09-protectoras.webp" alt="Directorio de protectoras" width="480"><br>
      <sub><b>Protectoras.</b> Directorio con buscador y botón para contactar.</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="docs/capturas/06-protectora-panel.webp" alt="Panel de la protectora" width="480"><br>
      <sub><b>Panel de la protectora.</b> Sus mascotas, su estado y la fecha de adopción.</sub>
    </td>
    <td align="center">
      <img src="docs/capturas/08-admin-pendientes.webp" alt="Protectoras pendientes de aprobación" width="480"><br>
      <sub><b>Administración.</b> Aprobar o rechazar protectoras nuevas.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="docs/capturas/07-admin-dashboard.webp" alt="Panel de administración con estadísticas" width="720"><br>
      <sub><b>Panel de administración.</b> Totales de usuarios, protectoras, mascotas y adopciones, y últimos registros.</sub>
    </td>
  </tr>
</table>

### Versión móvil

La interfaz es responsive: el menú se pliega y las tarjetas se adaptan al ancho.

<p align="center">
  <img src="docs/capturas/10-movil-portada.webp" alt="Portada en móvil" width="260">
  &nbsp;&nbsp;&nbsp;
  <img src="docs/capturas/11-movil-ficha.webp" alt="Ficha de mascota en móvil" width="260">
</p>

## Funciones

### Cualquier visitante
- Ver las mascotas agrupadas por especie y filtrarlas por nombre, raza y edad máxima.
- Abrir la ficha de una mascota: carrusel de fotos, edad, peso, descripción y datos de la protectora.
- Consultar el directorio de protectoras y buscar por nombre, ciudad, email o dirección.
- Enviar un mensaje desde el formulario de contacto: llega a la protectora elegida o, si no se elige ninguna, a los administradores.
- Registrarse como **usuario** o como **protectora**.

### Usuario
- Adoptar una mascota disponible desde su ficha, con confirmación previa. La adopción es inmediata: la mascota queda marcada como adoptada y asociada a la persona.
- Ver sus adopciones en «Mis adopciones».
- Editar su perfil y cambiar la contraseña.

### Protectora
- Su cuenta queda **pendiente** hasta que un administrador la apruebe; mientras tanto no puede iniciar sesión.
- Registrar mascotas con una o varias fotos, editarlas (añadir o quitar fotos) y eliminarlas.
- No puede eliminar mascotas que ya han sido adoptadas.
- Ver el estado de cada mascota y la fecha de adopción.
- Editar el perfil de la protectora.

### Administrador
- Panel con totales y últimos registros.
- Aprobar o rechazar protectoras pendientes.
- Listar, editar y eliminar usuarios y protectoras.
- Buscar y eliminar mascotas.
- Los administradores no pueden adoptar.

### Seguridad
- Contraseñas con BCrypt. Se exige mínimo 8 caracteres con mayúscula, minúscula, número y símbolo.
- Bloqueo de 15 minutos tras 5 intentos de login fallidos desde la misma IP.
- Protección CSRF y cabeceras de seguridad (CSP, HSTS, X-Frame-Options).
- Las fotos se validan por extensión (`.jpg`, `.jpeg`, `.png`, `.webp`), tipo de contenido y cabecera real del fichero; máximo 10 MB.
- Los teléfonos se validan con libphonenumber (`+prefijo número`).

## Cómo funciona

```mermaid
flowchart TD
    N["Navegador"] -->|"HTML, formularios y sesión HTTP"| A
    subgraph A["PetLink · Spring Boot"]
        direction TB
        C["Controladores MVC<br/>+ plantillas Thymeleaf"] --> S["Servicios"]
        S --> R["Repositorios<br/>Spring Data JPA"]
    end
    R --> DB[("MySQL<br/>usuarios, protectoras,<br/>mascotas, adopciones")]
    S -->|"sube y borra fotos"| M[("MinIO<br/>bucket público")]
    N -.->|"descarga las fotos por su URL pública"| M
    S -->|"SMTP"| E["Servidor de correo"]
```

Ciclo de vida de una mascota:

```mermaid
flowchart LR
    P["Protectora se registra"] --> Q["Pendiente"]
    Q -->|"el administrador aprueba"| O["Protectora activa"]
    O -->|"publica la mascota<br/>con fotos"| D["Disponible"]
    D -->|"un usuario adopta"| A["Adoptada"]
```

## Tecnologías

| Capa | Tecnología |
| --- | --- |
| Backend | Java 25, Spring Boot 3.5.8 (Web, Data JPA, Security, Validation, Mail), Lombok, libphonenumber |
| Base de datos | MySQL en ejecución normal; H2 en memoria para los tests |
| Frontend | Thymeleaf, Tailwind CSS 3.4, JavaScript sin framework |
| Imágenes | MinIO (cliente `io.minio:minio`) |
| Build | Maven (wrapper incluido); el plugin `frontend-maven-plugin` instala Node y compila Tailwind |
| CI/CD | Jenkinsfile: compila, construye la imagen Docker, la publica en GHCR y la despliega |

## Instalación y ejecución

### Requisitos
- **JDK 25** o superior.
- **MySQL** con una base de datos vacía (probado con MySQL 8.4). Hibernate crea las tablas al arrancar (`ddl-auto=update`).
- Un servidor **MinIO** (o compatible con S3) con un **bucket de lectura pública**: la aplicación no lo crea, y las fotos se descargan directamente desde el navegador.
- Un servidor **SMTP** para el formulario de contacto. Para probar sin enviar correos reales sirve un servidor de pruebas como [Mailpit](https://mailpit.axllent.org/).

No hace falta instalar Maven ni Node: el wrapper `./mvnw` descarga Maven y el plugin descarga Node y compila el CSS.

### 1. Clonar
```bash
git clone https://github.com/JorgeLopezValle/petlink.git
cd petlink
```

### 2. Variables de entorno
La aplicación lee su configuración del entorno (`application.properties` usa `${VARIABLE}`). Copia el ejemplo y rellénalo:

```bash
cp .env.example .env
```

| Variable | Qué es | Ejemplo |
| --- | --- | --- |
| `DB_URL` | URL JDBC de MySQL | `jdbc:mysql://localhost:3306/petlink` |
| `DB_USERNAME` / `DB_PASSWORD` | Credenciales de la base de datos | _las tuyas_ |
| `SESSION_TIMEOUT` | Duración de la sesión | `30m` |
| `MINIO_ENDPOINT` | URL de la API de MinIO que usa el servidor | `http://localhost:9000` |
| `MINIO_PUBLIC_URL` | URL base desde la que el navegador descarga las fotos. Las URLs guardadas son `<MINIO_PUBLIC_URL>/<bucket>/<ruta>` | `https://fotos.ejemplo.com` |
| `MINIO_ACCESS_KEY` / `MINIO_SECRET_KEY` | Credenciales de MinIO | _las tuyas_ |
| `MINIO_BUCKET` | Nombre del bucket | `petlink` |
| `MAIL_HOST` / `MAIL_PORT` | Servidor SMTP | `smtp.ejemplo.com` / `587` |
| `MAIL_USERNAME` / `MAIL_PASSWORD` | Credenciales SMTP (se usa autenticación y STARTTLS si el servidor lo ofrece) | _las tuyas_ |

> Nunca subas tu `.env` al repositorio.

> **Fotos y CSP.** La política de seguridad de `SecurityConfig` solo permite cargar imágenes del propio origen y del dominio de producción (`img-src`). En local, sirve MinIO bajo el mismo origen que la aplicación (por ejemplo, con un proxy inverso que reenvíe `/<bucket>/` a MinIO) o añade tu URL pública a `img-src`; si no, el navegador bloqueará las fotos.

### 3. Ejecutar

**Con Maven** (Spring Boot no lee `.env` por sí solo, hay que exportarlo antes):
```bash
# Linux / macOS
set -a; source .env; set +a
./mvnw spring-boot:run

# Windows: define las variables en el entorno y ejecuta
mvnw.cmd spring-boot:run
```

**Con Visual Studio Code:** abre el proyecto, ve a «Ejecutar y depurar», elige «Spring Boot App» (usa `.env` mediante `envFile`) y pulsa play.

**Con Docker:** el `Dockerfile` empaqueta el JAR ya compilado.
```bash
./mvnw -DskipTests package
docker build -t petlink .
docker run -d --name petlink -p 8080:8080 --env-file .env petlink
```

Abre **http://localhost:8080**.

### 4. Crear el primer administrador
No hay pantalla para crear administradores. Regístrate como usuario desde la web y cambia su rol en la base de datos (el rol se guarda como número; `0` es `ADMIN`):

```sql
UPDATE usuario SET rol = 0 WHERE email = 'tu@correo.com';
```

Después, inicia sesión con esa cuenta: verás el panel de administración y podrás aprobar protectoras.

### Tests
```bash
./mvnw test
```
Los tests usan el perfil `test` con H2 en memoria y no necesitan MySQL ni MinIO.

## Despliegue continuo

El `Jenkinsfile` ejecuta estas etapas: _checkout_, `mvn clean package` (con tests), construcción de la imagen Docker, publicación en GitHub Container Registry y despliegue del contenedor con las variables de entorno tomadas de las credenciales de Jenkins.

## Estructura del proyecto

```
petlink/
├── src/
│   ├── main/
│   │   ├── java/com/petlink/adopcion_mascotas/
│   │   │   ├── config/              # Seguridad, MinIO y manejo de excepciones
│   │   │   ├── controller/          # Controladores MVC
│   │   │   ├── dto/                 # Objetos de transferencia y validaciones
│   │   │   ├── enums/               # Rol y Ciudad
│   │   │   ├── helper/              # Prefijos telefónicos
│   │   │   ├── model/               # Entidades JPA
│   │   │   ├── repository/          # Repositorios Spring Data
│   │   │   ├── service/             # Lógica de negocio, MinIO y correo
│   │   │   └── util/                # Validador de imágenes y utilidades
│   │   └── resources/
│   │       ├── static/              # assets, css (Tailwind) y js
│   │       ├── templates/           # Plantillas Thymeleaf (_t, auth, home, mascota, protectora…)
│   │       └── application.properties
│   └── test/                        # Tests (H2 en memoria)
├── docs/capturas/                   # Capturas del README
├── .env.example                     # Variables de entorno de ejemplo
├── Dockerfile
├── Jenkinsfile                      # Pipeline CI/CD
├── package.json                     # Tailwind
├── pom.xml
├── tailwind.config.js
└── mvnw / mvnw.cmd                  # Maven Wrapper
```

## Cómo se hicieron las capturas

Se levantó una instancia temporal con MySQL, MinIO y un servidor de correo de pruebas, y se cargaron datos ficticios (protectoras, usuarios y mascotas) usando la propia web. No hay datos reales ni correos enviados. Las fotos de las mascotas son de [Wikimedia Commons](https://commons.wikimedia.org/):

<details>
<summary>Créditos de las fotos</summary>

| Mascota | Autoría | Licencia |
| --- | --- | --- |
| Rocky | MichaelMcPhee, [«Callie the golden retriever puppy»](https://commons.wikimedia.org/wiki/File:Callie_the_golden_retriever_puppy.jpg) | CC BY 3.0 |
| Luna | Johannnes89, [«Golden Retriever 2019»](https://commons.wikimedia.org/wiki/File:Golden_Retriever_2019.jpg) | CC BY-SA 4.0 |
| Toby | Slyronit, [«A Beagle resting on the sofa»](https://commons.wikimedia.org/wiki/File:A_Beagle_resting_on_the_sofa.jpg) y [«A Beagle sleeping on the beach»](https://commons.wikimedia.org/wiki/File:A_Beagle_sleeping_on_the_beach.jpg) | CC BY-SA 4.0 |
| Nala | Horacio Cambeiro, [«Argentine border collie»](https://commons.wikimedia.org/wiki/File:Argentine_border_collie.jpg) | CC BY-SA 4.0 |
| Max | Rebeccakhawk, [«Border Collie at beach»](https://commons.wikimedia.org/wiki/File:Border_Collie_at_beach.jpg) | CC BY-SA 4.0 |
| Mishi | George Chernilevsky, [«Brown tabby cat 2021 G1»](https://commons.wikimedia.org/wiki/File:Brown_tabby_cat_2021_G1.jpg) | CC BY-SA 4.0 |
| Tigre | Kızıl, [«Blue and white tabby cat»](https://commons.wikimedia.org/wiki/File:Blue_and_white_tabby_cat%E2%80%93IMG_6442_02.jpg) | CC BY-SA 4.0 |
| Cleo | Alvesgaspar, [«Cat March 2010-1»](https://commons.wikimedia.org/wiki/File:Cat_March_2010-1.jpg) | CC BY-SA 3.0 |
| Misu | BhaalPriestess, [«Siamese Mix Cat»](https://commons.wikimedia.org/wiki/File:Siamese_Mix_Cat.jpg) | CC BY 4.0 |
| Copito | Paul Korecky, [archivo en Commons](https://commons.wikimedia.org/wiki/File:2018-06-09_AT_Wien_13_Hietzing,_Tiergarten_Sch%C3%B6nbrunn,_Oryctolagus_cuniculus_f._domesticus_(48883665443).jpg) | CC BY-SA 2.0 |
| Canela | Paul Korecky, [archivo en Commons](https://commons.wikimedia.org/wiki/File:2018-05-10_AT_Wien_13_Hietzing,_Tiergarten_Sch%C3%B6nbrunn,_Oryctolagus_cuniculus_f._domesticus_(33820387888).jpg) | CC BY-SA 2.0 |
| Oreo | Paul Korecky, [archivo en Commons](https://commons.wikimedia.org/wiki/File:2018-06-09_AT_Wien_13_Hietzing,_Tiergarten_Sch%C3%B6nbrunn,_Oryctolagus_cuniculus_f._domesticus_(48942978561).jpg) | CC BY-SA 2.0 |

</details>

## Contribuir

1. Crea una rama: `git checkout -b feature/nombre-feature`
2. Haz tus cambios y commitea con [Conventional Commits](https://www.conventionalcommits.org/es/): `feat:`, `fix:`, `docs:`, `style:`, `refactor:`, `test:`, `chore:`.
3. Sube la rama (`git push origin feature/nombre-feature`) y abre un Pull Request en GitHub.

## Documentación adicional

- [Memoria del proyecto](https://drive.google.com/file/d/10s4MJWA2Vpw7svJ2eHdFCjun46jpxbI4/view?usp=sharing)
- [Manual de usuario](https://drive.google.com/file/d/1P22mDGx9_7WbYhU7dmFIT2vBQcLGJX4g/view?usp=sharing)
- [Presentación](https://drive.google.com/file/d/1EbO-Lzb2ZEurcQSfaip7C6-kvihieI-d/view?usp=sharing)

## Licencia

Este proyecto es parte de un Trabajo de Fin de Grado (TFG).

---

**Proyecto TFG hecho en conjunto por Jorge López del Valle, Rubén Rodríguez Orallo e Iker Ibarra Martín para ayudar a las mascotas a encontrar un hogar.**
