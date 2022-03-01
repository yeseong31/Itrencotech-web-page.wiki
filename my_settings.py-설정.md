## settings.py
* Django App 생성을 위해 `django-admin startproject [App이름] .` 명령어를 입력하면 5가지의 **.py** 파일이 생성된다.

  ![image](https://user-images.githubusercontent.com/66625672/156121749-a1f70abe-107f-4406-8b2d-55fb027092ee.png)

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

  ```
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

  ### 1. DATABASES
    * Heroku 관련 설정을 포함하고 있다. ([Heroku DB 설정](https://github.com/yeseong31/Itrencotech-web-page/wiki/Heroku-Database-%EC%84%A4%EC%A0%95) 참고)
  -
  * SECRET_KEY
    * settings.py의 SECRET_KEY를 my_settings.py에서 관리한다.
    * 이를 위해 settings.py의 내용을 일부 수정한다.
 
    


