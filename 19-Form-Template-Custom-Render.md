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
    <form action="" method="post">
    <legend>Post Form</legend>
     {% csrf_token %}
     {% for error in form.non_field_errors %}
     {{ error }}
     {% endfor %}
     <!-- hidden fields는 위젯만 렌더링 -->
     {% for field in form.hidden_fields %}
     {{ field }}
     {% endfor %}
     <!-- visible fields는 모든 요소 렌더링 -->
    <table>
     {% for field in form.visible_fields %}
    <tr>
    
    <td
    >{{ field.label_tag }}</td>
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
