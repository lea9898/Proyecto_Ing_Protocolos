# Induztek Protocolos

Aplicación móvil para la gestión de protocolos de ingeniería, personal y equipos industriales de Induztek Ingeniería SpA. Proyecto académico desarrollado con una arquitectura de microservicios REST.

## 1. Integrantes

| Leandro Lobos| Usuario de GitHub |


## 2. Funcionalidades

- Registro e inicio de sesión de usuarios.
- Gestión de usuarios, roles y datos personales.
- Edición de perfil, cambio de contraseña y carga de fotografía.
- Panel administrativo y panel de usuario con consulta en modo lectura.
- Registro y búsqueda de protocolos de inspección y resistencia de aislación.
- Cálculo del índice de polarización y clasificación del resultado de la prueba.
- Validación de los datos ingresados en los formularios.
- Registro y consulta de equipos.
- Persistencia de información mediante MySQL y comunicación con APIs REST.
- Pruebas unitarias en la aplicación móvil y los microservicios.

Los roles iniciales del backend son Administrador, Supervisor y Usuario. Los permisos de interfaz no sustituyen la autorización del servidor.

## 3. Tecnologías utilizadas

| Componente | Tecnología |
| Aplicación móvil | Kotlin, Jetpack Compose, Android Studio |
| Comunicación HTTP | Retrofit, Gson |
| Backend | Java 21, Spring Boot, Maven, Spring Data JPA |
| Comunicación entre servicios | OpenFeign |
| Base de datos | MySQL, Laragon |
| Compilación Android | Gradle Wrapper, SDK 35, Android mínimo API 24 |
| Pruebas | JUnit |
| Control de versiones | Git y GitHub |

## 4. Endpoints propios

Las siguientes rutas corresponden a los controladores REST incluidos en el código fuente. Las URLs usan localhost cuando se consultan desde el computador servidor.

| Microservicio | Puerto | Base URL |
| Roles | 8081 | `http://localhost:8081` |
| Usuarios | 8082 | `http://localhost:8082` |
| Protocolos | 8083 | `http://localhost:8083` |
| Equipos | 8084 | `http://localhost:8084` |

| Servicio | Método | Endpoint | Función |
| Roles | GET | `/api/roles` | Listar roles |
| Roles | GET | `/api/roles/{id}` | Consultar rol |
| Usuarios | GET | `/api/usuarios` | Listar usuarios |
| Usuarios | GET | `/api/usuarios/{id}` | Consultar usuario |
| Usuarios | POST | `/api/usuarios` | Registrar usuario |
| Usuarios | POST | `/api/usuarios/login` | Iniciar sesión |
| Usuarios | PUT | `/api/usuarios/{id}` | Actualizar usuario |
| Usuarios | PUT | `/api/usuarios/{id}/contrasena` | Cambiar contraseña |
| Usuarios | POST | `/api/usuarios/{id}/avatar` | Subir fotografía (multipart/form-data) |
| Usuarios | GET | `/api/usuarios/{id}/avatar` | Obtener fotografía |
| Usuarios | DELETE | `/api/usuarios/{id}` | Eliminar usuario |
| Protocolos | GET | `/api/protocolos` | Listar protocolos |
| Protocolos | POST | `/api/protocolos` | Registrar protocolo |
| Equipos | GET | `/api/equipos` | Listar equipos |
| Equipos | POST | `/api/equipos` | Registrar equipo |

## 5.código fuente


- [Código fuente de la aplicación móvil](./Proyecto_Ing_Protocolos-main/app/src/main/)
- [Microservicio de roles](./MiRegistro_Microservicios/roles-service/)
- [Microservicio de usuarios](./MiRegistro_Microservicios/usuarios-service/)
- [Microservicio de protocolos](./MiRegistro_Microservicios/protocolos-service/)
- [Microservicio de equipos](./MiRegistro_Microservicios/equipos-service/)
- [Script de base de datos](./laragon/crear_bases.sql)

## 6. Instrucciones para ejecutar el proyecto

