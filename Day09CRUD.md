CRUD
====
### Model Manager
* 데이터베이스 질의 인터페이스를 제공
* 디폴트 Manager 로서 ModelCls.objects 가 제공
```
    ModelCls.objects.all() # 특정 모델의 전체 데이터 조회
    ModelCls.objects.all().order_by('-id')[:10] # 특정 모델의 최근 10개 데이터 조회
    ModelCls.objects.create(title="New Title") # 특정 모델의 새 Row 저장
```
### QuerySet 
* SQL 을 생성해주는 인터페이스
* Model Manager 를 통해, 해당 Model 에 대한 QuerySet 을 획득
* Post.objects.all() 는 "SELECT * FROM post;" 와 같은 SQL을 생성하여, 데이터베이스로의 질의를 수행
* Post.objects.create(...) 는 "INSERT INTO ...;" 와 같은 SQL을 생성하여, 데이터베이스로의 질의를 수행
* **Chaining 지원 : QuerySet 수행 리턴값이 다시 QuerySet**

django shell_puls 불러오기  
    python manage.py shell_plus

```
    In [2]: from django.db import connection
    In [7]: Post.objects.all()
    Out[7]: <QuerySet [<Post: Post object>, <Post: Post object>, <Post: Post object>, <Post: Post object>]>
    #sql 문보기
    In [8]: connection.queries[-1]
    Out[8]: 
    {'sql': 'SELECT "blog_post"."id", "blog_post"."author", "blog_post"."title", "blog_post"."content", 
    "blog_post"."tags", "blog_post"."lnglat", "blog_post"."status", "blog_post"."created_at", "blog_post"."updated_at" 
    FROM "blog_post" LIMIT 21',
     'time': '0.001'}
    In [9]: Post??
    In [10]: Post.objects.create(author='관리자', title='테스트 제목', content='테스트 내용'
        ...: , status='d')
    #queryset으로 데이터베이스 질의 수행
    Out[10]: <Post: Post object>
```
아래와 같은 QuerySet에서 Post object부분을 제목으로 보고싶다면  
    <QuerySet [<Post: Post object>, <Post: Post object>, <Post: Post object>, <Post: Post object>]>
blog/models.py class Post 추가  
```
    def __str__(self):
        return self.title
```
터미털창 재시작
```  
    Post.objects.all()
    Out[1]: <QuerySet [<Post: "가성비로 끝장본다" AMD 라이젠 5 PC 추천견적>, <Post: 시리즈IT 최신 기술 동향 2년 설치해보니>, 
    <Post: 제목>, <Post: 시리즈새로운 기능 OPEN 소식 누구나 쉽고 예쁘게 글을 쓸 수 있는 SmartEdit>]>
    In [7]: for post in Post.objects.all():
       ...:     print(post)
       ...:     
    "가성비로 끝장본다" AMD 라이젠 5 PC 추천견적
    시리즈IT 최신 기술 동향 2년 채운 소프트웨어 업데이트, 갤럭시노트5 누가 설치해보니
    제목
    시리즈새로운 기능 OPEN 소식 누구나 쉽고 예쁘게 글을 쓸 수 있는 SmartEditor 3.0을 오픈했습니다!
    테스트 제목
```
**print(post) # -> str(post) -> post.__str__()**

