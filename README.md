# Hi-Coding Backend

> **스마트팜 키트 쇼핑몰과 식물 관리 서비스를 구현한 Java/Spring Boot 팀 프로젝트.** 커머스 API 개발과 AWS 서버 운영 과정에서 경험한 문제 해결을 중심으로 정리했습니다.

**Team Project** · Java 17 / Spring Boot 3.3.4 · AWS EC2 / RDS / S3 · Jenkins / Docker  
**운영 상태:** 비용 관리 목적으로 서비스 종료 (배포 및 트러블슈팅 기록 보존)

## 프로젝트 소개

Hi-Coding은 상품을 구매하고 재배 기기를 등록한 사용자가 식물을 관리할 수 있도록 쇼핑몰과 식물 관리 도메인을 결합한 프로젝트입니다. 인증, 상품·주문·결제·배송·쿠폰, 식물 및 성장 기록 관리 기능을 팀 단위로 개발했습니다.

팀 단위로 구현한 기능과 직접 참여한 작업을 구분해 소개합니다.

## 주요 기능

| 도메인 | 팀 프로젝트 구현 기능 |
| --- | --- |
| 계정·인증 | JWT 인증·재발급, Google/Naver OAuth2, 역할 기반 API 접근 제어 |
| 커머스 | 상품·카테고리 검색 및 관리, 장바구니, 주문·결제·환불, 배송, 쿠폰 |
| 식물 관리 | 기기 등록 후 식물 관리 권한 부여, 식물·성장 기록·환경 정보 관리 |
| 부가 기능 | MBTI 응답 기반 식물 추천, 이미지 업로드 및 AWS S3 저장 |

## 기술 스택

| 영역 | 주요 기술 |
| --- | --- |
| Backend | Java 17, Spring Boot 3.3.4, Spring Data JPA, Spring Security |
| Database | MySQL · Amazon RDS |
| Storage | Amazon S3 |
| Infrastructure | AWS EC2, Nginx, HTTPS / Certbot, Docker |
| CI/CD | Jenkins, GitHub Webhook, Docker Hub |

## 시스템 아키텍처

![Hi-Coding AWS 아키텍처](docs/images/hi-coding-architecture.svg)

AWS EC2에서 Nginx와 Spring Boot 애플리케이션을 운영하고 MySQL은 RDS로 분리했습니다. 식물 이미지 및 업로드 파일은 S3에 저장했습니다. **현재 운영 서버는 종료**되었으며, 그림은 당시 배포 구성을 설명합니다.

[배포 아카이브](docs/deployment-archive.md) · [S3 연동 문서](docs/aws-s3.md)

## 주요 엔티티 관계

쇼핑몰과 식물 관리가 결합된 도메인을 갖습니다. 아래 그림은 핵심 FK 참조 관계의 요약이며, 전체 스키마를 나타내는 완전한 ERD는 아닙니다.

<details>
<summary><b>엔티티 관계도 펼쳐 보기</b></summary>

![Hi-Coding 주요 엔티티 관계](docs/images/hi-coding-erd.svg)

</details>

## 개인 기여 및 운영 문제 해결

**상품·장바구니·주문 관련 커머스 API 일부 구현**과 **AWS 서버 운영·장애 대응**에 참여했습니다. 협업 과정에서는 API 연동 범위를 조율하고 서버 운영 문제를 해결했습니다.

| 경험 | 문제 또는 배경 | 대응 및 확인 사항 |
| --- | --- | --- |
| 커머스 API 협업 | 상품·장바구니·주문 도메인 간 데이터 및 API 연동 | 팀원 간 API 연동 범위 협의, 관련 기능 구현 참여 |
| EC2 메모리 부족 | 저사양 인스턴스에서 애플리케이션·Jenkins·Docker 빌드 동시 운영 | Swap 메모리 설정 및 운영 상태 확인 |
| 비정상 요청·봇 접근 | 반복적인 403/404 및 경로 탐색 요청 | Nginx 접근 로그 분석, Fail2Ban 적용 및 GeoIP·요청 제한 정책 검토·조정 |
| HTTPS 및 배포 운영 | HTTP 접근 및 수동 배포의 한계 | Nginx/Certbot 설정, Jenkins 기반 컨테이너 배포 구성 경험 |

구체적인 설정과 문제 해결 과정은 [트러블슈팅 문서](docs/troubleshooting.md)에 정리했습니다.

## Jenkins CI/CD

GitHub 변경 사항을 Jenkins가 받아 Gradle 빌드와 Docker 이미지 게시를 수행하고, EC2에서 최신 이미지를 받아 컨테이너를 교체하는 방식으로 운영했습니다.

<details>
<summary><b>Jenkins 배포 파이프라인 펼쳐 보기</b></summary>

![Hi-Coding Jenkins CI/CD](docs/images/hi-coding-jenkins-ci-cd.svg)

</details>

[CI/CD 상세 문서](docs/jenkins-ci-cd.md)에서 Jenkins 실행 방식과 파이프라인 설정을 확인할 수 있습니다.

## 상세 문서

- [주요 API](docs/api.md)
- [트러블슈팅](docs/troubleshooting.md)
- [AWS 배포 아카이브](docs/deployment-archive.md)
- [Jenkins CI/CD](docs/jenkins-ci-cd.md)
- [AWS S3](docs/aws-s3.md)

**후속 개인 프로젝트:** [Home-Socket](https://github.com/Dev-SSW/Home-Socket)
