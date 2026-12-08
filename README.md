
# 🚀 Spring Boot CI/CD Deployment

> Spring Boot 애플리케이션의 로컬 실행부터 Docker 컨테이너화, AWS EC2 배포, GitHub Actions를 활용한 자동 배포까지 구축하는 실습 프로젝트입니다.

![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?logo=springboot&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?logo=gradle&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-EC2-FF9900)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)

## 01. 프로젝트 목표

- Spring Boot 애플리케이션의 빌드 및 실행 원리 이해
- Docker 이미지와 컨테이너의 차이 이해
- Docker Hub를 활용한 이미지 저장 및 배포
- AWS EC2 기반 원격 서버 구축
- GitHub Actions 기반 CI/CD 파이프라인 구축
- Self-hosted Runner를 활용한 EC2 자동 배포

**최종 목표:** `main` 브랜치에 Git Push하면 빌드, 테스트, 이미지 업로드, 서버 배포가 자동으로 진행되는 환경 구축

---

## 02. 전체 아키텍처

```mermaid
flowchart TD
    A[Local PC / IntelliJ] -->|Git Push| B[GitHub Repository]
    B -->|Push Event| C
    subgraph CI[GitHub-hosted Runner / Build]
        C[Checkout] --> D[Java 21 설정]
        D --> E[Gradle Build & Test]
        E --> F[JAR 생성]
        F --> G[Docker Image Build]
        G --> H[Docker Image Push]
    end
    H --> I[(Docker Hub)]
    H -->|Build 성공 후 Deploy Job| J
    subgraph EC2[AWS EC2 / Ubuntu]
        J[Self-hosted Runner] --> K[Docker Pull]
        K --> L[기존 컨테이너 교체]
        L --> M[Spring Boot Container :8080]
    end
    I -->|최신 이미지 다운로드| K
    N[Client / Browser] -->|HTTP :8080| M
```

| 구성 요소 | 역할 |
| --- | --- |
| Local PC | 코드 개발 및 Git Push |
| GitHub | 소스코드 및 Workflow 저장 |
| GitHub-hosted Runner | 빌드, 테스트, 이미지 생성 및 업로드 |
| Docker Hub | Docker 이미지 저장소 |
| AWS EC2 | 실제 애플리케이션 실행 서버 |
| Self-hosted Runner | EC2 내부에서 배포 명령 실행 |
| Docker Engine | 컨테이너 생성 및 실행 |

---

## 03. 기술 스택 및 프로젝트 구조

### 기술 스택

| 구분 | 기술 |
| --- | --- |
| Language | Java 21 |
| Framework | Spring Boot / Spring Web |
| Build | Gradle (Groovy) |
| Container | Docker / Docker Hub |
| Infrastructure | AWS EC2 / Ubuntu / x86_64 |
| CI/CD | GitHub Actions / Self-hosted Runner |
| Version Control | Git / GitHub |

### 프로젝트 구조

```text
deployment-service/
├── .github/
│   └── workflows/
│       └── ci.yml             # CI/CD 설정 (cicd.yml도 가능)
├── src/
│   ├── main/
│   │   ├── java/              # Spring Boot 소스코드
│   │   └── resources/         # 애플리케이션 설정
│   └── test/                  # 테스트 코드
├── gradle/wrapper/
├── gradlew
├── gradlew.bat
├── build.gradle
├── settings.gradle
├── Dockerfile
├── .gitignore
└── README.md
```

> 구조는 실습 기준 예시입니다. 실제 패키지명과 workflow 파일명에 맞춰 적용합니다.

---

## 04. 로컬 개발 및 Gradle 빌드

Spring Initializr에서 Java 21, Gradle Groovy, Spring Web을 선택하여 프로젝트를 생성합니다.

### 4-1. API 작성

```java
@RestController
public class HelloController {
    @GetMapping("/hello")
    public String hello() {
        return "Hello World!";
    }
}
```

`RestController`, `GetMapping`은 `org.springframework.web.bind.annotation` 패키지에서 import합니다.

### 4-2. 로컬 실행 및 빌드 (Windows PowerShell)

```powershell
.\gradlew.bat bootRun
```

