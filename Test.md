# SSL 인증서
* HTTPS를 사용하기 위해서는 SSL 인증서가 필요하다.
* SSL 인증서를 발급 받는 방법은 다음과 같이 두 가지가 있다.

***

## 인증서 발급

#### 1. 공인된 인증기관(CA)에서 발급
* 이때 CA로부터 인증서를 발급받기 위해서는 **도메인 주소**가 필요하다는 불편함이 있다.

#### 2. 사설 인증서 발급 및 직접 인증서 생성
* 본 프로젝트에서는 _SSL 인증서를 직접 생성하는 방법_ 을 선택하여 진행했다.


## 인증서 생성

#### 1. 먼저 key 파일을 생성한다.
* cmd에는 openssl 명령어가 없어 **Git Bash**에서 진행했다.
* 프로젝트의 최상위 디렉터리에서 아래의 명령어를 입력한다.

`openssl genrsa 1024 > kodeal.key`
 
#### 2. 해당 key 파일을 가지고 crt 파일을 생성한다.

`openssl req -new -x509 -nodes -sha256 -days 265 -key kodeal.key > kodeal.crt`

#### 3. 생성한 key 파일과 crt 파일을 .gitignore에 추가한다.

![image](https://user-images.githubusercontent.com/66625672/155714946-5e75e4c8-8c35-4e98-bfd2-9465499fc717.png)

## Django 설정
#### 1. django-sslserver 설치

`pip install django-sslserver`

#### 2. settings.py 설정
* INSTALLED_APPS 내에 'sslserver'를 추가한다.

#### 3. 서버 실행
* 앞서 생성한 key 파일과 crt 파일을 이용하여 서버를 실행한다.

`python manage.py runsslserver 8001 --certificate kodeal.crt --key kodeal.key`

* 기존의 8000 포트는 서버 연결이 제대로 되지 않을 수 있으므로 8001 등 다른 포트로 연결한다.
* Chrome, Whale 등 브라우저 접속 시 **generate_204 오류**가 발생할 가능성이 있다.(https://tisiphone.tistory.com/282 참고)