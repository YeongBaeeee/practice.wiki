Class Based View Overview
=========================
## Class Based View (CBV) 
* 뷰의 정체는 호출가능한 객체 (Callable Object)
* CBV의 정체는 FBV를 만들어주는 클래스
* as_view 클래스함수를 통해 함수뷰를 생성
* 장고 기본 CBV 팩키지 위치 : django.views.generic
* CBV는 범용적 (generic) 으로 쓸 뷰
### 샘플) STEP 1 - FBV 버전
myapp/views_fbv.py
```
from django.shortcuts import get_object_or_404, render
def post_detail(request, id):
 post = get_object_or_404(Post, id=id)
 return render(request, 'blog/post_detail.html', {
 'post': post,
 })
def article_detail(request, id):
 article = get_object_or_404(Article, id=id)
 return render(request, 'blog/article_detail.html', {
 'article': article,
 })
```
### 샘플) STEP 2 - 함수를 통해, 뷰 생성 버전
```
def generate_view_fn(model):
 def view_fn(request, id):
 instance = get_object_or_404(model, id=id)
 instance_name = model._meta.model_name
 template_name = '{}/{}_detail.html'.format(model._meta.app_label, instance_name)
 return render(request, template_name, {
 instance_name: instance,
 })
 return view_fn
post_detail = generate_view_fn(Post)
article_detail = generate_view_fn(Article)
```
### 샘플) STEP 3 - CBV 형태로 컨셉만 구현한 버전
myapp/views_cbv.py
```
class DetailView(object):
 '이전 FBV를 CBV버전으로 컨셉만 간단히 구현. 같은 동작을 수행'
 def __init__(self, model):
 self.model = model
 def get_object(self, *args, **kwargs):
 return get_object_or_404(self.model, id=kwargs['id'])
 def get_template_name(self):
 return '{}/{}_detail.html'.format(self.model._meta.app_label, self.model._meta.model_name)
 def dispatch(self, request, *args, **kwargs):
 return render(request, self.get_template_name(), {
 self.model._meta.model_name: self.get_object(*args, **kwargs),
 })
 @classmethod
 def as_view(cls, model):
 def view(request, *args, **kwargs):
 self = cls(model)
 return self.dispatch(request, *args, **kwargs)
 return view
post_detail = DetailView.as_view(Post)
article_detail = DetailView.as_view(Article)
```
### 샘플) STEP 4 - 장고 기본 제공 DetailView CBV 쓰기
myapp/views_cbv2.py
```
from django.views.generic import DetailView
post_detail = DetailView.as_view(model=Post, pk_url_kwarg='id')
article_detail = DetailView.as_view(model=Article, pk_url_kwarg='id')
```
혹은 urls.py 내 이름을 id -> pk 로 변경하면
```
post_detail = DetailView.as_view(model=Post)
article_detail = DetailView.as_view(model=Article)
```
### 샘플) urls.py
myapp/urls.py0
```
from django.views.generic import DetailView
from .models import Post, Article
from . import views_fbv
from . import views_cbv
from . import views_cbv2
urlpatterns = [
 # views_fbv
 url(r'^posts/fbv/(?P<id>\d+)/$', views_fbv.post_detail),
 url(r'^articles/fbv/(?P<id>\d+)/$', views_fbv.article_detail),
 # views_cbv
 url(r'^posts/cbv/(?P<id>\d+)/$', views_cbv.post_detail),
 url(r'^posts/cbv/(?P<id>\d+)/$', views_cbv.DetailView.as_view(Post)),
 url(r'^articles/cbv/(?P<id>\d+)/$', views_cbv.article_detail),
 url(r'^articles/cbv/(?P<id>\d+)/$', views_cbv.DetailView.as_view(Article)),
 # views_cbv2
 url(r'^posts/cbv2/(?P<id>\d+)/$', views_cbv2.post_detail),
 url(r'^posts/cbv2/(?P<id>\d+)/$', DetailView.as_view(Post)), # views_cbv2 뷰 참조없음
 url(r'^articles/cbv2/(?P<id>\d+)/$', views_cbv2.article_detail),
 url(r'^articles/cbv2/(?P<id>\d+)/$', DetailView.as_view(Article)), # views_cbv2 뷰 참조없음
]
```
### 기본 제공 CBV
* Generic Display Views 
  * ListView, DetailView
* Generic Editing Views 
  * FormView, CreateView, UpdateView, DeleteView
* Generic Date Views 
  * ArchiveIndexView, YearArchiveView, MonthArchiveView,WeekArchiveView, DayArchiveView, TodayArchiveView, DateDetailView

## Generic Display Views 
###ListView 
[GET 요청] 지정 모델에 대한 전체 목록을 조회  
* paginate_by 옵션 : 페이지당 갯수 지정
* 디폴트 템플릿 경로 : “앱이름/모델명소문자_list.html”
* 디폴트 context object name : "모델명소문자_list"
  * ex) post_list, comment_list, tag_lis
