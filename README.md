<div align="center">

# 이현우 · HyunWoo Lee

**Embedded Software / Firmware Engineer**

리눅스 커널 드라이버부터 MCU 펌웨어, 그 위의 데몬까지 — 한 대의 장치를 세로로 관통해 만듭니다.

[![Email](https://img.shields.io/badge/yj050708@naver.com-03C75A?style=flat-square&logo=naver&logoColor=white)](mailto:yj050708@naver.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hyunwoo-lee-b71773393/)

</div>

---

## About

- 🔌 **Linux 커널 드라이버 3종**(serdev / I2C client / platform+DT)을 직접 작성하고 실기에 올렸습니다
- ⚙️ **STM32 베어메탈 펌웨어**의 실시간 시퀀서와 ISR 레벨 각도 래치를 설계했습니다
- 🧩 **RPi↔STM32 바이너리 프로토콜**과 **커널↔유저스페이스 ioctl 계약**을 소유하고 CI로 drift를 강제했습니다
- 📐 문제를 **숫자로 좁히는 것**을 좋아합니다 — "느리다"가 아니라 *750pps에서 셀당 1.067샘플, 채움률 99.47%*
- 📄 학부 시절 국내 학회 논문 **2편**을 1저자로 발표했습니다

---

## Tech Stack

**Languages**
![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**Embedded / Systems**
![Linux](https://img.shields.io/badge/Linux%20Kernel%20Module-FCC624?style=flat-square&logo=linux&logoColor=black)
![Device Tree](https://img.shields.io/badge/Device%20Tree%20Overlay-555?style=flat-square)
![STM32](https://img.shields.io/badge/STM32%20HAL-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![Yocto](https://img.shields.io/badge/Yocto-1A1A1A?style=flat-square&logo=yocto&logoColor=white)
![systemd](https://img.shields.io/badge/systemd-30B980?style=flat-square)
![RPi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)

**Protocols / Infra**
![UART](https://img.shields.io/badge/UART%20%2F%20I2C%20%2F%20SPI-4B5563?style=flat-square)
![MQTT](https://img.shields.io/badge/MQTT%20over%20mTLS-660066?style=flat-square&logo=mqtt&logoColor=white)
![OpenSSL](https://img.shields.io/badge/OpenSSL-721412?style=flat-square&logo=openssl&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Qt](https://img.shields.io/badge/Qt-41CD52?style=flat-square&logo=qt&logoColor=white)

**AI on Device**
![TFLite](https://img.shields.io/badge/TensorFlow%20Lite-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLOv5-00FFFF?style=flat-square&logo=yolo&logoColor=black)

---

## 대표 프로젝트

### 🛰️ 1D LiDAR Pan-Tilt 스캐너 기반 Edge AI CCTV 마커리스 자동 캘리브레이션
`2026.07 – 2026.09` · 한화비전 VEDA 4기 최종 프로젝트 · **Device 파트 총괄 (5인 팀)**

2축 팬틸트에 1D 라이다를 얹어 실내를 스캔하고, 얻은 포인트클라우드로 CCTV의 외부 파라미터를
마커 없이 자동 추정하는 시스템입니다. 저는 **RPi 커널 드라이버 · 통합 데몬 · STM32 시퀀서 ·
두 계층 사이의 프로토콜 계약**을 맡았습니다.

| 맡은 것 | 내용 |
|---|---|
| `/dev/turret` | serdev 기반 STM32 링크 드라이버. 프레임 조립/파싱, kfifo 스캔 스트림 |
| `/dev/led_sw` 모듈·`/dev/imu` 게이트 | platform driver + Device Tree, 하드웨어 PWM 부저, poll 기반 스위치 |
| `adts_daemon` | C11 단일 스레드 epoll, 락 없는 상태기계. MQTT·카메라 모듈 작성 |
| `protocol.h` v6 | `[SOF][CMD][LEN][PAYLOAD][CRC16]` 프레이밍. CI drift-check로 STM32 사본 동일성 강제 |
| STM32 `scan`/`uart_rpi` | 8-state 스캔 시퀀서, ISR 내 각도-거리 원자적 래치 |

**결과** — 40,400셀 격자 스캔 **채움률 99.47%**, 평면 피팅 잔차 **RMS 11.0mm**, 탈조 0회.
펌웨어 RAM 3.58% / FLASH 8.47%.

> 순항 속도를 800→750pps로 **낮춰서** 빈 셀을 332→214개로 줄였습니다. 라이다 100Hz와
> 틸트 각속도의 비가 셀당 1.00샘플이면 지터 한 번에 그 셀이 비기 때문입니다. 159회 완주
> 실측으로 한계효용이 꺾이는 지점을 찾았습니다.

[`RPi`](https://github.com/VEDA-4th-Oppenheimer/RPi) · [`STM32`](https://github.com/VEDA-4th-Oppenheimer/STM32) · [`docs`](https://github.com/VEDA-4th-Oppenheimer/docs) · [`QT`](https://github.com/VEDA-4th-Oppenheimer/QT)

---

### 📡 MPTCP 딥러닝 예측형 패킷 스케줄러 — 졸업 논문
`2024.09 – 2025.11` · 개인 프로젝트

MultiPath TCP 환경에서 각 subflow의 1초 후 처리율을 GRU로 예측하고, 그 값으로 패킷 분배 비율을
실시간 조정하는 **커스텀 리눅스 커널 스케줄러(PredRR)** 입니다.

- 커널 모듈로 Deficit Round Robin 변형 스케줄러 구현 (Linux 4.19 / MPTCP 0.95)
- GRU 처리율 예측 모델을 **TensorFlow Lite로 경량화**해 엣지에서 추론
- **Generic Netlink**로 유저스페이스 예측값을 커널 스케줄러에 실시간 전달
- FastAPI 기반 전송·모니터링 웹 UI

[![Repo](https://img.shields.io/badge/GitHub-capstone__design-181717?style=flat-square&logo=github)](https://github.com/mainvoid00/capstone_design)

---

### 🚌 대중교통용 지능형 AP 시스템 — *IEIE 2024 (1저자)*
`2024.03 – 2024.06`

DNN으로 클라이언트의 서비스 유형(영상/음성/텍스트)을 분류하고, **Linux TC의 HTB qdisc**로
서비스별 대역폭을 동적 할당하는 AP입니다. RTT·Throughput만으로 분류합니다.

[![Repo](https://img.shields.io/badge/GitHub-IntelligentAP-181717?style=flat-square&logo=github)](https://github.com/mainvoid00/IntelligentAP)

---

### ♿ 세그멘테이션 기반 개인형 이동장치 불법주차 단속 — *KICS 2024 (1저자)*
`2023.10 – 2024.01`

YOLOv5 instance segmentation으로 점자블록과 전동킥보드를 인식하고, 두 객체 간 거리로
불법주차를 판정합니다. 시각장애인 보행 안전이 동기였습니다.

[![Repo](https://img.shields.io/badge/GitHub-Illegal__Parking__System-181717?style=flat-square&logo=github)](https://github.com/mainvoid00/Illegal_Parking_System)
[![Paper](https://img.shields.io/badge/DBpia-논문-1E6FBA?style=flat-square)](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE11737137)

---

## Publications

1. **HyunWoo Lee**, B. Heo, S.-Y. Lee, M. Kim, J. Jang, D.-Y. Kim,
   "An Intelligent Access Points System for Efficient Communication Environment Within Public Transportation,"
   *IEIE Conference*, pp. 3213–3216, Jeju, Jun. 2024.
2. **HyunWoo Lee**, S.-Y. Lee, M. Kim, Y. Kim, D.-Y. Kim,
   "Segmentation-based Illegal Parking Enforcement System for Personal-mobility,"
   *KICS Symposium*, pp. 507–508, Kangwon, Jan. 2024.

## Education & Experience

| 기간 | |
|---|---|
| 2026.03 – 2026.08 | **한화비전 VEDA 4기** (Vision's Edge Device Academy, 810시간) — 최종 프로젝트 Device 파트 총괄 |
| 2020.03 – 2026.02 | **순천향대학교 컴퓨터소프트웨어공학과** 학사 (GPA 3.76 / 4.5) |
| 2023.03 – 2025.09 | **지능형 네트워크 시스템 연구실** 학부연구생 — LIG넥스원 방산 과제 시스템 통합 참여 |
| 2021.02 – 2022.11 | **대한민국 공군** 오산기지 정보체계관리 |

**수상** — 순천향대학교 빅데이터 분석·개발 경진대회 **대상** (2023.11)

---

<div align="center">

<img height="160" src="https://github-readme-stats.vercel.app/api?username=mainvoid00&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=58A6FF&icon_color=58A6FF" />
<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=mainvoid00&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=58A6FF" />

</div>
