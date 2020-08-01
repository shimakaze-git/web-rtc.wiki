## 接続手順

### 事前準備（共通） 1 ~ 3
この作業は接続する端末共通です。
ここまで実施することで、ブラウザで自身の姿が見れるようになるはずです。

### 接続対象へSDPを送受信してセッションを確立 4 ~ 7
Simple Traversal of UDP through NATs (STUN): NAT越えの方法としてRFC3489で定められた標準的な仕組みのこと

外部のSTUNサーバに対してクライアントが一度接続し、グローバルIPとマッピングされたポート番号を記憶しておくことで、そのデータを使ってPeerは相手のマシンを特定することができる。

### リモート側のストリームを共有する 8 ~ 11
接続経由を共有することで、端末Aと端末BをPeer to Peer接続

![代替connect webrtc](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/87a57870-c012-4bb1-a99e-e2bfa01a6e11/_2020-08-01_17.32.41.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200801%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200801T083636Z&X-Amz-Expires=86400&X-Amz-Signature=b72cca040e1e5a052ae5531bc448bd582be3c5521dc81b4955384c2bd2f0de59&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22%25E3%2582%25B9%25E3%2582%25AF%25E3%2583%25AA%25E3%2583%25BC%25E3%2583%25B3%25E3%2582%25B7%25E3%2583%25A7%25E3%2583%2583%25E3%2583%2588%25202020-08-01%252017.32.41.png%22)

# Links

- [WebRTC をさわってみる＆手動シグナリングしてみる](http://zoo-of-blue-and-red.blogspot.com/2014/08/webrtc.html)