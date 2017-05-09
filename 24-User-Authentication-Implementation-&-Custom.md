User Authentication
===================
### django.contrib.auth 앱을 통한 회원가입/로그인/로그아웃
관련 디폴트 settings  
```
# 기본 로그인 페이지 URL 을 지정
# login_required 장식자 등에 의해서 사용
LOGIN_URL = '/accounts/login/'

# 로그인 완료 후에 next 인자가 지정되면 해당 URL 로 페이지 이동
# next 인자가 없으면 본 URL 로 이동
LOGIN_REDIRECT_URL = '/accounts/profile/'

# 로그아웃 완료 후에
# - next_page 인자가 지정되면 next_page URL 로 페이지 이동
# - next_page 인자가 없으면 LOGOUT_REDIRECT_URL 이 지정되었을 경우 해당 URL로 이동
# - next_page 인자가 지정되지 않고 LOGOUT_REDIRECT_URL이 None일 경우
# redirect를 수행하지 않고 'registration/logged_out.html' 템플릿 렌더링
LOGOUT_REDIRECT_URL = None

# 인증에 사용할 커스텀 User 모델 지정, '앱이름.모델명'
AUTH_USER_MODEL = 'auth.User'
```
### 주요 모델의 주요 필드 살펴보기
django/contrib/auth/models.py
```
class AbstractBaseUser(models.Model):
 password = models.CharField(max_length=128) # (필수) 해싱된 암호
 last_login = models.DateTimeField(blank=True, null=True) # 마지막 로그인 일시
 # 생략
class PermissionsMixin(models.Model):
 is_superuser = models.BooleanField(default=False) # superuser 여부
 # 생략
class AbstractUser(AbstractBaseUser, PermissionsMixin):
 username = models.CharField(max_length=150, unique=True) # (필수) 로그인 아이디
 first_name = models.CharField(max_length=30, blank=True) # first name
 last_name = models.CharField(max_length=30, blank=True) # last name
 email = models.EmailField(blank=True) # email
 is_staff = models.BooleanField(default=False) # staff 여부 (admin페이지 접속 허용 여부)
 is_active = models.BooleanField(default=False) # 로그인 허용 여부
 date_joined = models.DateTimeField(default=timezone.now) # 가입일시
 # 생략
class User(AbstractUser): # 우리가 사용하는 User모델
 # 생략
class AnonymousUser: # 로그아웃 유저를 표현하기 위한 파이썬 클래스 (NOT 모델)
 id = None
 pk = None
 username = ''
 is_staff = False
 # 생략
```
### AbstractUser 클래스, 주요 속성/멤버함수
* .is_authenticated - 로그인 여부 (property)
* .is_anonymous - 로그아웃 여부 (property)
* .set_password(raw_password) - 지정 암호를 암호화해서 password 필드에 저장. save함수를 호출하진 않음. 직접호출해야함
* .check_password(raw_password) - 저장된 암호가 맞는 지 여부
* .set_unusable_password() - 로그인 불가 암호로 세팅 
* .has_unusable_password() - 로그인 불가 암호 설정 여부
#### 로그인 불가 암호로 세팅한다는 것의 의미
* 암호를 통한 로그인을 허용하지 않겠다.
* 외부 서비스 인증 (OAuth) 에 의한 유저일 경우
  * 주로 django-allauth 라이브러리 #ref 나 python-social-auth 라이브러리 #ref 를 통해 외부 서비스 인증 연동  