`http://localhost:8080/hello`에서 응답을 확인하고 `Ctrl+C`로 종료합니다.

```powershell
.\gradlew.bat clean build
java -jar build/libs/deployment-0.0.1-SNAPSHOT.jar
```

| 명령어 | 역할 |
| --- | --- |
| `bootRun` | Gradle을 통한 애플리케이션 실행 |
| `clean build` | 기존 빌드 결과 삭제, 컴파일, 테스트 및 패키징 |
| `java -jar` | 생성된 실행 가능한 JAR 실행 |

> JAR 이름은 실제 `build/libs`의 파일명을 확인하여 사용합니다. Docker 실행 전에 8080 포트를 사용하는 로컬 앱을 종료합니다.

---

## 05. Docker 이미지 생성 및 실행

### 5-1. Dockerfile 작성

프로젝트 최상위 디렉터리에 Dockerfile을 생성합니다.

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY build/libs/deployment-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

| 명령어 | 역할 |
| --- | --- |
| FROM | Java 21 실행 환경을 가진 베이스 이미지 |
| WORKDIR | 컨테이너 내부 작업 경로 지정 |
| COPY | 로컬 빌드 결과인 JAR을 이미지에 복사 |
| EXPOSE | 애플리케이션 사용 포트 명시 (포트 공개 자체는 아님) |
| ENTRYPOINT | 컨테이너 시작 시 JAR 실행 |

### 5-2. 이미지 빌드 및 컨테이너 실행

Docker Desktop 실행 후 로컬 터미널에서 진행합니다.

```powershell
docker build -t deployment-app .
docker run -d -p 8080:8080 --name deployment-container deployment-app
docker ps
docker logs deployment-container
```

`http://localhost:8080/hello`에서 응답을 확인합니다.

- **Image**: 애플리케이션과 실행 환경을 묶은 실행 템플릿
- **Container**: Image를 기반으로 실행되는 인스턴스
- `-p 8080:8080`: 호스트 8080 포트를 컨테이너 8080 포트에 연결
- `-d`: 백그라운드 실행

```powershell
docker stop deployment-container
docker start deployment-container
docker rm -f deployment-container
```

`start`는 기존 컨테이너 재시작, `run`은 새 컨테이너 생성 및 실행입니다. 마지막 명령은 컨테이너를 삭제합니다.

---

## 06. Docker Hub 이미지 업로드

Docker Hub에 `dayho00/deployment-app` 저장소를 생성합니다. 이번 실습은 공개 이미지 저장소 기준입니다.

```powershell
docker login
docker tag deployment-app dayho00/deployment-app:latest
docker push dayho00/deployment-app:latest
```

