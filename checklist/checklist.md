# ขั้นตอนการเช็คเบื้องต้น


## 1. ต่อสาย LAN กับไฟเลี้ยงให้กับ Rasberypi และทำการ shell เข้าโหนดของเรา

ทำการเช็ค Rasberypi ให้เีรียบร้อยว่าทำงานปกติไหม
- ไฟสีเขียวที่ช่อง LAN กระพริบไหม
- ไฟสีฟ้าที่ตัว HAT M.2 กระพริบ

เมื่อทุกอย่างทำงานปกติให้ลอง Shell เข้าโหนดได้เลย

1.1 ให้ทดสอบด้วยการ ping hostname ที่ตั้งได้

> หาก ping ไม่เจอให้ลองใช้ arp -a เพื่อดู ip เครื่องโหนด 

1.2 เมื่อเช็คว่า ping เจอแล้วให้ทำการ shell เข้าโหนดได้เลยโดยใช้คำสั่งนี้
```bash
ssh <username>@<hostname หรือจะใช้ ip ก็ได้เช่นกัน>
```
> ในกรณีที่ ping hostname ไม่เจอให้ใช้ ip ได้เลย


## 2. ให้เช็คสถานะของ biicoin core ทำงานไหม ซิงค์ถึง block ปัจจุบันหรอยัง

วิธีเช็คการทำงานของ bitcoin core ใช้คำสั่งนี้
```bash
sudo systemctl status bitcoind
```

ถ้า bitcoin core ทำงานปกติจะขึ้น active (running) แบบตัวอย่างด้านล่างนี้
```
satoshi@node:~$ sudo systemctl status bitcoind
● bitcoind.service - Bitcoin daemon
     Loaded: loaded (/etc/systemd/system/bitcoind.service; enabled; preset: enabled)
     Active: active (running) since Wed 2025-10-15 07:26:12 +07; 11h ago
    Process: 844 ExecStart=/usr/local/bin/bitcoind -daemon -pid=/run/bitcoind/bitcoind.pid -conf=/home/satoshi/.bitcoin/bitcoin.conf -datadir=/home/satoshi/.bitcoin (code=exited, status=0/SUCCESS)
   Main PID: 950 (bitcoind)
      Tasks: 30 (limit: 9067)
     Memory: 6.5G (peak: 7.0G)
        CPU: 8min 15.214s
     CGroup: /system.slice/bitcoind.service
             └─950 /usr/local/bin/bitcoind -daemon -pid=/run/bitcoind/bitcoind.pid -conf=/home/satoshi/.bitcoin/bitcoin.conf -datadir=/home/satoshi/.bitcoin

```

เช็คให้แน่ใจว่า bitcoin core ของเรากำลังทำการซิงค์ block อยู่โดยใช้คำสั่งนี้
```bash
tail -f ~/.bitcoin/debug.log
```
ถ้า bitcoin core ชิงค์ block ได้ปกติจะขึ้นแบบด้านล้างนี้
```
satoshi@node:~$ tail -f ~/.bitcoin/debug.log
2025-10-15T11:32:04Z Saw new header hash=00000000000000000000593b0dd771c399796e6a57f92734d2f3f31a13eeda64 height=919190
2025-10-15T11:32:04Z Saw new cmpctblock header hash=00000000000000000000593b0dd771c399796e6a57f92734d2f3f31a13eeda64 peer=8
2025-10-15T11:32:05Z UpdateTip: new best=00000000000000000000593b0dd771c399796e6a57f92734d2f3f31a13eeda64 height=919190 version=0x28280000 log2_work=95.880893 tx=1256769605 date='2025-10-15T11:31:49Z' progress=1.000000 cache=124.0MiB(941905txo)
```

> หากเจอ error ใน log จะแจ้งเตือนให้เราแก้ไขจุดนั้น


เมื่อทุกอย่างทำงานปกติให้เช็คว่ามีการซิงค์ถึง block ปัจจุบันหรือยังโดยใช้คำสั่งนี้
```bash
bitcoin-cli getblockchaininfo
```
ถ้าตัวเลข blocks ตรงกับ headers แล้วแสดงว่าคุณได้ซิงค์ถึงปัจจุบันแล้วแบบตัวอย่างด้านล่างนี้
```
satoshi@node:~$ bitcoin-cli getblockchaininfo
{
  "chain": "main",
  "blocks": 919191,
  "headers": 919191,
  "bestblockhash": "00000000000000000000302d5c39224b5e6d78fc9446cc7628ffe16611210496",
  "bits": "1701ddb4",
  "target": "00000000000000000001ddb40000000000000000000000000000000000000000",
  "difficulty": 150839487445890.5,
  "time": 1760528437,
  "mediantime": 1760526352,
  "verificationprogress": 0.9999998161670474,
  "initialblockdownload": false,
  "chainwork": "0000000000000000000000000000000000000000ebb749f5384ff4e16cfba2d8",
  "size_on_disk": 789262913183,
  "pruned": false,
  "warnings": [
  ]
}
```

เมื่่อ bitcoin core ทำการซิงค์เสร็จแล้วให้ไปเช็ค electrs ต่อได้เลย


## 3. เมื่อ Bitcoin core ทำการชิงค์ถึงปัจุบันแล้วให้เช็ค electrs ทำงานไหม

วิธีเช็คการทำงานของ electrs ใช้คำสั่งนี้
```bash
sudo systemctl status electrs
```
ถ้า electrs ทำงานปกติจะขึ้น active (running) แบบตัวอย่างด้านล่างนี้
```
satoshi@node:~$ sudo systemctl status electrs
● electrs.service - electrs
     Loaded: loaded (/etc/systemd/system/electrs.service; enabled; preset: enabled)
     Active: active (running) since Wed 2025-10-15 07:26:12 +07; 11h ago
   Main PID: 979 (electrs)
      Tasks: 20 (limit: 9067)
     Memory: 246.8M (peak: 632.1M)
        CPU: 45.892s
     CGroup: /system.slice/electrs.service
             └─979 /home/satoshi/electrs/target/release/electrs
```

> ถ้าไม่ขึ้นแบบตัวอย่างให้ลองใช้คำสั่ง restart แล้วกับมาเช็คสถานะ
> ```bash
> sudo systemctl restart electrs
> ```

เมื่อ electrs ทำงานได้ปกติ ตัวมันเองจะทำการเรียงฐานข้อมูลประมาณ 4-12 ชั่งโมง 
รอให้ electrs ทำฐานข้อมูลเสร็จ ให้ทดสอบเชื่อมเข้ากับ sparrow wallet ว่าใช้ได้ไหม

หากทำการเชื่อมสำเร็จจะขึ้นแบบนี้ใน sparrow wallet
----
Connected to electrs/0.10.10 on protocol version 1.4
Batched RPC enabled.
Server Banner: Welcome to electrs 0.10.10 (Electrum Rust Server)!

```

> หากพบปัญหาจุดไหนสามารถปรึกษาทีมผู้สอนและ TA ทุกท่านได้เลยครับทางจะได้ช่วยแก้ไขให้