장고는 로그인을 하면 외부든 내부든 유저 인터페이스가 생성되서 관리.  
만약 유저가 페이스북으로 회원가입했다면 페이스북을 갔다가 와야함 그래서 암호로 로그인 불가를 세팅  
### password 해싱 절차
```
>>> from django.contrib.auth import get_user_model 
>>> User = get_user_model()  # 현재 활성화된 유저 클래스를 얻어 올 수 있음
>>> User.objects.first().password
'pbkdf2_sha256$30000$zTKberfHpgkf$hbwaZtAFTA73fCT/c8OtekfRwFYU/WAbJrZRVRgzpaA='
$가 구분자임
pbkdf2_sha256 해싱을
총 30000회 수행하여 
seed 값으로 "zTKberfHpgkf"을 써서
"hbwaZtAFTA73fCT/c8OtekfRwFYU/WAbJrZRVRgzpaA=" 계산
```
### User 모델 클래스 획득하는 방법
방법1) 직접 User모델 import (BAD)
  * 인증 User모델을 다른 모델로 변경할 수 있기 때문
```
from django.contrib.auth.models import User
User.objects.all()
```
방법2) helper 함수를 통해 모델 클래스 참조 (GOOD)
```
from django.contrib.auth import get_user_model
User = get_user_model()
User.objects.all()
```
### User관련 추가 속성을 정의하고 싶다면
* 방법1) Profile 모델을 만들고, User모델과 1:1 관계 매핑 (추천)
* 방법2) Custom User Model 만들기
  * django.contrib.auth.models.AbstractUser 상속
  * Custom User Model의 '앱이름.모델명'을settings.AUTH_USER_MODEL으로 지정 (디폴트: 'auth.User')
인증 User 모델 클래스는 변경될 수 있으며,관계 지정시 User 모델클래스 참조는 settings.AUTH_USER_MODEL  
```
from django.conf import settings
from django.contrib.auth.models import User # BAD
from django.db import models
class Post(models.Model):
 author = models.ForeignKey(User) # BAD
 author = models.ForeignKey('auth.User') # BAD
 author = models.ForeignKey(settings.AUTH_USER_MODEL) # GOOD
```
User 모델클래스 획득은 django.contrib.auth.get_user_model  
```
from django.contrib.auth import get_user_model
User = get_user_model()
print(User.objects.all())
```
### 뷰에서 현재 로그인 유저 획득
뷰 FBV에서 request.user, 뷰 CBV에서 self.request.user  
* 로그인 상태 : settings.AUTH_USER_MODEL 클래스 인스턴스
* 로그아웃 상태 : django.contrib.auth.models.AnonymousUser
  * 모델 인스턴스가 아니므로, 다른 모델과 관계 불가
context_processors를 통해 user 제공    

User Authentication Implementation
==================================
#### 코드 구현
#### 회원가입/로그인/로그아웃/프로필
### 코드 구현에 앞서, accounts 앱을 생성

> python manage.py startapp accounts
> settings.INSTALLED_APPS 에 "accounts" 추가  

accounts/urls.py
```
from django.conf.urls import url
urlpatterns = []
```
askdjango/urls.py
```
from django.conf.urls import include, url
urlpatterns += [
 # django.contrib.auth 앱 내에서는 namespace를 쓰지 않는 것으로
 # 이미 구현이 되어있기 때문에, 이를 따라 본 accounts앱에서는
 # namespace를 절대 적용하지 않습니다.
 url(r'^accounts/', include('accounts.urls')),
```
### d.contrib.auth.forms 내 Form Class
* UserCreationForm : 회원 가입
  * 쓰고 있는 뷰가 없음.
* AuthenticationForm : 로그인
  * d.c.auth.views.login 뷰의 디폴트 Form Class
* PasswordResetForm : 암호변경 리셋 요청
  * d.c.auth.views.password_reset 뷰의 디폴트 Form Class
* PasswordChangeForm #ref : 암호변경
  * d.c.auth.views.password_change 뷰의 디폴트 Form Class
* SetPasswordForm #ref : 암호 설정
  * d.c.auth.views.password_reset_confirm 뷰의 디폴트 FormClass