myapp/views.py
```
from django.views.generic import ListView
post_list = ListView.as_view(model=Post) # 1안) 페이징 없이, 전체
post_list = ListView.as_view(model=Post, paginate_by=10) # 2안) 페이징당 10개씩 노출
# myapp/urls.py
urlpatterns = [
 url(r'^posts/$', views.post_list),
]
<!-- myapp/templates/myapp/post_list.html -->
<ul>
 {% for post in post_list %}
 <li>{{ post.title }}</li>
 {% endfor %}
</ul>
```
### DetailView 
[GET 요청] 지정 pk 혹은 slug의 모델 인스턴스에 대한 Detail  
* 디폴트 템플릿 경로 : “앱이름/모델명소문자_detail.html”
* 디폴트 context object name : "모델명소문자"
* ex) post, comment, tag
myapp/views.py
```
from django.views.generic import DetailView
post_detail = DetailView.as_view(model=Post)
# myapp/urls.py
urlpatterns = [
 url(r'^posts/(?P<pk>\d+)/$', views.post_detail),
]
<!-- myapp/templates/myapp/post_detail.html -->
<h1>{{ post.title }}</h1>
{{ post.content|linebreaks }}
```
## Generic Editing Views 
### CreateView / UpdateView
[GET/POST 요청] ModelForm을 통해 Model Instance를 생성/수정  
* model 옵션 (필수)
* form_class 옵션 : 미제공시, ModelForm 생성/적용
* fields 옵션 : form_class 미제공 시, 지정 field에 대해서만 Form 처리
* success_url 옵션 : 제공하지 않을 경우, model_instance.get_absolute_url() 획득을 시도
* 디폴트 템플릿 경로 : "앱이름/모델명소문자_form.html"
* GET 요청 : 입력 Form을 보여주고, 입력이 완료되면 같은 URL (즉 같은 뷰) 로 POST요청
* POST 요청 : 입력받은 POST데이터에 대해 유효성 검사를 수행하고
  * invalid 판정 시 : Error가 있으면 다시 입력Form을 보여줍니다.
  * valid 판정 시 : 데이터를 저장하고, success_url 로 이동
베이스 코드  
myapp/models.py
```
from django.db import models
class Post(models.Model):
 title = models.CharField(max_length=100)
 def get_absolute_url(self):
 return reverse('myapp:post_detail', args=[self.id])

myapp/views.py
```
post_detail = DetailView.as_view(model=Post)
```
myapp/urls.py
```
urlpatterns = [
 url(r'^(?P<id>\d+)/$', views.post_detail, name='post_detail'),
]
```
valid 판정을 받으면, 저장하고 post.get_absolute_url() 주소로 이동   
myapp/views.py
```
from django.views.generic import CreateView, UpdateView
from .models import Post
post_new = CreateView.as_view(Post)
post_edit = UpdateView.as_view(Post)
```
myapp/urls.py
```
urlpatterns = [
 url(r'^new/$', views.post_new, name='post_new'),
 url(r'^(?P<id>\d+)/edit/$', views.post_edit, name='post_edit'),
]
```
HTML 템플릿은 FBV에서와 동일합니다.  
```
<!-- myapp/templates/myapp/post_form.html -->
<form action="" method="post">
 {% csrf_token %}
 <table>
 {{ form.as_table }}
 </table>
 <input type="submit" />
</form>
```
### DeleteView
[GET/POST 요청] 지정 Model Instance 삭제확인 및 삭제  
* model 옵션 (필수)
* success_url 옵션 (필수)
* 디폴트 템플릿 경로 : "앱이름/모델명소문자_confirm_delete.html"
* GET 요청 : 삭제의사를 물어봅니다.
* POST 요청 : 삭제를 수행하고, 지정된 success_url 로 이동합니다.
myapp/views.py
```
from django.views.generic import DeleteView
from .models import Post
# valid판정받고 저장되면, post.get_absolute_url() 주소로 이동
post_delete = DeleteView.as_view(Post,
 success_url=reverse_lazy('myapp:post_list'))
```
myapp/urls.py
```
urlpatterns = [
 url(r'^(?P<id>\d+)/delete/$', views.post_delete, name='post_delete'),
]
```
<!-- myapp/templates/myapp/post_confirm_delete.html -->  
```
<form action="" method="post">
 {% csrf_token %}
 <p>
 정말 삭제하겠습니까?
 </p>
 <input type="submit" value="삭제하겠습니다." />
</form>
```
## reverse_lazy
### reverse_lazy
* 모듈 import 시점에 url reverse가 필요할 때 사용
* 전역변수/클래스변수
ex) Class 선언 시에
myapp/views.py
```
from django.views.generic import CreateView
from django.urls import reverse_lazy
from .models import Post
class PostCreateView(CreateView):
 model = Post
 success_url = reverse_lazy('blog:post_list') # !!!
 def form_valid(self, form):
 post = form.save(commit=False)
 post.ip = self.request.META['REMOTE_ADDR']
 post.user_agent = self.request.META['HTTP_USER_AGENT']
 return super().form_valid(form)
```
ex) django settings module 에서
myproj/settings.py
```
from django.urls import reverse_lazy
# LOGIN_URL = '/accounts/login/' # DO NOT
LOGIN_URL = reverse_lazy('login') # DO !!!
# LOGIN_REDIRECT_URL = '/accounts/profile/' # DO NOT
LOGIN_REDIRECT_URL = reverse_lazy('profile') # DO !!!
```