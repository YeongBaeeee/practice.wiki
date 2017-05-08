Static Files
=============
### Static and Media Files
* Static Files : 개발 리소스로서의 정적인 파일 (js, css, image, etc)
  * 앱 단위로 저장/서빙
  * 프로젝트 단위로 저장/서빙
* Media Files : 유저가 업로드한 모든 정적인 파일 (image, etc)
  * 프로젝트 단위로 저장/서빙
### Static Files Finders
Template Loader와 유사 다수 디렉토리 목록에서 지정 상대경로를 가지는 Static파일을 찾음  
* AppDirectoriesFinder : "앱/static" 경로를 추가
* FileSystemFinder : settings.STATICFILES_DIRS=[] 의 경로를 추가
위 Finder를 통해, Static 파일이 있을 후보 디렉토리 리스트를 작성합니다. 이는 장고 서버 초기 시작시에만 1회 작성됩니다.  
### Template Loader 와 비교
* app_directories.Loader : "앱/templates" 경로
* filesystem.Loader : settings.TEMPLATES 애 DIRS=[] 의 경로
### 템플릿 내에서 각 static 파일 URL처리
* 수동으로 settings.STATIC_URL Prefix 붙이기 (BAD)
```
 <img src="/static/blog/title.png" />
 경고 : settings.STATIC_URL 설정은 언제라도 변경될 수 있음
```
* Template Tag를 통해 Prefix 붙이기 (GOOD)
```
{% load static %}
<img src="{% static "blog/title.png" %}" />
```
### 개발환경에서의 static 파일 서빙
* 개발서버를 통해 settings.DEBUG = True 설정에 한해 서빙 지원
* 프로젝트/urls.py 에 Rule이 명시되어 있지 않아도 자동 Rule 추가
* 장고를 통해 직접 static파일 서빙하는 것은 개발목적으로만 제공
### 실 서비스 배포 전에 collectstatic
실서비스 정적파일 서빙은 외부 웹서버 권장 (nginx/apache/S3/CDN)  
여러 디렉토리에 나눠 저장된 static 파일들의 위치는 "현재 장고 프로젝트" 만이 알고 있음. 외부 웹서버는 전혀 알지 못함.  
외부 웹서버에서 Finder의 도움없이도 static파일 서빙을 하기위해,  
Finder를 활용하여 한 디렉토리 (settings.STATIC_ROOT) 로 파일들을 복사 => 복사된 파일을 서빙하면 Finder가 필요없다  
### 외부 웹서버에 의한 static/media 컨텐츠 서비스
* 정적인 컨텐츠는, 외부 웹서버에서 직접 응답을 하면, 더 빠른 응답
  * WAS (Django, RoR, Node) 보다 빠르고 효율적으로 동작
* 정적 컨텐츠와 동적 컨텐츠 분리를 통해, 그에 맞는 최적화 방법을 사용
  * memcache/redis 캐시 등
### static 파일 모으는 순서, 적용순서(배포시)
1. 먼저 python manage.py collectstatic 명령을 통해,
settings.STATIC_ROOT 경로 아래로 Static 파일들을 모두 복사
2. settings.STATIC_ROOT 경로에 모아진 파일을 배포서버로 복사
3. settings.STATIC_URL 설정이 배포서버를 가르키도록 수정
4. 실서비스 static 서빙 웹서버 설정 (nginx/apache/S3/CDN 등)
Media Files
============
뷰에는 HttpRequest.FILES를 통해 파일이 전달되고, 뷰에서는 이를 적절히 검증한 후, settings.MEDIA_ROOT 디렉토리 하단에 저장  
관련 settings 예시
/settings.py
```
    # 각 media 파일에 대한 URL Prefix
    MEDIA_URL = '/media/' # 항상 /로 끝이 나도록 설정
    # MEDIA_URL = 'http://static.myservice.com/media/' # 다른 서버로 media파일을 복사할 시
    # 업로드된 파일을 저장할 디렉토리 경로
    MEDIA_ROOT = os.path.join(BASE_DIR, '..', 'media')
```
### FileField/ImageField/PdfField(등등등..)
파일 저장을 지원하는 모델필드
파일은 settings.MEDIA_ROOT경로에 저장하며, DB필드에는 settings.MEDIA_ROOT내 저장된 하위 경로를 저장  
blog/models.py
```
from django.db import models
class Post(models.Model):
 title = models.CharField(max_length=100)
 content = models.TextField()
 photo = models.ImageField()
```
적용할때 ImageField를 쓸때 pillow 라이브러리가 없다고 에러를 낼 수 있음 미리 설치 하자
> pip install pillow
 
