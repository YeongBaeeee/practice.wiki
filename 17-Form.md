Form
====
* 장고를 더욱 장고스럽게 만들어주는 주옥같은 Feature
* Model클래스와 유사하게 Form클래스를 정의
  * 주요 역할 : 커스텀 Form클래스를 통해 ...
  * 입력폼 HTML 생성 : .as_table(), .as_p(), .as_ul() 기본제공
  * 입력폼 값 검증(validation) 및 값 변환
  * 검증을 통과한 값들을 사전타입으로 제공
장고폼 예시
```
    def post_new(request):
     if request.method == 'POST':
     form = PostForm(request.POST, request.FILES)
     if form.is_valid():
     post = Post(**self.cleaned_data)
     post.save()
     return redirect(post)
     else:
     form = PostForm()
     return render(request, 'blog/post_form.html', {
     'form': form,
     })
```

단계별 구현
----------
### Django Style  
폼 처리 시에 같은 URL(즉 같은 뷰)에서 GET/POST로 나눠 처리  
* GET방식으로 요청될 때 : 입력폼을 보여줌.
* POST방식으로 요청될 때
  * 데이터를 입력받아 유효성 검증 과정을 거침.
  * 검증 성공 시 : 해당 데이터를 저장하고 SUCCESS URL로 이동
  * 검증 실패 시 : 오류메세지와 함께 입력폼을 다시 보여줌.
#### Step 1) Form 클래스 정의  
dojo/models.py
```
class Post(models.Model):
    title = models.CharField(max_length=100)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```
dojo/forms.py
```
    from django import forms
    class PostForm(forms.Form):
     title = forms.CharField()
     content = forms.CharField(widget=forms.Textarea) #위젯 설정도 가능함. 이렇게하면 여러줄을 입력받는 텍스트창이 생김
```
models와 forms에서 데이터형이 차이나는 이유는 models에서는 db형식에 맞게 형태를 넣어준것.  

#### 필드 별로 유효성 검사 함수 추가 적용
기본 유효성 검사는 값이 있는지만 검사
dojo/validators.py
```
    from django import forms
    def min_length_3_validator(value):
     if len(value) < 3:
     raise forms.ValidationError('3글자 이상 입력해주세요.')
```
dojo/forms.py
```
    from django import forms
    class PostForm(forms.Form):
     title = forms.CharField(validators=[min_length_3_validator])
     content = forms.CharField(widget=form.Textarea)
```
#### View함수 내에서 Form 인스턴스 생성
GET요청을 통해 View 함수가 호출이 될 때,GET/POST 요청을 구분해서 Form 인스턴스 생성 1  
dojo/views.py
```
from .forms import PostForm
if request.method == 'POST':
 # POST 요청일 때
 form = PostForm(request.POST, request.FILES)
else:
 # GET 요청일 때
 form = PostForm()
1
```
if 조건체크를 POST에 대해 먼저 체크하는 것은 장고 스타일. GET요청은 Form 인스턴스 생성 이외에 특별한 루틴이 없어서인듯.  
#### 템플릿을 통해 HTML폼 생성
GET요청이거나 POST요청이지만 유효성 검증에서 실패했을 때 Form 인스턴스를 통해 HTML폼 출력,오류메세지도 있다면 같이 출력
/templates/dojo/post_form.html
```
    <table>
     <form action="" method="post">
     {% csrf_token %}
     <table>{{ form.as_table }}</table>
     <input type="submit" />
     </form>
    </table>
```
#### POST요청에 한해 입력값 유효성 검증
dojo/views.py
```
if request.method == 'POST':
 # POST인자는 request.POST와 request.FILES를 제공받음.
 form = PostForm(request.POST, request.FILES)
 # 인자로 받은 값에 대해서, 유효성 검증 수행
 if form.is_valid(): # 검증이 성공하면, True 리턴
 # 검증에 성공한 값들을 사전타입으로 제공받음.
 # 검증에 성공한 값을 제공받으면, Django Form의 역할은 여기까지 !!!
 # 필요에 따라, 이 값을 DB에 저장하기
 form.cleaned_data
 post = Post(**form.cleaned_data) # DB에 저장하기
 post.save()
 return redirect('/success_url/')
 else: # 검증에 실패하면, form.errors와 form.각필드.errors 에 오류정보를 저장
 form.errors
else:
 form = PostForm()
return render(request, 'myapp/form.html', {'form': form})
```
유저가 입력폼에 내용을 채우고 전송(submit)을 하면 해당 URL로 POST요청으로 전달하여 다시 유효성 검증 수행  
### Form Fields  
* Model Fields 와 유사
* Model Fields : Database Field 들을 파이썬 클래스화
* Form Fields : HTML Form Field 들을 파이썬 클래스화
* BooleanField, CharField, ChoiceField, DateField,DateTimeField, EmailField, FileField, ImageField, FloatField,  
IntegerField, RegexField 등