### Requisitos previos

- JDK 21 y Apache Maven instalados y configurados en PATH.
- Laragon con MySQL.
- Android Studio con Android SDK 35.
- Emulador Android o teléfono físico con Android 7.0 o superior.
- Internet para descargar dependencias en la primera compilación.

Comprobar las instalaciones en una terminal:

powershell
java -version
mvn -version

### Paso 1: Configurar MySQL

1. Abrir Laragon y presionar **Start All**.
2. Abrir un cliente MySQL y ejecutar `laragon/crear_bases.sql`.
3. Verificar que se crearon las bases `miregistro_roles`, `miregistro_usuarios`, `induztek_protocolos` e `induztek_equipos`.

La configuración local predeterminada utiliza localhost, puerto 3306 y usuario root sin contraseña. Si la instalación es diferente, configurar `DB_HOST`, `DB_PORT`, `DB_USER` y `DB_PASSWORD` según corresponda. Hibernate crea o actualiza las tablas al iniciar los servicios.

### Paso 2: Levantar los microservicios

En Windows, desde la raíz del proyecto, ejecutar primero:

```powershell
.\laragon\compilar_microservicios.bat
.\laragon\iniciar_servicios_laragon.bat
```

Alternativamente, abrir cuatro terminales independientes desde la raíz y ejecutar un bloque en cada una:

```powershell
cd MiRegistro_Microservicios/roles-service
mvn spring-boot:run
```

```powershell
cd MiRegistro_Microservicios/usuarios-service
mvn spring-boot:run
```

```powershell
cd MiRegistro_Microservicios/protocolos-service
mvn spring-boot:run
```

```powershell
cd MiRegistro_Microservicios/equipos-service
mvn spring-boot:run
```

Iniciar roles antes de usuarios y mantener las cuatro terminales abiertas. Comprobar las rutas GET indicadas en la sección de endpoints.

### Paso 3: Ejecutar la aplicación móvil

1. Abrir Android Studio y seleccionar **Open**.
2. Seleccionar `Proyecto_Ing_Protocolos-main`.
3. Sincronizar Gradle y seleccionar un emulador o dispositivo.
4. Presionar **Run**.

El emulador utiliza `10.0.2.2` para acceder al computador local. Para un teléfono físico u otro computador, conectar ambos equipos a la misma red, obtener la IPv4 del servidor con `ipconfig` y permitir los puertos 8081–8084 en el firewall. Configurar `servidorHost` en `gradle.properties` con la IP real del servidor y recompilar. Por ejemplo:

```properties
servidorHost=192.168.1.10
```

La IP anterior es solo un ejemplo. La configuración es utilizada por `RetrofitClient.kt` mediante `BuildConfig.SERVIDOR_HOST`.

## 7. APK firmado y archivo JKS

- **Keystore existente:** `Proyecto_Ing_Protocolos-main/firma/induztek.jks`.
- **Alias:** `induztek`.
- **APK release esperado:** `Proyecto_Ing_Protocolos-main/app/build/outputs/apk/release/app-release.apk`.
- **Estado:** pendiente de generar y verificar el APK release firmado. El ZIP contiene un APK debug, pero no un APK release firmado con la llave Induztek.

### Generar el APK firmado

1. En Android Studio, seleccionar **Build > Generate Signed Bundle / APK**.
2. Seleccionar **APK**.
3. Elegir el archivo `firma/induztek.jks` y el alias `induztek`.
4. Ingresar las contraseñas del almacén y de la clave.
5. Seleccionar la variante `release` y generar el APK.


```powershell
.\gradlew.bat assembleRelease
```

## 8. Pruebas unitarias

Desde `MiRegistro_Microservicios`:

```powershell
mvn test
```

Desde `Proyecto_Ing_Protocolos-main`:

```powershell
.\gradlew.bat testDebugUnitTest
```

El código incluye pruebas de validación de protocolos y equipos en el backend, y pruebas de repositorios, validaciones y ViewModels en Android. Los resultados deben comprobarse ejecutando los comandos.


