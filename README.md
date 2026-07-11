# smscodec

Go 语言的短信 (SMS) PDU 编解码库,供 IMS/VoWiFi 与 modem (AT/QMI/MBIM) 两条通路共用。

## 功能

- DELIVER / SUBMIT TPDU 编解码(GSM7 / UCS2,长短信分片)
- RP 层(RP-DATA / RP-ACK / RP-ERROR)解析与构造
- AT +CMGR/+CMGL PDU 头部裁剪
- 二进制短信分类(OMA CP / WAP Push / MMS 通知 / SIM OTA)
- OMA CP (WBXML) 解码
- 长短信重组器 (`Reassembler`)

## 使用

```go
import "github.com/iniwex5/smscodec"
```

纯编解码库,不含任何业务逻辑。
