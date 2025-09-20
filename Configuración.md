# 3.4 Configuración del Proyecto

La configuración y las dependencias de **BibliotecaDigital** se gestionan principalmente a través de dos archivos clave. Entenderlos es fundamental para saber cómo funciona el proyecto por debajo.

---

## 1. Archivo de Dependencias de Maven (`pom.xml`)

Este archivo es el **cerebro del proyecto Maven**. Funciona como una receta que le dice a NetBeans todo lo que necesita para construir y ejecutar la aplicación.

### Responsabilidades Principales

#### **🛒 Gestión de Dependencias**
Es la "lista de compras" de todas las librerías externas que necesita el proyecto. Aquí se declaran dependencias clave como:

- **jBCrypt**: La librería que usamos para el hashing seguro de contraseñas (`org.mindrot.jbcrypt`)
- **JUnit**: El framework para las pruebas unitarias
- **SQLite JDBC**: Driver adicional para SQLite (útil para desarrollo y testing)
- **Hibernate Community Dialects**: Dialectos adicionales de Hibernate
- **FlatLaf**: Look and Feel moderno para la interfaz Swing
- **AbsoluteLayout**: Layout manager específico de NetBeans

#### **🔨 Configuración del Build**
Define cómo debe compilarse el proyecto. Por ejemplo, aquí se especifica que el código fuente está escrito en **Java 23** y se configura el plugin del compilador para que lo use.

### Estructura del `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" 
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    
    <modelVersion>4.0.0</modelVersion>
    
    <!-- Información del proyecto -->
    <groupId>com.mycompany</groupId>
    <artifactId>BibliotecaDigital</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>
    
    <!-- Dependencias -->
    <dependencies>
        <!-- Testing -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-api</artifactId>
            <version>5.13.0-M3</version>
            <scope>test</scope>
            <type>jar</type>
        </dependency>
        
        <!-- Seguridad de contraseñas -->
        <dependency>
            <groupId>org.mindrot</groupId>
            <artifactId>jbcrypt</artifactId>
            <version>0.4</version>
        </dependency>
        
        <!-- JPA/Hibernate -->
        <dependency>
            <groupId>org.hibernate.orm</groupId>
            <artifactId>hibernate-core</artifactId>
            <version>6.4.4.Final</version>
        </dependency>
        
        <!-- SQLite Driver (para desarrollo/testing) -->
        <dependency>
            <groupId>org.xerial</groupId>
            <artifactId>sqlite-jdbc</artifactId>
            <version>3.45.1.0</version>
        </dependency>
        
        <!-- Dialectos adicionales de Hibernate -->
        <dependency>
            <groupId>org.hibernate.orm</groupId>
            <artifactId>hibernate-community-dialects</artifactId>
            <version>6.4.4.Final</version>
        </dependency>
        
        <!-- MySQL Driver -->
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <version>8.4.0</version>
        </dependency>
        
        <!-- NetBeans Layout Manager -->
        <dependency>
            <groupId>org.netbeans.external</groupId>
            <artifactId>AbsoluteLayout</artifactId>
            <version>RELEASE190</version>
        </dependency>
        
        <!-- Look and Feel moderno -->
        <dependency>
            <groupId>com.formdev</groupId>
            <artifactId>flatlaf</artifactId>
            <version>3.4.1</version>
        </dependency>
    </dependencies>
    
    <!-- Propiedades del proyecto -->
    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <maven.compiler.source>23</maven.compiler.source>
        <maven.compiler.target>23</maven.compiler.target>
        <exec.mainClass>com.mycompany.bibliotecadigital.BibliotecaDigital</exec.mainClass>
    </properties>
</project>
```

---

## 2. Archivo de Configuración de Persistencia (`persistence.xml`)

Este archivo, ubicado en `src/main/resources/META-INF/persistence.xml`, es la **configuración específica para JPA y Hibernate**. Le da a Hibernate las instrucciones exactas para conectarse a la base de datos.

### Componentes Clave

#### **La Unidad de Persistencia**
Un nombre que identifica a esta configuración (`biblioteca-pu`).

#### **La Lista de Entidades**
Como no se especifican explícitamente en el archivo, Hibernate descubre automáticamente todas las clases anotadas con `@Entity` en el classpath del proyecto.

#### **Propiedades de Conexión a MySQL**
- La **URL** del servidor de la base de datos (incluye `serverTimezone=UTC` para evitar problemas de zona horaria)
- El **usuario** y la **contraseña** para la conexión
- El **driver** específico de MySQL

#### **Propiedades de Hibernate**
Configuraciones adicionales que controlan el comportamiento de Hibernate, como `hibernate.hbm2ddl.auto`, que puede actualizar automáticamente la estructura de las tablas si hacemos cambios en nuestras clases de modelo.

### Estructura del `persistence.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<persistence version="3.0" xmlns="https://jakarta.ee/xml/ns/persistence">
    
    <persistence-unit name="biblioteca-pu" transaction-type="RESOURCE_LOCAL">
        <provider>org.hibernate.jpa.HibernatePersistenceProvider</provider>
        
        <properties>
            <!-- Configuración de conexión MySQL -->
            <property name="jakarta.persistence.jdbc.driver" 
                      value="com.mysql.cj.jdbc.Driver"/>
            <property name="jakarta.persistence.jdbc.url" 
                      value="jdbc:mysql://localhost:3306/biblioteca_db?serverTimezone=UTC"/>
            <property name="jakarta.persistence.jdbc.user" 
                      value="root"/>
            <property name="jakarta.persistence.jdbc.password" 
                      value="password"/>
            
            <!-- Configuración de Hibernate -->
            <property name="hibernate.dialect" 
                      value="org.hibernate.dialect.MySQLDialect"/>
            <property name="hibernate.hbm2ddl.auto" 
                      value="update"/>
            <property name="hibernate.show_sql" 
                      value="true"/>
            <property name="hibernate.format_sql" 
                      value="true"/>
        </properties>
        
    </persistence-unit>
</persistence>
```

---

## 🔧 Configuraciones Importantes

### **hibernate.hbm2ddl.auto**
Controla cómo Hibernate maneja el esquema de la base de datos:
- `create`: Crea las tablas desde cero (borra datos existentes)
- `update`: Actualiza el esquema preservando datos existentes
- `validate`: Solo valida que el esquema coincida
- `none`: No hace nada automáticamente

### **hibernate.show_sql**
- `true`: Muestra las consultas SQL en la consola (útil para debugging y desarrollo)
- `false`: No muestra las consultas (recomendado para producción)

### **Configuración de Conexión MySQL**
Asegúrate de:
1. Tener MySQL instalado y ejecutándose
2. Crear la base de datos `biblioteca_db`
3. Actualizar usuario y contraseña según tu configuración local
4. Verificar que el puerto (3306) sea el correcto

---

Estos dos archivos de configuración son la base que permite que todo el ecosistema de dependencias y persistencia funcione correctamente en **BibliotecaDigital**.