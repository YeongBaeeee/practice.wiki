Welcome to the practice wiki!

apt-get update
apt-get upgrade
sudo apt install python3-pip

$ sudo pip3 install beautifulsoup4

$ sudo pip3 install numpy

$ sudo apt-get install python3-scipy 
※ scipy랑 matplotlib는 왠만해선 apt-get으로 설치하는게 좋다고함.
$ sudo apt-get install libfreetype6-dev libxft-dev
$ sudo pip3 install matplotlib
$ sudo apt-get install python-matplotlib

Django 설치

프로젝트 생성
django-admin startproject askdjango

앱생성
python manage.py startapp blog

하나의 프로젝트안에 여라가지의 app을 생성가능하다 

app을 project에 등록이 우선

urlpatterns 와 정규표현(공부가 필요)

ngrok.com으로 외부에서 개발서버에 접속 가능

aws를 사용할 경우 8000포트를 열어주고 runserver에서 0.0.0.0:8000으로 서버 실행

그리고 setting.py의 ALLOWED_HOSTS를 ['*'] 혹은 aws Elastic IP로 수정해야함
