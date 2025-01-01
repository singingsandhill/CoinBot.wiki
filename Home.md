Welcome to the CoinBot wiki!

# 1. 프로젝트 개요
암호화폐 자동 매매를 위한 트레이딩 봇 프로젝트입니다.

# 2. 배포 환경
* 서비스 URL: http://run.blu2print.site:8081/market/chart (코인 자동 매매),<br>
&nbsp; &emsp; &emsp; &emsp; &emsp; http://run.blu2print.site:8081/running/home (러닝 크루 아카이브)
* 인프라: AWS EC2, Elastic Load Balancer, Route 53

# 3. 시스템 아키텍처
## 3-1. 서비스 구성
현재 단일 EC2 인스턴스에서 다음 3개의 프로젝트가 운영되고 있습니다.

1. CoinBot (포트: 8081)
* 암호화폐 트레이딩 봇 : Thymeleaf 기반 백엔드 서비스

2. Running Crew Archive (포트: 8081)
* 러닝크루 기록 관리 시스템 : Thymeleaf 기반 백엔드 서비스

3. KDT Hackathon Service (포트: 8080)
* 풀스택 개발 프로젝트

## 3-2. 아키텍처 설계 결정
**통합 배포 전략**: 
* 비용 최적화를 위해 CoinBot과 Running Crew Archive를 단일 애플리케이션으로 통합 

**리소스 최적화**:
* 컨트롤러 레벨에서 서비스 라우팅 구현
* 메모리 사용량 최소화를 위한 설계

**트래픽 관리**:
* AWS ELB를 통한 로드 밸런싱
* Route 53을 활용한 도메인 관리

## 3-3. 인프라 최적화 이력
초기에는 개별 EC2 인스턴스로 운영되었으나, 비용 효율성을 위해 현재의 통합 아키텍처로 마이그레이션되었습니다.

