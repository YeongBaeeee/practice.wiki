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
 # 필드 SQL: "user_id" integer NOT NULL REFERENCES "auth_user" ("id")
class Profile(models.Model):
 user = models.OneToOneField(User) ***# 1/1***
 # 필드 SQL: "user_id" integer NOT NULL UNIQUE REFERENCES "auth_user" ("id")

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
