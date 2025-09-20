# 3.2 Diagrama de Clases (UML)

El siguiente diagrama UML es la representación visual del **modelo de dominio** del sistema.

Este diseño se centra en una clase `Biblioteca` que actúa como el punto de gestión central para todas las operaciones.

---

## Diagrama del Modelo

```mermaid
classDiagram
    direction TB
    class MaterialBiblioteca {
        <<abstract>>
        -id: int
        -titulo: String
        -anio: int
        -disponible: boolean
        -rutaArchivo: String
        +autores: List<Autor>
        +mostrarInformacion() String
        +generarCitaAPA() String
    }
    class Libro {
        -isbn: String
        -editorial: String
        -numPaginas: int
        +generarCitaAPA() String
    }
    class Revista {
        -numero: int
        -editorial: String
        +generarCitaAPA() String
    }
    class Video {
        -duracion: float
        -formato: String
        +generarCitaAPA() String
    }
    class Audio {
        -duracion: float
        -formato: String
        +generarCitaAPA() String
    }
    class Autor {
        -id: int
        -nombre: String
        -nacionalidad: String
    }
    class Usuario {
        -id: int
        -nombre: String
        -email: String
        -contraseña: String
        -activo: boolean
    }
    class Prestamo {
        -id: int
        -fechaPrestamo: Date
        -fechaDevolucion: Date
        -estado: String
        +material: MaterialBiblioteca
        +usuario: Usuario
    }
    class Biblioteca {
        -materiales: List<MaterialBiblioteca>
        -usuarios: List<Usuario>
        -prestamos: List<Prestamo>
        +agregarMaterial(MaterialBiblioteca) void
        +buscarPorTitulo(String) List<MaterialBiblioteca>
        +buscarPorAutor(String) List<MaterialBiblioteca>
        +realizarPrestamo(Usuario, MaterialBiblioteca) Prestamo
        +registrarDevolucion(Prestamo) void
    }
    MaterialBiblioteca "1" --* "1..*" Autor
    MaterialBiblioteca <|-- Libro
    MaterialBiblioteca <|-- Revista
    MaterialBiblioteca <|-- Video
    MaterialBiblioteca <|-- Audio
    Biblioteca "1" o-- "*" MaterialBiblioteca
    Biblioteca "1" o-- "*" Usuario
    Biblioteca "1" o-- "*" Prestamo
    Prestamo "1" -- "1" MaterialBiblioteca
    Prestamo "1" -- "1" Usuario
```

---

## Relaciones Clave

### **Biblioteca** (Agregación)
Es la **clase central** del sistema. Contiene las colecciones de todos los materiales, usuarios y préstamos. Actúa como una fachada (`Facade`), proveyendo todos los métodos necesarios para gestionar la biblioteca, como agregar materiales o realizar préstamos.

### **MaterialBiblioteca** (Herencia)
Es una clase `abstracta` que define las propiedades comunes a todos los materiales. `Libro`, `Revista`, `Video` y `Audio` heredan de ella y especializan su comportamiento.

### **Prestamo** (Asociación)
Un `Prestamo` representa la acción de un `Usuario` tomando prestado **un único** `MaterialBiblioteca`. Esta relación directa asocia un préstamo a un solo material y a un solo usuario.

### **MaterialBiblioteca** y **Autor** (Asociación)
Un material puede tener uno o varios autores. Esta es una relación de uno a muchos.
