# ZigBeeHACoord

## Snooping on unix socket API
ZigbeeHACord exposes a unix socket `/tmp/ipc_sock` which is connected to by aprond. By using strace on aprond, or by an socat layer of indirection one can snoop on this traffic.

To use socat to snoop:
```bash
mv /tmp/ipc_sock /tmp/ipc_mock
socat -x -v UNIX-LISTEN:/var/run/ipc_sock UNIX-CLIENT:/var/run/ipc_mock
```

On another instance of ssh:
```bash
/etc/init.d/S61apron restart
```

## Reverse engineering the unix socket API

Unlike the Ember serial protocol, the unix socket API does not seem to be documented. Other then the command identifiers it is pretty straightforward. 

| MsgType | Seq | Cmd | MsgLen | Payload | NetAddr | LongAddr | Src Enpt | Dest Enpt | GroupID? | EOM |
|---------|-----|-----|--------|---------|---------|----------|-----------|----------|----------|-----|
| 43 | 01 | 04 00 | 0f | 01 | de df | 7c e5 24 00 00 0b 6a f0 | 01 | 01 | 00 | 00 |
| (C)ommand | | On/off | 15 bytes | 1 (OFF) | | | | | | |
| 43 | 02 | 0c 00 | 11 | ff 00 0f | de df | 7c e5 24 00 00 0b 6a f0 | 01 | 01 | 00 | 00 |
| (C)ommand | | Goto Level | 17 bytes | ff (255 full brightness) 00 0f (fade over 15x0.1 seconds) | | | | | | |


## See other

[Using ZigBeeHACoord](http://www.rootwink.com/viewtopic.php?f=10&t=22)

[Ember Protocol Spec](http://www.wless.ru/files/ZigBee/EM260/120-4028-000_EmberZNetAppDevGuide.pdf)


[EZSP Protocol](https://www.silabs.com/Support%20Documents/TechnicalDocs/UG100.pdf)

[EZSP UART Protocol](https://www.silabs.com/Support%20Documents/TechnicalDocs/UG101.pdf)

[EmberZNet 4.7.2 API 2012](http://www.silabs.com/Support%20Documents/TechnicalDocs/EmberZNet-API-EM35x.pdf)

[EmberZNet Web API](http://www.sicute.com/_a/blog/a23315662~/group__message.htm#gabb9c5869b1697125597090a1dab95441)

[Project Using Ember Library](https://github.com/feiranchen/emb)
