python -m startproject 프로젝트이름\  
git init  
git add.  
git commit -m "initial commit"  
git commit할때 한글이 깨져서 나옴 인코딩문제 아래 구문 추가  
$ git config --global i18n.commitEncoding cp949  
$ git config --global i18n.logOutputEncoding cp949  
python manage.py startapp blog  
settings.py에 blog 추가   
blog폴더에 urls.py 생성  
프로젝트urls.py에서 blog include  
git 무시하고 싶은 파일이름을 프로젝트 최상단 디렉토리에서  
.gitignore 파일 생성후 리스트 작성!  
git add ./.gitignore  
git commit -m "added .gitignore"  
git add blog photowall/settings.py  photowall/urls.py   
git git commit -m "blog앱 추가"  
python manage.py migrate  
python manage.py createsuperuser  
admin접속가능  
model Post 작성  
python manage.py makemigrations blog  
python manage.py sqlmigrate blog 0001으로 생성된 모델 sql구문 확인  
python manage.py migrate blog  
blog/admin.py에 Post등록  
Post예시글 게제  
models.py에 __str__추가해서 Post title로 바꾸기  
admin Post페이지에 제목만 덜렁 있는게 싫음   
@admin.register(Post)  
class PostAdmin(admin.ModelAdmin)  
아이디 제목 생성순서 추가  
아이디에 걸린 링크 클릭하기 힘듬 제목으로 옮김  
models.Post 에 공개여부 is_public 필드추가  
sql구문 확인  
admin.Post list_display, list_editable에 is_public추가  
git add blog/migrations/  
git commit -a -m "blog.models.Post 모델등록하고, admin 연결"  
사진 올리기  
models.py에 ImageField추가  
settings.py 제일 밑에  
MEDIA_URL = '/media/'  
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')  
추가  
python manage.py makemigrations blog   
하면 image필드가 필수 필드이기 때문에 공백을 어떻게 할꺼냐고 물어봄.  
디폴트값 주겠다 1 누르고 파일주소가 저장되어있을것이기 때문에 그냥 빈문자열 기본값으로 줌 ''  
사진이 첨부된 Post에서 사진을 클릭해보면 Page not found뜸  
미디어 파일에대새서 url 라우팅 처리가 안되어 있어서 그럼  
프로젝트/urls.py에 urlpatterns += static추가  
사진 잘나옴  
git commit -a -m "blog.models.Post에 photo ImageField 추가"  
이제 메인화면 작성  
blog/urls.py 와 views.py  index화면 작업  
그럼 템플릿 파일이 없다고 나옴  
템플릿 작성 꼭 서버 재시작   
bootstrap3 cdn 홈페이지로 가서 css와 java stript 복붙 jQuery cdn으로 들어가서 2.0대 버전 미니멀 주소 복사로 붙여 넣어주고    
부트스트랩이  제이쿼리를 사용한다고 함  
git commit -a -m "blog.views.index 뷰  구현"  
post_list.html작성  
글 제목을 눌렀을때 내용을 보고싶음   
post_detail.html작성. if문을 활용해서 사진이 있으면 사진을 나오도록..  
너무 심심하니까 부트스트립으로 효과를 좀 더 주자  
getbootstrap.com에가서 panel을 찾아서  
소스를 가져오고  
화면에 맞게 수정. 버튼에 링크도 걸어서 만들자  
구글지도 하는거 왜 안되지.. 그냥 실습하면서 만들었던 네이버지도 하는법으로쓰자  
자 이제 댓글을 만들어보자  
그럼 댓글을 저장한 코멘트 모델을 만든다   
models.py에 Comment Class 작성  
Post 와 comment는 1 : N 의 관계  
Author와 comment는 1: N 의 관계 이므로 둘다 ForeignKey로 설정  
메세지 필드와 만든날짜 업데이트 시각업데이트 필드 생성  
migrate   
이제 url에 comment_new 설정해주고  
form에서 정보를 받을 것  
forms.py생성  CommentForm이고 ModelForm으로 만들것임
오직 메시지만 받을것임.. 그래서 필드도 메시지만
코멘트는 로그인 사용자만 사용하게 만들것이므로 @login_required 붙여준다 라이브러리 인클루 해주고  
폼처리 가장 일반적인 방법은  post인지 get인지 구분하는것임.
폼생성하고 유효성 검사 그다음에 폼 세이브 commit은 false로 설정
코멘트에 작성자는 현자 리퀘스트의 유저
forms.py작성 후 comment_form.html도 마저 작성   
댓글쓰기 버튼 추가  
댓글을 바로 볼 수있게 post_detail.html 수정  
댓글 수정도 할수 있게 만들고 싶다.  
views.py에서 comment_new클래스를 복사해서 똑같이 쓰는데  
기존의 comment도 get_object_or_404로 얻어오고 Comment_Forms에 instance로  
얻어온 comment를 넘겨준다  
그리고서 이제 수정버튼 만들기!!  
수정을 모델에서 처리하게 할려고 함. .그럼  모델에 
def로 리버스 함수를 통해서  comment_edit로 페이지 이동 필요한 아그스를 넘겨주고
post_detail.html에서 넘겨줌..
오타오타 확인 또 확인  
작성자만 댓글 수정이 가능하게 할려면~   
if comment.author != request.user:  
그리고 이제 삭제도 만들어줌 수정과 비슷함...   
장고 메세지 프레임웍 The messages framework django 이거 문서 있으니까 이거보고 하면 될꺼 같음...     
이런거 처음이라... 워 부딫혀봐야하는데 참.. 힘드네 문서도 써야하는데 이거 언제 써야할까.. 걱정이다..  
git에서 디렉토리 옮기기 git mv 로 옮긴다  
이제 회원가입차례!!  
statrapp으로  accounts 생성 
settings에 등록하고 urls.py파일 생성  
url.py에 def signup 함수 생성 구현 html작성   
login html작성..그러면 profile 화면으로 넘어감.. 기본 설정으로 세팅되어있음.. 변경가능  
url에 profile등록 views에 profile구현 html 구현 html상에서 {{user}}사용이 가능한데 그 이유는    
장고의 context_processor 때문에 쓸 수 있다.   
전체 layout.html을 상속으로 변경  
왜냐 전체 상위에 네비게이션 앱을 얻을려고 하는것임    
http://getbootstrap.com/getting-started/  
에서 소스 body밑 nav 이부분을 긇어 옴    
layout에 붙여 넣고 login signup 구현 하이퍼링크 설정  
logout 도 만든골 로그인 상태일때와 로그아웃 상태일때 네비게이션바가 다르게 출력  
login시에  
```
    url(r'^logout/$', logout, name='logout', kwargs={
        'next_page' : 'login',
    }),  
``
요래 수정  
layout.html에서 현재있던 페이지로 오도록 하기 위해서
```
<li> <a href="{% url "login" %}?next={{ request.path }}">Login</a></li> 
```

이메일 중복도 추가!! 폼도 추가... 이제 새로 만들기해보기!!

