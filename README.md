# Spring Boot & MySQL Kubernetes 배포 실습

## 목차
- [1. 실습 개요](#1-실습-개요)
- [2. 실습 목적](#2-실습-목적)
- [3. 실습 환경](#3-실습-환경)
- [4. 전체 흐름](#4-전체-흐름)
- [5. 프로젝트 디렉토리 구조](#5-프로젝트-디렉토리-구조)
- [6. 실습](#6-실습)
  - [6-1. Spring Boot 설정](#6-1-spring-boot-설정)
  - [6-2. JAR 파일 빌드 및 Docker 이미지 생성](#6-2-jar-파일-빌드-및-docker-이미지-생성)
  - [6-3. 노드 역할 분리](#6-3-노드-역할-분리)
  - [6-4. Namespace 생성](#6-4-namespace-생성)
  - [6-5. ConfigMap / Secret 생성](#6-5-configmap--secret-생성)
  - [6-6. MySQL 영속성 구성](#6-6-mysql-영속성-구성)
  - [6-7. MySQL Deployment / Service 배포](#6-7-mysql-deployment--service-배포)
  - [6-8. Spring Boot Deployment / Service 배포](#6-8-spring-boot-deployment--service-배포)
- [7. 배포 명령어](#7-배포-명령어)
- [8. 배포 결과 확인](#8-배포-결과-확인)
- [9. 테스트 방법](#9-테스트-방법)
  - [9-1. 서비스 접근 테스트](#9-1-서비스-접근-테스트)
  - [9-2. DB 연결 테스트](#9-2-db-연결-테스트)
- [10. 트러블슈팅](#10-트러블슈팅)
  - [10-1. MySQL Pod가 Pending 상태](#10-1-mysql-pod가-pending-상태)
  - [10-2. Spring App가 CrashLoopBackOff 상태](#10-2-spring-app가-crashloopbackoff-상태)
  - [10-3. Docker Hub Push 권한 문제](#10-3-docker-hub-push-권한-문제)
- [11. 실습을 통해 이해한 핵심 개념](#11-실습을-통해-이해한-핵심-개념)
- [12. 최종 결과](#12-최종-결과)
- [13. 회고](#13-회고)

---

## 1. 실습 개요

이번 실습은 기존에 Docker Hub에 배포해둔 **Spring Boot 애플리케이션 이미지**를 활용하여,  
**Kubernetes 환경에서 MySQL과 함께 구동**하고,  
설정값과 민감정보를 각각 **ConfigMap**과 **Secret**으로 분리하여 관리하는 것을 목표로 한다.

또한 단순히 Pod를 실행하는 수준이 아니라,
- MySQL 데이터 영속성 보장
- 워커 노드 역할 분리
- NodePort를 통한 외부 접근
- DB 연동 및 API 테스트

까지 수행하여, 실무형 배포 구조를 경험하는 데 목적이 있다.

---

## 2. 실습 목적

- Spring Boot + MySQL 구조를 Kubernetes 환경에서 배포한다.
- 일반 설정값은 **ConfigMap**으로 분리한다.
- 비밀번호와 계정 정보는 **Secret**으로 분리한다.
- MySQL 데이터는 **PersistentVolume(PV)**, **PersistentVolumeClaim(PVC)** 를 통해 영속성을 보장한다.
- Spring Boot 애플리케이션은 **Docker Hub 이미지**를 활용하여 배포한다.
- 멀티 노드 환경에서 워커 노드별 역할을 분리하여 배포 구조를 이해한다.
- 서비스 접속 및 DB CRUD 테스트를 통해 정상 동작을 검증한다.

---

## 3. 실습 환경

### 클러스터 구성
<img width="351" height="338" alt="image" src="https://github.com/user-attachments/assets/db7734fa-c50d-46db-81b2-0a321dd23e8f" />

- `server01` : Master Node (Control Plane)
- `server02` : Worker Node (MySQL)
- `server03` : Worker Node (Spring Boot App)

### 시간 동기화

각 VM에서 시간대를 맞추고 NTP 동기화를 확인하였다.
```bash
sudo timedatectl set-timezone Asia/Seoul
timedatectl
```

<img width="553" height="162" alt="image" src="https://github.com/user-attachments/assets/49dcc442-38ff-4d94-aeb5-6a6fe01978ae" />


---

## 4. 전체 흐름

<img width="562" height="936" alt="image" src="https://github.com/user-attachments/assets/c9a64cc6-83b7-4b1e-bf83-7054dbd77629" />

### 리소스 구성 요약
- **Deployment**
  - spring-app
  - mysql
- **Service**
  - spring-app-service (NodePort)
  - mysql-service (ClusterIP)
- **ConfigMap**
  - app-config
  - mysql-config
- **Secret**
  - app-secret
  - mysql-secret
- **Storage**
  - mysql-pv
  - mysql-pvc

---

## 5. 프로젝트 디렉토리 구조

**server01**에서 작업을 진행하였다.

<img width="375" height="308" alt="image" src="https://github.com/user-attachments/assets/eca5197b-003f-4871-b5ed-9d96da93b619" />

---

## 6. 실습

### 6-1. Spring Boot 설정

```bash
spring.datasource.url=jdbc:mysql://${DB_HOST}:${DB_PORT}/${DB_NAME}?serverTimezone=Asia/Seoul&useSSL=false&allowPublicKeyRetrieval=true
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```


이를 통해 설정값은 외부 주입 방식으로 설정하였다.

---

### 6-2. JAR 파일 빌드 및 Docker 이미지 생성

Spring Boot 프로젝트를 빌드하여 JAR 파일을 생성하고,  
해당 JAR를 기반으로 Docker 이미지를 생성하였다.

#### Dockerfile

```dockerfile
FROM eclipse-temurin:17-jre
COPY step04_empAppMaven-0.0.1-SNAPSHOT.jar app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

#### 이미지 빌드

```bash
docker build -t <dockerhub-id>/step04-empapp:k8s .
```

#### Docker Hub 업로드

```bash
docker push <dockerhub-id>/step04-empapp:k8s
```

---

### 6-3. 노드 역할 분리

워커 노드에 역할을 부여하기 위해 라벨을 지정하였다.

```bash
kubectl label nodes server02 workload=mysql
kubectl label nodes server03 workload=app
```

- **server02** → MySQL
- **server03** → Spring Boot App

Deployment에서 **nodeSelector**를 사용하여 각 Pod가 원하는 노드에 배치되도록 구성하였다.

---

### 6-4. Namespace 생성

```bash
apiVersion: v1
kind: Namespace
metadata:
  name: spring-mysql
```

적용:
```bash
kubectl apply -f namespace.yaml
```

---

### 6-5. ConfigMap / Secret 생성

#### MySQL ConfigMap
- DB 이름 등 일반 설정 관리

#### MySQL Secret
- root 비밀번호, 사용자 계정, 사용자 비밀번호 저장

#### App ConfigMap
- DB Host, Port, DB Name 관리

#### App Secret
- DB 접속용 username, password 관리

이를 통해 이미지와 설정값을 분리하는 구조를 구성하였다.

---

### 6-6. MySQL 영속성 구성

MySQL은 데이터가 유지되어야 하므로 PV/PVC를 사용하였다.

#### PV

```bash
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  hostPath:
    path: /data/mysql
```

#### PVC

```bash
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
  namespace: spring-mysql
spec:
  storageClassName: ""
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

또한 `server02`에 실제 디렉토리를 생성하였다.

```bash
sudo mkdir -p /data/mysql
sudo chmod 777 /data/mysql
```

---

### 6-7. MySQL Deployment / Service 배포

MySQL Deployment는 **mysql:8.0** 이미지를 사용하고,  
**server02**에 배치되도록 구성하였다.

Service는 내부 통신용이므로 **ClusterIP**로 설정하였다.

---

### 6-8. Spring Boot Deployment / Service 배포

Spring Boot Deployment는 Docker Hub에 올린 이미지를 사용하였다.

```bash
image: <dockerhub-id>/step04-empapp:k8s
```

주요 설정:
- **replicas: 2**
- **nodeSelector: workload=app**
- **containerPort: 8083**

Service는 외부 접근을 위해 **NodePort**로 구성하였다.

```bash
type: NodePort
ports:
  - port: 80
    targetPort: 8083
    nodePort: 30080
```

---

## 7. 배포 명령어

```bash
kubectl apply -f namespace.yaml
kubectl apply -f mysql-configmap.yaml
kubectl apply -f mysql-secret.yaml
kubectl apply -f mysql-pv.yaml
kubectl apply -f mysql-pvc.yaml
kubectl apply -f mysql-deployment.yaml
kubectl apply -f mysql-service.yaml
kubectl apply -f app-configmap.yaml
kubectl apply -f app-secret.yaml
kubectl apply -f app-deployment.yaml
kubectl apply -f app-service.yaml
```

---

## 8. 배포 결과 확인

### 전체 리소스 확인
```bash
kubectl get all -n spring-mysql
```

### Pod 상세 확인
```bash
kubectl get pod -o wide -n spring-mysql
```

### 결과

<img width="889" height="163" alt="image" src="https://github.com/user-attachments/assets/23765f78-e827-4afc-a2aa-f821395c371f" />


- **mysql** Pod → **server02**
- **spring-app** Pod 2개 → **server03**

---

## 9. 테스트 방법

### 9-1. 서비스 접근 테스트

애플리케이션의 context-path가 **/emp**이므로 아래 주소로 접근한다.

```bash
http://10.0.2.25:30080/emp
```

예시 API:
- 모든 부서 조회: **GET /emp/deptall**

예시:

```bash
http://10.0.2.25:30080/emp/deptall
```

<img width="870" height="42" alt="image" src="https://github.com/user-attachments/assets/1e2ae374-432e-470e-ae3e-49d3a6c0434b" />

---

### 9-2. DB 연결 테스트

MySQL Pod 내부 접속:

```bash
kubectl exec -it deploy/mysql -n spring-mysql -- mysql -uuser01 -p
```
<img width="878" height="275" alt="image" src="https://github.com/user-attachments/assets/39ab4fb2-f4b2-49dd-a2f5-a1d9747866b5" />


SQL 확인:

```bash
USE fisa;
SHOW TABLES;
SELECT * FROM dept;
SELECT * FROM emp2;
```

<img width="259" height="185" alt="image" src="https://github.com/user-attachments/assets/df76d09d-b21c-42ee-8dce-afcb99734c98" />

<img width="260" height="170" alt="image" src="https://github.com/user-attachments/assets/2597d0d4-7e47-4842-ba88-666a7f5c73e2" />

<img width="285" height="159" alt="image" src="https://github.com/user-attachments/assets/e44d412e-c930-4c2e-a495-7e309beb3b1b" />

---

## 10. 트러블슈팅

### 10-1. MySQL Pod가 Pending 상태

<img width="887" height="192" alt="image" src="https://github.com/user-attachments/assets/aca34b44-a5d7-499d-86dd-f72bed46debb" />


#### 문제
MySQL Pod가 **Pending** 상태로 실행되지 않음.

#### 원인
PVC가 **Pending** 상태였으며, 아래 메시지를 확인하였다.

```bash
no persistent volumes available for this claim and no storage class is set
```

즉, 쿠버네티스가 사용할 수 있는 PV가 없고 StorageClass도 지정되지 않아 스토리지를 할당할 수 없는 상태였다.

#### 해결
- **mysql-pv.yaml** 생성
- **server02**에 **/data/mysql** 디렉토리 생성

#### 결과
PVC가 **Bound** 상태가 되었고, MySQL Pod가 정상적으로 **Running** 상태로 전환되었다.

---

### 10-2. Spring App가 CrashLoopBackOff 상태

<img width="876" height="181" alt="image" src="https://github.com/user-attachments/assets/6bbfa486-c8c4-478d-8f6a-a9d90383940d" />


#### 문제
Spring Boot Pod가 **CrashLoopBackOff** 상태.


#### 원인
초기에는 MySQL Pod가 정상 실행되지 않아 DB 의존성을 가진 Spring Boot 애플리케이션이 재시작되었다.

#### 해결
MySQL의 PV/PVC 문제를 먼저 해결한 뒤, DB가 정상적으로 실행되도록 조치하였다.

#### 결과
이후 Spring Boot Pod도 정상적으로 **Running** 상태로 전환되었다.

---

### 10-3. Docker Hub Push 권한 문제

<img width="891" height="435" alt="image" src="https://github.com/user-attachments/assets/b86d1ae7-6e01-441f-a8f4-2f38633bac83" />


#### 문제
docker login 을 했음에도 이미지 push 시 권한 관련 오류 발생

#### 원인
- **docker**와 **sudo docker** 권한 차이

#### 해결
- Docker 그룹 권한 설정

```bash
sudo usermod -aG docker $USER
```

<img width="498" height="41" alt="image" src="https://github.com/user-attachments/assets/59b52dd8-9085-4e6d-876e-e1c321946d40" />

---

## 11. 실습을 통해 이해한 핵심 개념

- Kubernetes에서는 VM에 직접 MySQL을 설치하지 않고, **MySQL 컨테이너 이미지**로 Pod를 실행한다.
- 워커 노드에 직접 애플리케이션을 설치하는 것이 아니라, **Control Plane에서 선언적으로 배포**한다.
- 설정과 비밀정보를 분리하기 위해 **ConfigMap / Secret**을 사용한다.
- VM 디스크 용량과 Kubernetes 스토리지는 다른 개념이며, Kubernetes에서는 **PV / PVC / StorageClass**를 통해 별도로 관리된다.
- Service를 통해 Pod IP가 바뀌더라도 안정적으로 통신할 수 있다.
- Deployment는 Pod 장애 발생 시 자동 복구 기능을 제공한다.

---

## 12. 최종 결과

- Spring Boot 이미지 Docker Hub 업로드 완료
- Kubernetes에 MySQL / Spring Boot 배포 완료
- ConfigMap / Secret 분리 적용 완료
- PV / PVC를 통한 MySQL 영속성 보장 완료
- 멀티 노드 환경에서 역할 분리 배포 완료
- **/emp/deptall** 포함 주요 API 정상 호출 확인
- DB 연동 및 테이블 생성 확인 완료

---

## 13. 회고

이번 실습을 통해 단순히 컨테이너를 실행하는 수준을 넘어,  
실제 운영 환경과 유사한 방식으로 **애플리케이션, DB, 설정, 보안, 스토리지**를 분리하여 배포하는 과정을 경험할 수 있었다.

특히 다음 부분에서 이해가 깊어졌다.

- Docker Compose 기반 구조와 Kubernetes 구조의 차이
- Control Plane과 Worker Node의 역할
- Pod, Service, Deployment의 관계
- ConfigMap / Secret의 목적
- PV / PVC를 통한 스토리지 관리
- 장애 발생 시 로그와 describe 명령어를 통한 트러블슈팅 방식
