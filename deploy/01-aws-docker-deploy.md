# AWS 리눅스 서버 설정과 Docker 배포

AWS Ubuntu 서버의 기본 설정부터 Docker Compose를 이용한 AI 에이전트 애플리케이션 배포까지의 과정 정리.

---

## 1. 배포 흐름

```text
SSH 접속 → 서버 기본 설정 → Docker 설치 → 소스 코드 전송
        → 모델 다운로드 → .env 작성 → docker compose up → 브라우저 확인
```

---

## 2. 서버 기본 설정

```bash
# 패키지 목록 갱신 및 업그레이드
sudo apt update
sudo apt upgrade -y

# 기본 도구 설치
sudo apt install -y curl vim tree unzip python3-venv

# 시간대 설정
sudo timedatectl set-timezone Asia/Seoul
```

| 명령어 | 역할 |
| :--- | :--- |
| `apt` | Ubuntu의 패키지 관리자 |
| `sudo` | 관리자 권한으로 명령 실행 |
| `su - root` | root 계정으로 전환 (`exit`로 종료) |

---

## 3. Swap 메모리 설정

메모리가 작은 서버에서는 빌드나 모델 로딩 중 프로세스가 종료될 수 있다. 디스크 일부를 메모리처럼 사용하는 Swap을 추가한다.

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# 재부팅 후에도 유지
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# 확인
free -h
```

> `swapon`만 실행하면 재부팅 후 해제되므로 `/etc/fstab`에도 등록해야 한다.

---

## 4. Docker 설치

[Docker 공식 설치 문서](https://docs.docker.com/engine/install/)의 Ubuntu 절차에 따라 설치한 뒤, 현재 사용자에게 실행 권한을 부여한다.

```bash
sudo usermod -aG docker $USER

# 그룹 변경 적용을 위해 재부팅
sudo reboot
```

---

## 5. 애플리케이션 준비

SFTP로 소스 코드를 서버에 전송한 뒤 압축을 해제한다.

```bash
cd ~
unzip -q agent-app-v1.0.zip
cd ~/agent-app-v1.0
```

### 모델 다운로드

시스템 파이썬에 영향을 주지 않도록 다운로드용 가상환경을 따로 만든다.

```bash
python3 -m venv ~/dlenv
~/dlenv/bin/pip install -q huggingface-hub
~/dlenv/bin/python scripts/download_models.py
```

### 환경 변수 작성

```bash
cp .env.example .env

# JWT_SECRET, POSTGRES_PASSWORD에 사용할 무작위 값 생성
python3 -c "import secrets; print(secrets.token_urlsafe(32))"

# 소유자만 읽고 쓸 수 있도록 권한 제한
chmod 600 .env
```

필수 값이 입력되었는지 확인할 때는 값 전체가 화면에 나오지 않게 한다.

```bash
grep -E '^(ANTHROPIC_API_KEY|JWT_SECRET|POSTGRES_PASSWORD|MODELS_DIR)=' .env | cut -d= -f1
```

---

## 6. 실행 및 확인

```bash
# 이미지 빌드 및 실행
docker compose up -d --build

# 상태 확인
docker compose ps

# 샘플 초기 데이터 추가 (선택)
docker compose exec backend python scripts/bootstrap.py --approval
```

브라우저에서 `http://서버_IP:8501`로 접속해 Streamlit 화면을 확인한다. 접속되지 않으면 컨테이너 상태와 함께 AWS 보안 그룹에서 해당 포트가 허용되어 있는지 확인한다.

---

## 7. 핵심 정리

* 비밀 값은 서버마다 새로 생성하고 `.env`는 Git에 올리지 않는다.
* 로컬 실습용 DB 비밀번호를 배포 환경에서 그대로 사용하지 않는다.
* 외부에 공개할 포트만 보안 그룹에서 허용한다.
* 사용이 끝난 AWS 자원은 비용이 발생하지 않도록 정리한다.
