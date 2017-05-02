ModelForm
=========
* Django Form Base
* 지정된 Model로부터 필드정보를 읽어들여, form fields 를 세팅
```
 class PostForm(forms.ModelForm):
 class Meta:
 model = Post
 fields = '__all__' # 전체 필드 지정. 혹은 list로 읽어올 필드명 지정
 fields = ['title', 'content'] # 이렇게도 받아 올 수 있음
```
* 내부적으로 model instance를 유지
* 유효성 검증에 통과한 값들로, 지정 model instance로의 저장 (save)을 지원 (Create or Update) save함수를 만들 필요 없음
### Form VS ModelForm
```
    from django import forms
    from .models import Post
    class PostForm(forms.Form):
     title = forms.CharField()
     content = forms.CharField(widget=forms.Textarea) 

     # 생성되는 Form Field는 PostForm과 거의 동일

     class PostModelForm(forms.ModelForm):
     class Meta:
     model = Post
     fields = ['title', 'content']
```
form은 필드 속성과 위젯도 지정하여 사용하는 반면 modelform은 meta class를 통하여 쉽게 값을 가져올 수 있음
### ModelForm.save(commit=True)
* Form의 cleaned_data를 Model Instance 생성에 사용하고, 그 Instance를 리턴
* commit=True : model instance의 save() 를 호출
  * form.save() != instance.save()
* commit=False
  * instance.save() 함수 호출을 지연시키고자할 때 사용
### ModelForm.save(commit=True) 예제
* 이미 실습으로 구현해 봤음
### ModelForm.save(commit=False) 예제
* post = form.save(commit=False)
```
    if request.method == 'POST':
        form = PostForm(request.POST, request.FILES)
        if form.is_valid():
            print(form.cleaned_data)
            post = form.save(commit=False)
            post.ip = request.META['REMOTE_ADDR']
            post.save()
            return redirect('/dojo/') # 혹은 namespace:name 써도됨
    else:
        form = PostForm()
```
굳지 save를 두번 할 필요가 없으므로 선행에 나온 form.save()의 commit을 False로 설정해 나중에 실행되게 설정함
#### 주의
* 비추천
```
form = CommentForm(request.POST)
if form.is_valid():
 # request.POST : 폼 인스턴스 초기 데이터
 message = request.POST['message'] # request.POST를 통한 접근 : BAD !!!
 comment = Comment(message=message)
 comment.save()
 return redirect(post)
```
* 추천
```
form = CommentForm(request.POST)
if form.is_valid():
 # form.cleaned_data : 폼 인스턴스 내에서 clean함수를 통해 변환되었을 수도 있을 데이터
 message = form.cleaned_data['message'] # form.cleaned_data를 통한 접근 : GOOD !!!
 comment = Comment(message=message)
 comment.save()
 return redirect(post)
```
validate를 통과한 값이라면  cleaned_data로 접근해서 가져오기!! 당연한거 아닌가!

### ModelForm을 활용한 Model Instance 수정 뷰

> ModelForm을 활용한 post_new뷰와 비교하여,
> ModelForm 인스턴스 생성 시에 instance 인자로서 Model Instance를 지정해주는 차이 뿐.

blog/views.py
```
    def post_edit(request, id):
     post = get_object_or_404(Post, id=id)
     if request.method == 'POST':
     form = PostModelForm(request.POST, request.FILES, instance=post)
     if form.is_valid():
     post = form.save()
     return redirect(post)
     else:
     form = PostModelForm(instance=post)
     return render(request, 'myapp/post_form.html', {
     'form': form,
     })
```

Form Validation
===============
* Form 인스턴스를 통해 유효성 검사가 수행되는 시점

> form.is_valid() 실행되는 시점

* form.is_valid() 호출
  * form.full_clean() 호출
    * 필드별 유효성 검사 수행하여, 필드별 에러 체크
      * 특정필드.clean() 를 통해 Form/Model Field validators 수행
      * form.clean_특정필드() 
    * form.clean() 호출하여, 다수 필드에 대한 에러 체크
  * 에러가 있었다면 False를 리턴하고 없었다면 True를 리턴
