# 3.1 Estructura del Proyecto

El código de **BibliotecaDigital** está organizado en tres capas principales para separar claramente las responsabilidades. Este enfoque, inspirado en el patrón **MVC**.

## Estructura de Paquetes

```text
src/main/java/com/bibliotecadigital/
├── domain/
│   ├── model/          # Las reglas y entidades del negocio (Ej: Libro, Usuario)
│   └── service/        # Las interfaces que definen las operaciones (Ej: UsuarioRepository)
├── infrastructure/
│   └── persistence/    # La implementación técnica para conectar con MySQL usando JPA
└── presentation/
    └── desktop/
        ├── controllers/    # El cerebro que conecta la vista con la lógica
        └── views/          # Las ventanas (JFrame) que el usuario ve y usa
```

---

## 📋 Descripción de las Capas

### 1. Capa de Dominio (`domain`) 

Es el **corazón de la aplicación**. Contiene toda la lógica de negocio y no sabe nada sobre bases de datos o interfaces de usuario.

* **`model`**: Define las entidades principales como `MaterialBiblioteca`, `Usuario` y `Prestamo`. Estas clases representan los conceptos clave de una biblioteca.

* **`service`**: Contiene las **interfaces** (contratos) como `MaterialRepository`. Define *qué* operaciones se pueden hacer (como `buscarPorTitulo`), pero no *cómo* se hacen.

### 2. Capa de Infraestructura (`infrastructure`) 

Esta capa es la **implementación técnica** de los contratos definidos en el dominio. Es el puente entre nuestra lógica de negocio y las herramientas externas.

* **`persistence`**: Aquí viven las clases como `JpaMaterialRepository` que implementan las interfaces del dominio. Utilizan **JPA** y **Hibernate** para traducir las operaciones a comandos SQL y comunicarse con la base de datos **MySQL**.

### 3. Capa de Presentación (`presentation`) 

Es la capa con la que el **usuario interactúa directamente**. En nuestro caso, es una aplicación de escritorio con **Java Swing**.

* **`views`**: Son las ventanas (`JFrame`, `JDialog`). Su única misión es mostrar datos y capturar las acciones del usuario (clics, texto, etc.).

* **`controllers`**: Actúan como los **directores de orquesta**. Cuando un usuario hace clic en un botón en una `view`, el `controller` recibe la acción, llama a los servicios del `domain` para ejecutar la lógica y, finalmente, actualiza la `view` para mostrar el resultado.

---

## Flujo de Comunicación

```text
Usuario interactúa → View → Controller → Domain Service → Infrastructure → Base de Datos
                                    ↓
Usuario ve resultado ← View ← Controller ← Domain Service ← Infrastructure ← Respuesta
```
