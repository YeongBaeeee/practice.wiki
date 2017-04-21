Template Engine (Template Tag)
==============================
### 장고 철학
Model  Template  View  
다른데서는  
Model  View   Control  
### Template Engines 몇 가지  
* Django Template Engine : Django 기본 지원 템플릿 엔진  
* Jinja2 : 써드파티 엔진이었으나, 최근에 최소한의 지원이 내장됨  
* Django Template Engine과 문법이 유사  
* 장고 프로젝트에 쓸려면 django-jinja 추천  
* Mako, HamlPy  
장고 프로젝트에서 다른 템플릿 엔진을 쓸 수도 있으나, 가급적이면 기본 장고 템플릿 엔진에 먼저 익숙해지기를 권장  

### Django Template Engine Syntax
```
{% extends "base.html" %}
{# 파이썬 로직 불가. 템플릿 렌더링 전에 필요한 값을 인자로 받습니다. #}
{% for row in rows %}
 <tr>
 {% for name in row %}
 <td>{{ name }}</td>
 {% endfor %}
 </tr>
{% endfor %}
```

### Mako Syntax
```
<%inherit file="base.html"/>
<%
 rows = [[v for v in range(0,10)] for row in range(0,10)]
%>
<table>
 % for row in rows:
 ${makerow(row)}
 % endfor
</table>
<%def name="makerow(row)">
 <tr>
 % for name in row:
 <td>${name}</td>\
 % endfor
 </tr>
</%def>
```
### HamlPy Syntax
```
#profile
 .left.column
 #date 2010/02/18
 #address Toronto, ON
 .right.column
 #bio Jesse Miller <div id='profile'>

<div class='left column'>

<div id='date'>2010/02/18</div>

<div id='address'>Toronto, ON</div>
 </div>

<div class='right column'>

<div id='bio'>Jesse Miller</div>
 </div>
</div>
```

### Django Template Engine Variables  
* {{ first_name }}  
* {{ mydict.key }} : dict의 key에 attr처럼 접근  
* {{ myobj.attr }}  
* {{ myobj.func }} : 함수호출도 attr처럼 접근. 인자있는 함수호출 불가  
* {{ mylist.0 }} : 인덱스 접근도 attr처럼 접근  

### Django Template Tag
* Django Templates 용 함수
* {% %} 홀로 쓰이기도 하며, 2개 이상이 조합되기도 함.
* 빌트인 Tag가 지원되며, 장고앱 별로 커스텀 Tag 추가 가능
* block, comment, csrf_token, extends, for, for ... empty, if, ifchanged, include, load, lorem, now, url, verbatim, with 등
몇가지를 살펴 보겠음.  
#### block tag
* 템플릿 상속에서 사용
* 자식 템플릿이 오버라이딩할 block 영역을 정의
* 자식 템플릿은 부모가 정의한 block에 한해서 재정의만 가능. 그 외는 모두 무시됨
> {% block block-name %}
>  block 내에 내용을 쓰실 수 있습니다.
> {% endblock %}

