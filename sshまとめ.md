## .sshファイルの内容
- .ssh
    - id_rsa : 公開鍵
    - id_rsa.pub : 秘密鍵
    - known_hosts : 接続先サーバーのフィンガープリントを保存しておくファイル
    - config : ssh設定ファイル
    - authorized_keys (サーバー) : クライアントの公開鍵を保存しておくファイル
## 公開鍵の登録手順
1. ssh-keygenで鍵を作成
2. ssh-copy-idでサーバーに公開鍵を設置  
```# ssh-copy-id -i ~/.ssh/id_rsa.pub 192.168.1.5```

## ssh設定ファイル
これやっとくと```$ ssh 「HOSTで指定した名称」```で入れる

| キーワード  | 値 |
|:----------:|:------------:|
| HOST | 任意の名称 |
| HostName | 接続先アドレス |
| User | 接続先ユーザー名 |
| IdentityFile | 秘密鍵へのパス |
| Port|使用するポート番号 |
| TCPKeepAlive | TCP keepaliveメッセージを送るか |
| IdentitiesOnly | IdentityFileファイルが必要か |
| ServerAliveInterval | 応答確認間隔時間 |
| ServerAliveCountMax | 応答確認が< ServierAliveCountMax >回成立しなかった際タイムアウト |
#### ex (~/.ssh/config)
```
Host gehoA
    HostName gehogeho.com
    User gehogeho
    IdentityFile ~/.ssh/test/gehogeho_a.key
    Port 20022
    TCPKeepAlive yes
    IdentitiesOnly yes
```

## sshが一定時間でタイムアウトする・・・
ServerAliveIntervalを設定すれば良い  
ServerAliveCountMaxはデフォルトで3らしい  
ちなみにサーバーの/etc/ssh/sshd_config内のClientAliveIntervalを設定するんでもおっけー

## ローカルネットワークへのトンネリング
[参考サイト: SSHポートフォワード（トンネリング）を使って、遠隔地からLAN内のコンピュータにログインする](http://www.clear-code.com/blog/2014/9/12.html)
```
% ssh 中継サーバ -R 待受ポート:目的サーバ:目的ポート
% ssh www.example.com -R 10022:192.168.1.10:22
```
これを目的サーバで叩いておけばよい  

## sshd_configを覚えたい
[参考サイト: sshd_configの設定項目の理解を目指す](https://unskilled.site/sshd_configの設定項目の理解を目指す/)