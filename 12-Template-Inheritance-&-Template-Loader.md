Template Inheritance
====================
여러 템플릿 파일 별로 필연적으로 발생하는 중복을 상속을 통해 중복 제거  
상속은 여러 번 이뤄질 수 있음  
부모 템플릿은 전체 레이아웃을 정의하며, 자식 템플릿이 재정의할 block을 다수 정의해야 함  
자식 템플릿은 부모 템플릿을 상속받은 후에 부모 템플릿의 ***block 영역에대해 재정의만 가능***하며 그 외 코드는 무시  
템플릿 상속 문법 : 항시 자식템플릿 코드 내, 최상단에 쓰여져야함.  
```
{% extends "부모템플릿경로" %}
```
상속을 쓰기 전
-------------
blog/templates/blog/post_list.html
////으로 중복영역 표시
```
///////////////////////////////////////////
<!doctype html>
<html>
<head>
 <meta charset="utf-8" />
 <title>AskDjango Blog</title>
</head>
<body>
 <h1>AskDjango Blog</h1>
///////////////////////////////////////////
 {% for post in post_list %}
 <a href="{% url "blog:post_detail" post.id %}">{{ post.title }}</a>
 {% endfor %}
///////////////////////////////////////////
 <hr/>
 &copy; 2017. AskDjango
</body>
</html>
///////////////////////////////////////////
```

blog/templates/blog/post_detail.html
```
///////////////////////////////////////////
<!doctype html>
<html>
<head>
 <meta charset="utf-8" />
 <title>AskDjango Blog</title>
</head>
<body>
 <h1>AskDjango Blog</h1>
///////////////////////////////////////////
 <h2>{{ post.title }}</h2>
 {% if post.image %}
 <img src="{{ post.image.url }}" />
 {% endif %}
 {{ post.content|linebreaks }}
///////////////////////////////////////////
 <hr/>
 &copy; 2017. AskDjango
</body>
</html>
///////////////////////////////////////////
```
상속을 쓰고 나면
---------------
blog/templates/blog/post_list.html
```
{% extends "blog/layout.html" %}
{% block content %}
 {% for post in post_list %}
 <a href="{% url "blog:post_detail" post.id %}">{{ post.title }}</a>
 {% endfor %}
{% endblock %}
```
blog/templates/blog/post_detail.html
```
{% extends "blog/layout.html" %}
{% block content %}
 <h2>{{ post.title }}</h2>
 {% if post.image %}
 <img src="{{ post.image.url }}" />
 {% endif %}
 {{ post.content|linebreaks }}
{% endblock %}
```
### 부모템플릿 작성법
blog/layout.html
```
<!doctype html> <html> <head>
<meta charset="utf-8" />
<title
>AskDjango Blog</title>
</head>
<body>

<h1>AskDjango Blog</h1>
 {% block content %}   
 {% endblock %}

<hr/>
 &copy; 2017. AskDjango
</body>
</html>
```
2단계의 상속을 추천
------------------
* 프로젝트 전반적인 레이아웃 템플릿 : askdjango/templates/layout.html
   * 각 앱 별 레이아웃 템플릿 #1 : blog/templates/blog/layout.html
   * 각 템플릿 #1 : blog/templates/blog/post_list.html
   * 각 템플릿 #2 : blog/templates/blog/post_detail.html
   * 각 템플릿 #3 : blog/templates/blog/post_form.html
   * 각 앱 별 레이아웃 템플릿 #2 : shop/templates/shop/layout.html
   * 각 템플릿 #4 : shop/templates/shop/item_list.html
   * 각 템플릿 #5 : shop/templates/shop/item_detail.html
   * 각 템플릿 #6 : shop/templates/shop/item_order_form.html
Template Loader에 대한 이해가 필요

templates/layout.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>{% block title %}Django{% endblock %}</title>
</head>
<body>

<h1>Django Blog</h1>

{% block content %}
{% endblock %}

</body>
</html>
```
blog/templates/blog/layout.html
```
{% extends "layout.html" %}

{%  block titel %}Blog{% endblock %}
```
blog/templates/blog/post_list.html
```
{% extends "blog/layout.html" %}

{% block content %}
    <form action="" method="get">
    <input type="text" name="q" value="{{ q }}"/>
    <input type="submit" value="검색"/>
</form>

<ul>
{% for post in post_list %}
    <li>
        {{ post.id }}
        <a href ="/blog/{{ post.id }}">
            {{ post.title }}
        </a>
        <small>by {{ post.author }}</small>
        <small>at {{ post.updated_at }} </small>
    </li>
{% endfor %}
</ul>

<ul>
    <li>http://www.13.124.86.222:8000/blog/ 로 접속해보세요.</li>
</ul>
{%  endblock %}
```
요렇게~~~~!!!!!!
그리고 마지막으로 setting.py에 새로만든 templates경로를 알려줘야함.

Template Loader
================