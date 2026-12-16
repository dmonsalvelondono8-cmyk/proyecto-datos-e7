# Bitácora

Una línea por decisión: qué decidimos y por qué. Lo más reciente arriba.

## Decisiones

- AAAA-MM-DD · Decisión · Por qué

2026-12-10 - Decidimos reemplazar algunos de los indicadores anteriores del proyecto e incorporamos nuevos para ampliar y mejorar el análisis de los datos.
  
2026-11-24 - Hoy nos pusimos de acuerdo sobre las consultas SQL que vamos a realizar con nuestra base de datos. Revisamos qué información queremos obtener y elegimos las consultas que nos pueden ayudar a responder la pregunta de nuestro proyecto.

2026-11-19 - Segun el analisis que se ha realizado en la base de datos se ha identificado que podemos sacar informacion importante para el correcto analisis y promulgacion de las buenas practicas de seguridad
  
## Limpieza (desde la sesión 4)

- Valores nulos · 0 filas · comprobar · Se revisaron los valores nulos de todas las columnas
- Posibles duplicados · 254744 filas · conservar · 327465 filas forman parte de grupos idénticos. No hay un identificador único para confirmar que sean copias del mismo delito
- Nombres de columnas · 0 filas · corregir · Se estandarizaron 7 encabezados a minúsculas y guiones bajos
- Espacios sobrantes · 0 filas · comprobar · Se revisaron espacios al inicio, al final y espacios consecutivos en las columnas de texto
- Nombres de municipios compartidos · 20170 filas · conservar · Hay 65 nombres asociados a más de un código municipal; se conservan los códigos y nombres
- Fecha inválida · 0 filas · revisar · La fecha no pudo ser convertida con el formato especificado
- Tipos de datos · 0 filas · comprobar · Se revisaron los tipos de las 7 columnas; fecha_hecho: datetime64[ns]
- Cantidad inválida · 0 filas · revisar · La cantidad debe ser un número entero mayor que cero
  
## Uso de IA

- Qué le pedimos · Qué aceptamos o cambiamos · Cómo lo verificamos

- Le pedimos ayuda con la mejora en la redacción de párrafos, Aceptamos algunos cambiaos y complementamos la información.
- le solicitamos ayuda en la conformacion de la estructura para realizar las consultas, aceptamos de como se forma la estructura y verificamos contrastando con la informacion de platzi.
- Le pedimos ayuda para cargar de manera local una base de datos.
- Utilizamos la IA como apoyo para revisar y corregir el código de limpieza, comprender las funciones y completar el registro de las comprobaciones en la bitácora.
- Utilizamos la IA para apoyar la revision y complementacion de algunos indicadores. Se adaptó el código y se verificaron los resultados.
