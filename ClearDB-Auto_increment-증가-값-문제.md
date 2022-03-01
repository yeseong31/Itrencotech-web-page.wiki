## Heroku ClearDB Auto_increment 문제
* 앞서 Django 프로젝트 배포를 위해 [Heroku 설정](https://github.com/yeseong31/Itrencotech-web-page/wiki/Heroku%EB%A1%9C-Django-Project-%EB%B0%B0%ED%8F%AC)과 MySQL 사용을 위한 [ClearDB 설정](https://github.com/yeseong31/Itrencotech-web-page/wiki/Heroku-Database-%EC%84%A4%EC%A0%95)을 진행했다.

* DB 설정이 정상적으로 완료된 상태에서 테이블에 데이터 삽입 시 다음과 같이 **id 값이 10씩 증가**하는 현상이 발생했다.

> `django_migrations` 테이블은 Django에 의해 기본적으로 생성되는 테이블이긴 하지만,<br/>
> `AUTO_INCREMENT` 속성의 애트리뷰트가 포함된 다른 테이블의 경우에도 상황은 마찬가지였다.
>  
> ![image](https://user-images.githubusercontent.com/66625672/156128170-a5ffbf2a-35ee-42e1-9c0e-2acd52fa3633.png)

* 아래의 쿼리문으로 데이터베이스 설정을 확인한 결과 `@@AUTO_INCREMENT_INCREMENT` 설정 값을 확인할 수 있었다.

  ```mysql
  SELECT @@AUTO_INCREMENT_INCREMENT;
  ```

  ![image](https://user-images.githubusercontent.com/66625672/156129079-3df3e5d7-b44b-48dd-a4cd-756ca0dc21a2.png)

* 이에 다음의 쿼리문으로 설정 값을 1로 수정했지만, _데이터가 저장될 때 id 값이 증가하는 폭은 그대로였다._

  ```mysql
  SET @@AUTO_INCREMENT_INCREMENT=1;
  SELECT @@AUTO_INCREMENT_INCREMENT;
  ```

* 이 현상에 대해서는 [ClearDB FAQs](https://w2.cleardb.net/faqs/#general_16)에서 확인할 수 있다.
  * master 간 동일한 PK를 사용하지 않도록 ClearDB에서 조치를 취한 것일 뿐, 큰 문제가 있는 것을 아니라고 한다.

    > **When I use auto_increment keys (or sequences) in my database, they increment by 10 with varying offsets. Why?**
    >
    > ClearDB uses circular replication to provide master-master MySQL support. As such, certain things such as auto_increment keys (or sequences) must be 
    > configured in order for one master not to use the same key as the other, in all cases. We do this by configuring MySQL to skip certain keys, and by 
    > enforcing MySQL to use a specific offset for each key used. The reason why we use a value of 10 instead of 2 is for future development.

  * 여담으로 증가 폭을 **10**으로 설정한 이유는 **_미래의 발전_** 을 생각한 결과라고 한다.

## ※ 중요: 프로젝트 수정 사항
* 증가 폭이 10으로 고정된다는 것을 확인한 상태에서 우리 프로젝트에 대해 다시 생각해 봐야 할 부분이 있다.

* 프로젝트를 구성하면서 우리는 `python manage.py shell` 명령어를 통해 다음의 쿼리문들을 작성한 적이 있다.

  ```
  from itrencotech.models import Category
  q = Category(category_main='onlyidea', category_sub='product_design')
  q.save()
  q = Category(category_main='onlyidea', category_sub='machine_system_design')
  q.save()
  q = Category(category_main='onlyidea', category_sub='HW_mechanical_design')
  q.save()
  q = Category(category_main='prototyping', category_sub='3Dprinting')
  q.save()
  q = Category(category_main='prototyping', category_sub='mockup_CNC')
  q.save()
  q = Category(category_main='prototyping', category_sub='parts_CNC')
  q.save()
  q = Category(category_main='prototyping', category_sub='smart_digital_mold')
  q.save()
  q = Category(category_main='protoduction', category_sub='injection_mold')
  q.save()
  q = Category(category_main='protoduction', category_sub='injection_molding')
  q.save()
  q = Category(category_main='protoduction', category_sub='sheet_metal_bending')
  q.save()
  quit()
  ```

  ```
  from itrencotech.models import Portfolio, Category
  q = Portfolio(category_index=Category.objects.get(category_index=1), portfolio_img='12yC5SuZ6UMGO80Q53_QKCTn9-63XuUFE', content='제품 디자인 01')
  q.save()
  q = Portfolio(category_index=Category.objects.get(category_index=1), portfolio_img='1EYcvguLXWp4NLl0AvEfLmYDdraYjmSyN', content='제품 디자인 02')
  q.save()
  q = Portfolio(category_index=Category.objects.get(category_index=1), portfolio_img='1CGrsu_AINPreoAd6ytdeSl22I2rUJgh7', content='제품 디자인 03')
  q.save()
  ```

* 쿼리문의 결과로 `category` 테이블과 `portfolio` 테이블에 데이터들이 정상적으로 삽입되지만,
`category` 테이블의 경우 이들의 **인덱스 값**이 10씩 증가하는 형태로 나타나기 때문에 **_주문 과정_** 등에서 문제가 생길 수 있다.

  ![image](https://user-images.githubusercontent.com/66625672/156134765-2f9b1ee0-49b1-4803-ac27-7a590ca7f1c6.png)

* 따라서 위의 쿼리문 수행 직후 `category` 테이블에 저장된 인덱스 값을 아래처럼 원래 의도했던 값들로 수정하는 작업이 필요하다.

  ![image](https://user-images.githubusercontent.com/66625672/156135264-e34a7448-3380-4726-a667-f15e2373a525.png)

* DB Tool을 이용하거나 다음의 SQL 문을 쿼리 창에 입력하여 인덱스 값을 수정한다.

  ```mysql
  UPDATE `[호스트]`.`category` SET `category_index`='8' WHERE  `category_index`=71;
  ```
