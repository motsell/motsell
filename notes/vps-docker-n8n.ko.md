# n8n 3.4.2, PostgreSQL, Docker Compose 유럽 Linux VPS 이전 점검 가이드

셀프 호스팅 n8n이나 Docker Compose + PostgreSQL 스택을 새 서버로 옮길 때 자주 발생하는 문제는 Compose 프로젝트 이름 변경으로 인한 볼륨 이름 불일치, `N8N_ENCRYPTION_KEY` 누락, 그리고 3.x 메이저 업그레이드 이후 이미지 태그만 되돌리는 실수입니다.

이 문서는 전환 전 확인할 기술 항목과 독일 및 핀란드 MOTSELL 자체 관리형 KVM Linux VPS의 실시간 사양, 요금, 결제 조건을 정리합니다.

## 이전 전 확인할 3가지 기술 항목

### 1. Docker Compose 볼륨 접두사 변경과 `external: true` 주의사항

`compose.yaml`에 `name:`이나 `--project-name`을 명시하지 않으면 Docker Compose는 상위 디렉터리 이름을 프로젝트 접두사로 사용합니다. 공개된 [프로젝트 이름 비교 실험](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md)에서 동일한 `compose.yaml`을 `original-workspace`와 `new-workspace` 폴더에 두고 정규화했을 때 PostgreSQL 볼륨 이름이 `original-workspace_pgdata`에서 `new-workspace_pgdata`로 바뀌었습니다. 새 VPS에서 그대로 기동하면 빈 데이터베이스로 시작하게 됩니다.

반대로 같은 Docker 호스트에서 볼륨에 고정 `name:`을 주거나 `external: true`를 지정하면 프로젝트 접두사가 붙지 않아 서로 다른 프로젝트가 같은 스토리지를 가리킬 수 있습니다.

전환 전에 원본과 대상의 정규화된 JSON 설정을 로컬에만 저장해 비교하세요(`docker compose config`는 환경 변수를 확장하므로 비밀 값이 포함될 수 있어 저장소나 CI 로그에 올리면 안 됩니다).

```sh
docker compose config --format json > source.json
```

데이터를 외부로 전송하지 않는 [브라우저 오프라인 점검 도구(영문)](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=ko_docker_n8n) 또는 `@motsell/compose-check` CLI로 비교할 수 있습니다.

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

