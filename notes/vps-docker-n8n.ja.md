# n8n 3.4.2・PostgreSQL・Docker Compose を欧州 Linux VPS へ移行する際の手順と確認事項

セルフホストの n8n や Docker Compose + PostgreSQL 環境を別の VPS へ移行する際、アプリケーション設定ではなく「Compose のプロジェクト名変更によるボリューム名のずれ」「`N8N_ENCRYPTION_KEY` の欠落」「メジャーバージョン間の非互換なデータ構造」で復旧が止まる事例がよく見られます。

このドキュメントでは、移行前に手元で確認できる検証手順と、ドイツ・フィンランドで提供されている MOTSELL の自己管理型 KVM Linux VPS の公開仕様・料金・決済条件をまとめています。

## 移行前に確認する 3 つの技術ポイント

### 1. Docker Compose のボリューム名ずれと `external: true` の挙動

Docker Compose は、明示的に `name:` や `--project-name` を指定しない場合、作業ディレクトリ名をプレフィックスとして名前付きボリュームを生成します。[プロジェクト名検証メモ](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md)のとおり、同一の `compose.yaml` を `original-workspace` と `new-workspace` に配置して正規化すると、PostgreSQL 用ボリューム名は `original-workspace_pgdata` から `new-workspace_pgdata` へ変化します。新環境でそのまま起動すると、空のデータベースで初期化されます。

逆に、同一の Docker ホスト上で `name:` を固定したり `external: true` を指定したりするとプロジェクト名のプレフィックスが付かなくなるため、別プロジェクトが同じボリュームを参照して本番データを上書きする危険があります。

本番切り替え前に、移行元と移行先の正規化済み JSON を手元に書き出して差分を確認してください（`docker compose config` は環境変数を展開して機密値を含み得るため、公開リポジトリや CI ログへ保存しないでください）：

```sh
docker compose config --format json > source.json
```

外部へデータを送信せず比較できる[ブラウザ版チェッカー（英語）](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave3_20261218&utm_content=ja_docker_n8n)または CLI 版 `@motsell/compose-check` を利用します：

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

