# Linux Infrastructure Portfolio

## 1. プロジェクト概要

AlmaLinuxを使用したWebサーバー構築・監視・障害対応の
技術ポートフォリオです。

Linuxサーバーの構築から監視、障害検知・復旧、
セキュリティ設定までを実践しました。

## 2. システム環境

| 項目 | 使用技術 |
|---|---|
| ホストOS | Windows 11 |
| 仮想化 | VirtualBox |
| ゲストOS | AlmaLinux 10.3 |
| Webサーバー | Apache 2.4.63 |
| 監視システム | Zabbix Server |
| 監視エージェント | Zabbix Agent 2 |
| セキュリティ | SSH、firewalld、SELinux |

※AlmaLinux仮想マシン1台で構築しています。

## 3. 実施した内容

### Webサーバー構築
- Apacheのインストールと起動
- Webページの作成
- HTTPステータスコード「200 OK」の確認
- mod_statusによる統計情報の取得

### Zabbix監視
- Linuxホストの監視設定
- Apache監視テンプレートの適用
- CPU使用率の監視
- Apacheリクエスト数の監視
- 監視グラフの表示

### 障害対応
- Apacheサービスの意図的な停止
- HTTP接続障害の確認
- Zabbixによる障害検知
- Apacheサービスの復旧
- Zabbixによる復旧確認

### セキュリティ対策
- SSH公開鍵認証の設定
- SSHパスワード認証の無効化
- rootのSSHログイン禁止
- firewalldの状態確認
- SELinuxの状態確認

### ログ調査
- SSH認証ログの確認
- Apacheアクセスログの確認
- Apacheエラーログの確認

## 4. 障害対応の検証結果

Apacheを意図的に停止させ、
Zabbixによる障害検知から復旧確認までを検証しました。

検証結果：

- 障害：Apache: Service is down
- 障害継続時間：3分
- 復旧状態：解決済み

## 5. 本プロジェクトで習得した技術

- Linuxサーバーの基本操作
- Apacheの構築・管理
- Zabbixによる監視設定
- 障害検知と復旧対応
- SSH公開鍵認証
- Linuxログの調査

## 6. ポートフォリオ資料

- [ポートフォリオPDFを見る](ポートフォリオ.pdf)

## 7. Zabbix HTTP監視の設計・検証（フェーズ1）

Apacheの稼働状態だけでなく、HTTP応答コードによって
Webサイトの正常性を確認する仕組みを構築しました。

### 実施内容

- Zabbix Webシナリオを作成
- HTTP 200を正常条件として設定
- 1分間隔でHTTP応答を監視
- HTTP 200の取得と正常判定（OK）を確認
- 検証用シナリオで期待値を302に変更し、
  HTTP 200との不一致による失敗判定を確認

### 検証結果

正常監視ではHTTP 200を取得し、OKと判定されました。

検証用シナリオでは、実際のHTTP応答は200のまま、
期待値を302に設定したことで失敗判定となりました。

※実際のHTTP 302障害を発生させた検証ではありません。

### 今後の課題

- 実際のHTTP 302障害の検知
- トリガー・通知の実装
- 復旧後の正常化確認

### 詳細記録

[Zabbix HTTP監視の設計・検証（フェーズ1）](docs/monitoring/http-monitoring-phase1.md)

※本プロジェクトは個人学習環境で実施したものです。

### 技術資料

- [Apache障害対応記録](docs/apache-incident-report.md)
