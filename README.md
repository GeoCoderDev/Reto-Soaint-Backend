# Guía de Uso del Framework Karate DSL

Proyecto: QA Automation Junior con Karate DSL – Juan Chavez (Karate)

Este proyecto implementa pruebas automatizadas con Karate DSL para validar el funcionamiento correcto de la API de administración de usuarios del sistema ServeRest. 
Se ha empleado una estrategia de reutilización de funciones para optimizar tiempos y aumentar la eficiencia de las pruebas, evitando la creación manual de usuarios en cada caso de prueba. 
Esto facilita la ejecución de los tests de GET, PUT y DELETE sin requerir la gestión manual del ID de usuarios, debido a que el POST de creación se reutiliza de forma automática.

## 📁 Estructura del Proyecto
```
features/
├── POST-usuario.feature                # Genera un usuario con email aleatorio y retorna su ID
├── usuarios-post-invalid.feature       # Caso negativo: intento de registro con email duplicado
├── buscarUsuarioPorId.feature          # Invoca crearUsuarioValido, obtiene el ID y ejecuta GET /usuarios/{id}
├── usuarios-put.feature                # Invoca crearUsuarioValido, obtiene el ID y ejecuta PUT /usuarios/{id}
├── usuarios-delete.feature             # Invoca crearUsuarioValido, obtiene el ID y ejecuta DELETE /usuarios/{id}
├── usuarios-get-list.feature           # Obtiene todos los usuarios (independiente de crearUsuarioValido)
└── UsersRunner.java                    # Clase Runner JUnit para la ejecución de todos los features

karate-config.js                        # Configuración de ambientes y baseUrl
pom.xml                                 # Dependencias y plugin de Karate DSL
```

## ⚙️ Requisitos Previos

- Java 8+ (se utilizó Java 17)
- Maven o Gradle instalado y configurado en $PATH
- IDE (IntelliJ, VS Code, etc.)
- Acceso a la API: https://serverest.dev

La instalación de Karate DSL se realizó siguiendo:
https://github.com/karatelabs/karate/wiki/Get-Started:-Maven-and-Gradle

## 🧪 Ejecuciones

Todas las ejecuciones deben realizarse mediante command prompt

### 1️⃣ Ejecución por Tags
Para ejecutar casos de prueba específicos utilizando tags:
```bash
mvn test -Dkarate.options="--tags @Test"
```

### 2️⃣ Ejecución por Entornos
Para ejecutar pruebas en un ambiente específico como QA:
```bash
mvn test -Dkarate.options="--tags @Test" -Dkarate.env="QA"
```

## 🧪 Ejecución de Pruebas CRUD

Debido a que todos los tests reutilizan POST-usuario.feature, NO es necesario:

- Ejecutar un POST de forma manual
- Introducir un ID en los archivos de GET, PUT o DELETE

Simplemente ejecuta el comando con el tag correspondiente:

### POST-usuarioInvalid
Registro de usuario con escenario negativo (email duplicado)
```bash
mvn test -Dkarate.options="--tags @registrarUsuarioEmailExistente" -Dkarate.env=QA
```

### GET /usuarios/{_id}
Consultar usuario por ID
```bash
mvn test -Dkarate.options="--tags @buscarUsuarioId" -Dkarate.env=QA
```

### PUT /usuarios/{_id}
Modificar usuario
```bash
mvn test -Dkarate.options="--tags @actualizarUsuario" -Dkarate.env=QA
```

### DELETE /usuarios/{_id}
Eliminar usuario
```bash
mvn test -Dkarate.options="--tags @eliminarUsuario" -Dkarate.env=QA
```

### GET /usuarios
Obtener listado completo de usuarios
```bash
mvn test -Dkarate.options="--tags @listarUsuarios" -Dkarate.env=QA
```

## 🌎 Entornos (env)

Para modificar la baseUrl según el ambiente, ajusta karate.env:
```javascript
if (env == 'QA') {
    config.baseUrl = 'https://serverest.dev/'
}
```

Las URLs están configuradas en el archivo karate-config.js.

## 🎯 Prácticas Implementadas

- Generación de emails únicos mediante java.util.UUID para evitar colisiones.
- Uso de call read() para encadenar features y compartir variables entre ellos.
- Cada feature se mantiene enfocado en un único escenario principal.
- Implementación de escenarios positivos y negativos.
- Configuración de ambientes en Karate-config.

## 🛠 Mejoras Futuras

Las validaciones pueden mejorarse mediante la creación de carpetas para:

- **Requests**: Modularización de las peticiones a la API.
- **Schemas y Response**: Validaciones detalladas de las respuestas obtenidas.
- **Más Scenarios**: Ampliar la cobertura de casos de prueba.
- **Reporte de Cucumber**: Obtener resultados más completos y visuales.

## 📊 Visualizar Reportes

Tras ejecutar las pruebas, Karate genera automáticamente los reportes en el directorio target/karate-reports/. Dentro encontrarás:

- **karate-summary.html**: Resumen consolidado de todas las ejecuciones.

Para visualizar los reportes, simplemente abre el archivo karate-summary.html en tu navegador.

## 🙋‍♂️ Autor

Juan Chavez – QA Automation