### Form 에서 제공하는 2가지 유효성 검사  
* validator 함수를 통한 유효성 검사
  * 값이 원하는 조건에 맞지 않을 때, ValidationError 예외를 발생
  * 리턴값을 쓰지 않음
* Form 클래스 내 clean 멤버함수를 통한 유효성 검사 및 ***값 변경***
  * 값이 원하는 조건에 맞지 않을 때, ValidationError 예외를 발생
  * 리턴값을 통해 값 변환(리턴한 값으로 변경)
#### Tip: ValidationError 예외가 발생되면
form.add_error를 통해 에러가 기록됩니다.  
django/forms/forms.py  
```
    class BaseForm:
     def _clean_fields(self):
     for name, field in self.fields.items():
     # 중략
     try:
     if isinstance(field, FileField):
     initial = self.get_initial0_for_field(field, name)
     value = field.clean(value, initial)
     else:
     value = field.clean(value)
     self.cleaned_data[name] = value
     if hasattr(self, 'clean_%s' % name):
     value = getattr(self, 'clean_%s' % name)()
     self.cleaned_data[name] = value
     except ValidationError as e:
     self.add_error(name, e)
```
### validators함수
* 유효성 검사를 수행할 값 인자를 1개받는 Callable Object
* 값이 원하는 조건에 안 맞으면 ValidationError 예외를 발생시켜야함
  * ValidationError 예외 발생 시, 해당 필드에 대한 오류로서 분류
* 리턴값은 무시됨
* 함수 validator는 snake_case, 클래스 validator는 CamelCase
  * 클래스 validator의 인스턴스는 함수처럼 호출가능
### 기본제공 validators
* RegexValidator #ref : 지정 정규표현식에 부합하는 문자열인지
* EmailValidator #ref : 이메일주소 문자열이 맞는 지
* URLValidator #ref : URL문자열이 맞는 지
* MaxValueValidator #ref : 지정값보다 작거나 같은 지
* MinValueValidator #ref : 지정값보다 크거나 같은 지
* MaxLengthValidator #ref : 지정길이보다 짧거나 같은 지
* MinLengthValidator #ref : 지정길이보다 길거나 같은 지
카멜 케이스  
* validate_email #ref : EmailValidator 인스턴스
* validate_slug #ref : RegexValidator 인스턴스
* validate_unicode_slug #ref : RegexValidator 인스턴스
* validate_ipv4_address #ref : RegexValidator 인스턴스
* validate_ipv6_address #ref : RegexValidator 인스턴스
* validate_ipv46_address #ref
* validate_comma_separated_integer_list #ref : RegexValidator 인스턴스
* int_list_validator #ref : RegexValidator 인스턴스
스네이크 케이스  
#### 모델필드에 적용되어있는 디폴트 validators
* models.EmailField #src : CharField상속 + validate_email
* models.URLField #src : CharField상속 + URLValidator()
* models.GenericIPAddressField #src : ip_address_validators
* models.SlugField #src : CharField상속 + validate_slug 혹은 validate_unicode_slug
### 클래스 Validator의 인스턴스는 Callable Object
클래스 validator의 인스턴스는 함수처럼 호출하여 유효성 검사 수행  
```
    phone_number_validator = RegexValidator(r'^010[1-9]\d{7}$')
    phone_number_validator('01012341234')
```
클래스에서 __call__멤버함수를 구현하여, 인스턴스를 호출문법으로 호출  
myapp/validators.py
```
    import re
    from django import forms
    class SimpleRegexValidator:
     '클래스 Validator 컨셉 구현'
     def __init__(self, pattern):
     self.pattern = pattern
     def __call__(self, value):
     if not re.match(self.pattern, value):
     raise forms.ValidationError('invalid pattern')
```
myapp/models.py
```
    from django.db import models
    from .validators import SimpleRegexValidator
    class Profile(models.Model):
     phone_number = models.CharField(max_length=11, validators=[SimpleRegexValidator(r'^010[1-9]\d{7}$')])
```
### Form clean 멤버함수
2가지 유형의 clean 멤버함수에게 다음 역할을 기대  
* "필드별 Error 기록" 혹은 "NON 필드 Error 기록"(2가지 이상의 필드를 체크 거의 폼에러를 본다고 생각하면됨)
  * 값이 조건에 안 맞으면 ValidationError 예외를 통해 오류 기록
  * 혹은 add_error(필드명, 오류내용) 함수호출을 통해 오류 기록
