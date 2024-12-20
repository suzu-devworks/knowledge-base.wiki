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
