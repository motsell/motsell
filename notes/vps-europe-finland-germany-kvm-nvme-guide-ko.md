# 유럽 (핀란드 / 독일) Linux KVM NVMe VPS: 리전, 요금 및 결제 안내

한국에서 유럽 Linux KVM VPS 를 선택할 때는 두 가지 조건을 먼저 확인하게 됩니다. 한국에서 유럽 데이터센터까지의 왕복 지연 시간이 서비스 성격에 맞는지, 그리고 첫 주문 전에 계정에 잔액을 미리 충전하지 않고 바로 결제할 수 있는지입니다. 이 문서는 MOTSELL의 실제 제공 리전, 현재 USD 요금제, 결제 수단 및 운영 조건을 정리한 안내서입니다.

## 핀란드와 독일 리전만 제공, 한국 내 데이터센터 없음

MOTSELL 서버는 Hetzner의 유럽 3개 거점에서만 운영됩니다. 독일 뉘른베르크 (`nbg1`) 와 팔켄슈타인 (`fsn1`), 그리고 핀란드 헬싱키 (`hel1`) 이며, 한국이나 동아시아 지역에는 노드가 없습니다.

한국에서 유럽까지는 장거리 국제 회선을 거치므로 서울이나 수도권 데이터센터보다 네트워크 지연 시간이 큽니다. 따라서 국내 사용자 대상의 초저지연 응답이 필수인 서비스보다는 24시간 Telegram 봇, Python 워커, 백그라운드 배치, 유럽 측 API 와 통신하는 Docker Compose 스택 또는 유럽 사용자 대상 서비스에 적합합니다. 주문 전 브라우저에서 직접 회선 경로를 테스트할 수 있습니다.