* 원하는 포맷으로 값 변경
  * 리턴값을 통해 값 변경 지원
* "clean_필드명" 멤버함수 : 특정 필드 별 검사/변경
*   ValidationError 예외 발생 시, 해당 필드 Error로 분류
* "clean" 멤버함수 : 다수 필드에 대한 검사/변경
  * ValidationError 예외 발생 시, non_field_errors로 분류
  * add_error함수를 통해 필드별 Error기록도 가능
### 언제 validators를 쓰고, 언제 clean을 쓰나
가급적이면 모든 validators는 모델에 정의하시고, ModelForm을 통해 모델의 validators정보도 같이 가져오는게 좋음
clean은 언제 쓰나
* 특정 Form에서 1회성 유효성 검사 루틴이 필요할 때
* 다수 필드값을 묶어서, 유효성 검사가 필요할 때
* 필드 값을 변경할 필요가 있을 때 : validator를 통해서는 값을 변경할 수 없음. 단지 값의 조건만 체크할 뿐.
### 예제코드 - clean 버전
myapp/models.py
```
class GameUser(models.Model):
 server = models.CharField(max_length=10)
 username = models.CharField(max_length=20)
```
myapp/forms.py
```
    class GameUserSignupForm(forms.ModelForm):
     class Meta:
     model = GameUser
     fields = ['server', 'username']
     def clean_username(self):
         'username 필드값의좌/우 공백을 제거하고, 최소 3글자 이상 입력되었는지 체크'
         username = self.cleaned_data.get('username', '').strip()
         if username:
             if len(username) <3:
                 raise forms.ValidationError('3글자 이상 입력해주세요.')
                 #이 리턴값으로 self.cleaned_data['username'] 값이 변경됩니다.
                 #좌/우 공백이 제거된 (strip) username으로 변경됩니다.
         return username
     def clean(self):
         cleaned_data = super().clean()
         if self.check_exist(cleaned_data['server'], cleaned_data['username']):
             # clean내 ValidationError는 non_field_errors 로서 노출 
            raise forms.ValidationError('서버에 이미 등록된 username입니다.')
         return cleaned_data
     def check_exist(self, server, username):
         return GameUser.objects.filter(server=server, username=username).exists()
```
### 예제코드 - clean을 덜 쓰고, 보다 정갈하게 개선된 버전 (추천 코드)

Fat Model
```
    from django.core.validators import MinLengthValidator

    class GameUser(models.Model):
     server = models.CharField(max_length=10)
     username = models.CharField(max_length=20, validators=[MinLengthValidator(3)])
         class Meta:
             unique_together = [
             ('server', 'username'),
             ]    # 유니크하게 유지 시켜줌?!?!?!

    class GameUserSignupForm(forms.ModelForm):
        class Meta:
         model = GameUser
         fields = ['server', 'username']
     def clean_username(self):
     '값 변환은 clean함수에서만 가능합니다. validator에서는 지원하지 않습니다.'
     return self.cleaned_data.get('username', '').strip()
```
### form.add_error(필드명, 예외/오류내용)
* ValidationError 예외 발생 외에도 add_error를 통해 오류기록 지원
* add_error에 지정된 필드는 self.cleaned_data에서 자동제외 #src
* ValidationError는 예외로서 처리되기 때문에 오류기록 시점에 clean함수가 종료
* add_error는 함수호출이기 때문에 clean함수가이어서 계속 실행