1000개의 게시글 생성
```
    In [8]: import random
    In [9]: for i in range(1000):
       ...:     status = random.choice(['d', 'p', 'w'])
       ...:     Post.objects.create(author='관리자', title='제목 #{}'.format(i), content='테스트 내용', status=
       ...: status)
```
filter and조건으로 검색
```
    In [11]: Post.objects.filter(title__icontains='1') #ignore case 영대소문자 구분하지않고 지정된 문자가 포함되어있다면
    Out[11]: <QuerySet [<Post: 제목 #1>, <Post: 제목 #10>, <Post: 제목 #11>, <Post: 제목 #12>, <Post: 제목 #13>목 #14>, 
    <Post: 제목 #15>, <Post: 제목 #16>, <Post: 제목 #17>, <Post: 제목 #18>, <Post: 제목 #19>, <Post: 제st: 제목 #31>, <Post: 
    제목 #41>, <Post: 제목 #51>, <Post: 제목 #61>, <Post: 제목 #71>, <Post: 제목 #81>, <P, <Post: 제목 #100>, '...(remaining 
    elements truncated)...']>

    In [13]: Post.objects.filter(title__icontains='1', title__endswith='3') # 1이 포함되어있고 3으로 끝난다면
    Out[13]: <QuerySet [<Post: 제목 #13>, <Post: 제목 #103>, <Post: 제목 #113>, <Post: 제목 #123>, <Post: 제목 st: 제목 
    #143>, <Post: 제목 #153>, <Post: 제목 #163>, <Post: 제목 #173>, <Post: 제목 #183>, <Post: 제목 #19목 #213>, <Post: 제목 
    #313>, <Post: 제목 #413>, <Post: 제목 #513>, <Post: 제목 #613>, <Post: 제목 #713>, <P3>, <Post: 제목 #913>]>

    In [18]: Post.objects.filter(title__icontains='1').exclude(title__endswith='3') # 1이 포함되어있고 3으로 끝나지않는것만
    Out[18]: <QuerySet [<Post: 제목 #1>, <Post: 제목 #10>, <Post: 제목 #11>, <Post: 제목 #12>, <Post: 제목 #14>목 #15>, 
    <Post: 제목 #16>, <Post: 제목 #17>, <Post: 제목 #18>, <Post: 제목 #19>, <Post: 제목 #21>, <Post: 제st: 제목 #41>, <Post: 
    제목 #51>, <Post: 제목 #61>, <Post: 제목 #71>, <Post: 제목 #81>, <Post: 제목 #91>, <P>, <Post: 제목 #101>, '...
    (remaining elements truncated)...']>
```
or조건으로 검색  
```
    In [19]: from django.db.models import Q
    In [20]: Post.objects.filter(Q(title__icontains='1') | Q(title__endswith='3'))
    Out[20]: <QuerySet [<Post: 제목 #1>, <Post: 제목 #3>, <Post: 제목 #10>, <Post: 제목 #11>, <Post: 제목 #12>, #13>, <Post: 
    제목 #14>, <Post: 제목 #15>, <Post: 제목 #16>, <Post: 제목 #17>, <Post: 제목 #18>, <Post: 제목t: 제목 #21>, <Post: 제목 
    #23>, <Post: 제목 #31>, <Post: 제목 #33>, <Post: 제목 #41>, <Post: 제목 #43>, <Po <Post: 제목 #53>, '...(remaining 
    elements truncated)...']>
```

QuerySet을 통해서 database로부터 가저오게되는데 언제 가져오는냐  
실제 데이터 Row 에 접근할 때, 데이터베이스에 쿼리 (Lazy하게 가져온다)  

| & 기타언어에서 비트연산자 || && 논리연산자

### blog.views.post_list 뷰에서 간단 검색 구현  
blog/views.py
```
from .models import Post

    def post_list(request):
        qs = Post.objects.all()
        return render(request, 'blog/post_list.html',
                  {
                       'post_list': qs,
                      })
```
post_list.html의 템플릿상에서 쓸기위해 포스트 리스트라는 이름의 랜더 세번째인자로 사전 변수형태로 넘긴다

