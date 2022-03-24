## 1. Heroku 설치
* Django 프로젝트 배포에 필요한 Heroku 관련 패키지를 설치한다.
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
  * `whitenoise`는 static 파일의 사용을 위한 미들웨어이다.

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

  ```python
  """config/settings.py"""
  
  import os
  
  ...
  
  # SECURITY WARNING: don't run with debug turned on in production!
  # DEBUG = True
  DEBUG = bool(os.environ.get('DJANGO_DEBUG', True))
  
  ...
  
  MIDDLEWARE = [
      'whitenoise.middleware.WhiteNoiseMiddleware',
       ...
  ]
  
  ...
  
  # 맨 마지막에 추가
  # Heroku Database settings
  db_from_env = dj_database_url.config(conn_max_age=500)
  DATABASES['default'].update(db_from_env)
  ```

* SECRET_KEY의 경우 config/my_settings.py로 이동하여 별도의 설정을 해준다.
* 본인의 SECRET_KEY를 `os.environ.get()` 함수의 두 번째 매개변수에 입력하면 된다.

  ```python
  """config/my_settings.py"""
  
  # SECURITY WARNING: keep the secret key used in production secret!
  SECRET_KEY = os.environ.get('DJANGO_SECRET_KEY', '') 
  ```

## 4. Procfile 생성
* Heroku에서 프로젝트를 돌리기 위해서는 Procfile 파일이 필요하다.
* 프로젝트의 최상위 디렉터리에 **Procfile 파일**을 만들어 준다.
* 본 명령은 Heroku Dashboard에서도 확인할 수 있다.

  ```
  web: gunicorn config.wsgi --log-file -
  ```

  <img width="640" alt="image" src="https://user-images.githubusercontent.com/66625672/159842716-32ed802f-5bbb-49bc-ba16-2dbc25f12270.png">

### ※ 주의할 점
* **README.md**, **requirements.txt**와 같은 위치에 생성 ([The Procfile](https://devcenter.heroku.com/articles/procfile) 참고)
* Procfile은 **확장자가 없는 파일**로 생성해야 한다.
* 우리의 메인 프로젝트의 이름은 **config**이다.
  * 프로젝트 초기에 `django-admin startproject config .` 명령어로 App을 생성했기 때문 ([점프 투 장고 1-04](https://wikidocs.net/72377) 참고)

## 5. runtime.txt 생성
* Heroku 배포를 위해 runtime.txt 파일도 다음과 같이 생성해 준다.

  ```
  python-3.8.5
  ```

### ※ 유의할 점
* 우리 프로젝트는 Python 버전을 3.8.5를 기준으로 했기 때문에 위와 같이 runtime.txt를 구성했다.
* 해당 Python 버전이 배포판에 큰 영향을 주지는 않지만 모든 Heroku 관련 설정이 완료된 이후에<br/>
배포를 위해 `git push heroku master` 명령어를 입력하면 아래 사진과 같이 경고 문구가 출력된다.

    <img width="800" alt="image" src="https://user-images.githubusercontent.com/66625672/155956380-cd19fb50-2842-42e7-998d-299b82c970af.png">

* 이는 Heroku에서 지원하는 Python 버전이 지정되어 있기 때문이다. ([Specifying a Python version](https://devcenter.heroku.com/articles/python-support#specifying-a-python-version) 참고)
* 당장 문제가 되지 않는 설정이지만, 염두하고 있어야 할 부분인 듯하다.

## 6. Heroku 설치 및 로그인
* 먼저 본인의 운영체제에 맞는 [Heroku를 설치](https://devcenter.heroku.com/articles/getting-started-with-python#set-up)한다.
* 설치 후 다음의 명령어를 입력하여 Heroku 서비스에 로그인(회원가입) 한다.

  ```
  heroku login
  ```

* 로그인이 완료되면 다음의 명령어로 App을 생성한다.
* 이때 App의 이름은 Django 프로젝트의 이름이 아니라 **Heroku Dashboard에 등록되는 App의 이름**이다.
* 여기서는 App 이름을 **itrencotech-makeit**으로 한다.

  ```
  heroku create itrencotech-makeit
  ```

* 이후 [Heroku Dashboard](https://dashboard.heroku.com/apps)에 들어가면 등록한 이름의 App이 생성되어 있다.

  <img width="800" alt="image" src="https://user-images.githubusercontent.com/66625672/155956924-6022e48d-3f4b-4b38-a37e-dbed0367a1b2.png">

## 7. 배포
* `git remote`에 Heroku를 추가한다.

  ```
  heroku git:remote -a itrencotech-makeit
  ```

* 이는 `git remote -v`로 확인할 수 있다.

   <img width="800" alt="image" src="https://user-images.githubusercontent.com/66625672/155958407-92f7134b-f5db-40f0-b571-1800306e797a.png">

* 등록이 완료되었다면 Django 프로젝트의 내용을 Heroku로 Push한다.

  ```
  git add .
  git commit -am "commit message"
  git push heroku master
  ```

* 아직 DB에 프로젝트의 모델에 대한 설정이 없으므로 **마이그레이션**을 해준다.

  ```
  heroku run python manage.py migrate
  ```

* 관리자 계정이 필요하다면 아래 명령어를 사용하여 **슈퍼 유저**를 생성해 준다.

  ```
  heroku run python manage.py createsuperuser
  ```

* 정상적으로 Push가 완료되었다면 다음의 명령어로 배포된 버전을 브라우저로 열 수 있다.

  ```
  heroku open
  ```

### ※ 주의할 점
* `git push heroku master` 명령어 입력 시 아래와 같이 오류 문구가 출력될 수 있다.
    
  <img width="800" alt="image" src="https://user-images.githubusercontent.com/66625672/155964685-490e743a-e53e-4627-a81b-592c20a4072f.png">
  
* 위와 같은 오류가 발생한다면 다음의 명령어를 입력한 뒤 다시 `git push heroku master` 명령어를 실행한다.
    
  ```
  heroku config:set DISABLE_COLLECTSTATIC=1
  ```

* 정상적으로 배포가 완료되었다면 `DISABLE_COLLECTSTATIC` 값을 다시 원래 상태로 되돌려 놓는다.

  ```
  heroku config:unset DISABLE_COLLECTSTATIC
  ```

### ※ 추가
* `heroku ps` 명령어로 배포된 버전이 잘 돌아가고 있는지 확인할 수 있다.

  <img width="800" alt="image" src="https://user-images.githubusercontent.com/66625672/155962835-520c2578-f907-484e-8862-9dcfc39f1cff.png">

* `heroku ps:scale web=1` 또는 `heroku ps:scale web=0` 명령어로 스케일 조정 및 App 구동/정지가 가능하다.

* Heroku 내에서 Shell에 접속해야 하는 경우 `heroku run python manage.py shell` 명령어를 입력한다.

* 배포 버전의 **남은 할당량**을 확인해야 하는 경우 `heroku ps -a [App이름]` 명령어를 입력한다.

* 로그 확인은 `heroku logs --tail --app [App이름]` 명령어를 입력하면 된다.
