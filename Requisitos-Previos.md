# 4.1 Requisitos Previos

Antes de instalar y ejecutar **BibliotecaDigital**, es fundamental que te asegures de tener el siguiente software instalado y funcionando correctamente en tu sistema.

---

## Software Necesario

### 1. Java Development Kit (JDK) - Versión 23

La aplicación está construida con **Java 23**, por lo que necesitas tener esta versión (o una compatible) instalada para poder ejecutarla.

**Cómo verificar tu versión:**
Abre una terminal o consola y escribe el comando:
```bash
java -version
```

**Resultado esperado:**
```bash
openjdk version "23" 2024-09-17
OpenJDK Runtime Environment (build 23+37-2369)
OpenJDK 64-Bit Server VM (build 23+37-2369, mixed mode, sharing)
```

---

### 2. Servidor de Base de Datos MySQL

**BibliotecaDigital** guarda toda su información (materiales, usuarios, préstamos) en una base de datos **MySQL**. Por lo tanto, es indispensable que tengas un servidor de MySQL instalado y en ejecución en tu computadora.

**Versión recomendada:**
**MySQL 8.0** o superior.



**Configuración importante:**
Durante la instalación, asegúrate de:
- Recordar (o anotar) el **usuario** y la **contraseña** del administrador (`root`)
- Configurar el servidor para que inicie automáticamente
- Usar el puerto estándar **3306** (a menos que tengas una razón específica para cambiarlo)

**Cómo verificar que MySQL está funcionando:**
```bash
mysql --version
```

**O conectarte al servidor:**
```bash
mysql -u root -p
```

---

## Requisitos del Sistema

### Hardware Mínimo
- **RAM**: 4 GB (8 GB recomendado)
- **Espacio en disco**: 500 MB libres
- **Procesador**: Dual core 2.0 GHz o superior

### Sistemas Operativos Compatibles
- **Windows**: 10, 11
- **macOS**: 10.14 (Mojave) o superior
- **Linux**: Distribuciones modernas con soporte para Java 23

---

## Lista de Verificación

Antes de continuar con la instalación, confirma que tienes:

- [ ] **Java 23** instalado y funcionando (`java -version`)
- [ ] **MySQL 8.0+** instalado y en ejecución
- [ ] **Credenciales de MySQL** anotadas (usuario `root` y contraseña)
- [ ] Al menos **500 MB** de espacio libre en disco
- [ ] **Conexión a internet** (para la descarga inicial)

---

Una vez que tengas estos dos componentes instalados y funcionando, estarás listo para continuar con [[4.2 Guía de Instalación|Instalación]]