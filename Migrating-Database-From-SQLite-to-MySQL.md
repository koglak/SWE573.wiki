Django has default database as SQLite. However, we will migrate database to MySQL.


## 1) Go to cmd and migrate your database.**

     python manage.py dumpdata > db.json

![image](https://user-images.githubusercontent.com/24697147/158037002-2835d05a-f231-4e09-bb5c-a0807af476aa.png)



## 2) Go to setting.py and edit code.

```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'djangodatabase',
        'USER': 'root',
        'PASSWORD': 'Nilufer12*',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```

## 3) Migrate your database

     python manage.py migrate


Note if you receive error:  No module named 'pymysql' then try below code.

     python -m pip install PyMySQL

     pip install mysqlclient


## 4) Open your shell

    python manage.py shell

## 5) Type below codes in same order.

    from django.contrib.contenttypes.models import ContentType

    ContentType.objects.all().delete()

    exit()

![image](https://user-images.githubusercontent.com/24697147/158037138-1ff592bc-2d94-4429-b47f-27ab4e4ad091.png)

## 6) Load Data

     python manage.py loaddata db.json

## 7) Run web on server

     python manage.py runserver

![image](https://user-images.githubusercontent.com/24697147/158037338-a4d9e215-cca7-409d-9517-3e2fdae0ba8e.png)
