# 2.1 Configuración del Entorno de Desarrollo

Para poder compilar y modificar el código de **BibliotecaDigital**, es fundamental que prepares tu entorno de desarrollo con las herramientas y versiones correctas.

---

## Requisitos de Software

Antes de empezar, asegúrate de tener instalado el siguiente software:

* **Java Development Kit (JDK) 23**: El proyecto está construido sobre la versión 23 de Java. Es crucial usar esta versión para evitar problemas de compatibilidad.
    * Puedes verificar tu versión actual con el comando `java -version` en tu terminal.


* **Apache NetBeans IDE 19**: Este es el Entorno de Desarrollo Integrado (IDE) recomendado, ya que el proyecto está configurado para trabajar con él.
    * [[Descargar Apache NetBeans 19](https://netbeans.apache.org/front/main/download/nb19/)]

* **Git**: El sistema de control de versiones que usamos para gestionar el código fuente.
    * [[Descargar Git](https://git-scm.com/downloads)]

---

## Pasos para la Configuración

### 1. Clonar el Repositorio

Primero, clona el repositorio desde GitHub a una carpeta en tu computadora. Abre tu terminal o Git Bash y ejecuta el siguiente comando:

```bash
git clone https://github.com/jangelmm/BibliotecaDigital.git
```

Una vez finalizado, navega a la nueva carpeta creada:

```bash
cd BibliotecaDigital
```

### 2. Abrir el Proyecto en NetBeans

1. Abre **Apache NetBeans IDE 19**.
2. Ve al menú `File` > `Open Project...`.
3. Busca y selecciona la carpeta `BibliotecaDigital` que acabas de clonar.
4. NetBeans detectará automáticamente el archivo `pom.xml` y reconocerá el proyecto como un proyecto de **Maven**.

### 3. Configurar la Base de Datos
El proyecto utiliza una base de datos **MySQL**. Sigue estos pasos para configurarla correctamente:

**Paso 1: Crear la base de datos en MySQL**

Antes de ejecutar el proyecto, necesitas crear la base de datos ejecutando el siguiente comando en tu servidor MySQL:

```sql
CREATE DATABASE biblioteca_db;
```

**Paso 2: Configurar la conexión**

Modifica el archivo `src/main/resources/META-INF/persistence.xml` con los datos de tu servidor MySQL:

```xml
<!-- Ejemplo de configuración para MySQL -->
<property name="javax.persistence.jdbc.user" value="tu_usuario"/>
<property name="javax.persistence.jdbc.password" value="tu_contraseña"/>

```

**Notas importantes:**
- Asegúrate de tener MySQL instalado y funcionando en tu sistema
- Reemplaza `tu_usuario` y `tu_contraseña` con tus credenciales de MySQL
- Si tu servidor MySQL usa un puerto diferente al 3306, ajústalo en la URL de conexión

### 4. Construir el Proyecto

Al abrirlo, NetBeans comenzará a descargar las dependencias necesarias que están definidas en el `pom.xml`.

Para asegurarte de que todo está correcto, realiza una construcción limpia del proyecto:

1. En el panel de Proyectos, haz clic derecho sobre el proyecto `BibliotecaDigital`.
2. Selecciona la opción `Clean and Build`.

Espera a que el proceso termine. Si en la consola de salida ves el mensaje `BUILD SUCCESS`. Tu entorno ya está listo.


