Model Relationship Fields
=========================

포스팅과 댓글, 포스팅과 글쓴이, 포스팅과 카테고리 등의 정보를 RDBMS(Relational Database management System)  
에 저장하기 위해서는, Relation에 대한 이해가 필요관계가 있는 Record끼지 서로 연결(Link)  
* ForeignKey - 1:N 관계를 표현
* ManyToManyField - M:N 관계를 표현
* 중간 테이블이 생성되며, ForeignKey 관계로 참조
* OneToOneField - 1:1 관계를 표현

### 데이터베이스 정규화
* 정규화 : RDBMS 설꼐에서 중복을 최소화하게 데이터를 구조화하는 프로세스
* 충분히 정규화하지 않는다면, 중복 정보가 복수 개의 Row/Column에 혼재 
* Record 갱신/삭제 시에 관련 Row/Column에 대해서 처리되지 않을 경우, 논리적 모순 발생  
* 경우에 따라 비정규화 과정이 필요

### 1:N - 포스팅과 댓글
```
class Comment(models.Model):
    post = models.ForeignKey(Post) # Point!!
    author = models.CharField(max_length=50)
    massage = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```
blog/..../post_detail.html
```
<body>
...<생략>
<hr/>
<h3>Comment</h3>
<ul>
    <li>
    {% for comment in post.comment_set.all %}
        {{ comment.message }}
        <small>by {{ comment.author }}</small>
        <small>at {{ comment.updated_at }}</small>
    </li>
    {% endfor %}
</ul>
```
### 1:1 - User와 Profile  
Django 에서는 django.contrib.auth.models.User 모델을 기본 제공 우리가 admin을 사용할 수 있는 이유  
User에 대한 부가적인 정보(전화번호, 주소 등)를 저장하기 위해, Profile 모델을 1:1 관계로 설계 가능  

프로필을 만들기위해서 account라는 app을 하나 만듬

```
python manage.py startapp accounts
```
accounts/urls.py 파일 생성
```
from django.conf.urls import url

urlpatterns =[
]
```
project urls.py에 include  

models.py에 Profile 모델
```
from django.db import models
from django.contrib.auth.models import User

class Porfile(models.Model):
    user = models.OneToOneField(User) # Bad case
    phone_number = models.CharField(max_length=20)
    address = models.CharField(max_length=50)
```
마지막으로 admin.py
```
from django.contrib import admin
from .models import Porfile

@admin.register(Porfile)
class ProfileAdmin(admin.ModelAdmin):
    pass
```
이렇게 하나의 앱을 생성!!

### ForeignKey 와 OneToOneField의 차이
생성되는 필드명은 같으나 유일성의 차이  
class Post(models.Model):
 user = models.ForeignKey(User)    ***# 1/N***
  필드 SQL: "user_id" integer NOT NULL REFERENCES "auth_user" ("id")
class Profile(models.Model):
 user = models.OneToOneField(User) ***# 1/1***
  필드 SQL: "user_id" integer NOT NULL UNIQUE REFERENCES "auth_user" ("id")

#### ForeignKey
```
In [1]: Comment
Out[1]: blog.models.Comment
In [2]: comment = Comment.objects.first()
In [3]: from django.db import connection
In [4]: connection.queries[-1]
Out[4]: 
{'sql': 'SELECT "blog_comment"."id", "blog_comment"."post_id", "blog_comment"."author", "blog_comment"."massage", "blog_comment"."created_at", "blog_comment"."updated_at" FROM "blog_comment" ORDER BY "blog_comment"."id" ASC LIMIT 1',
 'time': '0.001'}
In [5]: comment.post_id
Out[5]: 4
In [6]: comment.post
Out[6]: <Post: 시리즈새로운 기능 OPEN 소식 누구나 쉽고 예쁘게 글을 쓸 수 있는 SmartEditor 3.0을 오픈했습니다!>
In [8]: connection.queries[-1]
Out[8]: 
{'sql': 'SELECT "blog_post"."id", "blog_post"."author", "blog_post"."title", "blog_post"."content", "blog_post"."tags", "blog_post"."lnglat", "blog_post"."status", "blog_post"."created_at", "blog_post"."updated_at" FROM "blog_post" WHERE "blog_post"."id" = 4',
 'time': '0.000'}
In [9]: print(comment.post)
시리즈새로운 기능 OPEN 소식 누구나 쉽고 예쁘게 글을 쓸 수 있는 SmartEditor 3.0을 오픈했습니다!
In [10]: print(Post.objects.get(id=comment.post_id))
시리즈새로운 기능 OPEN 소식 누구나 쉽고 예쁘게 글을 쓸 수 있는 SmartEditor 3.0을 오픈했습니다!
```

