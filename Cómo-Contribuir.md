# 2.2 Cómo Contribuir

¡Nos encanta que quieras contribuir a **BibliotecaDigital**! Toda ayuda es bienvenida, ya sea reportando errores, sugiriendo nuevas funcionalidades o escribiendo código.

Para mantener el proyecto organizado, por favor sigue estos lineamientos.

---

## Reporte de Bugs (Errores)

Si encuentras un error en la aplicación:

1. **Busca primero**: Revisa la [[sección de Issues](https://github.com/jangelmm/BibliotecaDigital/issues)] para asegurarte de que el error no ha sido reportado antes.

2. **Crea un nuevo Issue**: Si no encuentras nada, crea un nuevo *issue*. Asegúrate de incluir:
   - Un **título claro y descriptivo**
   - Los **pasos exactos para reproducir el error**
   - **Qué esperabas que sucediera** y **qué sucedió en realidad**
   - Capturas de pantalla, si son relevantes
   - Información sobre tu entorno (versión del SO, versión de Java, versión de NetBeans)

---

## Sugerencias de Nuevas Funcionalidades

Si tienes una idea para mejorar el proyecto:

1. Abre un nuevo *issue* con la etiqueta `enhancement` (mejora)
2. Describe la funcionalidad que te gustaría ver y explica **por qué** sería útil para el proyecto
3. Si es posible, proporciona ejemplos de cómo funcionaría

---

## 🔄 Proceso de Contribución de Código (Pull Requests)

### Preparación del entorno

1. **Fork del repositorio**: Haz un *fork* del proyecto a tu propia cuenta de GitHub.

2. **Clona tu fork**: Clona tu *fork* en tu máquina local.
   ```bash
   git clone https://github.com/TU_USUARIO/BibliotecaDigital.git
   cd BibliotecaDigital
   ```

3. **Configura el repositorio upstream** (opcional pero recomendado):
   ```bash
   git remote add upstream https://github.com/jangelmm/BibliotecaDigital.git
   ```

### Desarrollo

4. **Crea una nueva rama**: Crea una rama descriptiva para tus cambios. Nómbrala según la funcionalidad o el bug que vas a solucionar:
   ```bash
   git checkout -b feature/generar-citas-mla
   # o
   git checkout -b fix/error-busqueda-autor
   ```

5. **Haz tus cambios**: Escribe tu código, asegurándote de seguir las [[buenas prácticas](https://claude.ai/chat/2.3-Buenas-Practicas.md)](2.3-Buenas-Practicas.md) del proyecto.

6. **Prueba tus cambios**: Antes de hacer commit, asegúrate de que:
   - El proyecto compila sin errores (`Clean and Build`)
   - Las funcionalidades existentes siguen funcionando
   - Tu nueva funcionalidad funciona como esperabas

### Envío de cambios

7. **Confirma tus cambios (Commit)**: Haz *commits* atómicos con mensajes claros que expliquen *qué* y *por qué* cambiaste.
   ```bash
   git add .
   git commit -m "feat: Añade soporte para generar citas en formato MLA"
   ```

8. **Sube tus cambios (Push)**: Sube tu rama a tu *fork* en GitHub.
   ```bash
   git push origin nombre-de-tu-rama
   ```

9. **Crea un Pull Request**: Ve al repositorio original y abre un *Pull Request* (PR) desde tu rama hacia la rama `main` del proyecto. En la descripción del PR:
   - Explica **qué** cambios hiciste
   - Explica **por qué** los hiciste
   - Menciona si resuelve algún issue existente (ej. "Resuelve #15")

---

## Convenciones para Commits

Usa estos prefijos para tus mensajes de commit:

- `feat:` - Nueva funcionalidad
- `fix:` - Corrección de bug
- `docs:` - Cambios en documentación
- `style:` - Cambios de formato (no afectan la funcionalidad)
- `refactor:` - Refactorización de código
- `test:` - Añadir o modificar tests

**Ejemplo:**
```bash
git commit -m "feat: Añade validación de ISBN en formulario de libros"
git commit -m "fix: Corrige error al buscar libros por autor con acentos"
git commit -m "docs: Actualiza guía de instalación"
```

---

## Proceso de Revisión

Una vez que envíes tu Pull Request:

1. El equipo revisará tu contribución
2. Es posible que te soliciten algunos cambios
3. Una vez aprobado, tu código será integrado al proyecto principal

**¡Gracias por tu contribución!** 🎉