# 欧州 (フィンランド / ドイツ) Linux KVM NVMe VPS: 拠点、料金、決済方法

日本から欧州の Linux KVM VPS を契約する場合、購入前に確認したい点は主に 2 つあります。日本から欧州データセンターまでの実際の往復遅延が用途に合うか、そして初回注文時に事前チャージなしでそのまま支払えるかです。このガイドでは、MOTSELL のフィンランドおよびドイツ拠点、公開料金、決済手段、運用条件を事実ベースで整理します。

## フィンランドとドイツのみ提供、日本国内に拠点はありません

MOTSELL のサーバーは Hetzner の欧州 3 拠点のみで稼働しています。ドイツのニュルンベルク (`nbg1`) とファルケンシュタイン (`fsn1`)、およびフィンランドのヘルシンキ (`hel1`) です。日本国内やアジア太平洋地域にデータセンターはありません。

日本からの通信は長距離の国際回線を経由するため、東京や大阪の国内サーバーと比べて応答遅延が大幅に高くなります。そのため、リアルタイム性が厳しい日本向けゲームや超低遅延が必須のエンドポイントよりも、Telegram ボット、Python ワーカー、バックグラウンドジョブ、欧州側 API と通信する Docker Compose サービス、あるいは欧州在住者向けサービスに適しています。契約前に自身の回線からブラウザ上でルートを確認できます。

- [フィンランド拠点 (`hel1`) のルート確認](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ja_kvm_nvme#route-check)
- [ドイツ拠点 (`nbg1` / `fsn1`) のルート確認](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ja_kvm_nvme#route-check)

ブラウザ測定は Hetzner 各リージョン (`hel1`、`nbg1`、`fsn1`) の公開テストホストに対する目安です。ご利用プロバイダから各リージョンへの一般的な経路は把握できますが、注文後に割り当てられる個別ホストの厳密なミリ秒数値を保証するものではありません。拠点一覧は [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ja_kvm_nvme) にまとまっています。

## KVM NVMe プラン仕様と USD 料金

3 プランすべてで Linux KVM 仮想化と NVMe SSD ストレージを採用し、共有 vCPU コアおよび最低帯域保証なしの共有 10 Gbit/s 回線を使用します。GPU 非搭載の CPU 専用サーバーで、リージョンの割り当てに応じて IPv4 と IPv6 アドレスが付与されます。現在の [公開カタログ](https://motsell.com/catalog.json) の USD 料金 (1、3、6、12 ヶ月) は以下の通りです。

| プラン | vCPU | RAM | NVMe SSD | 1 ヶ月 | 3 ヶ月 | 6 ヶ月 | 12 ヶ月 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

2 CPU / 4 GB RAM / 40 GB NVMe は PostgreSQL を含む小型の Docker Compose 構成、軽量な Django / FastAPI サービス、常時稼働の Telegram ボット、小規模なプライベート Minecraft Java サーバー向けです。4 CPU / 8 GB RAM / 80 GB NVMe はローカルの DB ダンプやビルドキャッシュ、複数コンテナの運用に余裕があります。8 CPU / 16 GB RAM / 160 GB NVMe は大きめのデータベースや並列ワーカー向けです。

## 初回チャージ不要と 16 種類の決済手段

公開カタログでは `requiresMotsellBalanceBeforeFirstOrder` が `false` に設定されており、初回注文の前に MOTSELL 残高へ事前入金する必要はありません。支払いは Digiseller の決済画面 (`id_d=2988381`) で直接行い、ライブ API 上では 16 種類の決済手段が有効です。

- カードおよび地域決済: クレジット / デビットカード (`BNK` と `CL1` 経由の `Card`)、Alipay (`PSN`)、PIX (`PSC`)、PhonePe UPI (`FPY`)、SberPay (`SMS`)、Faster Payments System (`ATM`)、Gift Card (`GCT`)
- 暗号資産およびウォレット: Binance Pay (`CCR`)、USDT (`TRC`)、Bitcoin (`BTC`)、Litecoin (`LTC`)、Ethereum (`GMH`)、WebMoney (`WMT`)、PAYMER (`PPZ`)、Digiseller (`PRZ`)

お住まいの国や通貨で実際に利用できる決済手段と最終請求額は、確定前のチェックアウト画面に表示されます。ここでは独自の為替レートや手数料を仮定していません。必ず決済画面で最終金額を確認してください。

## 待機キューとセルフマネージド運用

注文前に [VPS 概要](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ja_kvm_nvme) と [よくある質問](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ja_kvm_nvme) の 2 点を確認しておくと安心です。

1. サーバーはセルフマネージド (非マネージド) です。OS の維持、セキュリティ更新、ファイアウォール、DNS、TLS 証明書、バックアップはすべて利用者自身の管理範囲になります。
2. 選択したリージョンの空き容量が一時的に埋まっている場合、注文はプロビジョニング待機キューに入ります。支払い済み契約期間は決済時点ではなく、サーバー引き渡し時点から開始します。

## Docker Compose / Python / Minecraft 移行時の確認

40 GB または 80 GB の NVMe ディスクへ移行する前に、用途別の資料とツールを確認できます。

- `@motsell/compose-check@0.2.1` (Node.js >= 22、外部依存なし、[GitHub リポジトリ](https://github.com/motsell/compose-check)) を使うと、新ホストでの起動前に 2 つの Compose ファイルをローカルで比較できます。`'important'` 判定の差分 (`VOLUME_PHYSICAL_NAME_CHANGED`、`NETWORK_PHYSICAL_NAME_CHANGED`、`MOUNT_MISSING`、`SERVICE_MISSING`) でのみ終了コード `1` を返し、`'review'` 項目 (`IMAGE_CHANGED`、`PORTS_CHANGED`) では `0`、入力エラーでは `2` を返します。`restart` ポリシーは検査せず、脆弱性スキャナの代替にはなりません。ディスク予算や手順は [Docker VPS](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ja_kvm_nvme#migration-disk-fit)、[Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md)、[Compose Check 解説](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ja_kvm_nvme) に記載しています。
- Python アプリおよび Telegram ボットについては [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ja_kvm_nvme#order) と [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ja_kvm_nvme) を参照してください。
- 欧州向けゲームサーバーの仕様は [Minecraft VPS](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave27_20261231&utm_content=ja_kvm_nvme#order) にあります。MOTSELL による独立した VPS サービスです。公式の Minecraft サービスではなく、Mojang または Microsoft による承認や提携はありません。

在庫状況や進行中の注文に関する問い合わせは [support@motsell.com](mailto:support@motsell.com) までお送りください。パスワード、トークン、秘密鍵は絶対に添付しないでください。
