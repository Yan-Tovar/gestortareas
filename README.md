# 📚 Gestión Tareas

Proyecto desarrollado en **Django** utilizando el patrón de arquitectura **Modelo - Template - Vista (MTV)**.  
Este sistema permite la gestión de **tareas**.  

El proyecto fue creado como una **prueba de aprendizaje** para demostrar organización de código, separación de responsabilidades y buenas prácticas en desarrollo.

---

## 🛠️ Tecnologías utilizadas

- **Django**
- **Python**
- **BD**
- **Bootstrap 5** (para estilos y componentes visuales)
- **HTML5**

---

## 📂 Estructura del proyecto

El proyecto se estructura segun el tipo de arquitectura que maneja django (MTV)

## 🔑 Cosas que deben hacer quienes clonen tu proyecto

# 1. Crear un entorno virtual
Como no vas a subir env/ ni venv/ (tu entorno local), cada persona debe crear el suyo:

python -m venv env
source env/bin/activate   # Linux / Mac
env\Scripts\activate      # Windows


# 2. Instalar las dependencias
Tú debes subir un archivo requirements.txt con las librerías necesarias:

pip freeze > requirements.txt


Luego, quien clone hace:

pip install -r requirements.txt


# 3. Configurar las variables sensibles
Si usas .env (lo recomendado para el SECRET_KEY, DB, etc.), ese archivo no se sube.
Lo que haces es:

# 4. Crear un archivo ejemplo llamado .env.example con la estructura:

SECRET_KEY=tu_clave_aqui
DEBUG=True
DATABASE_URL=sqlite:///db.sqlite3


Así, quien clone solo lo copia a .env y lo llena con sus valores reales.

# 5. Base de datos
No subes db.sqlite3, así que quien clone debe correr:

python manage.py migrate


Esto crea la base de datos desde cero.

# 6. Archivos estáticos
Si usas Bootstrap desde CDN, no hay lío.
Si usas archivos en static/, al correr runserver, Django los sirve solo.
Si usas collectstatic, eso ya es para producción (ejemplo: subir a un servidor).

✅ En resumen:
# Quien clone tu repo debe:

# Crear el entorno virtual.

# Instalar dependencias (requirements.txt).

# Configurar .env.

# Migrar la base de datos (python manage.py migrate).

# Correr el servidor (python manage.py runserver).


## 📌 Funcionalidades principales

    CRUD de Tareas (crear, editar, eliminar, listar).

## 🚀 Próximos pasos

    Agregar autenticación de usuarios (roles: administrador, empleado).

    Implementar búsqueda avanzada con filtros.


## 🧑‍💻 Autor

    Nombre: Yan Carlos Tovar Maldonado

    Correo: yantovar2007@gmail.com

    LinkedIn/GitHub: https://github.com/Yan-Tovar