設定名の比較だけではデータの移行や起動は保証されません。独立したボリュームへの復元手順を検証用 VM で確認したい場合は、[PostgreSQL 復元演習ラボ](https://github.com/motsell/compose-migration-lab)を参照してください。

### 2. n8n 3.4.2 の暗号化キー・DB・アプリケーションボリューム

ワークフローの JSON エクスポートだけではインスタンス全体を復元できません。移行時には次の 4 点を揃えて保全します：

1. 非公開 `.env` 内の元の `N8N_ENCRYPTION_KEY`。このキーが一致しないと、PostgreSQL 内の保存済み認証情報を復号できません。
2. PostgreSQL のカスタム形式バックアップ（`pg_dump -Fc`）。[MOTSELL n8n Compose スターター](https://github.com/motsell/n8n-compose-starter)では `postgres:17-alpine` を採用しています。
3. `/home/node/.n8n` にマウントされる `n8n_data` ボリューム一式。
4. 同一ドメインを継続する場合は Caddy の設定と証明書ボリューム。

2026 年 12 月 2 日の n8n 3.4.2・PostgreSQL 17.12・Caddy 2.11.9 を用いた公開リハーサル（[検証記録](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)）では、新規コンテナ作成時に Docker が空ボリュームへイメージ内ファイルを自動展開し、その後のアーカイブ復元が非空ボリューム判定で停止する挙動を確認しました。新規ボリュームへ復元する際は事前の自動展開を避け、検査回避のために既存データを削除しないでください。

2.x から 3.4.2 へのアップグレード時はデータベース構造が更新されるため、イメージタグを 2.x へ戻すだけではロールバックできません。戻す場合はアップグレード前のバックアップを別ボリュームへ復元する必要があります。手順の詳細は[日本語の n8n 3.x 移行・復元検証ガイド](https://github.com/motsell/n8n-compose-starter/blob/main/guides/n8n-3-upgrade-rehearsal.ja.md)をご覧ください。なお npm / npx 構成は 3.x 前に Docker 構成へ移行する必要があり、n8n 1.x のサポートは 2026 年 12 月 31 日で終了します。

### 3. 移行時のディスク所要量を見積もる

復元作業中は OS・Docker イメージ・圧縮ダンプ・展開後の PostgreSQL データ（インデックス含む）・WAL や展開用一時領域が同じディスク上に共存します。事前に [n8n VPS ガイド（英語）](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave3_20261218&utm_content=ja_docker_n8n)と [Docker 移行ディスク容量計算ツール（英語）](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave3_20261218&utm_content=ja_docker_n8n#migration-disk-fit)で合計容量を確認してください。

## ドイツ・フィンランド KVM Linux VPS の公開プラン（USD）

MOTSELL は[ドイツ（ニュルンベルク `nbg1` / ファルケンシュタイン `fsn1`）](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave3_20261218&utm_content=ja_docker_n8n)および[フィンランド（ヘルシンキ `hel1`）](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave3_20261218&utm_content=ja_docker_n8n)で、ローカル NVMe SSD 搭載の自己管理型 KVM Linux VPS を提供しています。配備後は IPv4 アドレス（データセンターが割り当てる場合は IPv6 も含む）と `root` SSH アクセスが付与されます。vCPU と冗長 10 Gbit/s 回線はホスト上で共有され、VPS 単体の帯域保証はありません。

| プラン | 仕様 | 1 か月 | 3 か月 | 6 か月 | 12 か月 |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU · 4 GB RAM · 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU · 8 GB RAM · 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU · 16 GB RAM · 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

価格は米ドル（USD）表記です。小規模なワークフローでは 4 GB RAM プランが出発点になりますが、ヘッドレスブラウザやビルド処理、大きな JSON ペイロードを PostgreSQL と同居させる場合は 8 GB または 16 GB プランと比較してください。いずれのプランにも GPU は含まれません。

[n8n 向け VPS プランを見る（英語）](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave3_20261218&utm_content=ja_docker_n8n#order) · [Docker 向け VPS プラン（英語）](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave3_20261218&utm_content=ja_docker_n8n#order) · [全 Linux VPS プラン（英語）](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=i18n_wave3_20261218&utm_content=ja_docker_n8n#order)

## 決済・待機キュー・運用上の注意点

初回注文時は事前の MOTSELL アカウント作成や残高チャージは不要です。決済完了後、ポータルへのログインリンクがメールで届き、利用可能な拠点（ドイツまたはフィンランド）と Linux イメージ（提供されている場合は Docker CE + Compose プラグイン同梱の Ubuntu 24.04 イメージを含む）を選択できます。

決済は Digiseller を経由します。Digiseller のリアルタイム API（`id_d=2988381`、`v=2`）で確認できる一覧には `Card`、`Binance Pay`、`USDT`、`Bitcoin`、`Litecoin`、`Ethereum`、`PIX`、`PhonePe (UPI)`、`SberPay`、`Faster Payments System`、`WebMoney`、`PAYMER`、`Gift Card`、`Digiseller` などが含まれます。国やアカウントごとの実際の利用可否、決済通貨、最終請求額は支払い確定前の Digiseller 決済画面に表示される内容を基準にしてください（特定の現地決済や通貨での決済は保証されません）。

契約前に以下の運用条件をご確認ください：

- 希望拠点の空き容量が不足している場合、注文は待機キューに入ることがあります。契約期間はサーバーの引き渡し時点から開始されます。
- OS 更新、n8n とコンテナのアップデート、DNS 設定、サーバー外部へのバックアップ保管は利用者側の管理範囲です。
- サーバー拠点は欧州（ドイツ・フィンランド）です。日本国内のユーザーや API との通信遅延が要件に影響する場合は、事前に実測のうえ選定してください。
- 決済手段や請求書、トラフィック要件に関する事前確認は、注文前に `support@motsell.com` までお問い合わせください。
