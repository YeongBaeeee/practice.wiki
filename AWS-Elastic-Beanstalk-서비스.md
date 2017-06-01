AWS Elastic Beanstalk
=====================
PaaS가 아니라, 자동화된 IaaS 관리 서비스 
파스                  이아스  
* AWS CloudFormation을 통한 배포 서비스
* 용량 프로비저닝, 로드 밸런싱, Auto Scaling, 애플리케이션 배포 등의 세부 정보를 자동으로 처리하여 사용자의 애플리케이션 버전을 실행할 수 있는 환경  
* EC2, RDS, Elastic Load Balancing, Auto Scaling, S3, SNS 등을 조합
* Python, Java, PHP, Node.js,Ruby, .NET, Go, Docker 지원 AWS
### 주요 용어
* Application : 다수 Environment을 담는 컨테이너
* Environment : 장고 애플리케이션 적용 환경
* Application Versions
  * 장고 애플리케이션 배포 히스토리
  * 언제라도 지정 버전으로 Environment에 배포 가능 (롤백)
## AWS EB 배포 준비
### EB에 파이썬 플랫폼 배포 순서
* 장고 소스코드 체크
  * .gitignore 파일 체크
  * requirements.txt 파일 체크 : 지정해두면 자동 설치
  * AWS EB용 settings 체크
* EB 설정
  * .ebextensions/options.config 파일 생성/체크
    * 파일명은 Don't care.
    * .ebextensions 디렉토리내 모든 config를 수행
* EB 배포
  * 방법1) 프로젝트를 zip 압축해서, EB 콘솔에서 배포
  * 방법2) EB CLI통해서 배포
