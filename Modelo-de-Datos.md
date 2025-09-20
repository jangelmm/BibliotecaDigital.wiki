# 3.3 Modelo de Datos y Persistencia

La persistencia de datos en **BibliotecaDigital** se gestiona a través de **Jakarta Persistence API (JPA)**, usando **Hibernate** como el motor de fondo. Este enfoque nos permite trabajar con objetos Java y dejar que el framework se encargue de traducirlos a operaciones en la base de datos **MySQL**.

---

## Mapeo Objeto-Relacional (ORM)

Usamos anotaciones de JPA directamente en nuestras clases de modelo (en el paquete `domain.model`) para definir cómo deben guardarse en la base de datos. Anotaciones como `@Entity`, `@Id`, `@ManyToMany` le indican a Hibernate cómo crear las tablas y gestionar las relaciones.

### Estrategia de Herencia

Para manejar los diferentes tipos de materiales (`Libro`, `Revista`, etc.), usamos una estrategia de **tabla única (`SINGLE_TABLE`)**.

```java
@Entity
@Inheritance(strategy = InheritanceType.SINGLE_TABLE)
@DiscriminatorColumn(name = "TIPO_MATERIAL", discriminatorType = DiscriminatorType.STRING)
public abstract class MaterialBiblioteca {
    // ...
}
```

**Ventajas de esta estrategia:**
- **Eficiencia**: Todos los materiales se guardan en una sola tabla (`MaterialBiblioteca`)
- **Simplicidad**: Una columna especial (`TIPO_MATERIAL`) nos indica el tipo específico de cada material
- **Rendimiento**: Las consultas son más rápidas al no necesitar JOINs entre tablas

### Ejemplo de Mapeo de Entidades

```java
@Entity
@DiscriminatorValue("LIBRO")
public class Libro extends MaterialBiblioteca {
    
    @Column(name = "isbn", unique = true)
    private String isbn;
    
    @Column(name = "editorial")
    private String editorial;
    
    @Column(name = "num_paginas")
    private int numPaginas;
    
    // constructores, getters, setters...
}
```

---

## Patrón Repositorio

Para mantener nuestro código limpio y desacoplado, la lógica de la aplicación no habla directamente con la base de datos. En su lugar, usamos el **Patrón Repositorio**.

### 1. Contratos (Interfaces)

En el paquete `domain.service` definimos interfaces como `MaterialRepository`. Estas interfaces actúan como un contrato, estableciendo qué operaciones se pueden realizar:

```java
public interface MaterialRepository {
    List<MaterialBiblioteca> findByTitulo(String titulo);
    List<MaterialBiblioteca> findByAutor(String autor);
    MaterialBiblioteca save(MaterialBiblioteca material);
    void delete(MaterialBiblioteca material);
    List<MaterialBiblioteca> findAll();
}
```

### 2. Implementaciones (Clases)

En el paquete `infrastructure.persistence` creamos las clases concretas (ej: `JpaMaterialRepository`) que implementan esas interfaces:

```java
@Repository
public class JpaMaterialRepository implements MaterialRepository {
    
    @PersistenceContext
    private EntityManager entityManager;
    
    @Override
    public List<MaterialBiblioteca> findByTitulo(String titulo) {
        return entityManager.createQuery(
            "SELECT m FROM MaterialBiblioteca m WHERE m.titulo LIKE :titulo", 
            MaterialBiblioteca.class)
            .setParameter("titulo", "%" + titulo + "%")
            .getResultList();
    }
    
    // más implementaciones...
}
```

---

## Configuración de la Base de Datos

### Archivo `persistence.xml`

La configuración de JPA se encuentra en `src/main/resources/META-INF/persistence.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<persistence xmlns="https://jakarta.ee/xml/ns/persistence" version="3.0">
    <persistence-unit name="BibliotecaPU">
        <provider>org.hibernate.jpa.HibernatePersistenceProvider</provider>
        
        <!-- Entidades del modelo -->
        <class>com.bibliotecadigital.domain.model.MaterialBiblioteca</class>
        <class>com.bibliotecadigital.domain.model.Libro</class>
        <class>com.bibliotecadigital.domain.model.Usuario</class>
        <!-- más entidades... -->
        
        <properties>
            <!-- Configuración de MySQL -->
            <property name="jakarta.persistence.jdbc.driver" 
                      value="com.mysql.cj.jdbc.Driver"/>
            <property name="jakarta.persistence.jdbc.url" 
                      value="jdbc:mysql://localhost:3306/biblioteca_db"/>
            <property name="jakarta.persistence.jdbc.user" value="root"/>
            <property name="jakarta.persistence.jdbc.password" value="password"/>
            
            <!-- Configuración de Hibernate -->
            <property name="hibernate.dialect" 
                      value="org.hibernate.dialect.MySQL8Dialect"/>
            <property name="hibernate.hbm2ddl.auto" value="update"/>
            <property name="hibernate.show_sql" value="false"/>
            <property name="hibernate.format_sql" value="true"/>
        </properties>
    </persistence-unit>
</persistence>
```

---

## Beneficios de esta Arquitectura

### **Separación de Responsabilidades**
- **Dominio**: Se enfoca en la lógica de negocio
- **Infraestructura**: Maneja los detalles técnicos de persistencia
- **Presentación**: Se concentra en la interfaz de usuario

### **Facilidad de Testing**
```java
// Podemos hacer mock de los repositorios para testing
@Test
void deberiaEncontrarLibrosPorTitulo() {
    // Given
    MaterialRepository mockRepo = Mockito.mock(MaterialRepository.class);
    when(mockRepo.findByTitulo("Java")).thenReturn(librosDeJava);
    
    // When & Then
    // Test de la lógica de negocio sin base de datos real
}
```

### **Mantenibilidad**
- Cambios en la base de datos no afectan la lógica de negocio
- Podemos cambiar de MySQL a otra base de datos con mínimas modificaciones
- El código es más limpio y fácil de entender

---

Este patrón nos permite separar la lógica de negocio de los detalles de la base de datos, haciendo el sistema más fácil de probar y mantener.