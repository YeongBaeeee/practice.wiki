Django Admin
============


```
class PostAdmin(admin.ModelAdmin):
    list_display = ['id', 'title', 'content']
admin.site.register(Post, PostAdmin) # 참고: 같은 모델 중복 등록은 불가

# 등록법 3 : 장식자 형태로 지원
@admin.register(Post)
class PostAdmin(admin.ModelAdmin):
list_display = ['id', 'title', 'content']
```
Admin Action
-------------
* 대개 선택된 Model Instance 들에 대해 Bulk Update 용도  
* ModelAdmin 클래스내 멤버함수로 action 함수를 구현  
    * 멤버함수.short_description 을 통해, action 설명 추가  
* ModelAdmin actions 내에 등록  

blog/models.py에  
```
    #
    # blog/models.py
    #
    STATUS_CHOICES = (
    ('d', 'Draft'),
    ('p', 'Published'),
    ('w', 'Withdrawn'),
    )
    class Post(models.Model):
    # 중략
    status = models.CharField(max_length=1, choices=STATUS_CHOICES)
```
이렇게 수정해주고 makemigrations 해주면 
```
    (myvenv) ubuntu@ip-172-31-17-74:~/askdjango$ python manage.py makemigrations blog
    You are trying to add a non-nullable field 'status' to post without a default; we can't do that (the database needs something to populate existing rows).
    Please select a fix:
     1) Provide a one-off default now (will be set on all existing rows with a null value for this column)
     2) Quit, and let me add a default in models.py
    Select an option: 1
    Please enter the default value now, as valid Python
    The datetime and django.utils.timezone modules are available, so you can do e.g. timezone.now
    Type 'exit' to exit this prompt
    >>> 'd'        
    Migrations for 'blog':
      blog/migrations/0004_post_status.py
        - Add field status to post
```
이렇게 물어봄. 새로생긴 field인 status에 default값이 없다고 말하는것. 지정해줄래 아니면 그냥 models에서 지정할까?  
나는  'd'로 지정하겠다고 했음  

action을 이제 admin.py에 등록해야함  
```
class PostAdmin(admin.ModelAdmin):
    actions = ['make_published']
    def make_published(self, request, queryset):
        updated_count = queryset.update(status='p') #Queryset.update를 사용
        self.message_user(request, '{} sucessfully marked as published'.format(updated_count)) # django의 message framework을 사용
        make_published.short_description = 'Mark selected stories as published'
```

CRUD
====
