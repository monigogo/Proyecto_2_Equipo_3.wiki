cuando ejecutamos el comando `python manage.py test folder_name` django busca un fichero llamado tests.py dentro de la carpeta indicada (folder_name ) y ejecuta el código (los tests) que hallamos escrito en él. Para ello Django crea una base de datos temporal que luego, una vez terminados los tests, elimina. Django no podía eliminarla cuando la creaba en nuestra remota Supabase (decía que otras sesiones la estaban utilizando,....) La solución para evitar este problema es que Django genere esa base de datos para los tests en tu máquina (local). Para ello debemos conectar con nuestro postgres local:

`sudo -u postgres psql`

y generamos nosotros un usuario temporal, con su password y su base de datos para tests....:

`postgres=# CREATE USER testuser WITH PASSWORD 'testpassword' CREATEDB;`

`postgres=# CREATE DATABASE testdb OWNER testuser;`

Salimos de postgres (tecleando \q). Para que Django conecte ahora con esta base de datos, en lugar de con la remota de Supabase, debemos, en nuestro fichero .env comentar los valores de Supabase y añadir los de la base de datos local para tests, Tu fichero .env debe ser así:

`DJANGO_SUPERUSER_USERNAME=buttuser`

`DJANGO_SUPERUSER_EMAIL=buttuser@example.com`

`DJANGO_SUPERUSER_PASSWORD=buttpass`

`# SUPABASE_DB_NAME=postgres`

`# DB_PASSWORD=dbpass`

`# SUPABASE_DB_USER=postgres.vvuuskttcvvmnvynxuqx`

`# DB_HOST=aws-0-eu-north-1.pooler.supabase.com`

`# DB_PORT=6543  `

`# .env file for LOCAL testing`

    `SUPABASE_DB_NAME=testdb`

    `SUPABASE_DB_USER=testuser`

    `DB_PASSWORD=testpassword`

    `DB_HOST=localhost`

    `DB_PORT=5433`

¡¡¡ojo!!! postgres, por defecto, corre en el puerto 5432 de tu máquina, pero yo lo tengo corriendo en mi máquina en el puerto 5433 porque WSL da problemas y detecta el puerto 5432 como ocupado aunque en realidad no  lo esté. De modo que comprueba en que puerto está corriendo postgres en tu máquina y escribe ese valor en la última línea (DB_PORT=5433)

### CUANDO TERMINES DE HACER LOS TESTS RECUERDA COMENTAR LOS VALORES DE LA BASE DE DATOS DE TESTS Y DESCOMENTAR LOS DE LA Supabase:

`DJANGO_SUPERUSER_USERNAME=buttuser`

`DJANGO_SUPERUSER_EMAIL=buttuser@example.com`

`DJANGO_SUPERUSER_PASSWORD=buttpass`

` SUPABASE_DB_NAME=postgres`

` DB_PASSWORD=dbpass`

` SUPABASE_DB_USER=postgres.vvuuskttcvvmnvynxuqx`

` DB_HOST=aws-0-eu-north-1.pooler.supabase.com`

` DB_PORT=6543  `

`# .env file for LOCAL testing`

 #   `SUPABASE_DB_NAME=testdb`

 #   `SUPABASE_DB_USER=testuser`

 #   `DB_PASSWORD=testpassword`

 #   `DB_HOST=localhost`

 #   `DB_PORT=5433`