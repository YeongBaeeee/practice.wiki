Messages Framework
==================
회성 메세지를 담는 용도  
HttpRequest 인스턴스를 통해 메세지를 남길 수 있음.  
메세지는 1회 노출이 되고, 사라집니다. 새로고침하면 보여지지 않음.  
ex) "저장되었습니다.", "로그인되었습니다."  
### Message Levels를 통한 메세지 분류
파이썬 로깅 모듈과 유사. 레벨 별로 필터링이 가능하며, 템플릿에서 다른스타일로 노출이 가능  
* DEBUG : 디폴트 설정 상으로 메세지를 남겨도 무시
* INFO
* SUCCESS
* WARNING
* ERROR
### 메세지 등록 코드
해당 뷰 요청을 한 유저에게만 노출할 메세지를 다수 등록 유저 별로 메세지가 따로 등록  
blog/views.py
```
    from django.contrib import messages
    def post_new(request):
     # 중략
     if form.is_valid():
     post = form.save()
     messages.add_message(request, messages.INFO, '새 글이 등록되었습니다.')
     messages.info(request, '새 글이 등록되었습니다.') # 혹은 shortcut 형태
     return redirect(post)
```
이렇게 등록해도 보여지지 않음.  
## 메세지 소비 코드
메세지가 등록되고 난 후, 템플릿 렌더링을 통해 메세지 노출 모든 템플릿에 넣어두는것이 맞다.. 코드중복을 피하기 위해서  
템플릿 최상위 상단에 넣어 상속후 활용
messages context_processors #src 를 통해 message list에 접근  
  * message.tags속성을 통해 레벨을 제공
  * message.message속성을 통해 내용을 제공 (= str(message) 구현되어있어서 message만 써도 된다)
```
    <!-- askdjango/templates/layout.html -->
    {% if messages %}
     <ul class="messages">
     {% for message in messages %}
     <li {% if message.tags %} class="{{ message.tags }}"{% endif %}>
     {{ message.message }}
     </li>
     {% endfor %}
     </ul>
    {% endif %}
```
#### Django Context Processors
템플릿에서 쓸 변수목록을 템플릿 렌더링 요청 시에 넘기지 않아도, 독립적으로 Context Processors 함수가 호출되어, 그 리턴값 (사전타입) 을 모아서 템플릿에서 참조  
 * 디폴트 context_processors : debug, request, auth, messages
### Bootstrap Alert 스타일로 메세지 노출하기
* bootstrap alert class-name #ref : alert-info, alert-success, alertwarning, alert-danger
* message tags : debug, info, success, warning, error
```
    <!-- askdjango/templates/layout.html -->
    {% if messages %}
     <div class="messages">
     {% for message in messages %}
     <div {% if message.tags %} class="alert alert-{{ message.tags }}"{% endif %}>
     {{ message.message }}
     </div>
     {% endfor %}
     </div>
    {% endif %}
```
### bootstrap 측에 alert-debug 스타일이 없음
```
.alert-debug {
 background-color: #eee;
 border-color: #eee;
 color: #333;
}
```
Tip: 장고 기본설정으로 debug 메세지는 무시되고 있음. debug level을
쓸려면 아래와 같이 settings.MESSAGE_LEVEL을 변경해줘야함
 askdjango/settings.py

> from django.contrib.messages import constants as messages_constants
> MESSAGE_LEVEL = messages_constants.INFO # 디폴트 설정
> MESSAGE_LEVEL = messages_constants.DEBUG # 이렇게 설정해줘야 debug메세지가 노출됨


### bootstrap 측은 error가 아닌 danger
* error로 지정하지만 message.tags는 danger로 출력토록 설정 추천!!!!!  
settings.py

> from django.contrib.messages import constants as messages_constants
> MESSAGE_TAGS = {message_constatns.ERROR: 'danger'}

* alert-error 스타일 만들기 (매 bootstrap 테마마다 일일이 설정해줘야 하므로 비추)