설정 이름이 같더라도 실제 데이터 복사는 별개입니다. 빈 볼륨 시나리오와 독립 볼륨 복구 절차는 일회용 Linux VM에서 실행하는 [PostgreSQL 복구 실습 저장소](https://github.com/motsell/compose-migration-lab)에서 직접 재현해 볼 수 있습니다.

### 2. n8n 3.4.2 암호화 키와 전체 데이터 백업

워크플로 JSON 내보내기만으로는 n8n 인스턴스 전체를 복원할 수 없습니다. 이전 시 다음 4가지를 함께 보존해야 합니다.

1. 비공개 `.env` 파일에 들어 있는 원래 `N8N_ENCRYPTION_KEY` 값(없으면 PostgreSQL에 저장된 인증 정보를 복호화할 수 없음).
2. 커스텀 포맷의 PostgreSQL 논리 백업(`pg_dump -Fc`, [MOTSELL n8n Compose 스타터](https://github.com/motsell/n8n-compose-starter)는 `postgres:17-alpine` 기준).
3. `/home/node/.n8n`에 마운트되는 애플리케이션 볼륨 `n8n_data`.
4. 동일 도메인을 유지하는 경우 Caddy 설정과 인증서 볼륨.

2026년 12월 2일 n8n 3.4.2, PostgreSQL 17.12, Caddy 2.11.9 기반 격리 복구 테스트([검증 기록](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md))에서는 컨테이너를 먼저 생성할 때 Docker가 빈 볼륨에 이미지 내부 파일을 복사해 넣어 아카이브 복원 스크립트가 중단되는 현상을 확인했습니다. 새 볼륨에 복원할 때는 복원 전 이미지 자동 초기화를 피하고, 점검을 우회하려고 기존 데이터 볼륨을 비우지 마세요.

n8n 2.x에서 3.4.2로 올리면 데이터베이스 스키마가 바뀝니다. 2.x로 되돌리려면 이미지 태그만 낮추는 것으로 부족하며 업그레이드 전 백업을 별도 볼륨에 복원해야 합니다. `npm` 또는 `npx` 설치 환경은 3.x 이전에 Docker 기반으로 옮겨야 하며, n8n 1.x 지원은 2026년 12월 31일 종료됩니다.

### 3. 이전 기간 중 디스크 여유 공간 계산

복원 작업 중에는 OS, Docker 이미지, 압축 덤프, 인덱스를 포함한 복구된 PostgreSQL 데이터, WAL 및 압축 해제 임시 공간이 같은 디스크에 동시에 존재합니다. [n8n VPS 구성 가이드(영문)](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=ko_docker_n8n)와 [Docker 이전 디스크 용량 계산기(영문)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=ko_docker_n8n#migration-disk-fit)로 필요한 용량을 먼저 확인하세요.

## 독일·핀란드 KVM Linux VPS 사양 및 요금 (USD)

MOTSELL은 [독일(뉘른베르크 `nbg1`, 팔켄슈타인 `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=ko_docker_n8n)과 [핀란드(헬싱키 `hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=ko_docker_n8n)에서 로컬 NVMe SSD를 탑재한 자체 관리형 KVM Linux VPS를 제공합니다. 배포 후 IPv4 주소(데이터센터 할당 시 IPv6 포함)와 `root` SSH 접근 권한이 제공됩니다. vCPU는 호스트 자원을 공유하며, 호스트의 이중화 10 Gbit/s 회선도 공유 구조로 VPS별 대역폭 보장은 없습니다.

| 플랜 | 사양 | 1개월 | 3개월 | 6개월 | 12개월 |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU · 4 GB RAM · 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU · 8 GB RAM · 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU · 16 GB RAM · 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

요금은 미국 달러(USD) 기준입니다. 소규모 워크플로는 4 GB RAM 플랜으로 시작할 수 있으며, PostgreSQL과 함께 빌드 작업, 헤드리스 브라우저 또는 큰 JSON 페이로드를 처리한다면 8 GB나 16 GB 플랜과 비교해 선택하세요. 모든 플랜은 CPU 전용이며 GPU는 포함되지 않습니다.

[n8n용 VPS 플랜 보기(영문)](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=ko_docker_n8n#order) · [Docker용 VPS 플랜 보기(영문)](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=ko_docker_n8n#order) · [전체 Linux VPS 카탈로그(영문)](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=ko_docker_n8n#order)

## 결제 수단, 대기열 및 운영 안내

첫 주문 시 사전에 MOTSELL 계정을 만들거나 잔액을 충전할 필요가 없습니다. 결제가 처리되면 이메일로 포털 로그인 링크가 발송되며, 포털에서 가용 도시(`nbg1`, `fsn1`, `hel1`)와 Linux 이미지(제공되는 경우 Applications 섹션의 Docker CE + Compose 플러그인 포함 Ubuntu 24.04 이미지 선택 가능)를 고를 수 있습니다.

결제는 Digiseller를 통해 진행됩니다. Digiseller 실시간 상품 API(`id_d=2988381`, `v=2`) 기준 목록에는 `Card`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `WebMoney`, `PAYMER`, `Gift Card`, `Digiseller` 등이 포함됩니다. 국가나 결제 계정에 따른 실제 지원 여부, 결제 통화 및 최종 청구 금액은 결제 확정 전 Digiseller 체크아웃 화면에서 직접 확인해야 하며 특정 현지 결제 수단이나 통화는 보장되지 않습니다.

주문 전 다음 운영 조건을 확인하세요.

- 선택한 위치의 잔여 용량이 부족하면 주문이 대기열에 들어갈 수 있습니다. 계약 기간은 서버가 실제로 인도된 시점부터 시작됩니다.
- 자체 관리형 VPS이므로 OS 보안 업데이트, n8n 및 컨테이너 업그레이드, DNS 관리, 서버 외부 백업은 사용자 책임입니다.
- 모든 서버는 독일과 핀란드([위치 안내](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave4_20261218&utm_content=ko_docker_n8n))에 있습니다. 한국 등 아시아권 사용자 대상 서비스라면 실제 접속 네트워크에서 지연 시간을 먼저 측정한 뒤 결정하세요.
- 결제 수단, 영수증/인보이스 또는 트래픽 요건 확인이 필요하면 주문 전 `support@motsell.com`으로 문의하세요.
