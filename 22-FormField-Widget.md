FormField Widget
================
Widget
* UI 입력 요소
* class Widget(attrs=None)
* attrs : 해당 tag 의 property 지정
* self.attrs 를 통해 접근가능
```
>>> from django import forms
>>> name = forms.TextInput(attrs={'size': 10, 'title': 'Your name',})
>>> name.render('name', 'value', attrs=None)
'<input title="Your name" type="text" name="name" value="A name" size="10" required />'
```
### built-in widgets
* 텍스트 입력 : TextInput, NumberInput, EmailInput, URLInput, PasswordInput, HiddenInput, DateInput, DateTimeInput, TimeInput,Textarea
* select/콤보박스 : CheckboxInput, Select, NullBooleanSelect, SelectMultiple, RadioSelect, CheckboxSelectMultiple
* File upload : FileInput, ClearableFileInput
* Composite : MultipleHiddenInput, SplitDateTimeWidget, SplitHiddenDateTimeWidget, SelectDateWidget
### 위젯 지정
* Widget클래스 혹은 Widget인스턴스로 지정
  * Form Field 정의 시에 widget 을 통해 지정
```
class PostForm(forms.Form):
 lnglat = forms.CharField(max_length=50, widget=NaverMapPointWidget())
```
  * ModelForm Class 의 Meta 내 widgets를 통해 widget만 변경
```
class PostForm(forms.ModelForm):
 class Meta:
        .....
 widgets = {
 'lnglat': NaverMapPointWidget(),
 }
```
### 커스텀 위젯
위젯을 변경한다고 해서, 서버로 전달되는 값이 변경되는 것은 아님.  
단지 유저에게 UI편의성을 제공  
만드는 법  
* django.forms.Widget.render 멤버함수 재정의를 통해, 추가
HTML/CSS/JavaScript를 정의  
* ex) forms.TextInput 이나 forms.HiddenInput 기반에서 네이버 맵
위젯, 다음 맵 위젯, 구글 맵 위젯  
#### 네이버맵 경도/위도 입력위젯 -NaverMapPointWidget
* Naver Maps JavaScript API v3, 자바스크립트 지도 공식예제
* 오픈API이용신청을 통해 앱 등록 및 client id 발급
"애플리케이션 이름" 입력 및 "카테고리" 선택
이용목적 : "비로그인 오픈API" 체크  
비로그인 오픈 API 서비스 환경  
  * "지도" 체크
  * "웹 서비스 URL" 입력 : http://localhost:8000
#### 코드 예시
앱 등록 후, 발급받은 client id를 각 앱의 개요 탭에서 확인 가능  
/settings.py
> NAVER_CLIENT_ID = 'q768Di--------------' # FIXME: 이대로 복사하지마세요. 필히 각자 client_id를 지정
/widgets/naver_map_point_widget.py
````
import re
from django import forms
from django.conf import settings
from django.template.loader import render_to_string
class NaverMapPointWidget(forms.TextInput)
:
 BASE_LAT, BASE_LNG = '37.497921', '127.027636' # 강남역
 def render(self, name, value, attrs)
:
 width = str(self.attrs.get('width', 800))
 height = str(self.attrs.get('height', 600))
 if width.isdigit(): width += 'px'
 if height.isdigit(): height += 'px'
 context = { 'naver_client_id': settings.NAVER_CLIENT_ID,
 'id': attrs['id'], # 현재 formfield
의 html id
 'width': width, 'height': height,
'base_lat': self.BASE_LAT, 'base_lng': self.BASE_LNG}
 if value:
 try
:
 lng, lat = re.findall(r'[+-]?[\d\.]+', value)
 context.update({'base_lat': lat, 'base_lng': lng})
 except (IndexError, ValueError):
 pass
 attrs['readonly'] = 'readonly'
 parent_html = super().render(name, value, attrs)
 html = render_to_string('widgets/naver_map_point_widget.html', context)
 return parent_html + html
```