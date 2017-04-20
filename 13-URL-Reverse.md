URL Reverse
===========
urls.py 변경만으로 "각 뷰에 대한 URL"이 변경되는, 유연한 URL 시스템  
```
urlpatterns = [
 url(r'^blog/$', blog_views.post_list, name='post_list'),
 url(r'^blog/(?P<id>\d+)/$', blog_views.post_detail, name='post_detail'),
]
```  
"/blog/", "/blog/1/" 주소로 서비스하다가, 아래와 같이 변경하면  
```
urlpatterns = [
 url(r'^weblog/$', blog_views.post_list, name='post_list'),
 url(r'^weblog/(?P<id>\d+)/$', blog_views.post_detail, name='post_detail'),
]  
```
이제 "/weblog/", "/weblog/1/" 주소로 서비스하게 됩니다.  
### URL Reverse 의 혜택
* 개발자가 일일이 URL을 계산하지 않아도 됨
* URL이 변경되더라도, URL Reverse가 변경된 URL을 추적
  * 누락될 일이 없음!  
blog/urls.py
```
urlpatterns =[
    url(r'^$', views.post_list, name='post_list'),
    url(r'^(?P<id>\d+)$', views.post_detail, name='post_detail'),
]
```
blog/templates/blog/post_list.html
```
{% for post in post_list %}
    <li>
        {{ post.id }}
        <a href ="{% url "post_detail" post.id %}">
            {{ post.title }}
        </a>
        <small>by {{ post.author }}</small>
        <small>at {{ post.updated_at }} </small>
    </li>
{% endfor %}
```
이렇게 해도
> url(r'^dfsdfsdf(?P<id>\d+)$', views.post_detail, name='post_detail'),  
url 알아서 추적해서 링크를 잘 보여줌  
### URL Reverse를 수행하는 4가지 함수  
* reverse 함수 : 매칭 URL이 없으면 NoReverseMatch 예외 발생  return str
* resolve_url 함수 : 매칭 URL이 없으면 "인자 문자열"을 그대로 리턴  return str
  * 내부적으로 reverse 함수를 사용   
* redirect 함수 : 매칭 URL이 없으면 "인자 문자열"을 URL로 판단  return HR
  * 내부적으로 resolve_url 함수를 사용  
* url template tag : 내부적으로 reverse 함수가 사용  return str
blog:  <--- namespace  
```
    In [2]: from django.core.urlresolvers import reverse
    In [3]: reverse('blog:post_list')
    Out[3]: '/blog/'
    In [5]: reverse('blog:post_detail', args=[10])
    Out[5]: '/blog/10'
    In [6]: reverse('blog:post_detail', kwargs={'id':10})
    Out[6]: '/blog/10'
    In [8]: from django.shortcuts import resolve_url
    In [9]: resolve_url('blog:post_list')
    Out[9]: '/blog/'
    In [11]: resolve_url('blog:post_detail', 10)
    Out[11]: '/blog/10'
    In [12]: resolve_url('blog:post_detail', id=10)
    Out[12]: '/blog/10'
    In [14]: resolve_url('/hello/')
    Out[14]: '/hello/'
    In [15]: from django.shortcuts import redirect
    In [16]: redirect('blog:post_detail', 10)
    Out[16]: <HttpResponseRedirect status_code=302, "text/html; charset=utf-8", url="/blog/10">
```
최상위 주소에는 아직 아무것도 매칭 안되어있음 blog로 연결되도록 하고싶음.
project/urls.py
```
from django.shortcuts import redirect
from django.views.generic import RedirectView

#def root(request):
#    return redirect('blog:post_list')

urlpatterns = [
    #url(r'^$', root, name='root'),
    #url(r'^$', RedirectView.as_view(pattern_name='blog:post_list'), name='root'),
    url(r'^$', lambda r:redirect('blog:post_list'), name='root'),
```
### URL Reverse, 뷰 이름을 지정하는 2가지 방법  
여러 앱에서 같은 name을 지정할 경우, 우선순위에 있는 url로만 reverse가 수행  
그래서 <include() namespace>와 <url() name>의 조합으로 사용  
### 모델 클래스내 get_absolute_url 멤버함수  
resolve_url 함수는 가장 먼저 get_absolute_url 함수의 존재여부 를 체크하고, 존재하면 호출하며 그 리턴값으로 URL을 사용.  
```
In [4]: from blog.models import Post
In [5]: post = Post.objects.first()
In [7]: post
Out[7]: <Post: 새로운 비즈니스 기회, ‘챗봇 구축가이드 A to Z’ 세미나 개최>
In [8]: reverse('blog:post_detail', args=[post.id])
Out[8]: '/blog/1006'
In [10]: from django.core.urlresolvers import reverse
In [12]: from django.shortcuts import resolve_url
In [13]: resolve_url('blog:post_detail', post.id)
Out[13]: '/blog/1006'
In [14]: post.get_absolute_url()
Out[14]: '/blog/1006'
In [15]: resolve_url(post)
Out[15]: '/blog/1006'
```
resolve_url(post) 이게 제일 간단함 왜 가능한것인가.  
djanog git을 가보면(https://github.com/django/django/blob/master/django/shortcuts.py)
```
def resolve_url(to, *args, **kwargs):
    """
    Return a URL appropriate for the arguments passed.
    The arguments could be:
        * A model: the model's `get_absolute_url()` function will be called.
        * A view name, possibly with arguments: `urls.reverse()` will be used
          to reverse-resolve the name.
        * A URL, which will be returned as-is.
    """
    # If it's a model, use get_absolute_url()
    if hasattr(to, 'get_absolute_url'):
        return to.get_absolute_url()
```
get_absolute_url 함수가 있으면 사용함.. 그래서 가능하다~~~~   강추~~~  
CreateView, UpdateView (CBV)에 success_url을 제공하지 않을 경우,  
해당 model instance 의 get_absolute_url 주소로 이동이 가능한지체크하고, 이동이 가능할 경우 이동  

blog/views_cbv.py
```
from django.views.generic import CreateView
from .models import Post
from django import forms

# 원래는 별로도 blog/forms.py에 구현해야하지만, 안헷갈리게 하기위해.. 나중에 수정할듯?!
class PostForm(forms.ModelForm):
    class Meta:
        model = Post
        fields = '__all__'

class PostCreateView(CreateView):
    model = Post
    form_class  = PostForm
post_new = PostCreateView.as_view()
```
blog/urls.py 
> url(r'^cbv/new/$', views_cbv.post_new),  
blog/templates/blog/post_form.html
```
<form action="" method="post" enctype="multipart/form-data">
    {% csrf_token %}
    <table>
        {{ form.as_table }}
    </table>
    <input type="submit"/>
</form>
```
이렇게해서 /blog/cbv/new로 접속해서 양식을 작성후 제출하면, blog페이지로 이동되는것을 볼 수 있음.