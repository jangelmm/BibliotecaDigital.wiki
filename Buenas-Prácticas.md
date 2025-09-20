# 2.3 Buenas Prácticas y Convenciones de Código

Para mantener la calidad y consistencia del código, pedimos a todos los colaboradores que sigan estas convenciones.

---

## Convenciones de Nomenclatura en Java

* **Paquetes**: En minúsculas, separados por puntos. 
  ```java
  com.bibliotecadigital.domain.model
  com.bibliotecadigital.service
  ```

* **Clases e Interfaces**: `UpperCamelCase` (PascalCase).
  ```java
  MaterialBiblioteca
  UsuarioRepository
  GestorPrestamos
  ```

* **Métodos y Variables**: `lowerCamelCase`.
  ```java
  // Métodos
  generarCitaAPA()
  buscarPorAutor()
  
  // Variables
  autorSeleccionado
  fechaDevolucion
  ```

* **Constantes**: `UPPER_SNAKE_CASE`.
  ```java
  public static final int MAX_PRESTAMOS = 5;
  public static final String FORMATO_FECHA = "dd/MM/yyyy";
  ```

* **Nombres descriptivos**: Los nombres deben ser claros y expresar su propósito.
  ```java
  // ✅ Bien
  List<MaterialBiblioteca> materialesEncontrados;
  boolean isUsuarioActivo;
  
  // ❌ Evitar
  List<MaterialBiblioteca> lista;
  boolean flag;
  ```
---

## Mensajes de Commit

Utilizamos el estándar de **Conventional Commits** para mantener un historial limpio y generar changelogs automáticamente.

### Formato
```
<tipo>[ámbito opcional]: <descripción>

[cuerpo opcional]

[footer opcional]
```

### Tipos Principales
* `feat` - Nueva funcionalidad
* `fix` - Corrección de bug
* `docs` - Cambios en documentación
* `style` - Cambios de formato (no afectan funcionalidad)
* `refactor` - Refactorización sin cambios funcionales
* `test` - Añadir o modificar tests
* `chore` - Tareas de mantenimiento (dependencias, build, etc.)

### Ejemplos
```bash
feat: Implementar sistema de renovación de préstamos
fix: Corregir validación de ISBN en formulario de libros
docs: Actualizar guía de instalación en README
style: Aplicar formato consistente en clase UsuarioService
refactor: Extraer lógica de validación a clase separada
test: Añadir tests unitarios para GestorPrestamos
chore: Actualizar dependencias de Maven
```

### Commits Detallados
Para cambios importantes, incluye más detalles:

```bash
feat: Añadir sistema de notificaciones por email

- Implementar servicio de email con JavaMail
- Crear plantillas HTML para diferentes tipos de notificación
- Añadir configuración SMTP en persistence.xml
- Incluir notificaciones para préstamos vencidos

Closes #23
```

---

## Manejo de Errores

* **Siempre valida parámetros** en métodos públicos
* **Usa excepciones específicas** en lugar de genéricas
* **Proporciona mensajes de error claros**

```java
public void crearPrestamo(Usuario usuario, MaterialBiblioteca material) {
    if (usuario == null) {
        throw new IllegalArgumentException("El usuario no puede ser null");
    }
    if (material == null) {
        throw new IllegalArgumentException("El material no puede ser null");
    }
    if (!material.isDisponible()) {
        throw new MaterialNoDisponibleException(
            "El material '" + material.getTitulo() + "' no está disponible para préstamo"
        );
    }
    
    // lógica del préstamo...
}
```

---

## Testing

* **Escribe tests** para toda funcionalidad nueva
* **Nombra los tests** de forma descriptiva:
  ```java
  @Test
  void deberiaCrearPrestamoExitosamenteCuandoMaterialEstaDisponible() {
      // test implementation
  }
  
  @Test
  void deberiaLanzarExcepcionCuandoUsuarioEsNull() {
      // test implementation
  }
  ```

---

Seguir estas convenciones nos ayuda a mantener un código limpio, legible y fácil de mantener para todos los colaboradores. ¡Gracias por contribuir!