[Docker Hub 저장소](https://hub.docker.com/r/dayho00/deployment-app) → Tags에서 `latest`를 확인합니다.

Docker Hub는 이미지 저장소이며, 애플리케이션을 직접 실행하는 서버가 아닙니다.

---

## 07. AWS EC2 수동 배포

### 7-1. EC2 인스턴스 생성

| 항목 | 실습 설정 |
| --- | --- |
| Region | Asia Pacific (Seoul) |
| Name | deployment-server |
| OS | Ubuntu LTS / x86_64 |
| Instance Type | t3.micro |
| Storage | 8 GiB gp3 |
| Public IPv4 | 활성화 |
| Key Pair | deployment-key.pem |
| Security Group | TCP 22, TCP 8080: My IP |

> 실습용 설정입니다. EC2, EBS 및 공인 IPv4 등에 비용이 발생할 수 있습니다. 실제 요금은 AWS 콘솔에서 확인합니다.

### 7-2. SSH 접속 (로컬 PowerShell)

```powershell
ssh -i "C:\Users\<USER>\deployment-key.pem" ubuntu@<EC2_PUBLIC_IP>
```

`<USER>`, `<EC2_PUBLIC_IP>`는 실제 값으로 교체합니다. 이후 명령은 EC2 Ubuntu 터미널에서 실행합니다.

### 7-3. Docker 설치

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo docker version
```

### 7-4. 이미지 다운로드 및 실행

```bash
sudo docker pull dayho00/deployment-app:latest
sudo docker run -d -p 8080:8080 --name deployment-container dayho00/deployment-app:latest
sudo docker ps
```

브라우저에서 `http://<EC2_PUBLIC_IP>:8080/hello`에 접속합니다.

### 7-5. 수동 재배포

```bash
sudo docker pull dayho00/deployment-app:latest
sudo docker stop deployment-container
sudo docker rm deployment-container
sudo docker run -d -p 8080:8080 --restart unless-stopped --name deployment-container dayho00/deployment-app:latest
```

이미지를 새로 다운로드해도 기존 컨테이너가 자동으로 교체되지는 않습니다.

---

## 08. GitHub Actions CI 구축

GitHub 저장소: [DAYHO00/deployment-service](https://github.com/DAYHO00/deployment-service)

`.github/workflows/ci.yml`을 생성합니다.

```yaml
name: Spring Boot CI
on:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v6
      - name: Set up Java 21
        uses: actions/setup-java@v5
        with:
          java-version: '21'
          distribution: 'temurin'
      - name: Grant execute permission
        run: chmod +x gradlew
      - name: Gradle Build and Test
        run: ./gradlew clean build
```

GitHub Actions의 Ubuntu 가상 컴퓨터에서 코드를 다운로드하고 Java 환경을 설정한 뒤 빌드와 테스트를 실행합니다. AWS EC2와 별개의 컴퓨터입니다.

```powershell
git add .
git commit -m "Add CI workflow"
git push origin main
```

GitHub → Actions에서 성공 여부를 확인합니다.

---

## 09. Docker Build & Push 자동화

### 9-1. Docker Hub Access Token 발급

[Docker Hub Personal Access Tokens](https://app.docker.com/settings/personal-access-tokens)에서 Read & Write 권한의 토큰을 생성합니다.

### 9-2. GitHub Secrets 등록

GitHub → Settings → Secrets and variables → Actions → New repository secret

| Secret Name | Value |
| --- | --- |
| `DOCKERHUB_USERNAME` | `dayho00` |
| `DOCKERHUB_TOKEN` | 발급받은 Access Token |

실제 토큰은 YAML에 작성하지 않습니다. `${{ secrets.DOCKERHUB_TOKEN }}`으로 참조합니다.

### 9-3. 기존 build Job에 추가

```yaml
      - name: Docker Hub Login
        uses: docker/login-action@v4
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}
      - name: Docker Image Build
        run: docker build -t dayho00/deployment-app:latest .
      - name: Docker Image Push
        run: docker push dayho00/deployment-app:latest
```

Push 후 Actions 성공 여부 및 Docker Hub `latest` 갱신을 확인합니다. 이 단계만으로는 EC2 서비스가 변경되지 않습니다.

---

## 10. AWS Self-hosted Runner 구축

### 10-1. 도입 이유

GitHub-hosted Runner는 EC2와 별개의 컴퓨터입니다. EC2의 SSH 인바운드를 내 IP만 허용하도록 유지하기 위해 EC2 자체에 Runner를 설치합니다.

**보안 전제:** 신뢰할 수 있는 본인 전용 Private 저장소에서만 이번 구성을 사용합니다. Ubuntu 사용자에게 sudo 권한이 있어 워크플로를 실행할 수 있는 사람은 사실상 서버에 높은 권한을 갖게 됩니다.

### 10-2. Runner 등록

GitHub → Settings → Actions → Runners → New self-hosted runner → Linux / x64

EC2 SSH 터미널에서 실행합니다.

```bash
mkdir -p ~/actions-runner
cd ~/actions-runner
```

GitHub 화면의 Download 명령어를 순서대로 실행합니다. 실습 당시 버전은 `2.338.2`였으며 재설치 시 화면에 표시된 버전 및 해시를 사용합니다.

```bash
# 아래는 실습 당시 다운로드 예시
curl -L -o actions-runner-linux-x64-2.338.2.tar.gz https://github.com/actions/runner/releases/download/v2.338.2/actions-runner-linux-x64-2.338.2.tar.gz

# GitHub 화면의 SHA-256 검증 명령을 실행하여 OK인지 확인

# 검증 성공 후 압축 해제
tar xzf ./actions-runner-linux-x64-2.338.2.tar.gz
```

Configure 부분의 `./config.sh --url ... --token ...` 명령 전체를 GitHub에서 복사해 실행합니다.

등록 토큰을 공유하거나 커밋하지 않습니다. Runner 이름, 추가 라벨, 작업 디렉터리는 기본값으로 진행할 수 있습니다.

### 10-3. 서비스 등록 및 실행

Runner 등록 성공 후 같은 디렉터리에서 실행합니다.

```bash
sudo ./svc.sh install
sudo ./svc.sh start
sudo ./svc.sh status
```

정상 로그:

```text
Loaded: loaded (...; enabled; ...)
Active: active (running)
Connected to GitHub
```

GitHub Runners 화면에서 `Idle`이면 작업을 받을 준비가 된 상태입니다. `enabled` 상태이면 EC2 재부팅 후에도 서비스가 자동 시작됩니다.

> 이 방식은 EC2_HOST, EC2_USERNAME, EC2_SSH_KEY Secrets를 사용하지 않습니다. 이전 SSH 배포 준비 과정에서 등록했다면 불필요한 Secrets는 삭제합니다.

---

## 11. 최종 CI/CD Workflow

기존 `ci.yml`을 아래 내용으로 교체합니다. 파일명을 `cicd.yml`로 바꿔도 되지만 동일한 workflow를 중복으로 남겨 두지 않습니다.

```yaml
name: Spring Boot CI/CD

on:
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: deployment-main
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v6

      - name: Set up Java 21
        uses: actions/setup-java@v5
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Grant execute permission
        run: chmod +x gradlew

      - name: Gradle Build and Test
        run: ./gradlew clean build

      - name: Docker Hub Login
        uses: docker/login-action@v4
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Docker Image Build
        run: docker build -t dayho00/deployment-app:latest .

      - name: Docker Image Push
        run: docker push dayho00/deployment-app:latest

  deploy:
    needs: build
    runs-on: [self-hosted, Linux, X64]

    steps:
      - name: Deploy to EC2
        run: |
          sudo docker pull dayho00/deployment-app:latest
          sudo docker stop deployment-container || true
          sudo docker rm deployment-container || true
          sudo docker run -d \
            -p 8080:8080 \
            --restart unless-stopped \
            --name deployment-container \
            dayho00/deployment-app:latest
```

### 주요 설정의 의미

| 설정 | 역할 |
| --- | --- |
| `on.push.branches` | main 브랜치 Push 이벤트 감지 |
| `permissions.contents: read` | 소스코드 읽기 권한 |
| `runs-on: ubuntu-latest` | GitHub-hosted Runner에서 빌드 |
| `needs: build` | build 성공 후 deploy 실행 |
| `runs-on: [self-hosted, Linux, X64]` | EC2 Runner에서 배포 실행 |
| `concurrency` | 같은 그룹의 동시 실행 제한 (대기 작업은 교체될 수 있음) |
| `--restart unless-stopped` | 명시적으로 중지하지 않은 컨테이너 자동 재시작 |
| `\|\| true` | stop/rm 실패 시 다음 명령으로 진행 |

> 실습 당시 작성한 workflow입니다. 재구축 시 Action 버전 호환성을 확인합니다. `|| true`는 다른 오류도 무시할 수 있으므로 운영 환경에서는 컨테이너 존재 여부 검사, 헬스 체크, 롤백 등을 추가하는 것이 좋습니다.

---

## 12. 최종 자동 배포 검증

### 12-1. 코드 변경

```java
@GetMapping("/hello")
public String hello() {
    return "Hello Auto Deployment!";
}
```

### 12-2. 로컬에서 Git Push

```powershell
git add .
git commit -m "Test automatic deployment"
git push origin main
```

### 12-3. 결과 확인

- [ ] GitHub Actions `build` 성공
- [ ] Docker Hub 이미지 갱신
- [ ] GitHub Actions `deploy` 성공
- [ ] `http://<EC2_PUBLIC_IP>:8080/hello`에서 새로운 응답 확인

네 가지가 모두 확인되면 자동 배포 구축 완료입니다. Runner 연결 및 수동 재배포 성공은 실습에서 확인했으며, 최종 자동 배포 로그 및 응답은 별도로 확인합니다.

---

## 13. Troubleshooting

| 문제 | 원인 및 해결 |
| --- | --- |
| `UnsupportedClassVersionError` | Java 21로 빌드했으나 Java 17 이미지 사용. Dockerfile을 Java 21로 변경 후 재빌드 |
| SSH `UNPROTECTED PRIVATE KEY FILE` | Windows 개인 키 파일 권한 과다. 본인 계정만 읽을 수 있도록 ACL 조정 |
| `Username and password required` | GitHub Secrets 누락 또는 이름 불일치. Repository secrets 및 YAML 확인 후 재실행 |
| Runner 등록 `404 Not Found` | `NEW_TOKEN`을 그대로 입력했거나 토큰이 잘못됨. GitHub에서 새 Configure 명령 복사 |
| `./svc.sh: command not found` | Runner 등록 미완료. `config.sh` 성공 후 서비스 설치 |
| Docker Hub 갱신 후 응답 미변경 | 기존 컨테이너가 실행 중. 이미지 Pull 및 컨테이너 재생성 필요 |
| EC2 재시작 후 접속 실패 | 공인 IP 변경, 보안 그룹, 컨테이너 상태 확인 |
| deploy Job 대기 | Runner Offline/Busy 또는 라벨 불일치 확인 |
| Actions 성공 후 HTTP 실패 | `docker run -d` 성공이 앱 준비 완료를 보장하지 않음. 로그 및 HTTP 응답 확인 |

### 상태 확인 명령어 (EC2)

```bash
sudo docker ps -a
sudo docker images
sudo docker logs --tail 100 deployment-container
curl -f http://localhost:8080/hello
cd ~/actions-runner
sudo ./svc.sh status
```

---

## 14. 운영 및 보안 유의사항

- `.pem`, `.env`, 토큰 및 비밀번호를 GitHub에 커밋하지 않습니다.
- Self-hosted Runner는 신뢰할 수 있는 Private 저장소에서 사용하고 SSH 22번 포트는 My IP로 제한합니다.
- 실습 종료 후 EC2를 중지하여 불필요한 컴퓨팅 비용을 줄입니다. EBS 등 별도 비용은 남을 수 있습니다.
- EC2 중지 후 시작하면 공인 IP가 바뀔 수 있습니다. Self-hosted Runner는 공인 IP를 Secrets로 참조하지 않습니다.
- EC2 중지 중에는 deploy 작업이 진행될 수 없습니다.
- Docker Hub 공개 이미지에는 민감한 데이터가 포함되지 않도록 합니다.
- 현재 방식은 기존 컨테이너를 교체하므로 일시적인 서비스 중단이 발생할 수 있습니다.
- 운영 개선 방향: 커밋 SHA 기반 이미지 태그, 헬스 체크, 롤백, HTTPS, 최소 권한 및 무중단 배포.

---

## 15. 최종 핵심 정리

| 작업 | 실행 환경 | 방식 |
| --- | --- | --- |
| 소스코드 수정 및 Git Push | Local PC | 수동 |
| Gradle Build & Test | GitHub-hosted Runner | 자동 |
| Docker Build & Push | GitHub-hosted Runner | 자동 |
| Docker Image 저장 | Docker Hub | 자동 |
| Docker Pull 및 컨테이너 교체 | AWS Self-hosted Runner | 자동 |
| Spring Boot 실행 | AWS EC2 | 자동 배포 결과 |

**CI (Continuous Integration)**: 코드 변경 시 빌드 및 테스트를 자동화합니다.

**CD (Continuous Delivery / Deployment)**: 검증된 코드를 배포 가능한 이미지로 제공하고 실제 서버에 반영합니다.

> 최종적으로 개발자는 코드 수정 → Commit → Push에 집중하고, 나머지는 CI/CD 파이프라인이 수행합니다.

---

## References

- [GitHub Actions Documentation](https://docs.github.com/actions)
- [Self-hosted Runners](https://docs.github.com/actions/hosting-your-own-runners)
- [Docker Documentation](https://docs.docker.com/)
- [Amazon EC2 Documentation](https://docs.aws.amazon.com/ec2/)