### 개발환경에서의 media 파일 서빙
* static files와 다르게 개발서버에서 서빙 미지원
* 개발 편의성 목적으로 직접 서빙 Rule 추가 가능
askdjango/urls.py
```
    from django.conf import settings
    from django.conf.urls.static import static
    # 중략
    # settings.DEBUG=False에서는 static함수에서 빈 리스트를 리턴(디버그모드에서만 서빙됨!! 주의!!)
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```
### 파일 업로드 시의 form enctype(참고)
* form method는 필히 POST : GET method는 enctype이"application/x-www-form-urlencoded"로 강제됨  
* form enctype은 필히 "multipart/form-data" : "application/xwww-form-urlencoded"로 지정될 경우, 파일명만 전송
```
<form action="" method="post" enctype="multipart/form-data">
 {% csrf_token %}
 <table>
 {{ form.as_table }}
 </table>
 <input type="submit" />
</form>
```
### FileField
File Storage API (디폴트: FileSystemStorage)를 통해 파일을 저장  
해당 필드를 옵션필드로 두고자 할 경우, blank=True옵션 적용  
ImageField (FileField 상속)   
Pillow 이미지 처리 라이브러리 를 통해 이미지 width/height 획득 
### 파일 저장경로
* 디폴트 설정으로 업로드된 파일은 "settings.MEDIA_ROOT/파일명"경로에 저장되며, DB에는 "파일명"만 저장

ex) travel-20170131.jpg 파일을 업로드할 경우
  * MEDIA_ROOT/travel-20170131.jpg 경로에 저장되며
  * DB필드에는 "travel-20170131.jpg" 문자열 저장
### 파일 저장경로 커스텀 by upload_to
각 필드 별로 다른 디렉토리 저장경로를 가지게 하기  
한 디렉토리에 파일들을 너무 많이 몰아둘 경우, OS 파일찾기 성능 저하  
디렉토리 Depth가 깊어지는 것은 성능에 큰 영향이 없음  
  * 필드 별로 다른 디렉토리에 저장 비추....
  * 업로드 시간대별로 다른 디렉토리에 저장
#### travel-20170131.jpg 파일을 업로드할 경우
photo = models.ImageField(upload_to="blog")  
* MEDIA_ROOT/blog/travel-20170131.jpg 경로에 저장
* DB필드에는 "blog/travel-20170131.jpg" 문자열 저장
photo = models.ImageField(upload_to="blog/photo")
* MEDIA_ROOT/blog/photo/travel-20170131.jpg 경로에 저장
* DB필드에는 "blog/photo/travel-20170131.jpg" 문자열 저장
#### strftime 포맷팅 지원
업로드 당시의 시각을 디렉토리 경로에 쓸 수 있음.  
photo = models.ImageField(upload_to="blog/%Y/%m/%d")
업로드 시각이 2017년 2월 1일이라면,
* MEDIA_ROOT/blog/2017/02/01/travel-20170131.jpg 경로
* DB필드에는 "blog/2017/02/01/travel-20170131.jpg"
#### 템플릿 내에서 각 media 파일 URL처리
방법1) 수동으로 settings.MEDIA_URL Prefix 붙이기 (BAD)  
<img src="/media/blog/2017/02/01/travel-20170131.jpg" />  
경고 : settings.MEDIA_URL 설정은 언제라도 변경될 수 있음  
방법2) FileField/ImageField의 .url 속성을 통해 자동으로 settings.MEDIA_URL Prefix 붙이기
    <img src="{{ post.photo.url }}" %}" />  
Tip) .path속성은 파일시스템 상의 절대경로  
  * settings.MEDIA_ROOT가 Prefix로 붙음
### 개발환경에서의 static 파일 서빙
* static files와 다르게 개발서버에서 서빙 미지원
* 개발 편의성 목적으로 직접 서빙 Rule 추가 가능
askdjango/urls.py
```
from django.conf import settings
from django.conf.urls.static import static
# 중략
# settings.DEBUG=False에서는 static함수에서 빈 리스트를 리턴
urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```
좀 더 일반적인 코딩...
```
import re
from django.conf import settings
from django.views.static import serve
if '://' not in settings.MEDIA_URL: # 외부서버를 지정하지 않았다면
 prefix = re.escape(settings.MEDIA_URL.lstrip('/'))
 pattern = r'^%s(?P<path>.*)$' % prefix
 urlpatterns += [
 url(pattern, serve, {'document_root': settings.MEDIA_ROOT}),
 ]
```
#### File Upload Handler
* 메모리에 담겨 전달 (by MemoryFileUploadHandler)
  * 파일크기가 2.5MB (settings.FILE_UPLOAD_MAX_MEMORY_SIZE) 이하일 경우
