## 1. Heroku Dashboard 확인
* 앞서 [Heroku로 Django Project 배포](https://github.com/yeseong31/Itrencotech-web-page/wiki/Heroku%EB%A1%9C-Django-Project-%EB%B0%B0%ED%8F%AC)까지 수행한 상태에서 [Heroku Dashboard](https://dashboard.heroku.com/apps/)로 들어가<br/>
본인의 App을 확인해 보면 다음과 같이 App에 대한 전반적인 내용을 확인할 수 있다.

  ![image](https://user-images.githubusercontent.com/66625672/155992954-d819656f-93b9-4a02-ab85-a574b1766b3e.png)

* `Installed add-ons` ▶ `Configure Add-ons` 메뉴로 들어가 보면 Add-on 설정된 DB 정보를 살펴볼 수 있다.

  ![image](https://user-images.githubusercontent.com/66625672/155993381-9a62812f-7fd7-4bf9-a981-0b54d22b9270.png)

* 나같은 경우 위의 사진과 같이 ClearDB MySQL과 Heroku Postgres가 Add-on 된 상태였다.
  * 이유는 잘 모르겠지만 이전에 Heroku 설정 당시 기존에 사용하던 MySQL에 대한 내용을 수정하지 않은 것과<br/>
`dj-database-url`, `psycopg2-binary` 패키지 설치가 원인이지 않았을까 싶다(물론 확실하지는 않음).

* 이는 Terminal 창에서 `heroku addons` 명령어를 통해서도 확인할 수 있었다.

  ![image](https://user-images.githubusercontent.com/66625672/155993820-f5869b48-f635-41ef-8673-c153a8f6179d.png)

* 우리 프로젝트에서는 MySQL을 사용했기 때문에 **ClearDB MySQL**만을 남겨두고, Heroku Postgres는 Detach 시켰다.

## 2. ClearDB MySQL 설정 값 확인
* Add-on 되어 있는 ClearDB MySQL을 클릭하면 다음과 같이 NAVISITE라는 사이트로 이동된다.

  ![image](https://user-images.githubusercontent.com/66625672/155995124-9c0e35d3-e482-450b-a974-a6c585bc7a38.png)

* 이미 생성되어 있는 DB의 이름을 누른 뒤 System Information을 클릭해 보면 DB에 대한 Username과 Password 정보를 확인할 수 있다.

  ![image](https://user-images.githubusercontent.com/66625672/155995793-41d8c576-ed12-4609-98c1-3726367f06b2.png)

* 이 과정까지 해서 확인할 수 있는 정보는 다음의 세 가지이다.
  * DB 이름
  * Username
  * Password

## 3. my_settings.py 설정
* 위의 3가지 값을 config/my_settings.py의 DATABASES 영역에 적용한다.

  ```python
  DATABASES = {
      'default': {
          'ENGINE': 'django.db.backends.mysql',  # mysqlclient 라이브러리 설치
          # —————————— heroku ClearDB ——————————
          'NAME': '',           # database 이름
          'USER': '',           # user 이름
          'PASSWORD': '',       # 비밀번호
          'HOST': '',           # 호스트
          'PORT': '3306',       # Port 번호
          'OPTIONS': {
              'init_command': "SET sql_mode='STRICT_TRANS_TABLES'",
              'charset': 'utf8',
              'use_unicode': True,
          }
      }
  }
  ```
