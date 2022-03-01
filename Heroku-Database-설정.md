## 1. Heroku Dashboard 확인
* 앞서 [Heroku로 Django Project 배포](https://github.com/yeseong31/Itrencotech-web-page/wiki/Heroku%EB%A1%9C-Django-Project-%EB%B0%B0%ED%8F%AC)까지 수행한 상태에서 [Heroku Dashboard](https://dashboard.heroku.com/apps/)로 들어가<br/>
본인의 App을 확인해 보면 다음과 같이 App에 대한 전반적인 내용을 확인할 수 있다.

  ![image](https://user-images.githubusercontent.com/66625672/155992954-d819656f-93b9-4a02-ab85-a574b1766b3e.png)

* `Installed add-ons` ▶ `Configure Add-ons` 메뉴로 들어가 보면 Add-on 설정된 DB 정보를 살펴볼 수 있다.

  ![image](https://user-images.githubusercontent.com/66625672/155993381-9a62812f-7fd7-4bf9-a981-0b54d22b9270.png)

* 나같은 경우 위의 사진과 같이 ClearDB MySQL과 Heroku Postgres가 Add-on 된 상태였다.
  * 이유는 잘 모르겠지만 이전에 Heroku 설정 당시<br/>기존에 사용하던 MySQL에 대한 내용을 수정하지 않은 것이 영향이 있지 않았을까 싶다(물론 확실하진 않음).

* Add-on 된 DB에 대한 정보는 Terminal 창에서 `heroku addons` 명령어를 통해서도 확인할 수 있다.

  ![image](https://user-images.githubusercontent.com/66625672/155993820-f5869b48-f635-41ef-8673-c153a8f6179d.png)

* 우리 프로젝트에서는 MySQL을 사용했기 때문에 **ClearDB MySQL**만을 남겨두고, Heroku Postgres는 Detach 시켰다.

## 2. ClearDB MySQL 설정 값 확인
* App 메인 화면에서 `Settings` ▶ `Config Vars` ▶ `Reveal Config Vars`로 **CLEARDB_DATABASE_URL** 값을 확인한다. 

  ![image](https://user-images.githubusercontent.com/66625672/155997789-ef674a27-7641-468b-bb68-7aeb3dd303b1.png)

* 이 값은 **config/my_settings.py** 영역(우리 프로젝트 기준)을 수정하는 데 사용되므로 잘 기억해 놓자.

  ```
  mysql://[사용자이름]:[비밀번호]@[호스트]/[DB이름]?reconnect=true
  ```

## 3. my_settings.py 설정
* **CLEARDB_DATABASE_URL** 값을 통해 확인할 수 있는 정보는 다음의 4가지이다.
  * 사용자이름
  * 비밀번호
  * 호스트
  * DB이름

* 위의 4가지 값을 config/my_settings.py의 **DATABASES** 영역에 채워 넣는다.

  ```python
  """ config/my_settings.py """

  DATABASES = {
      'default': {
          'ENGINE': 'django.db.backends.mysql',
          # —————————— heroku ClearDB ——————————
          'NAME': '',           # DB이름
          'USER': '',           # 사용자이름
          'PASSWORD': '',       # 비밀번호
          'HOST': '',           # 호스트
          'PORT': '3306',       
          'OPTIONS': {
              'init_command': "SET sql_mode='STRICT_TRANS_TABLES'",
              'charset': 'utf8',
              'use_unicode': True,
          }
      }
  }
  ```

* **마이그레이션**을 통해 해당 DB에 프로젝트에 사용되는 테이블 등을 추가한다.

  ```
  python manage.py migrate
  ```

* 프로젝트의 변경 사항을 Heroku에 배포한다.

  ```
  git add .
  git commit -am "commit message"
  git push heroku master
  ```

* MySQL Workbench, HeidiSQL 등의 Tool을 통해 위의 4가지 정보를 이용하여 Connection을 시도한다.
* 성공적으로 Connection이 완료된다면 아래와 같이 DB 정보가 저장된 모습을 볼 수 있다.

  ![image](https://user-images.githubusercontent.com/66625672/155999690-c0e23750-714f-4a8b-960b-11f9689619b8.png)

  ![image](https://user-images.githubusercontent.com/66625672/156101132-98ef02f4-6687-439c-96b8-eeae9d6e0c51.png)


### ※ 중요 
* Django 프로젝트 수정에 앞서 위의 내용을 진행하기 위해서는 `mysqlclient` 라이브러리가 설치되어 있어야 함

  ```
  pip install mysqlclient
  ```  

* Heroku ClearDB 사용 시 Auto_increment와 관련하여 유의해야 할 점이 있음([ClearDB Auto_increment 증가 값 문제](https://github.com/yeseong31/Itrencotech-web-page/wiki/ClearDB-Auto_increment-%EC%A6%9D%EA%B0%80-%EA%B0%92-%EB%AC%B8%EC%A0%9C) 참고)