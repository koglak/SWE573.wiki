## 1) Go File Menu in Pythonanywhere, find the path where your manage.py and db.sqlite3 documents. Copy the path!


![image](https://user-images.githubusercontent.com/24697147/158411511-cea34f5d-5d7c-4914-970c-21e9c5712cee.png)


## 2) Go your bash terminal and go the path you copied!

     cd /home/koglak/koglak.pythonanywhere.com

## 3) Install mysqlclient!

    pip install mysqlclient

## 4) Go to Databases Menu and Create your password!

Note that password. You will use it later!

## 5) Enter a database name:

![image](https://user-images.githubusercontent.com/24697147/158412572-44aabe51-7020-47e2-8c31-1721dca114c0.png)

## 6) Note marked informations!

![image](https://user-images.githubusercontent.com/24697147/158413049-714bd9ec-19cb-404b-be91-da2cb95c4ec9.png)


## 7) Find your setting.py file in file menu and click it!

![image](https://user-images.githubusercontent.com/24697147/158412230-587a09c2-2e01-4728-84be-94acbdd35d88.png)

## 8) Find your database code. It supposed to be like below

![image](https://user-images.githubusercontent.com/24697147/158413232-027091ce-dbf8-4609-a944-080662ab843e.png)


## 9) Update your code!

```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'koglak$default',  
        'USER': 'koglak',
        'PASSWORD': '123456', #use your password here!
        'HOST': 'koglak.mysql.pythonanywhere-services.com',
        'OPTIONS': {
            "init_command": "SET sql_mode='STRICT_TRANS_TABLES'",
        }
    }
}
```

## 10) Don't Forget to Save! 🥳 

![image](https://user-images.githubusercontent.com/24697147/158413470-0e097402-1fe2-4536-9dbc-ee6fe2950069.png)


