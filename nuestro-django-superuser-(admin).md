**todos los developers de este proyecto debemos poseer el usuario y contraseña para poder acceder al panel de admin** (http://localhost:8000/admin/ en tu navegador). Pero no podemos, por razones de seguridad, subir estos datos al repositorio de github. En los requisitos del proyecto se nos exige que usemos "Variables de entorno para datos sensibles". (¿[Qué son las variables de entorno](https://www.dreamhost.com/blog/environment-variables/)?)
Vamos a crear 3 variables de entorno: DJANGO_SUPERUSER_USERNAME, DJANGO_SUPERUSER_EMAIL y DJANGO_SUPERUSER_PASSWORD a las que vamos a signar los valores que elija el developer que cree este superuser. Este developer comunicará al resto los valores que ha elegido para que el resto de developers los guarde en su fichero .env (Este fichero no debe subirse DE NINGÚN MODO al repositorio remoto en GitHub. Como es un fichero oculto -comienza por '.'- nuestro git lo va a ignorar, ya que así lo hemos establecido en nuestro fichero .gitignore). Así pues cada developer debe crear un fichero .env que contenga estas 3 lineas:

```
DJANGO_SUPERUSER_USERNAME=value
DJANGO_SUPERUSER_EMAIL=value
DJANGO_SUPERUSER_PASSWORD=value
```

(donde 'value' serán los valores comunicados por el coder que creó el superuser y que será necesario introducir en el navegador cuando se desee acceder al panel admin)

el fichero .env debe ser creado por cada developer en la misma carpeta en que se encuentra el fichero manage.py. Django accede a los datos que contiene el fichero .env ya que cuando se ejecuta un comando de django (python manage.py ....) al comienzo del fichero manage.py se ha añadido la instrucción dotenv.load_dotenv()

*el modulo dotenv ha sido instalado con pip install python-dotenv y está incluído en el fichero requirements.txt (los coders tendrán pues que actualizar su entorno virtual para instalar este paquete ejecutando `pip install -r requirements.txt`)