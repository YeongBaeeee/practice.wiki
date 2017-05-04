Form Template Custom Render
===========================
### 기본 스타일로 렌더링Form 의 기본 제공 HTML Render  
* form.as_table(), form.as_ul(), form.as_p()  
* str(form)을 통해 .as_table() 함수 호출  
```
    <form action="" method="post">
     {% csrf_token %}
    
    <legend>Post Form</legend>
    
    <table>
     {{ form.as_table }}
     </table>
    
    <input type="submit" />
    </form>
    <script>
    /* 자바스크립트로 user_agent 필드값 채워넣기 */
    var dom = document.getElementById('{{ form.user_agent.id_for_label }}');
    dom.value = navigator.userAgent;
    </script>
```
### bootstrap3로 약간 멋내기
```
    <link rel="stylesheet"
     href="//maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" />
    <form method="post" action="">
     <legend>Post Form</legend>
     {% csrf_token %}
     <table class="table table-bordered table-hover">
     {{ form.as_table }}
     </table>
     <input type="submit" class="btn btn-primary btn-lg" />
    </form>
    <script>
    /* 자바스크립트로 user_agent 필드값 채워넣기 */
    var dom = document.getElementById('{{ form.user_agent.id_for_label }}');
    dom.value = navigator.userAgent;
    </script>
```
## 한땀한땀 직접 HTML 마크업하기
### 템플릿 Level 1 - 필드별로 하나하나 지정해 서 렌더링 
자유도가 가장 높음!!  
```
    <form action="" method="post">
    <legend>Post Form</legend>
     {% csrf_token %}
     {% for error in form.non_field_errors %} <!-- non 필드 errors 목록 노출 -->
     {{ error }}
     {{ form.user_agen }}
     {% endfor %} <!-- 위젯 렌더링 -->
    <table>
    <tr>
    <td>{{ form.title.label_tag }}</td>
    <td> {{ form.title }} <!-- 위젯 렌더링 -->
     {{ form.title.help_text }} <!-- help_text 노출 -->
     {% for error in form.title.errors %} <!-- title errors 목록 노출 -->
     {{ erorr }}
     {% endfor %}
     </td>
     </tr>
    <tr>
    <td>{{ form.content.label_tag }}</td>
    <td>
     {{ form.content }}
     {{ form.content.help_text }}
     {% for error in form.content.errors %}
     {{ error }}
     {% endfor %}
     </td>
     </tr>
     </table>
    <input type="submit" />
    </form>
    <script>
    /* 자바스크립트로 user_agent 필드값 채워넣기 */
    var dom = document.getElementById('{{ form.user_agent.id_for_label }}');
    dom.value = navigator.userAgent;
    </script>
```
### 템플릿 Level 2 - 일괄적으로 렌더링 (비추)
의도치않게 hidden필드인 user_agent 필드의 label이 노출됨  
```
    <form action="" method="post">
    <legend>Post Form</legend>
     {% csrf_token %}
     {% for error in form.non_field_errors %}
     {{ error }}
     {% endfor %}
     <!-- visible/hidden fields 모두한 스타일로 렌더링 hidden fields에 대해서도 label_tag/help_text가 출력되기 때문에 비추 -->
    <table>
     {% for field in form %}
    <tr>
    <td>{{ field.label_tag }}</td>
    <td>
     {{ field }}
     {{ field.help_text }}
     {% for error in field.errors %}
     {{ error }}
     {% endfor %}
     </td>
     </tr>
     {% endfor %}
     </table>
    <input type="submit" />
    </form>
    <script>
    var dom = document.getElementById('{{ form.user_agent.id_for_label }}');
    dom.value = navigator.userAgent;
    </script>
```
## 템플릿 Level 3 - visible/hidden 필드를구분하여 렌더링 (추천)
```
<link rel="stylesheet" href="//maxcdn.bootstrapcdn.com/bootswatch/3.3.7/lumen/bootstrap.min.css" />
<script src="http://code.jquery.com/jquery-2.2.4.min.js"></script>

<div class="container">
    <div class="row">
        <div class="col-md-12">
            <h1>Post Form</h1>


<form action="" method="post" class="form-horizontal">
    {%  csrf_token %}

    {% for error in form.non_field_errors %}
        <div class="alert alert-danger">
            {{ error }}
        </div>
    {% endfor %}

    {% for field in form.hidden_fields %}
        {{ field }}
    {% endfor %}

    {% for field in form.visible_fields %}
        <div class="form-group">
            {{ field.label_tag }}
            <div class="col-sm-10">
                {{ field }}
                {% if field.help_text %}
                    <p class="help-block">{{ field.help_text }}</p>
                {% endif %}
                {% for error in field.errors %}
                    <div class="alert alert-danger">
                        {{ error }}
                    </div>
                {% endfor %}
            </div>
        </div>
    {% endfor %}
    <input type="submit" class="btn btn-primary btn-lg"/>
</form>
        </div>
    </div>
</div>


<script>
$(function() {
    $('.form-group label').addClass('col-sm-2');
    $('.form-group input, .form-group textarea').addClass('form-control'); });
    var dom = document.getElementById('{{ form.user_agent.id_for_label }}');
    dom.value = navigator.userAgent;
</script>
```
스펠링 조심하자.. 이걸로 한나절 날렸음.아 눈물난다.  
### django-bootstrap3 팩키지

>pip3 install django-bootstrap3
>settings.INSTALLED_APPS 에 "bootstrap3" 추가
```
{% load bootstrap3 %}

{% bootstrap_css %}
{% bootstrap_javascript %}

<div class="container">
    <div class="row">
        <div class="col-md-6 col-md-offset-3">
            <h1>Post Form</h1>
            <form action="" method="post">
                {% csrf_token %}
                {% bootstrap_form form %}
                <input type="submit" class="btn btn-primary" />
            </form>
        </div>
    </div>
</div>


<script>
    var dom = document.getElementById('{{ form.user_agent.id_for_label }}');
    dom.value = navigator.userAgent;

</script>
```
#### django-bootstrap3(pagination)
dojo/views.py
```
from django.views.generic import ListView
from .models import Post
post_list = ListView.as_view(model=Post, paginate_by=10)
```
dojo/post_form.html
```
{% load bootstrap3 staticfiles %}
{% bootstrap_css %}
{% bootstrap_javascript %}


<div class="container">
    <div class="row">
        <div class="col-md-6 col-md-offset-3">
            <table class="table table-bordered table-hover">
            <caption>Post List</caption>
            <thead>
                <tr>
                 <th>title</th>
                    <th>created at</th>
                 </tr>
             </thead>
            <tbody>
            {% for post in post_list %}
                <tr>
                    <td>{{ post.title }}</td>
                    <td>{{ post.updated_at }}</td>
                 </tr>
             {% endfor %}
     </tbody>
</table>

        </div>
    </div>
</div>

<div class="text-center">
    {% bootstrap_pagination page_obj %}
```