### auth.User 모델과 관계를 맺을 때
```
from django.conf import settings
from django.contrib.auth.models import User
# 방법1) 비추천
user = models.OneToOneField(User)
# 방법2) 비추천
user = models.OneToOneField('auth.User')
# 방법3) 추천
user = models.OneToOneField(settings.AUTH_USER_MODEL) # AUTH_USER_MODEL == auth.User
```
장고 사용자 인증에 사용되는 ***User모델 변경을 지원***


### ForeignKey.on_delete 옵션  
1측의 Row가 삭제될 경우, N측의 Row의 처리에 대한 동작을 지정(1:N관계 포스팅과 댓글)  
* ***CASCADE : 연결된 Row 를 일괄 삭제 (디폴트 동작)***  # 보통 이정도면 충분 
* PROTECT : ProtectedError 예외를 발생시키며, 삭제 방지  
* SET_NULL : null=True 설정이 되어있을 때, 삭제되면 해당 필드를 null 설정  
* SET_DEFAULT : 필드에 지정된 디폴트값으로 설정  
* SET : 값이나 함수를 지정. 함수의 경우 호출결과값을 지정  

ForeignKey에서 related_name 지정의 필요성
1:N 관계에서 1측에서 N측으로 접근 시의 속성명 : 모델명소문자_set
# blog/models.py
```
class Post(models.Model):
 user = models.ForeignKey(settings.AUTH_USER_MODEL)
```
이때, 특정 user_instance의 Post목록
* blog.models.Post.objects.filter(user=user_instance)
* user_instance.post_set.all()  

#### Related_name
at shell_plus  
```
post = Post.ojects.first()
print(Comment.objects.filter=(post=post)) # 방법1
print(post.comment_set.all()) # 방법2
Comment.objects.create(post=post, author="관리자", message="댓글#3") # 첫번째 post에 댓글 1~3까지 등록
print(post.comment_set.all()) 실행하면
 <QuerySet [<Comment: 댓글#1>, <Comment: 댓글#2>, <Comment: 댓글#3>]>
```
author 필드 삭제, user 필드 추가
blog/mdoels.py
```
from django.conf import settings
 #... 생략
user = models.ForeignKey(settings.AUTH_USER_MODEL)
```
at shell_plus
```
In [1]: User
Out[1]: django.contrib.auth.models.User

In [2]: user = User.objects.first()

In [3]: user.post_set.all()
Out[3]: <QuerySet [<Post: 새로운 비즈니스 기회, ‘챗봇 구축가이드 A to Z’ 세미나 개최>, <Post: 제목 #4>, <Po2>, <Post: 제목 #1>, <Post: 제목 #0>, <Post: 테스트 제목>, <Post: 시리즈새로운 기능 OPEN 소식 누구나 쉽고 예 3.0을 오픈했습니다!>, <Post: 제목>, <Post: 시리즈IT 최신 기술 동향 2년 채운 소프트웨어 업데이트, 갤럭시노트D 라이젠 5 PC 추천견적>]>
In [6]: user.post_set.filter(title__icontains='챗봇')
Out[6]: <QuerySet [<Post: 새로운 비즈니스 기회, ‘챗봇 구축가이드 A to Z’ 세미나 개최>]>

```
user.post_set.all() 이 구문이 가능함 왜냐면 
account.models.Porfile.user(1) : blog.models.Post (N) 관계이기 때문!!! 
아직 명쾌하게 이해가 가지않지만 무슨말 하는지는 알겠음.  

