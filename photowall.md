python -m startproject 프로젝트이름\
git init
git add.
git commit -m "initial commit"
git commit할때 한글이 깨져서 나옴 인코딩문제 아래 구문 추가
git config core.quotepath false 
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