- [핀란드 (`hel1`) 경로 확인](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ko_kvm_nvme#route-check)
- [독일 (`nbg1` / `fsn1`) 경로 확인](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ko_kvm_nvme#route-check)

브라우저 측정은 Hetzner 각 리전 (`hel1`, `nbg1`, `fsn1`) 의 공개 테스트 호스트를 조회합니다. 사용 중인 ISP 에서 해당 리전으로 가는 일반적인 경로 특성을 파악하는 데 도움이 되지만, 주문 후 실제로 할당되는 개별 물리 노드의 정확한 밀리초 수치를 보장하지는 않습니다. 전체 위치 목록은 [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ko_kvm_nvme) 에서 확인할 수 있습니다.

## KVM NVMe 요금제 및 하드웨어 사양

세 가지 플랜 모두 Linux KVM 가상화, NVMe SSD 스토리지, 공유 vCPU 코어 및 보장된 최소 대역폭이 없는 공유 10 Gbit/s 회선을 사용합니다. GPU 가 없는 순수 CPU 전용 서버이며 리전 할당 풀에 따라 IPv4 와 IPv6 주소가 제공됩니다. 현재 [공개 카탈로그](https://motsell.com/catalog.json) 기준 1, 3, 6, 12개월 USD 가격은 다음과 같습니다.

| 요금제 | vCPU | RAM | NVMe SSD | 1개월 | 3개월 | 6개월 | 12개월 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

2 CPU / 4 GB RAM / 40 GB NVMe 구성은 PostgreSQL 을 포함한 소형 Docker Compose 스택, 가벼운 Django 또는 FastAPI 백엔드, Telegram 봇, 소규모 개인용 Minecraft Java 서버에 알맞습니다. 4 CPU / 8 GB RAM / 80 GB NVMe 는 로컬 데이터베이스 백업, 빌드 캐시, 다수의 컨테이너를 함께 운용할 여유 공간을 제공합니다. 8 CPU / 16 GB RAM / 160 GB NVMe 사양은 더 큰 데이터베이스와 병렬 작업 처리에 맞춰져 있습니다.

## 사전 잔액 충전 없는 첫 주문 및 16개 결제 수단

카탈로그 설정의 `requiresMotsellBalanceBeforeFirstOrder` 값은 `false` 로 되어 있어 첫 구매 전에 MOTSELL 계정 잔액을 미리 충전할 필요가 없습니다. 결제는 Digiseller 체크아웃 (`id_d=2988381`) 에서 바로 진행되며, 현재 제품 엔드포인트에는 16가지 수단이 등록되어 있습니다.

- 카드 및 지역 결제: 신용카드 / 체크카드 (`BNK` 및 `CL1` 경유 `Card`), Alipay (`PSN`), PIX (`PSC`), PhonePe UPI (`FPY`), SberPay (`SMS`), Faster Payments System (`ATM`), Gift Card (`GCT`)
- 암호화폐 및 디지털 지갑: Binance Pay (`CCR`), USDT (`TRC`), Bitcoin (`BTC`), Litecoin (`LTC`), Ethereum (`GMH`), WebMoney (`WMT`), PAYMER (`PPZ`), Digiseller (`PRZ`)

선택한 국가와 통화에서 실제로 지원되는 결제 수단 및 최종 결제 금액은 확정 전 체크아웃 화면에 표시됩니다. 이 문서에서는 고정 환율이나 임의 수수료를 가정하지 않으므로 결제 전 화면의 최종 합계를 직접 확인하시기 바랍니다.

## 공급 대기열 및 자체 관리 책임

구매 전 [VPS 개요](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ko_kvm_nvme) 와 [자주 묻는 질문](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ko_kvm_nvme) 에 안내된 두 가지 운영 기준을 참고하세요.

1. 서버는 비관리형 (self-managed) 으로 제공됩니다. 운영체제, 보안 패치, 방화벽, DNS 레코드, TLS 인증서 및 백업 관리 책임은 전적으로 구매자에게 있습니다.
2. 선택한 리전의 가용 용량이 일시적으로 소진된 경우 주문은 프로비저닝 대기열에 등록됩니다. 결제한 이용 기간은 결제 시점이 아니라 서버가 실제로 인도된 시점부터 시작됩니다.

## Docker Compose, Python, Minecraft 이전 전 점검 사항

기존 환경을 40 GB 또는 80 GB NVMe 디스크로 옮기기 전에 작업 유형별 가이드를 확인할 수 있습니다.

- `@motsell/compose-check@0.2.1` (Node.js >= 22, 외부 패키지 의존성 없음, [GitHub 저장소](https://github.com/motsell/compose-check)) 를 사용하면 새 호스트에 배포하기 전에 두 Compose 파일을 로컬에서 비교할 수 있습니다. `'important'` 등급 변경 (`VOLUME_PHYSICAL_NAME_CHANGED`, `NETWORK_PHYSICAL_NAME_CHANGED`, `MOUNT_MISSING`, `SERVICE_MISSING`) 에서만 종료 코드 `1` 로 종료하고, `'review'` 항목 (`IMAGE_CHANGED`, `PORTS_CHANGED`) 은 `0`, 입력 오류는 `2` 를 반환합니다. `restart` 정책은 검사하지 않으며 취약점 스캐너를 대체하지 않습니다. 디스크 용량 계획은 [Docker VPS](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ko_kvm_nvme#migration-disk-fit), [Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md), [Compose Check 안내](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ko_kvm_nvme) 를 참고하세요.
- Python 앱과 Telegram 봇 이전 가이드는 [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ko_kvm_nvme#order) 와 [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ko_kvm_nvme) 에 정리되어 있습니다.
- 유럽 지역 게임 서버 사양은 [Minecraft VPS](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ko_kvm_nvme#order) 페이지에서 확인할 수 있습니다. MOTSELL이 제공하는 독립 VPS 서비스입니다. 공식 Minecraft 서비스가 아니며, Mojang 또는 Microsoft의 승인을 받거나 제휴된 서비스가 아닙니다.

재고나 진행 중인 주문에 대한 문의는 [support@motsell.com](mailto:support@motsell.com) 으로 보내주세요. 메일 본문에는 비밀번호, 액세스 토큰, 개인 키를 절대 포함하지 마세요.
