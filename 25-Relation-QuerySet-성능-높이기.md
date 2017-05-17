select_related prefetch_related
===============================
### 웹서비스, 각 요청 반응속도에서의 병목
* 데이터베이스 : 아주 중요
  * DB로 전달/실행되는 SQL갯수를 줄이고
    * 절대적인 SQL갯수를 줄이고,
    * 조회 SQL의 경우 "JOIN"을 통해 쿼리갯수를 줄일 수 있음. (중요 이번에 주요하게 살펴 볼것임.)
  * 각 SQL의 성능/처리속도 최적화가 필요
* 로직의 복잡도 : 중요
* 프로그래밍 언어의 종류 : 대개는 미미
### DB단/파이썬단 조인을 통한 조회쿼리 성능 향상
HOW?  
* ForeignKey 혹은 OneToOneField 관계
  * QuerySet.select_related()
* ManyToManyField 혹은 ForeignKey의 reverse relation
  * QuerySet.prefetch_related()
## QuerySet.select_related()
### ForeignKey 혹은 OneToOneField 관계
```
from blog.models import Comment
qs = Comment.objects.all()
for comment in qs: # 첫 Fetch시에 DB 쿼리 : 1건
 print(comment) # 이미 로딩되어있기 때문에, 추가 DB 쿼리 없음.
 print(comment.post) # comment별로 post 획득을 위해 DB 쿼리 : N건
```
SQL 수행내역 : 1개 + Comment갯수  
-- 처음 1회 수행  
SELECT * FROM "blog_comment" ORDER BY "blog_comment"."id" DESC;  
 -- 매 comment마다 수행  
 SELECT * FROM "blog_post" WHERE "blog_post"."id" = 개별_post_id;  

sql구문을 확인하기위해서는 꼭 html파일에 바디 테그를 넣을것!!
실습 
```
In [1]: from blog.models import Post, Comment

In [2]: Post.objects.all()
Out[2]: <QuerySet [<Post: 당산역!!!>, <Post: 썸네일 테스트>, <Post: 업로드 테스트#1>, <Post: 업로드 테스트>st: 제목제목>, <Post: message framework test>, <Post: dfdf>, <Post: 안녕하세요>, <Post: 제목>, <Post: 새로운 구축가이드 A to Z’ 세미나 개최>, <Post: 제목 #4>, <Post: 제목 #3>, <Post: 제목 #2>, <Post: 제목 #1>, <Post시리즈새로운 기능 OPEN 소식 누구나 쉽고 예쁘게 글을 쓸 수 있는 SmartEditor 3.0을 오픈했습니다!>, <Post: 제목프트웨어 업데이트, 갤럭시노트5 누가 설치해보니>, <Post: "가성비로 끝장본다" AMD 라이젠 5 PC 추천견적>]>

In [3]: post_list = list(Post.objects.all())

In [4]: post_list
Out[4]: 
[<Post: 당산역!!!>,
 <Post: 썸네일 테스트>,
 <Post: 업로드 테스트#1>,
 <Post: 업로드 테스트>,
 <Post: 제목(수정)>,
 <Post: 제목제목>,
 <Post: message framework test>,
 <Post: dfdf>,
 <Post: 안녕하세요>,
 <Post: 제목>,
 <Post: 새로운 비즈니스 기회, ‘챗봇 구축가이드 A to Z’ 세미나 개최>,
 <Post: 제목 #4>,
 <Post: 제목 #3>,
 <Post: 제목 #2>,
 <Post: 제목 #1>,
 <Post: 테스트 제목>,
 <Post: 시리즈새로운 기능 OPEN 소식 누구나 쉽고 예쁘게 글을 쓸 수 있는 SmartEditor 3.0을 오픈했습니다!>,
 <Post: 제목>,
 <Post: 시리즈IT 최신 기술 동향 2년 채운 소프트웨어 업데이트, 갤럭시노트5 누가 설치해보니>,
 <Post: "가성비로 끝장본다" AMD 라이젠 5 PC 추천견적>]

In [5]: random.choice(post_list)
---------------------------------------------------------------------------
NameError                                 Traceback (most recent call last)
<ipython-input-5-8a533f64e831> in <module>()
----> 1 random.choice(post_list)

NameError: name 'random' is not defined

In [6]: import random

In [7]: random.choice(post_list)
Out[7]: <Post: 안녕하세요>

In [8]: random.choice(post_list)
Out[8]: <Post: 제목 #4>

In [9]: Comment??

In [10]: for i in range(30)
  File "<ipython-input-10-12658622c5fe>", line 1
    for i in range(30)
                      ^
SyntaxError: invalid syntax


In [11]: for i in range(30):
    ...:     comment = Comment()
    ...:     comment.post = random.choice(post_list)
    ...:     comment.author = "admin"
    ...:     comment.message = '벌크 댓글'
    ...:     comment.save()
    ...:     

In [12]: Comment.objects.all()
Out[12]: 
<QuerySet [<Comment: 첫번째 댓글>, <Comment: 그래픽카드 바꾸고 싶다>, <Comment: 홍홍이랑 더 넓은 곳으로 이사가고 싶어요~

삶에 욕심이 생김니다~>, <Comment: 댓글#1>, <Comment: 댓글#2>, <Comment: 댓글#3>, <Comment: 벌크 댓글>, <Coment: 벌크 댓글>, <Comment: 벌크 댓글>, <Comment: 벌크 댓글>, <Comment: 벌크 댓글>, <Comment: 벌크 댓글>, <Cment: 벌크 댓글>, <Comment: 벌크 댓글>, <Comment: 벌크 댓글>, <Comment: 벌크 댓글>, <Comment: 벌크 댓글>, <.(remaining elements truncated)...']>

In [13]: Comment.objects.all().count()
Out[13]: 36

```
### QuerySet.select_related()
ForeignKey/OneToOneField 관계에서 Lazy하게 쿼리하지 않고, INNER JOIN으로 쿼리할 수 있음.
```
from blog.models import Comment
qs = Comment.objects.all().select_related('post')
for comment in qs: # 첫 Fetch시에 DB 쿼리 : 1건
 print(comment) # 이미 로딩되어있기 때문에, 추가 DB 쿼리 없음.
 print(comment.post) # 첫 DB 쿼리 시에 이미 post record까지 로딩했기 때문에, 추가 DB 쿼리 없음.
```
SQL 수행내역 : 1개  
``
SELECT * FROM "blog_comment"
 INNER JOIN "blog_post" ON ("blog_comment"."post_id" = "blog_post"."id")
 ORDER BY "blog_comment";