blog/templates/blog/post_list.html
```
    <h1>AskDjango</h1>
    <p>안녕하세요. 여러분의 파이썬/장고 페이스메이커가 되겠습니다.</p>
    {%  for post in post_list %}
        <li>
            {{ post.id }}
            {{ post.title }}
            <small>by {{ post.author }}</small>
            <small>at {{ post.updated_at }} </small>
        </li>
    {% endfor %}
    <ul>
        <li>http://www.13.124.86.222:8000/blog/ 로 접속해보세요.</li>
```
장고 template문법임... 아직 따로 페이지네이션 처리를 하진않아 전체가 노출됨 
여기에 검색창을 하나만들고 쿼리를 연결하면 우리가 아는 검색창이 만들어짐  
blog/templates/blog/post_list.html 추가
```
    <form action="" method="get">
        <input type="text" name="q" value="{{ q }}"/>
        <input type="submit" value="검색"/>
    </form>
```
blog/views.py
```
    q = request.GET.get('q', '') #q가 있으면 가져오고 없으면 빈문자열가져옴
        if q:
            qs = qs.filter(title__contains=q)

        return render(request, 'blog/post_list.html',
                  {
                          'post_list': qs,
                          'q' : q,
                   })
```
### 데이터베이스에 특정 필드로 정렬 조건 추가
지정 조건으로 DB로부터 데이터를 Fetch  
```
# 지정 조건의 데이터 Row를 순회
for model_instance in queryset:
 print(model_instance)
# 지정 조건 내에서 특정 인덱스 데이터 Row를 Fetch
model_instance = queryset[0] # 갯수 밖의 인덱스를 요청할 경우 IndexError 예외 발생
model_instance = queryset[1]
# 특정 조건의 데이터 Row 1개 Fetch (1개!! 2개이상말고 1개!! 0개말고 1개!!)
model_instance = queryset.get(id=1)
model_instance = queryset.get(title='my title')
```
queryset.get  
* 해당 조건에 해당되는 데이터가 1개임을 기대
* 0개 매칭 : ModelCls.DoesNotExist 예외 발생
* 1개 매칭 : 정상적으로 처리
* 2개이상 매칭 : ModelCls.MultipleObjectsReturned 예외 발생

qureyset.first() 혹은 queryset.last()  
* 지정 조건 내에서 첫번째/마지막 데이터 Row를 Fetch
* 지정 조건에 맞는 데이터 Row가 없더라도, DoesNotExist 예외가 발생하지 않고, None을 반환  
```
    model_instance = queryset.first() # model instance 또는 None
    model_instance = queryset.last() # model instance 또는 None
```
### create  
```
    인스턴스 = ModelCls.objects.create(필드명1=값1, 필드명2=값2)
```
### update  
```
    queryset = Post.objects.all()
    queryset.update(tags="Python, Django") # 일괄 update 요청
```
### delete
```
    queryset = Post.objects.all()
    queryset.delete()
```

### django-debug-toolbar

현재 request/response 에 대한 다양한 디버깅 정보를 보여줍니다.  
SQLPanel을 통해 각 요청 처리 시에 발생한 SQL 내역 확인 가능  
웹서비스 성능과 직결 = 응답속도  
```
    pip install django-debug-toolbar
```
 프로젝트/settings.py
```
    INSTALLED_APPS = [..., "debug_toolbar"]
    MIDDLEWARE = ["debug_toolbar.middleware.DebugToolbarMiddleware", ...]
    #INTERNAL_IPS = ["127.0.0.1"] 기본설정?
    INTERNAL_IPS=['13.124.86.222']
    #아래 코드까지 추가 해줘야 툴바가 보임!!!
    def show_toolbar(request):
        return True
    DEBUG_TOOLBAR_CONFIG = {
        "SHOW_TOOLBAR_CALLBACK" : show_toolbar,
}
```
프로젝트/urls.py
```
    from django.conf import settings
    from django.conf.urls import include, url
    # 중략
    if settings.DEBUG:
    import debug_toolbar
    urlpatterns += [
    url(r'^__debug__/', include(debug_toolbar.urls)),
    ]
```
해당 페이지의 템플릿에 "<body>" 태그가 있어야만, djangodebug-toolbar html/script 가 주입됨  

requirements 문서를 만들어놓으면 좋음!!
requirements.txt
```
django==1.11.0
django-debug-toolbar
django-extenstions
ipython

```
아래 명령어를 통하여 편리하게 설치
```
    pip install -r requirements.txt 
```

git commit 파일명 -m "coment"