* 디스크에 담겨 전달 (by TemporaryFileUploadHandler)
  * 파일크기가 2.5MB 초과할 경우

Image썸네일 만들기
=================
### 파이썬 이미지 처리 라이브러리
* PIL (Python Image Library) : 마지막 업데이트 2009
* Pillow : PIL fork
* 기존 PIL 활용코드를 그대로 쓸 수 있습니다.
* PILKit : PIL 유틸리티 라이브러리
* Wand #doc : ImageMagick 파이썬 바인딩
### PILKit
> pip install pilkit

### 다양한 Processors 지원
* ProcessorPipeline, Adjust, Reflection, Transpose, Anchor, MakeOpaque
* TrimBorderColor, Crop, SmartCrop
* ColorOverlay
* Resize, ResizeToCover, ResizeToFill, SmartResize, ResizeCanvas, AddBorder, ResizeToFit, Thumbnail
다 볼 수 없으니 여기선 Thumbnail만 보기로 함... 
### requests를 이용하여, 이미지 다운받기
* 설치 : pip install requests
```
    import requests
    img_binary = requests.get("이미지URL").content
    with open("저장할파일경로", "wb") as f:
     f.write(img_binary)
```
### [PILKit] Thumbnail
```
    from PIL import Image
    from pilkit.processors import Thumbnail
    processor = Thumbnail(width=300, height=300)
    img = Image.open("읽어올이미지경로")
    thumb_img = processor.process(img)
    thumb_img.save("sample-300x300.png")
    for quality in [100, 80, 60, 40, 20]:
     thumb_img.save("sample-300x300-{}.jpg".format(quality), quality=quality)
```
ImageField 썸네일
================
이미지 썸네일 Helper 장고 앱. 몇 가지
* django-imagekit 추천!!
* sorl-thumbnail
* easy-thumbnails
#### django-imagekit 설치
> pip install pillow
> pip install django-imagekit # PILKit 추가설치

* settings.INSTALLED_APPS 에 "imagekit" 추가
* 실제 이미지 처리 시에는 PILKit 가 사용됨.

#### 활용 - 원본 ImageField로부터 썸네일 Field 생성
```
from django.db import models
from imagekit.models import ImageSpecField
from imagekit.processors import Thumbnail
class Post(models.Model):
 photo = models.ImageField()
 photo_thumbnail = ImageSpecField( # settings.MEDIA_ROOT 내 CACHES/ 하위 경로에 생성
 source='photo', # 원본 ImageField 명
 processors=[Thumbnail(100, 50)], # 처리할 작업목록
 format='JPEG', # 최종 저장포맷
 options={'quality': 60}) # 저장 옵션
```
ImageSpecField  
* url, path, width, height 속성 지원
* Form에서는 렌더링되지 않음  
#### 활용 - 원본 이미지를 유지 X, 썸네일 Field만 저장
```
from django.db import models
from imagekit.models import ProcessedImageField
from imagekit.processors import Thumbnail
class Post(models.Model):
 photo_thumbnail = ProcessedImageField(
 upload_to='blog/post',
 processors=[Thumbnail(100, 50)], # 처리할 작업목록
 format='JPEG', # 최종 저장포맷
 options={'quality': 60}) # 저장 옵션
```
#### 템플릿에서 직접 이미지 썸네일 처리하기
기본 지원 Generator : "imagekit:thumbnail" #
* width (int) : thumbnail 가로크기 지정
* height (int) : thumbnail 세로 크기 지정
* crop (bool, 디폴트 True) : 이미지가 클 경우, Crop 여부
* upscale (bool, 디폴트 True) : 이미지가 작을 경우, 이미지 확대 여부
#### thumbnail Template Tag 활용
* source 상단에 {% load imagekit %} 추가
```
    {% thumbnail "300x300" post.photo %} <!-- 이미지 태그 생성 -->
    {% thumbnail "300x300" post.photo as thumb %} <!-- 썸네일 file object 획득 -->
    <img src="{{ thumb.url }}" width="{{ thumb.width }}" height="{{ thumb.height }}/>
    {% thumbnail "300x300" post.photo -- id="myimg" classs="mycls" %} <!-- 추가 속성 정의 -->
```
#### generateimage Template Tag 활용
```
    {% generateimage "imagekit:thumbnail" source=post.photo width=300 height=300 %}
    {% generateimage "imagekit:thumbnail" source=post.photo width=300 height=300 as thumb %}
    <img src="{{ thumb.url }}" width="{{ thumb.width }}" height="{{ thumb.height }}/>
    {% generateimage "imagekit:thumbnail" source=post.photo width=300 height=300 -- id="myimg" class="mycls" %}
```