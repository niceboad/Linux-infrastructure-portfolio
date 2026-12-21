# Apache障害対応記録

## 1. 検証目的

Apacheのサービス停止を意図的に発生させ、
Zabbixによる障害検知から復旧確認までの
一連の対応を検証する。

## 2. 検証環境

| 項目 | 内容 |
|---|---|
| OS | AlmaLinux 10.3 |
| Webサーバー | Apache 2.4.63 |
| 監視システム | Zabbix Server |
| 監視対象ホスト | AlmaLinux |

## 3. 障害の発生

Apacheサービスを意図的に停止した。

実行コマンド：

```bash
sudo systemctl stop httpd
```

## 4. 障害の確認

Apache停止後にHTTP接続を試行し、接続できないことを確認した。

実行コマンド：

```bash
curl -I --max-time 5 http://localhost
```

実行結果：

```text
Failed to connect to localhost port 80
```

Apacheが停止したことにより、
HTTP接続ができない状態を確認した。

## 5. Zabbixによる障害検知

Zabbixの障害画面で以下を確認した。

- 障害名：Apache: Service is down
- 障害発生時刻：12:20:14
- 障害継続時間：3分

## 6. 原因

今回の障害は、検証のためにApacheサービスを
意図的に停止したことが原因である。

## 7. 復旧対応

Apacheサービスを起動した。

実行コマンド：

```bash
sudo systemctl start httpd
```

## 8. 復旧確認

以下を確認した。

- Apacheサービスの正常起動
- HTTP通信の復旧
- Zabbixで障害が「解決済み」と表示
- 発生中の障害が0件

## 9. 検証結果

Apacheの停止によるHTTP接続障害を再現し、
Zabbixによる障害検知と復旧確認に成功した。

この検証を通じて、Linuxサービスの操作、
障害の切り分け、監視システムを利用した
復旧確認の流れを実践した。

## 10. 補足

本検証は個人学習環境で実施したものである。
