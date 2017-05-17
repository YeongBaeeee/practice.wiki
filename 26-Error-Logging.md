Error Logging
=============
### 로그
특정 형식으로 현 상황을 기록하는 문자열 기록  
* 디버그 로그 : 디버깅을 목적으로 자세하게 로깅
* 웹서버 ACCESS LOG / ERROR LOG
> [09/Feb/2017 07:04:26] "GET /blog/1/ HTTP/1.1" 200 18314
> [09/Feb/2017 07:04:33] "GET /blog/6/ HTTP/1.1" 200 12314

* 오류 로그 : 오류에 대한 자세한 정보를 로깅 
* 그 외 다양한 상황을 기록
### logging 
파이썬 빌트인 logging 모듈을 통해 지원  
장고 로깅 설정은 logging.config.dictConfig 포맷을 사용  
* Loggers 
* Handlers 
* Filters 
* Formatters : LogRecord 속성 지원
### logger
named bucket을 지정하여, 현 모듈에서 쓸 logger 획득  
지원 Level : debug, info, warning, error, critical  
myapp/views.py
```
import logging
logger = logging.getLogger('myapp.views' <-- named bucket!)
def post_list(request):
 logger.error('Something went wrong!')
```
### named bucket
* 마침표로 parent/child 계층 구분
  * ex) django.security.csrf 로그: django.security와 django에 전파
* 부모 namespace로의 전파를 막을려면, 해당 handlers에 propagate=False 설정
#### django 에서 사용 중인 named bucket
* django
* django.contrib.gis
* django.db.backends
* django.db.backends.schema
* django.request
* django.security.csrf
* django.server
* django.template
별도 설정해서 log 처리도 가능
### sentry
* Error 로깅은 Sentry 를 이용하시면 편리
  * 지원 언어/플랫폼 : Python, JavaScript, PHP, Ruby, Java, Cocoa, C#, Go, Elixir 등등...
* 실 서버 배포했을 때, 오류현황을 모아서 볼 수 있고, 이메일 알림도 지원
* 서비스 버전 pricing 및 설치 버전 제공
### sentry 서비스, 장고설정
쉘> pip install raven
프로젝트/settings.py
```
INSTALLED_APPS = [
 # 생략
 'raven.contrib.django.raven_compat',
]
import raven
GIT_ROOT = os.path.join(BASE_DIR, '..') # FIXME: 현 프로젝트 ROOT 지정
if os.path.exists(os.path.join(GIT_ROOT, '.git')):
 release = raven.fetch_git_sha(GIT_ROOT) # 현재 최근 커밋해시 획득
else:
 release = 'dev'
RAVEN_CONFIG = {
 'release': release,
 # FIXME: 각자 설정에 맞춰 수정 - https://docs.sentry.io/clients/python/integrations/django/
 'dsn': 'https://--------------------------------:--------------------------------@sentry.io/124899',
}
```
장고 프로젝트에서 sentry 연동 테스트
쉘> python manage.py raven test
Client configuration:
 base_url : https://sentry.io
 project : 12***1
 public_key : c164****************************
 secret_key : 3920****************************
Sending a test message... Event ID was '7697********423*********ba1*****'
