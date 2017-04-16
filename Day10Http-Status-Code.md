HTTP Status Code
=================
##### 대표적 HTTP 응답 상태 코드
* 200 : 성공. 서버가 요청을 잘 처리했다. (OK)
* 302 : 임시 URL로 이동했다. (Redirect)
* 404 : 서버가 요청한 페이지를 찾을 수 없음. (Not Found)
* 500 : 서버 오류 발생 (Server Error)

> 예시
> * 내서버
>```
>[16/Apr/2017 11:27:15] "GET /blog/ HTTP/1.1" 200 151763
>      요청 시각  / 요청메소드 / 요청url/ 프로토콜 종류 / http status code / body 

* 1단계
  * 2단계
    * 3단계
    * 3단계
  * 2단계

###### status 200 으로 응답하기  
```
from django.http import HttpResponse, JsonResponse
from django.shortcuts import render

def view1(request):
 return HttpResponse('안녕하세요.')

def view2(request):
 return render(request, 'template.html')

def view3(request):
 return JsonResponse({'hello': 'world'})
```

###### status code 302 로 응답하기
```
from django.http import HttpResponseRedirect
from django.shortcuts import redirect, resolve_url

def view1(request):
 return HttpResponseRedirect('/blog/')

def view2(request):
 url = resolve_url('blog:post_list') # 후에 배울 URL Reverse 적용
 return HttpResponseRedirect(url)

def view3(request):  # view2를줄여서 숏컷형태로 나타낸것임
 return redirect('blog:post_list')
```
###### status code 404 로 응답하기
```
from django.http import Http404, HttpResponseNotFound
from django.shortcuts import get_object_or_404

def view1(request):
 raise Http404 # Exception Class  #return이 아니라 예외 발생임(raise)

def view2(request):
 post = get_object_or_404(Post, id=100) # 없는 id에 접근할 경우 Http404 예외 발생
 # 생략

def view3(request):
 return HttpResponseNotFound() # 잘 쓰지 않는 방법
```
###### status code 500 으로 응답하기
* 이는 서버에서 요청 처리 중에 예기치못한 오류 (코드오류, 설정오류) 가 발생할 경우
```
IndexError, KeyError, django.db.models.ObjectDoesNotExist, ... 등
from blog.models import Post

def view1(request):
 name = ['Tom', 'Steve'][100]
 # 생략

def view2(request):
 post = Post.objects.get(id=100) # 없는 id에 접근할 경우 Post.DoesNotExist예외가 발생
```

지정 Record가 없는 것은 서버오류가 아님! (1005게시물이 없는데 찾는것 처럼..) ~~이는 명확히 404 응답으로 처리~~
```
from blog.models import Post

def view1(request, id):
 try:
 post = Post.objects.get(id=id)
 except (Post.DoesNotExist, Post.MultipleObjectsReturned):
 raise Http404
 # 생략

def view2(request, id):
 try:
     post = Post.objects.filter(id=id)[0]
 except IndexError:
 raise Http404
 # 생략

post = get_object_or_404(Post, id=id)  # 아주 편한방법이다 이걸 쓰자

```