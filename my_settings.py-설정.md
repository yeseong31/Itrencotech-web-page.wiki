## settings.py
* Django App 생성을 위해 `django-admin startproject [App이름] .` 명령어를 입력하면 5가지의 **.py** 파일이 생성된다.
  * __init__.py 파일
  * asgi.py 파일
  * settings.py 파일
  * urls.py 파일
  * wsgi.py 파일

* 이 중 **settings.py** 파일에는 프로젝트와 관련된 다양한 설정들이 저장된다. ([settings.py 살펴보기](https://hyun-am-coding.tistory.com/entry/settingspy-%EC%82%B4%ED%8E%B4%EB%B3%B4%EA%B8%B0) 참고)

* settings.py에 저장되는 내용 중에는 `SECRET_KEY`를 포함하여 개발 중에 추가되는 민감한 정보들이 포함될 수 있으므로<br/>
이 정보들이 GitHub에 Push되는 일이 없도록 신경을 써주어야 한다.

* 우리 프로젝트에서는 이러한 민감한 정보들이 공개되지 않도록 **my_settings.py** 파일로 분리하여 관리했다.

## settings.py 수정
* 코드 작성에 앞서 `.gitignore` 파일에 다음의 내용을 추가한다.

  ```
  """.gitignore"""
  
  my_settings.py

  ```

* my_settings.py에 추가되는 정보는 `DATABASES`, `SECRET_KEY`, `EMAIL`(추가 설정), 이렇게 3가지이다.
* 기존에 settings.py에서 관리하고 있던 정보들을 이곳으로 옮겨오기 위해 일부 코드 수정이 필요하다.

  ```python
  """settings.py"""
  import config.my_settings as my_settings    # App 이름이 'config'인 경우

  ...
  
  # SECURITY WARNING: keep the secret key used in production secret!
  SECRET_KEY = my_settings.SECRET_KEY

  ...

  # Database
  # https://docs.djangoproject.com/en/3.1/ref/settings/#databases
  DATABASES = my_settings.DATABASES

  ...
  ```

* 우리 프로젝트에서는 **이메일 인증번호 전송** 기능을 위해 `EMAIL` 설정을 추가하였으므로 이 내용도 수정한다.

  ```python
  """settings.py"""

  # Email
  EMAIL_BACKEND = my_settings.EMAIL['EMAIL_BACKEND']
  EMAIL_USE_TLS = my_settings.EMAIL['EMAIL_USE_TLS']
  EMAIL_PORT = my_settings.EMAIL['EMAIL_PORT']
  EMAIL_HOST = my_settings.EMAIL['EMAIL_HOST']
  EMAIL_HOST_USER = my_settings.EMAIL['EMAIL_HOST_USER']
  EMAIL_HOST_PASSWORD = my_settings.EMAIL['EMAIL_HOST_PASSWORD']
  SERVER_EMAIL = my_settings.EMAIL['SERVER_EMAIL']
  DEFAULT_FROM_EMAIL = EMAIL_HOST_USER  # 응답 메일 관련 설정
  ```

* 이외에도 감추고 싶은 정보들이 더 있다면 my_settings.py에서 관리할 수 있도록 코드를 수정해 준다.

## my_settings.py 작성
* settings.py와 같은 위치에 **my_settings.py** 파일을 생성한다.

  ![image](https://user-images.githubusercontent.com/66625672/156123417-0f0f46ed-77c8-40f1-a389-6c7ae18886e2.png)

* 이후 위에서 언급한 3가지 정보들에 대해 my_settings.py에 다음과 같이 작성한다.

  ```python
  DATABASES = {
      'default': {         
          'ENGINE': 'django.db.backends.mysql',   
          'NAME': '',                       # database 이름
          'USER': '',                       # user 이름
          'PASSWORD': '',                   # 비밀번호
          'HOST': '',                       # 호스트
          'PORT': '',                       # Port 번호
      }
  }  

  # SECURITY WARNING: keep the secret key used in production secret!
  SECRET_KEY = os.environ.get('DJANGO_SECRET_KEY', '')    # 본인의 SECRET_KEY를 두 번째 인자로 전달

  EMAIL = {
      'EMAIL_BACKEND': 'django.core.mail.backends.smtp.EmailBackend',
      'EMAIL_USE_TLS': True,               # TLS 보안 설정
      'EMAIL_PORT': '587',
      'EMAIL_HOST': 'smtp.gmail.com',
      'EMAIL_HOST_USER': '',               # 사용할 계정(이메일) 주소
      'EMAIL_HOST_PASSWORD': '',           # 계정 비밀번호
      'SERVER_EMAIL': '',                  # 서버 이름
      'REDIRECT_PAGE': 'http://127.0.0.1:8000/'
  }
  ```

-

## ※ 중요
* 우리 프로젝트는 Heroku 배포를 위해 [ClearDB 설정 과정](https://github.com/yeseong31/Itrencotech-web-page/wiki/Heroku-Database-%EC%84%A4%EC%A0%95#2-cleardb-mysql-%EC%84%A4%EC%A0%95-%EA%B0%92-%ED%99%95%EC%9D%B8)이 추가적으로 있으니 참고할 것

* `SECRET_KEY`의 경우 Django 프로젝트 생성 시 부여되는 본인의 고유한 `SECRET_KEY`를 입력할 것

* `EMAIL` 내의 `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`, `SERVER_EMAIL`는<br/>
각각 **계정(이메일) 주소**, **계정 비밀번호**, **서버 이름**을 나타내며, 본인의 이메일 설정을 추가해야 함
  
  * Gmail 계정 설정
    1. [Gmail PIP/IMAP 설정 창](https://mail.google.com/mail/u/2/?ogbl#settings/fwdandpop)으로 이동
    2. `IMAP 액세스` ▶ `IMAP 사용` 설정
    3. [보안 수준이 낮은 앱의 액세스](https://myaccount.google.com/lesssecureapps?pli=1&rapt=AEjHL4MITmHwbKkGYpUxWaAL3X7M4t2Iz-cEFdknOVLmm1A_RmVln8lQMG0tLj7IWZCCJT3XN_Lv__IKQetUn0dtFJrrTIEJWQ)를 `허용`으로 설정
