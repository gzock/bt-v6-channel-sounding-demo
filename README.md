# Bluetooth v6 Channel-Sounding デモ

nRF54L15DKベースでチャネルサウンディングを実行したときに、その結果をWebで簡単に表示させるでもアプリ。
普通にやるとターミナルで出力を見るしかないが、それだとどうしてもどういう距離感なのかいまいちわかりづらかったりする。
そのためWebでグラフィカルに表示させてわかりやすくしよう！というもの。

## 主な機能
- Web Serial 接続（Chrome/Edge）: シリアルデバイスとボーレートを選択（115200/230400/460800 またはカスタム）。
- デモ出力をリアルタイムにパースし、2 つの距離推定を表示:
  - Round-Trip Timing (RTT)
  - Phase-Based Ranging (PBR)
- ログ表示: タイムスタンプ付き、クリア・コピー操作付き。
- 接続・エラー状態を示すステータスインジケータ。
- 1m 未満の距離は自動で cm 表記に切り替え。

## 前提条件
- nRF54L15 ボード上で nRF Connect SDK の Channel Sounding サンプルを実行していること。
- サンプルコード: https://github.com/nrfconnect/sdk-nrf/tree/main/samples/bluetooth/channel_sounding
- ボードを PC に USB (CDC/シリアル) で接続し、サンプルがシリアルに距離を出力している状態で本アプリを使用する。

## 使い方
1. 最新の Chrome/Edge で `index.html` を開く。
2. **Select & Connect** を押し、BLE ボードの USB CDC/シリアルデバイスを選択。
3. ファームウェアに合わせたボーレートを選ぶ（デフォルト 115200）。
4. RTT と PBR の距離がリアルタイムに更新されるのを確認。ログにはデバイス出力が記録される。
5. **Disconnect** ボタン、またはデバイスを抜いて切断。

> Web Serial は HTTPS もしくは localhost での提供が必要です。`file://` 直開きではブロックされる場合があります。必要に応じて簡易サーバーを使ってください（例: `python -m http.server 8000` を実行し、 `http://localhost:8000` を開く）。
