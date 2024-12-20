# VSCode Dev Containers 設定

## Troubleshooting

### macOS では TCP port=5000 に接続できない

macOS Sequoia 15.1.1 で使用されているようです。
他を当たりましょう。

```shell
lsof -i:5000
```

```console
COMMAND   PID  USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME
ControlCe 591 akira   10u  IPv4 0xdf59e5f5ee938f1d      0t0  TCP *:commplex-main (LISTEN)
ControlCe 591 akira   11u  IPv6 0x86f831f7b79a8621      0t0  TCP *:commplex-main (LISTEN)
```

### Empty reply from server

```shell
curl http://localhost:80
```

```console
curl: (52) Empty reply from server
```

SSLでは別のエラーになる

```shell
curl https://localhost:443 
```

```console
curl: (35) Recv failure: Connection reset by peer
```

ESET Cyber security を使用している場合ファイアーウォールに阻まれまれるようです。  
アプリケーションルールへ Docker.app を追加する必要があるようです。

設定 > ファイアーウォール > アプリケーションルール

<img width="484" alt="Adding Docker to Application Rules" src="https://github.com/user-attachments/assets/8f3a781f-3f6a-4bc6-95f7-f64928ea1168" />

