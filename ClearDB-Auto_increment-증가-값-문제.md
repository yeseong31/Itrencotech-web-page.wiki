## Heroku ClearDB Auto_increment
* 앞서 Django 프로젝트 배포를 위해 [Heroku를 세팅](https://github.com/yeseong31/Itrencotech-web-page/wiki/Heroku%EB%A1%9C-Django-Project-%EB%B0%B0%ED%8F%AC)과 MySQL 사용을 위한 [ClearDB 설정](https://github.com/yeseong31/Itrencotech-web-page/wiki/Heroku-Database-%EC%84%A4%EC%A0%95)을 진행했다.

* DB Connection까지 모두 정상적으로 마친 상태에서 테이블에 데이터를 삽입하자 다음과 같이 id 값이 10씩 증가하는 현상이 발생했다.

> 아래 사진의 `django_migrations` 테이블은 Django에 의해 기본적으로 생성되는 테이블이긴 하지만,<br/>
> `AUTO_INCREMENT` 속성의 애트리뷰트가 포함된 테이블도 상황은 마찬가지였다.
>  
> ![image](https://user-images.githubusercontent.com/66625672/156128170-a5ffbf2a-35ee-42e1-9c0e-2acd52fa3633.png)

