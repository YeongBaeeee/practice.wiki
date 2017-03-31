anaconda 설치

내 환경은 python 3.5 conda버전은 4.3.1로 python 3.6 대응이다. 4.3.1로 설치해도 되는지 고민이된다.
최신버전인만큼 3.5도 지원해주겠지?
2.4.0에서 3.5f지원 해주었고 갑자기 4.0으로 점프되었는데 혹시 모를 conda안에 파이썬버전의 혼동을 피하기 위해서
결과적으로 4.3.0이나 4.3.1 이나 거의 찾이가 없는듯 Navigator 버그 픽스되었음.
4.3.0 설치 결정

https://repo.continuum.io/archive/ 에 접속해서 원하는 버전 선택!

curl -O https://repo.continuum.io/archive/Anaconda3-4.3.0-Linux-x86_64.sh // -O 서버의 파일이름으로 저장

파일 완전성 검증
sha256sum Anaconda3-4.3.0-Linux-x86_64.sh  
e9169c3a5029aa820393ac92704eb9ee0701778a085ca7bdc3c57b388ac1beb6  Anaconda3-4.3.0-Linux-x86_64.sh

bash Anaconda3-4.3.0-Linux-x86_64.sh 

설치경로 기본값 마지막 path 등록 yes!! 하지만 해도 conda 실행 안됨.

.bashrc  파일 열어서 마지막줄 export PATH=/home/ubuntu/anaconda3/bin:$PATH 등록 

세션 재시작!! 그럼 됨!

알아두어야 할 사항은 현재 가상환경에서는 conda가 python과 연결은 안되있음 하지만 기본 쉘에는 연결되어있음.

Django

dojo app 추가 

정규표현식 매핑 연습

뷰인자로 넘겨받은 값은 문자열이다!

urls.py  # 인자를 1~3개 넘겨 받는 

url(r'^sum/(?P<x>\d+)/$', views.mysum),
url(r'^sum/(?P<x>\d+)/(?P<y>\d+)/$', views.mysum),
url(r'^sum/(?P<x>\d+)/(?P<y>\d+)/(?P<z>\d+)/$', views.mysum),

하지만 여러개 받을시에는 부적절 그래서 정규식을 좀 너프하게 구성

url(r'^sum/(?P<numbers>[\d/]+)/$', views.mysum),  # '숫자/' 한번이상 반복되면 views.mysum을 실행


views.py

def mysum(request, numbers):
    # request : HttpRequest
    # numbers = "1/2/3/4/5"  # 이런식으로 받게 된다.
    return HttpResponse(numbers)


In[2]: numbers ="234234/234/2341/5/14352352435/2345"
In[3]: numbers.split("/")
Out[3]: 
['234234', '234', '2341', '5', '14352352435', '2345']
In[4]: map(int, numbers.split('/'))  # int로 변환
Out[4]: 
<map at 0x4967940>
In[5]: list(map(int, numbers.split('/'))) # 시각적으로 확인
Out[5]: 
[234234, 234, 2341, 5, 14352352435, 2345]
In[6]: sum(map(int, numbers.split('/'))) # sum
Out[6]: 
14352591594

views.py

def mysum(request, numbers):
    # request : HttpRequest
    # numbers = "1/2/3/4/5"  # 이런식으로 받게 된다.
    return HttpResponse(sum(map(int, numbers.split('/'))))  # 수정



