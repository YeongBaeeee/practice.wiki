Model Relationship Fields
=========================

포스팅과 댓글, 포스팅과 글쓴이, 포스팅과 카테고리 등의 정보를 RDBMS(Relational Database management System)  
에 저장하기 위해서는, Relation에 대한 이해가 필요관계가 있는 Record끼지 서로 연결(Link)  
* ForeignKey - 1:N 관계를 표현
* ManyToManyField - M:N 관계를 표현
* 중간 테이블이 생성되며, ForeignKey 관계로 참조
* OneToOneField - 1:1 관계를 표현

### 데이터베이스 정규화
* 정규화 : RDBMS 설꼐에서 중복을 최소화하게 데이터를 구조화하는 프로세스
* 충분히 정규화하지 않는다면, 중복 정보가 복수 개의 Row/Column에 혼재 
* Record 갱신/삭제 시에 관련 Row/Column에 대해서 처리되지 않을 경우, 논리적 모순 발생  
* 경우에 따라 비정규화 과정이 필요

### 1:N - 포스팅과 댓글
```
class Comment(models.Model):
    post = models.ForeignKey(Post) # Point!!
    author = models.CharField(max_length=50)
    massage = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```
blog/..../post_detail.html
```
<body>
...<생략>
<hr/>
<h3>Comment</h3>
<ul>
    <li>
    {% for comment in post.comment_set.all %}
        {{ comment.message }}
        <small>by {{ comment.author }}</small>
        <small>at {{ comment.updated_at }}</small>
    </li>
    {% endfor %}
</ul>
```
