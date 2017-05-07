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
  * message.message속성을 통해 내용을 제공 (= str(message))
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