### 로그인/로그아웃 구현
accounts/urls.py
```
from django.conf import settings
from django.contrib.auth import views as auth_views
urlpatterns += [
 url(r'^login/$', auth_views.login, name='login',
 kwargs={'template_name': 'accounts/login_form.html'}),
 url(r'^logout/$', auth_views.logout, name='logout',
 kwargs={'next_page': settings.LOGIN_URL}),
]
```
템플릿은 일반적인 form template  
### Profile 뷰 구현
#### 로그인 유저의 프로필 정보 보여주기
settings.LOGIN_REDIRECT_URL 에 맞춰, /accounts/profile/ 주소를 처리토록 accounts.views.profile 뷰를 구성
accounts/urls.py
```
from . import views
urlpatterns += [
 url(r'^profile/$', views.profile, name='profile'),
]
# accounts/views.py
@login_required
def profile(request):
 return render(request, 'accounts/profile.html')
```
### 레이아웃 템플릿에 회원가입/로그인/로그아웃 링크 노출
<!-- askdjango/templates/layout.html -->
```
{% if not user.is_authenticated %}
 <a href="{% url "signup" %}">회원가입</a>
 <a href="{% url "login" %}?next={{ request.path }}">로그인</a>
{% else %}
 <a href="{% url "profile" %}">{{ user }}'s 프로필</a>
 <a href="{% url "logout" %}?next={{ request.path }}">로그아웃</a>
{% endif %}
```
login 뷰에서는 next 인자 지원 : 로그인을 성공하면, 로그인을 요청했던 페이지로 다시 돌아오기  
### 장식자를 통한 뷰 접근 제한
로그아웃 상태일 때, 해당 뷰에 접근하면 settings.LOGIN_URL 로 이동  
```
from django.contrib.auth.decorators import login_required
@login_required
def profile(request):
 return render(request, 'accounts/profile.html')
```
체킹 루틴을 함수로 지정 가능
```
from django.contrib.auth.decorators import user_passes_test
@user_passes_test(lambda user: user.is_authenticated() and user.point > 50000)
def gold_membership(request):
 return render(request, 'app/gold_membership.html')
```
유저 포인트가 50000이상일때 골드 멤버쉽 뷰를 불러줄것임  

Authentication Custom
=====================
### 회원가입/로그인 커스텀
####회원가입 UserCreationForm 커스텀
####case 1) 기존 username/password만 입력. email 추가 입력받기  
accounts/forms.py
```
from django import forms
from django.contrib.auth.forms import UserCreationForm
class SignupForm(UserCreationForm):
 class Meta(UserCreationForm.Meta):
 fields = UserCreationForm.Meta.fields + ['email']
```
accounts.views.signup 뷰 Form Class를 SignupForm으로 변경  

#### case 2) phone_number 추가 입력받기
ModelForm은 하나의 모델만 지원합니다. Profile 모델 정의하고, User 모델 인스턴스 생성 시
에 Profile 모델 인스턴스도 같이 생성해줍시다.
accounts/models.py
```
from django.conf import settings
from django.core.validators import RegexValidator
from django.db import models
class Profile(models.Model):
 user = models.ForeignKey(settings.AUTH_USER_MODEL)
 phone_number = models.CharField(max_length=20, validators=[RegexValidator(r'^010[1-9]\d{7}$')])
```
accounts/forms.py
```
from django import forms
from django.contrib.auth.forms import UserCreationForm
class SignupForm(UserCreationForm):
 phone_number = forms.CharField()
 def save(self):
 user = super().save()
 profile = Profile.objects.create(user=user, phone_number=self.cleaned_data['phone_number'])
 return user
```
### 로그인 AuthenticationForm 커스텀
username/password 와 더불어, 숫자 퀴즈를 맞혀야 로그인  
accounts/forms.py
```
from django import forms
from django.contrib.auth.forms import AuthenticationForm
class LoginForm(AuthenticationForm):
 answer = forms.IntegerField(label='3+3=?')
 def clean_answer(self):
 if self.cleaned_data.get('answer', None) != 6:
 raise forms.ValidationError('땡~!!!')
```
accounts/urls.py
```
url(r'^login/$', auth_views.login, name='login', kwargs={
 'authentication_form': LoginForm,
 'template_name': 'accounts/login_form.html',
})
```