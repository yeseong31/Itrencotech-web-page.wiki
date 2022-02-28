## 1. Heroku 설치
* Django Project 배포에 필요한 Heroku 관련 패키지를 설치한다.
* 가상 환경에 들어가 다음의 명령어를 cmd 창 또는 Pycharm 내 Terminal 창에 입력한다.

  ```
  pip install dj-database-url
  pip install psycopg2-binary
  pip install gunicorn
  pip install whitenoise
  ```

* 위의 명령어들이 필요한 이유는 다음과 같다.
  * `dj-database-url`과 `psycopg2-binary`는 Heroku의 DB인 **postgresql**을 위한 패키지를 구성한다.
  * `gunicorn`은 Heroku를 통한 프로젝트의 배포를 위해 필요한 패키지이다.
  * `whitenoise`는 static 파일의 사용을 위한 **MiddleWare**이다.

## 2. requirements.txt 갱신
* 다음의 명령어로 requirements.txt의 내용을 갱신한다.

  ```
  pip freeze > requirements.txt
  ``` 

* 다른 사용자에 의해 변경된 설정을 프로젝트에 반영하기 위해서는 다음의 명령어를 사용한다.

  ```
  pip install -r requirements.txt
  ```

## 3. settings.py 설정
* 프로젝트를 배포하기 위해서는 내부에서 사용하는 민감한 정보들을 감출 필요가 있다.
* 코드 변경에 앞서 우리 프로젝트에서는 config/my_settings.py도 함께 사용하므로 설정에 유의하자.
* config/settings.py의 코드를 다음과 같이 변경 및 추가한다.

  * config/settings.py
  > ```python
  > import os
  > 
  > ...
  > 
  > # SECURITY WARNING: don't run with debug turned on in production!
  > # DEBUG = True
  > DEBUG = bool(os.environ.get('DJANGO_DEBUG', True))
  > 
  > ...
  > 
  > MIDDLEWARE = [
  >     'whitenoise.middleware.WhiteNoiseMiddleware',
  >      ...
  > ]
  > 
  > ...
  > 
  > # 맨 마지막에 추가
  > # Heroku Database settings
  > db_from_env = dj_database_url.config(conn_max_age=500)
  > DATABASES['default'].update(db_from_env)
  > ```

* SECRET_KEY의 경우 config/my_settings.py로 이동하여 별도의 설정을 해준다.
* 본인의 SECRET_KEY를 `os.environ.get()` 함수의 두 번째 매개변수에 입력하면 된다.

  * config/my_settings.py
  > ```python
  > # SECURITY WARNING: keep the secret key used in production secret!
  > SECRET_KEY = os.environ.get('DJANGO_SECRET_KEY', '') 
  > ```

## 4. Procfile 생성
* Heroku에서 프로젝트를 돌리기 위해서는 Procfile이 필요하다.
* 프로젝트의 최상위 디렉터리에 **Procfile 파일**을 만들어 준다.
  * README.md, requirements.txt와 같은 위치에 생성
  * 자세한 내용은 [The Procfile](https://devcenter.heroku.com/articles/procfile) 참고
* 주의할 점으로 Procfile은 _**확장자가 없는 파일**_로 생성해야 한다.

  ```
  web: gunicorn config.wsgi --log-file -
  ```
  <img width="1000" alt="image" src="https://user-images.githubusercontent.com/66625672/155945125-2e973ef0-c53c-4309-89f5-9c244b918911.png">


 
  
 
  