#### comment tag
* 템플릿 주석 {# 주석 #} 한줄 주석 /**/ javascript <!-- --> html
* comment 영역을 서버 단에서 처리하지 않음. JavaScript 주석과 헷갈리면 안됨
> {% comment "Optional note" %}
> 이 부분은 렌더링되지 않습니다.
> {% endcomment %}

#### csrf_token tag
* Cross Site Request Forgeries를 막기 위해 CSRF Middleware가 제공  
* 이는 HTML Form의 POST요청에서 CSRF토큰을 체크하며, 이때 CSRF토큰이 필요  
* csrf_token tag를 통해 CSRF토큰을 발급받을 수 있음
```
<form method="POST" action="">
 {% csrf_token %}
 <input type="text" name="author" />
 <textarea name="message"></textarea>
 <input type="submit" />
</form>
```
### extends tag
* 자식 템플릿에서 부모 템플릿 상속을 명시
* extends tag는 항상 템플릿의 처음에 위치해야합니다.
* 상속받은 자식 템플릿은 부모 템플릿에서 정의한 block만 재정의할 수 있습니다.
> {% extends "base.html" %}

### for tag
* 지정 객체를 순회
* 파이썬의 for문과 동일
```
    <ul>
    {% for athlete in athlete_list %}
     <li>{{ athlete.name }}</li>
    {% endfor %}
    </ul>
```
### loop내 추가 지원 Variable
* forloop.counter : 반복 인덱스 (1부터 시작하여 1씩 증가)
* forloop.counter0 : 반복 인덱스 (0부터 시작하여 1씩 증가)
* forloop.revcounter : 반복 인덱스 (끝인덱스부터 시작, 1씩 감소)
* forloop.revcounter0 : 반복 인덱스 (끝인덱스-1부터 시작, 1씩 감소)
* forloop.first, forloop.last : 첫 실행 여부, 마지막 실행 여부
* forloop.parentloop : 중첩 loop에서 부모 loop를 지정
### for ... empty tag
* for tag 내에서 지정 object를 찾을 수 없거나, 비었을 때 empty block이 수행
```
    <ul>
     {% for athlete in athlete_list %}
     <li>{{ athlete.name }}</li>
     {% empty %}
     <li>Sorry, no athletes in this list.</li>
     {% endfor %}
    </ul>
```
### if tag 
* 파이썬의 if문과 동일
```
    {% if athlete_list %}
     Number of athletes: {{ athlete_list|length }}
    {% elif athlete_in_locker_room_list %}
     Athletes should be out of the locker room soon!
    {% else %}
     No athletes.
    {% endif %}
```
### if changed
* 변수가 지정되지 않으면, content의 내용이 변경되었을 때 True 판정
* 변수가 지정되면, 지정 변수값 변경이 되었을 때 True 판정
```
    <h1>Archive for {{ year }}</h1>
    {% for date in days %}
     {% ifchanged %}<h3>{{ date|date:"F" }}</h3>{% endifchanged %}
     <a href="{{ date|date:"M/d"|lower }}/">{{ date|date:"j" }}</a>
    {% endfor %}
    {% for date in days %}
     {% ifchanged date.date %}
     {{ date.date }}
     {% endifchanged %}
     {% ifchanged date.hour date.date %}
     {{ date.hour }}
     {% endifchanged %}
    {% endfor %}
```
### include tag  
* 다른 템플릿을 로딩/렌더링을 수행하며, 현재 context가 그대로 전달  context 변수 목록같은것!
* include 시에 keyword 인자를 지정하여, 추가 context 지정 가능  
> {% include "foo/bar.html" %}
> {% include "name_snippet.html" with person="Jane" greeting="Hello" %}

### load tag 
* 커스텀 Template Tag/Filter Set 로딩
* load 시에 다수 팩키지 기입 가능
> {% load custom_tags1 package.other_tags2 %}

* load 시에 library내 특정 filter/tag 선택적 로딩 기능
> {% load foo bar from custom_tags1 %}

* 더 알아보기 : https://docs.djangoproject.com/en/1.10/howto/custom-template-tags/
### lorem tag 
* 랜덤 채우기 텍스트를 생성
> {% lorem [count] [method] [random] %}

* count : 생성할 단락/단어의 수 (디폴트 : 1)
* method : 단어일 경우 w 지정, HTML 단락일 경우 p 지정, Plain Text 단락일 경우 b 지정 (디폴트: b)
* random : random 지정/미지정, 지정 시에는 보통의 채우기 텍스트 ("Lorem ipsum dolor sit amet ...")를 쓰지 않고, 랜덤 문자열 생성
#### Examples
* {% lorem %} : 보통의 채우기 텍스트 출력
* {% lorem 3 p %} : HTML 단락 3개 출력
* {% lorem 2 w random %} : 랜덤 단어 2개 출력
### now tag   
* 현재 날짜/시각을 출력  
* 출력포맷은 date templatetag(https://docs.djangoproject.com/en/1.10/ref/templates/builtins/#std:templatefilter-date) 참고  
> It is {% now "jS F Y H:i" %}

### url tag  
* URL Reverse를 수행한 URL문자열을 출력
* 인자처리는 django.shortcuts.resolve_url 함수와 유사하게 처리하나, get_absolute_url 처리는 하지 않음.
```
    {% url "some-url-name-1" %}
    {% url "some-url-name-2" arg arg2 %}
    {% url "some-url-name-2" arg arg2 as the_url %}
```
### verbatim
* 지정 블락 내에서는 장고 템플릿 엔진을 통한 렌더링을 수행하지 않음. 다른언어에서 처리하기위해..
* 대개 자바스크립트에서 {{ }} 를 쓸 수 있도록 하기 위한 목적
> {% verbatim %}
> {{if dying}}Still alive.{{/if}}
> {% endverbatim %}

* AngularJS는 장고템플릿엔진과 동일한 interpolation symbol 을 쓰기 때문에 충돌 발생.
* 방안1) 장고 측에서 verbotim tag 를 통해 angularjs에서 쓸 수 있도록 영역을 보장해주거나,
* 방안2) angularjs 측에서 interpolation symbol을 변경
```
    {% verbatim %}
    <div ng-app="">
     <p>Name: <input type="text" ng-model="name"></p>
     <p>You wrote: {{ name }}</p> <!-- verbatim을 쓰지 않으면, 이 부분을 django에서 먼저 처리해버림. -->
    </div>
    {% endverbatim %}
```
### with tag 
* 변수에 새로운 값을 assign
```
    {% with alpha=1 beta=2 %}
     ...
    {% endwith %}
    {% with total=business.employees.count %}
     {{ total }} employee{{ total|pluralize }}
    {% endwith %}
```
이외에도 수많은 빌트인 Template Tag(https://docs.djangoproject.com/en/1.10/ref/templates/builtins/#built-in-tag-reference)  
Template Engines (Template Filter)
==================================
템플릿 변수값 변환을 위한 함수이며, 다수 필터 함수를 연결 가능
* {{ var|filter1 }}, {{ var|filter2:인자 }}, {{ var|filter3:인자|filter4 }}
   첫번째인자->           1-->     <--2           1-->     <--2
                                               filter3의 결과값 -->           
* 빌트인 Filter가 지원되며, 장고앱 별로 커스텀 Filter 추가 가능
* date, time, timesince, timeuntil, default, default_if_none, join, length, linebreaks, linebreaksbr, pprint, random, safe, slice, striptags, truncatechars, truncatechars_html,truncatewords, truncatewords_html, urlencode, urlize 등  
### 날짜/시각 출력형식 지정 date filter / time filter  
* 지정포맷으로 출력
* PHP의 date() 포맷 과 유사
```
    {{ datetime_obj|date:"D d M Y" }} => 'Wed 09 Jan 2008'
    {{ datetime_obj|date:"DATE_FORMAT" }} => 디폴트 'N j, Y' (e.g. Feb. 4, 2003)
    {{ datetime_obj|date:"DATETIME_FORMAT" }} => 디폴트 'N j, Y, P' (e.g. Feb. 4, 2003, 4 p.m.)
    {{ datetime_obj|date:"SHORT_DATE_FORMAT" }} => 디폴트 'm/d/Y' (e.g. 12/31/2003)
    {{ datetime_obj|date:"SHORT_DATETIME_FORMAT" }} => 디폴트 'm/d/Y P' (e.g. 12/31/2003 4 p.m.)
    {{ datetime_obj|time:"TIME_FORMAT" }} => 디폴트 'P' (e.g. 4 p.m.)
```
* DATE_FORMST, DATETIME_FORMAT,
SHORT_DATE_FORMAT, SHORT_DATETIME_FORMAT은 프로젝트 settings 내에서 재정의
* {{ datetime_obj|date }} 와 같이 인자가 지정되지 않을 경우, DATE_FORMAT 설정이 사용됨.

### timesince filter / timeuntil filter
``
    {{ past_dt|timesince }} => 현재시각 기준 (now - past_dt)
    {{ past_dt|timesince:criteria_dt }} => 기준시각 기준 (criteria_dt - past_dt)
    {{ future_dt|timeuntil }} => 현재시각 기준 (future_dt - now)
    {{ future_dt|timeuntil:past_dt}} => 기준시각 기준 (future_dt - past_dt)
```
* timesince : 과거시각 (past_dt) (1 June 2006), 기준시각 (08:00on 1 June 2006) 일 경우 : "8 hours" 출력 페북처럼...
* timezone 정보가 없는 (offset-naive) datetime object와 timezone 정보가 있는 (offset-aware) datetime object를 서로 비교할 경우, 빈 문자열을 출력  
### default filter / default_if_none filter  
* default : 값이 False일 경우, 지정 디폴트값으로 출력
* 값이 None이거나 빈 문자열/리스트/튜플 등
* default_if_none : 값이 None일 경우, 지정 디폴트값으로 출력
```
    {{ value|default:"nothing" }}
    {{ value|default_if_none:"nothing" }}
```
### join filter  
* 순회가능한 객체를 지정 문자열로 연결
* 파이썬의 str.join(list)과 동일
> {{ value|join:" // " }} => ['a', 'b', 'c'] 일 경우, "a // b // c"를 출력

### length filter  
* value의 길이를 출력
* 파이썬의 len(value)과 동일
* Undefined 변수일 경우 0을 출력
> {{ value|length }} => ['a', 'b', 'c', 'd'] 일 경우 4 를 출력

### linebreaks filter
* 빈 줄은 단위로 <p>태그로 감싸고, 개행1개는 <br>태그로 출력
```
    value = "Joel\nis a slug"
    {{ vaule|linebreaks }}
    <p>Joel<br/>is a slug</p>
``
### linebreaksbr filter
* 모든 개행을 <br>태그로 출력
```
    value = "Joel\nis a slug"
    {{ vaule|linebreaks }}
    Joel<br/>is a slug
```
### pprint filter  
* pprint.pprint() 래핑
* 디버깅 목적
### random filter 
* 지정 리스트에서 랜덤 아이템을 출력
> {{ value|random }} => ['a', 'b', 'c', 'd'] 일 경우 'b' 출력 가능

### safe filter 
* HTML Escaping이 수행되지 않도록, 문자열을 SafeString으로 변환
* autoescaping이 off로 지정될 경우, 이 필터는 작동하지 않음.
### slice filter 
* 슬라이싱된 리스트를 출력
* 파이썬의 리스트 슬라이싱 문법과 동일
> {{ some_list|slice:":2" }} => ['a', 'b', 'c']일 경우 ['a', 'b']

### striptags filter 
* [X]HTML 태그를 모두 제거하지만, non valid HTML 일 경우 제거가되지 않을 수 있음.
* 좀 더 견고한 제거가 필요하다면, bleach 파이썬 라이브러리 (clean메소드) 출력
```
    value = "<b>Joel</b> <button>is</button> a <span>slug</span>"
    {{ value|striptags }} => "Joel is a slug".
```
### truncatechars filter / truncatechars_html filter  
* truncatechars : 문자열을 지정 글자갯수까지 줄이며, 줄여질 경우 끝에 "..."를 추가  
* truncatechars_html : html태그를 보호하면서, 문자열을 지정 글자갯수까지 줄이며, 줄여질 경우 끝에 "..."를 추가  
```
    value1 = "Joel is a slug"
    value2 = "<p>Joel is a slug</p>"
    {{ value1|truncatechars:9 }} => "Joel i..."
    {{ value2|truncatechars_html:9 }} => "<p>Joel i...</p>"
```
### truncatewords filter / truncatewords_html filter
* truncatewords : 문자열을 지정 단어갯수까지 줄이며, 줄여질 경우 끝에 "..."를 추가  
* truncatewords_html : html태그를 보호하면서, 문자열을 지정 단어 갯수까지 줄이며, 줄여질 경우 끝에 "..."를 추가  
```
    value1 = "Joel is a slug"
    value2 = "<p>Joel is a slug</p>"
    {{ value1|truncatewords:2 }} => "Joel is ..."
    {{ value2|truncatewords_html:2 }} => "<p>Joel is ...</p>"
```
### urlencode filter 
* 지정값을 urlencode 처리
```
    value = "https://www.example.org/foo?a=b&c=d"
    {{ value|urlencode }} => "https%3A//www.example.org/foo%3Fa%3Db%26c%3Dd"
```
### urlize filter 
* URL 문자열과 이메일주소 문자열을 클릭가능한 링크로 변환/출력  
* URL일 경우  
* 문자열이 http://, https://, www. 로 시작할 경우 변환  
* 문자열이 도메인만 지정되었을 경우, 최상위 도메인이 .com, .edu, .gov, .int, .mil, .net, .org 일 경우 변환  
* 생성된 URL에는 rel="nofollow" 속성이 추가
* https://goo.gl/aia1t 는 변환되나, goo.gl/aia1t 는 변환 불가
```
    value1 = "Check out www.djangoproject.com"
    value2 = "Send questions to foo@example.com"
    {{ value1|urlize }}
     => "Check out <a href="http://www.djangoproject.com" rel="nofollow">
     www.djangoproject.com
     </a>"
    {{ value2|urlize }}
     => "Send questions to <a href="mailto:foo@example.com">foo@example.com</a>"
```