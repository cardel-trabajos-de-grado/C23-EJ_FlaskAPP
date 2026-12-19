# EJ_FlaskAPP

Ejemplo de una aplicación en Python con Flask: una agenda de contactos guardada en MySQL.

| | |
|---|---|
| Trabajo de grado | Detección de vulnerabilidades de la configuración de seguridad en aplicaciones Flask mediante el uso de pruebas de mutación |
| Autores | Harold Andrés Montaño Hurtado y Juan Steban Veloza Guevara |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2025 |
| Repositorios del trabajo | [cors_cfg_security](https://github.com/cardel-trabajos-de-grado/C23-cors_cfg_security) (generador de mutantes), [Prueba2](https://github.com/cardel-trabajos-de-grado/C23-Prueba2) (caso de estudio que cita el documento), [DemoTG](https://github.com/cardel-trabajos-de-grado/C23-DemoTG) (aplicación Flask con base de datos), [EJ_FlaskAPP](https://github.com/cardel-trabajos-de-grado/C23-EJ_FlaskAPP) (ejemplo de Flask), [MutPy_ej](https://github.com/cardel-trabajos-de-grado/C23-MutPy_ej) y [MutPy_SimpleTests](https://github.com/cardel-trabajos-de-grado/C23-MutPy_SimpleTests) (ejemplos con MutPy), [Pdf_TG](https://github.com/cardel-trabajos-de-grado/C23-Pdf_TG) (comparación de metodologías) |
| Repositorio original | [HaroldMontanoHurtado/EJ_FlaskAPP](https://github.com/HaroldMontanoHurtado/EJ_FlaskAPP) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C23-configuracion-web/ |

## De qué trata

El trabajo estudia la configuración de seguridad de aplicaciones Flask con pruebas de mutación. Este repositorio, de marzo de 2024, es un ejercicio sencillo con Flask, sin CORS ni clave de API. DemoTG tiene una organización parecida, con animales en lugar de contactos.

## Cómo funciona

| Método y ruta | Qué hace |
|---|---|
| `GET /` | Lista los contactos |
| `POST /add_contact` | Agrega un contacto con nombre, teléfono y correo |
| `GET /edit/<id>` | Abre el formulario de edición |
| `POST /update/<id>` | Guarda los cambios |
| `GET /delete/<id>` | Elimina el contacto |

El código está en `App.py` y las páginas, en `templates/`.

## Tecnologías

Python, Flask, flask_mysqldb, plantillas Jinja y MySQL.

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar.

1. Instalar las dependencias con `pip install flask flask-mysqldb`. No hay archivo de versiones.
2. Crear en MySQL la base `flaskcontacts` con la tabla `contacts` y las columnas `id`, `fullname`, `phone` y `email`. El repositorio no trae el script.
3. Ajustar en `App.py` los datos de conexión.
4. Ejecutar `python App.py` y abrir `http://localhost:3000`.

## Limitaciones

No tiene pruebas. La ruta de eliminación arma la consulta SQL con el identificador que llega en la dirección, sin parámetros, y por eso admite inyección de SQL.

## Licencia

El repositorio no declara licencia.
