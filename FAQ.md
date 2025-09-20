# 7.1 Guía de Errores y Preguntas Frecuentes

Errores más comunes que puedes encontrar en cada etapa del proceso, desde la configuración inicial hasta el uso diario de la aplicación.

---

## 1. Errores al Clonar y Configurar el Entorno

### **Problema: El comando `git` no se reconoce en la terminal**
- **Causa**: Git no está instalado o no está configurado en el PATH de tu sistema.
- **Solución**: Asegúrate de haber instalado Git correctamente. Durante la instalación, la opción "Add to PATH" debe estar seleccionada. Puedes descargarlo desde la [[sección de configuración del entorno](https://claude.ai/chat/2.1-Configuracion-del-Entorno.md)](2.1-Configuracion-del-Entorno.md).

### **Problema: El proyecto muestra errores al abrirlo en NetBeans (clases en rojo)**
- **Causa**: Las dependencias de Maven no se han descargado.
- **Solución**: Haz clic derecho sobre el proyecto y selecciona **`Clean and Build`**. Asegúrate de tener una conexión a internet activa para que Maven pueda descargar las librerías del archivo `pom.xml`.

---

## 2. Errores de Compilación (`Build`)

### **Problema: El `Build` falla con un error de `source version` o `release version`**
- **Causa**: Tu NetBeans no está configurado para usar **JDK 23**.
- **Solución**:
  1. Haz clic derecho en el proyecto → **`Properties`**
  2. En la pestaña **`Sources`**, verifica que "Source/Binary Format" esté en **`23`**
  3. En la pestaña **`Libraries`**, asegúrate de que la "Java Platform" sea **JDK 23**

### **Problema: La compilación falla y dice que una dependencia no se encuentra (`Could not resolve dependency`)**
- **Causa**: Maven no pudo descargar una librería, posiblemente por un problema de red o un repositorio caído.
- **Solución**:
  1. Verifica tu conexión a internet
  2. Intenta de nuevo con `Clean and Build`
  3. Si el problema persiste, revisa el archivo `pom.xml` para asegurarte de que las dependencias están escritas correctamente

---

## 3. Errores al Iniciar la Aplicación

### **Problema: La aplicación no inicia o se cierra al instante al usar `java -jar`**
- **Causa**: Este es el error más común y tiene varias posibles causas. Revisa esta lista en orden:
- **Solución**:
  1. **Servidor MySQL apagado**: Asegúrate de que tu servidor de base de datos MySQL esté **encendido y funcionando**
  2. **La base de datos no existe**: Confirma que ejecutaste el comando `CREATE DATABASE biblioteca_db;` en tu consola de MySQL
  3. **Credenciales incorrectas**: Revisa **dos veces** que el usuario y la contraseña en el archivo `persistence.xml` sean los correctos
  4. **Versión de Java incorrecta**: Ejecuta `java -version` en tu terminal. Debes tener la versión **23** para que el `.jar` funcione

### **Problema: La aplicación inicia pero muestra una excepción de `SQLException` o `JDBC` en la consola**
- **Causa**: La aplicación se conectó al servidor MySQL, pero hay un problema con la base de datos o el driver.
- **Solución**:
  - **Driver incorrecto**: Asegúrate de que la dependencia `mysql-connector-j` en el `pom.xml` sea la correcta para tu versión de MySQL
  - **Permisos de usuario**: Verifica que el usuario de MySQL que configuraste en `persistence.xml` tenga permisos para crear, leer, actualizar y borrar tablas en la base de datos `biblioteca_db`

---

## 4. Errores de Uso y Datos

### **Problema: No puedo eliminar un autor o un material**
- **Causa**: Integridad de los datos. No puedes eliminar un autor si está asociado a un material, ni un material si está en un préstamo activo.
- **Solución**: Primero desvincula o elimina los elementos dependientes. Por ejemplo, para borrar un autor, primero reasigna sus libros a otro autor o elimínalos.

### **Problema: Añadí un material, pero no aparece en la ventana para crear un préstamo**
- **Causa**: El material no está marcado como "Disponible".
- **Solución**: Edita el material y asegúrate de que su estado sea **"Disponible"**. El sistema solo permite prestar ítems que están físicamente en la biblioteca.

---

## 5. Errores de Interfaz y Casos Específicos

### **Problema: He añadido/editado un registro, pero la tabla no se actualiza**
- **Causa**: La vista no se refrescó automáticamente después del cambio en la base de datos.
- **Solución**: Cierra la ventana de gestión (ej. "Gestión de Autores") y vuelve a abrirla desde el menú principal. Esto forzará a la aplicación a recargar los datos desde la base de datos. Si hay un botón "Actualizar", úsalo primero.

### **Problema: Al crear un usuario, recibo un error de `ConstraintViolationException` o `Duplicate entry`**
- **Causa**: Estás intentando registrar un usuario con un **correo electrónico que ya existe** en la base de datos.
- **Solución**: El campo de email debe ser único. Utiliza una dirección de correo electrónico diferente para el nuevo usuario.

### **Problema: La apariencia de la aplicación (ventanas, botones) se ve anticuada**
- **Causa**: El "Look and Feel" moderno **FlatLaf** no pudo cargarse por alguna razón en tu entorno de Java.
- **Solución**: No es un error crítico. La aplicación volverá a la apariencia clásica de Java Swing. Aunque se vea diferente a las capturas de pantalla, **toda la funcionalidad seguirá operando con normalidad**.

### **Problema: Los caracteres con acentos o la letra 'ñ' se ven extraños**
- **Causa**: Es un problema de codificación de caracteres (character encoding) entre la aplicación y la base de datos.
- **Solución**: Asegúrate de que tu base de datos `biblioteca_db` esté configurada para usar la codificación **UTF-8**. Puedes verificarlo y cambiarlo con este comando SQL:
  ```sql
  ALTER DATABASE biblioteca_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
  ```

---

## 6. Errores de Red y Conectividad

### **Problema: `Communications link failure` o `Connection timed out`**
- **Causa**: Problemas de red entre la aplicación y el servidor MySQL.
- **Solución**:
  1. Verifica que MySQL esté ejecutándose: `sudo service mysql status` (Linux/Mac) o busca "Services" en Windows
  2. Confirma que el puerto 3306 esté abierto y disponible
  3. Si usas un firewall, asegúrate de que permita conexiones al puerto 3306
  4. Revisa la URL en `persistence.xml` - debe ser exactamente: `jdbc:mysql://localhost:3306/biblioteca_db?serverTimezone=UTC`

### **Problema: `Access denied for user 'root'@'localhost'`**
- **Causa**: Credenciales incorrectas o usuario sin permisos.
- **Solución**:
  1. Verifica las credenciales conectándote manualmente: `mysql -u root -p`
  2. Si olvidaste la contraseña de root, puedes restablecerla siguiendo la documentación oficial de MySQL
  3. Asegúrate de que el usuario tenga todos los permisos necesarios:
     ```sql
     GRANT ALL PRIVILEGES ON biblioteca_db.* TO 'root'@'localhost';
     FLUSH PRIVILEGES;
     ```

---

## 7. Errores de Dependencias Maven

### **Problema: `Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin`**
- **Causa**: Conflicto en la configuración del compilador de Maven.
- **Solución**:
  1. Limpia completamente el proyecto: `Clean and Build`
  2. Si persiste, elimina la carpeta `target` manualmente y vuelve a construir
  3. Verifica que las propiedades en `pom.xml` sean correctas:
     ```xml
     <maven.compiler.source>23</maven.compiler.source>
     <maven.compiler.target>23</maven.compiler.target>
     ```

### **Problema: `Could not find or load main class`**
- **Causa**: La clase principal no está correctamente especificada en el JAR.
- **Solución**: Verifica que en `pom.xml` tengas la línea correcta:
  ```xml
  <exec.mainClass>com.mycompany.bibliotecadigital.BibliotecaDigital</exec.mainClass>
  ```

---

## 8. Problemas de Performance

### **Problema: La aplicación funciona muy lenta**
- **Causa**: Consultas ineficientes a la base de datos o falta de recursos del sistema.
- **Solución**:
  1. Cierra otras aplicaciones que consuman mucha memoria
  2. Si tienes muchos registros, considera paginar los resultados
  3. En `persistence.xml`, cambia `hibernate.show_sql` a `false` para mejorar el rendimiento
  4. Asegúrate de tener al menos 4GB de RAM disponible

### **Problema: Tiempo de espera excesivo al iniciar**
- **Causa**: Hibernate está creando/actualizando muchas tablas en la primera ejecución.
- **Solución**: Es normal en la primera ejecución. Las siguientes ejecuciones serán mucho más rápidas. Si persiste, revisa los logs para identificar consultas lentas.

---

## 9. Solución de Problemas Avanzados

### **Habilitar logs detallados para diagnóstico**
Si ninguna de las soluciones anteriores funciona, puedes habilitar logs más detallados:

1. En `persistence.xml`, cambia:
   ```xml
   <property name="hibernate.show_sql" value="true"/>
   <property name="hibernate.format_sql" value="true"/>
   ```

2. Ejecuta la aplicación desde terminal para ver todos los mensajes de error:
   ```bash
   java -jar BibliotecaDigital-1.0-SNAPSHOT.jar
   ```

3. Los mensajes de error te darán pistas más específicas sobre qué está fallando.

### **Reiniciar completamente el entorno**
Si tienes múltiples errores persistentes:

1. **Detén MySQL** completamente
2. **Elimina la carpeta `target`** del proyecto
3. **En NetBeans**: Clean Project
4. **Reinicia MySQL**
5. **Vuelve a crear la base de datos**:
   ```sql
   DROP DATABASE IF EXISTS biblioteca_db;
   CREATE DATABASE biblioteca_db;
   ```
6. **Clean and Build** el proyecto nuevamente

---

## Obtener Ayuda Adicional

Si después de revisar esta guía sigues teniendo problemas:

1. **Revisa los logs completos** de la aplicación
2. **Anota el mensaje de error exacto** que aparece
3. **Documenta los pasos** que realizaste antes del error
4. **Verifica tu configuración** contra los [[requisitos previos|Requisitos Previos]
5. **Consulta la documentación** de [[Configuración del Entorno]

