## settings.py
* Django 프로젝트 App 생성을 위해 `django-admin startproject [App이름] .` 명령어를 입력하면 아래 사진과 같이 5가지의 .py 파일이 생성된다.

  ![image](https://user-images.githubusercontent.com/66625672/156121749-a1f70abe-107f-4406-8b2d-55fb027092ee.png)

* 이 중 **settings.py** 파일에는 프로젝트와 관련된 다양한 설정들이 저장된다. ([settings.py 살펴보기](https://hyun-am-coding.tistory.com/entry/settingspy-%EC%82%B4%ED%8E%B4%EB%B3%B4%EA%B8%B0) 참고)

* settings.py에 저장되는 내용 중에는 `SECRET_KEY`를 포함하여 개발 중에 추가되는 민감한 정보들이 포함될 수 있으므로<br/>
이 정보들이 GitHub에 Push되는 일이 없도록 신경을 써주어야 한다.

* 우리 프로젝트에서는 이러한 민감한 정보들이 공개되지 않도록 **my_settings.py** 파일로 분리하여 관리했다.

## my_settings.py
* my_settings.py에 추가되는 정보는 다음의 3가지이다.
  * DATABASES
    - 


