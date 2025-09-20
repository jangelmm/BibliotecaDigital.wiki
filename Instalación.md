# 4.2 Guía de Instalación

Esta guía te mostrará cómo ejecutar la aplicación **BibliotecaDigital**. El proceso se basa en construir el proyecto desde el código fuente para generar un archivo ejecutable (`.jar`).

---

## Antes de Comenzar

Asegúrate de haber completado todos los [[Requisitos Previos](https://claude.ai/chat/4.1-Requisitos-Previos.md)](4.1-Requisitos-Previos.md):
- ✅ Java 23 instalado
- ✅ MySQL 8.0+ ejecutándose
- ✅ Credenciales de MySQL disponibles

---

## Paso 1: Configurar la Base de Datos

### Crear la Base de Datos

Primero, necesitas crear la base de datos que usará la aplicación:

1. **Conectarte a MySQL:**
   ```bash
   mysql -u root -p
   ```
   
2. **Crear la base de datos:**
   ```sql
   CREATE DATABASE biblioteca_db;
   EXIT;
   ```

### Configurar la Conexión

Antes de construir el proyecto, es **crucial** que la aplicación sepa cómo conectarse a tu base de datos MySQL.

1. **Abre el proyecto en NetBeans.**

2. **Navega al archivo:** `src/main/resources/META-INF/persistence.xml`

3. **Modifica las siguientes líneas** con tus credenciales de MySQL:
   ```xml
   <property name="jakarta.persistence.jdbc.user" value="root"/>
   <property name="jakarta.persistence.jdbc.password" value="tu_contraseña_mysql"/>
   ```

4. **Si tu configuración de MySQL es diferente**, también puedes ajustar:
   ```xml
   <!-- Si usas un puerto diferente al 3306 -->
   <property name="jakarta.persistence.jdbc.url" 
             value="jdbc:mysql://localhost:PUERTO/biblioteca_db?serverTimezone=UTC"/>
   
   <!-- Si usas un usuario diferente a 'root' -->
   <property name="jakarta.persistence.jdbc.user" value="tu_usuario_mysql"/>
   ```

5. **Guarda el archivo.**

**Nota importante**: Si no realizas este paso, la aplicación no podrá conectarse a la base de datos y fallará al iniciar.

---

## 🔨 Paso 2: Construir el Archivo Ejecutable (`.jar`)

Ahora que la configuración es correcta, vamos a compilar el código y empaquetarlo en un archivo `.jar` ejecutable.

### Desde NetBeans:

1. **En NetBeans**, haz clic derecho sobre el proyecto `BibliotecaDigital` en el panel de la izquierda.

2. **Selecciona la opción** `Clean and Build`.

3. **NetBeans compilará** el proyecto y ejecutará las pruebas. Si todo va bien, verás un mensaje de `BUILD SUCCESS` en la consola.

### Desde la Terminal (Alternativa):

Si prefieres usar la terminal:
```bash
cd ruta/a/tu/proyecto/BibliotecaDigital
mvn clean package
```

### Resultado:

Este proceso creará una carpeta llamada `target` dentro de tu directorio de proyecto. Dentro de `target`, encontrarás el archivo ejecutable: `BibliotecaDigital-1.0-SNAPSHOT.jar`.

---

## Paso 3: Ejecutar la Aplicación

¡Ya casi terminamos! Para iniciar el programa:

### Método 1: Desde la Terminal

1. **Abre una terminal** o símbolo del sistema (CMD).

2. **Navega hasta la carpeta `target`:**
   ```bash
   cd ruta/a/tu/proyecto/BibliotecaDigital/target
   ```

3. **Ejecuta el comando:**
   ```bash
   java -jar BibliotecaDigital-1.0-SNAPSHOT.jar
   ```

### Método 2: Doble clic (Alternativa)

En algunos sistemas, puedes hacer **doble clic** directamente sobre el archivo `.jar` para ejecutarlo.

---

## Verificación de la Instalación

Si todo está configurado correctamente:

1. **La interfaz gráfica** de BibliotecaDigital debería aparecer en tu pantalla
2. **No deberías ver errores** de conexión a base de datos en la consola
3. **Deberías poder navegar** por los menús de la aplicación

### Primera Ejecución:

La primera vez que ejecutes la aplicación:
- **Hibernate creará automáticamente** las tablas necesarias en la base de datos `biblioteca_db`
- **Puede tardar unos segundos** más en cargar mientras se inicializa la base de datos
- **En la consola verás las consultas SQL** (si `hibernate.show_sql=true`)

---

## Estructura Final

Después de la instalación exitosa tendrás:
```
BibliotecaDigital/
├── src/                     # Código fuente
├── target/
│   └── BibliotecaDigital-1.0-SNAPSHOT.jar  # ← Archivo ejecutable
├── pom.xml                  # Configuración Maven
└── ...
```

---

Ahora tienes **BibliotecaDigital** funcionando en tu sistema. Puedes continuar con [4.3 Guía de Uso|Guía de Uso]