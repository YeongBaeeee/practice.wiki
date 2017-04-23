Cross-site request forgery
==========================
사이트 간 요청 위조 공격  
* 사용자가 의도하지 않게 게시판에 글을 작성하거나, 쇼핑을 하게 하는등의 공격
```
<!-- 공격자 사이트의 웹페이지에 접속하면, 그 즉시 site-victim.com에 새글쓰기 요청이
 사용자 모르게 전달됩니다. -->
    <body onload="document.attack_form.submit();">
     <form name="attack_form" method="post"
     action="http://site-victim.com/blog/post/new/">
     <input type="hidden" name="title" value="스팸 제목" />
     <input type="hidden" name="content" value="스팸 내용" />
     </form>
    </body>
```
### CSRF를 막기 위해 POST요청에 한해, csrf token 발급 및 체크  
POST요청에 한해 CsrfViewMiddleware를 통해 csrf token을 체크
  * Middleware란 client에서 URLconf에 맞게 view함수를 요청할때 호출되는 함수들을 가리킴  
* 체크 오류 시에는 403 Forbidden 응답
* GET요청에서는 csrf token이 불필요
```
    <form action="" method="post">
     {% csrf_token %} <!-- csrf token 발급 : POST요청에서는 필수 !!! -->
     <input type="text" name="title" />
     <textarea name="content"></textarea>
     <input type="submit" />
    </form>
```
csrf_token != 유저인증 Token  
대개 GET요청은 조회목적, POST요청은 추가/수정/삭제목적으로 사용  
### csrf_exempt 장식자
특정 뷰에 한해 csrf token 체크를 해제할려면, csrf_exempt 장식자 적용
* 기본 제공되는 보안기능이므로, 어쩔 수 없는 경우 (앱 API 기능을 제공하는 경우) 를 제외하고는 구지 제거하지 말자.
```
    from django.views.decorators.csrf import csrf_exempt
    @csrf_exempt
    def my_view(request):
     return HttpResponse('Hello world')
```
jquery에서 post요청 보낼때 jquery django csrf 구글신에게 물어보기 그럼 장고 도큐먼트가 나옴.  

HttpRequest and HttpResponse
============================
### HttpRequest 
* 클라이언트부터의 모든 요청 내용을 담고 있으며, 매 요청 시마다 뷰 함수의 첫번째 인자로 전달  
* CBV에서는 self.request로 요청
*HttpRequest objects 에서 폼 처리 관련 속성들
  * request.method : 요청의 종류, 무조건 "GET" 또는 "POST"
  * request.GET : GET인자, QueryDict 타입 (GET요청/POST요청 시)
  * request.POST : POST인자, QueryDict 타입 (POST요청 시)
  * request.FILES : POST업로드 파일 인자, MultiValueDict 타입
### MultiValueDict
동일 key의 다수 value를 지원하는 사전  
URL의 Query String은 같은 Key로서 다수 Value지정을 지원
 - name=Tom&name=Steve&name=Tomi
### QueryDict
수정 불가능한 (Immutable) MultiValueDict
#### MultiValueDict(dict)
동일 key의 다수 value를 지원하는 사전
```
>>> from django.utils.datastructures import MultiValueDict
>>> d = MultiValueDict({'name': ['Adrian', 'Simon'], 'position': ['Developer']})
>>> d['name']
'Simon'
>>> d.getlist('name')
['Adrian', 'Simon']
>>> d.getlist('doesnotexist')
[]
>>> d['name'] = 'changed'
>>> d
<MultiValueDict: {'name': ['changed'], 'position': ['Developer']}>
```
getlist함수로 중복된 이름의 값을 가져올 수 있다.  
#### QueryDict(MultiValueDict)
* 수정 불가능한 (Immutable) MultiValueDict
* 아래 코드는 Django Shell을 통해서 실행이 가능
```
>>> from django.http import QueryDict
>>> qd = QueryDict('name=Adrian&name=Simon&position=Developer', encoding='utf8')
>>> qd['name']
'Simon'
>>> qd.getlist('name')
['Adrian', 'Simon']
>>> qd['name'] = 'changed'
AttributeError: This QueryDict instance is immutable
```
### HttpResponse
뷰 함수의 리턴값으로서 HttpResponse의 인스턴스를 기대(Feat. Middleware)  
여러 Helper 함수를 통해 손쉽게 HttpResponse 인스턴스 생성  
(django.shortcuts.render, django.shortcuts.redirect,django.http.JsonResponse 등)  