```
외래키 혹은 1:1 필드 쓸때 잘 활용할것!!!  
## QuerySet.prefetch_related()
### ManyToManyField 혹은 ForeignKey의 reverse relation
```
from blog.models import Post
qs = Post.objects.all()
for post in qs:
 print(post)
 print(post.comment_set.all()) 외래키 리버스 릴레이션
 print(post.tag_set.all()) 메니투 메니 필드 이야기 하는것.
```
SQL 수행내역 : 1개 + Post갯수 * 2  
-- 처음 1회 수행  
SELECT * FROM "blog_post";  
-- 매 post마다 수행  
SELECT * FROM "blog_comment" WHERE "blog_comment"."post_id" = 개별_post_id;  
SELECT * FROM "blog_tag"  
 INNER JOIN "blog_post_tag_set" ON ("blog_tag"."id" = "blog_post_tag_set"."tag_id")  
 WHERE "blog_post_tag_set"."post_id" = 개별_post_id;  
### QuerySet.prefetch_related()
각 관계 별로 DB쿼리를 수행하고, 파이썬 단에서 조인을 수행  
```
from blog.models import Post
qs = Post.objects.prefetch_related('comment_set', 'tag_set').all()
for post in qs:
 print(post)
 print(post.comment_set.all())
 print(post.tag_set.all())
```
SQL 수행내역 : 3개  
-- post list 쿼리 : 1개  
SELECT * FROM "blog_post";  
-- comment list 쿼리 : 1개  
SELECT * FROM "blog_comment" WHERE "blog_comment"."post_id" IN (관련 post_id 목록);  
-- tag list 쿼리 : 1개  
SELECT * FROM "blog_tag"  
 INNER JOIN "blog_post_tag_set" ON ("blog_tag"."id" = "blog_post_tag_set"."tag_id")  
 WHERE "blog_post_tag_set"."post_id" IN (관련 post_id 목록);  
## django admin에 적용
### select_related
방법1) ModelAdmin.list_select_related 옵션 적용
```
class CommentAdmin(admin.ModelAdmin):
 list_select_related = ['post']
```
방법2) ModelAdmin.get_queryset 멤버함수 재정의를 통해 적용
```
class CommentAdmin(admin.ModelAdmin):
 def get_queryset(self, request):
 qs = super().get_queryset(request)
 return qs.select_related('post')
```
### prefetch_related
ModelAdmin.get_queryset 멤버함수 재정의를 통해 적용  
```
class PostAdmin(admin.ModelAdmin):
 def get_queryset(self, request):
 qs = super().get_queryset(request)
 return qs.prefetch_related('comment_set')
```