#### related_name 이름 중복 발생
startapp shop 생성
models.py
```
class Post(models.Model):
    user = models.ForeignKey(settings.AUTH_USER_MODEL)
    message = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```
작성후 makegrations shop 해주면
```
(myvenv) ubuntu@ip-172-31-17-74:~/askdjango$ python manage.py makemigrations shop
SystemCheckError: System check identified some issues:

ERRORS:
blog.Post.user: (fields.E304) Reverse accessor for 'Post.user' clashes with reverse accessor for 'Post.user'.
        HINT: Add or change a related_name argument to the definition for 'Post.user' or 'Post.user'.
shop.Post.user: (fields.E304) Reverse accessor for 'Post.user' clashes with reverse accessor for 'Post.user'.
        HINT: Add or change a related_name argument to the definition for 'Post.user' or 'Post.user'.
```
이런 error가 뜸 
* user_instance.post_set 은 어떤 앱 (blog/shop) 의 Post인가?
* related_name이 중복되지 않도록 지정을 해야만, makemigrations 명령이 동작  
* 외래키 foreignkey설정시 이인자를 설정
# blog/models.py
```
class Post(models.Model):
 user = models.ForeignKey(settings.AUTH_USER_MODEL, related_name='blog_post_set')
```
# shop/models.py
```
class Post(models.Model):
 user = models.ForeignKey(settings.AUTH_USER_MODEL, related_name='shop_post_set')
```
* 혹은 related_name을 쓰지 않도록 지정도 가능 : "+"  
   * 포기하는 것임 => user.post_set.all()이렇게 안쓰겠다.
   * shop.models.Post.objects.filter(user=user) 이렇게는 가능
* 중복이 된다면 한쪽을 포기하던지 중복을 제거하던지 하는것.. 당연한거 아닌가...  
* save되지 않은 모델 인스턴스와 Relation은 불가  
   * ValueError: save() prohibited to prevent data loss due to unsaved related object
   * ValueError: "<Post: Post Object>" needs to have a value for field"post" before this many-to-many relationshiop can be used.
* Relation은 pk로 관계를 맺는데, 초기 save() 전에는 pk 미할당 상태
* pk는 primary key를 뜻하며, 현재 id필드가 primary key이다.

### ManyToManyField
```
# 사전작업 : 관련 Object 획득
post = Post.objects.first()
tag1 = Tag.objects.all()[0]
tag2 = Tag.objects.all()[1]
tag3 = Tag.objects.all()[2]
tag_qs = Tag.objects.all()[:3]
# 관계에 추가
post.tag_set.add(tag1)
post.tag_set.add(tag1, tag2)
post.tag_set.add(tag1, tag2, tag3)
post.tag_set.add(*tag_qs) #언팩문법?!
# 관계에서 제거
post.tag_set.remove(tag1)
post.tag_set.remove(*tag_qs)
```

#### 갯수 카운트하는 2가지 방법
```
from blog.models import Post
from django.db import connection

# 방법1) len(QuerySet) - 모든 Record를 메모리에 로드하여, 카운트
# 'SELECT "blog_post"."id", "blog_post"."title", "blog_post"."content",
# "blog_post"."tags", "blog_post"."lnglat", "blog_post"."created_at",
# "blog_post"."test_field" FROM "blog_post"

print(len(Post.objects.all()))

# 방법2) QuerySet.count() - 해당 Record갯수를 DB에게 질의   --- 추천!!!!
# 'SELECT COUNT(*) AS "__count" FROM "blog_post"

print(Post.objects.all().count()) 
```