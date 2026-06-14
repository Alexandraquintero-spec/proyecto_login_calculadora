# Guía de Instalación y Ejecución - Proyecto Login + Calculadora Científica

## Aprendiz

Yeimy Alexandra Quintero Sotelo

## Descripción del Proyecto

Este proyecto consiste en una aplicación web desarrollada con:

* Frontend: HTML, CSS y JavaScript
* Backend: Node.js y Express
* Base de Datos: MySQL
* Seguridad: Contraseñas cifradas con bcrypt

El sistema permite:

* Registro de usuarios.
* Inicio de sesión.
* Visualización de página de bienvenida.
* Uso de una calculadora científica.
* Almacenamiento del historial de operaciones en MySQL.
* Consulta del historial de operaciones realizadas por el usuario.


# 1. Requisitos Previos

Antes de ejecutar el proyecto, asegúrese de tener instalado:

* Node.js (versión 18 o superior)
* MySQL Server
* Visual Studio Code (opcional)
* Navegador web (Google Chrome, Edge o Firefox)

Verificar instalación:

```bash
node -v
npm -v
mysql --version
```


# 2. Estructura del Proyecto

```text
proyecto_login_calculadora/
│
├── backend/
│   ├── server.js
│   ├── db.js
│   ├── package.json
│   ├── package-lock.json
│   └── v_entorno.env
│
├── database/
│   └── script.sql
|
├── frontend/
│   ├── index.html
│   ├── registro.html
│   ├── bienvenida.html
│   ├── calculadora.html
│   ├── css/
│   ├── js/
│   └── calculadora/
│

│
└── documentacion.md
```

# 3. Configuración de la Base de Datos

Abrir MySQL Workbench o la terminal de MySQL.

Ejecutar el archivo:

```text
database/script.sql
```

O desde terminal:

```bash
mysql -u root -p < database/script.sql
```

Este script:

* Crea la base de datos login_db.
* Crea la tabla usuarios.
* Crea la tabla historial_operaciones.

Verificar que la base de datos exista:

```sql
SHOW DATABASES;
```

Debe aparecer:

```text
login_db
```

---

# 4. Configuración del Archivo de Entorno

Abrir:

```text
backend/v_entorno.env
```

Verificar que contenga:

```env
PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=login_db
```

Importante:

Si el usuario root de MySQL tiene contraseña, debe agregarse en:

```env
DB_PASSWORD=su_contraseña
```


# 5. Instalación de Dependencias

Abrir una terminal dentro de la carpeta backend:

```bash
cd backend
```

Instalar dependencias:

```bash
npm install
```


# 6. Iniciar el Backend

Desde la carpeta backend ejecutar:

```bash
npm start
```

Si todo está correcto aparecerá:

```text
✓ Conexión a MySQL exitosa
✓ Servidor corriendo en http://localhost:3000
```

Mantener esta terminal abierta durante las pruebas.


# 7. Ejecutar el Frontend

Abrir el archivo:

```text
frontend/index.html
```

O utilizar Live Server de Visual Studio Code.



# 8. Prueba Completa del Sistema

Para verificar el correcto funcionamiento del proyecto se recomienda seguir el siguiente flujo:

## Paso 1: Registro

1. Abrir Registro.
2. Completar:

   * Nombre completo
   * Correo electrónico
   * Teléfono
   * Contraseña
3. Presionar "Registrarme".

Resultado esperado:

```text
Usuario registrado exitosamente.
```

## Paso 2: Inicio de Sesión

1. Regresar al Login.
2. Ingresar:

   * Correo registrado.
   * Contraseña registrada.
3. Presionar "Ingresar".

Resultado esperado:

```text
Inicio de sesión exitoso.
```

El sistema redirecciona a la página de bienvenida.


## Paso 3: Página de Bienvenida

Verificar que aparezca:

* Nombre del usuario.
* Botón para acceder a la calculadora.
* Opciones disponibles del sistema.



## Paso 4: Calculadora Científica

Realizar varias operaciones:

### Operaciones básicas

```text
5 + 5
10 - 3
8 × 4
20 ÷ 5
```

### Funciones científicas

```text
√25
sin(30)
cos(60)
tan(45)
log(10)
```

Verificar que los resultados se calculen correctamente.



## Paso 5: Historial

Realizar varias operaciones.

Abrir la opción Historial.

Resultado esperado:

Se deben visualizar las operaciones realizadas junto con sus resultados.



# 9. Solución de Problemas

## Error al conectar MySQL

Verificar:

```env
DB_HOST
DB_USER
DB_PASSWORD
DB_NAME
```

y que MySQL esté iniciado.



## Error en el servidor

Verificar la terminal donde se ejecutó:

```bash
npm start
```

Allí se mostrará el error específico.



## Puerto ocupado

Modificar:

```env
PORT=3000
```

por otro puerto disponible.



# 10. Resumen de Ejecución

```bash
# Crear base de datos
mysql -u root -p < database/script.sql

# Instalar dependencias
cd backend
npm install

# Ejecutar backend
npm start
```

Luego abrir:

```text
frontend/index.html
```

o ejecutar mediante Live Server.



# Verificación Final

El proyecto se considera funcional cuando el instructor puede:

✓ Registrar un usuario.

✓ Iniciar sesión con ese usuario.

✓ Acceder a la página de bienvenida.

✓ Utilizar la calculadora científica.

✓ Guardar operaciones en el historial.

✓ Consultar el historial almacenado en MySQL.
