# Mecanum RC (Web)

4WD 메카넘 차량(Arduino UNO + HC-06)을 브라우저에서 조종하는 단일 페이지 컨트롤러.

**바로 열기:** https://xoguskim.github.io/mecanum-rc-web/

| 연결 | API | 대상 | 브라우저 |
|---|---|---|---|
| HC-06 연결 | Web Serial | 컴퓨터와 페어링한 HC-06 (Classic SPP) | 데스크톱 Chrome / Edge |
| BLE 연결 | Web Bluetooth | BLE UART 모듈 (HM-10·HC-08 계열 FFE0/FFE1, Nordic UART) | Chrome (데스크톱·Android) |

HC-06은 Classic Bluetooth이므로 Web Bluetooth로는 연결되지 않는다. iOS Safari는 두 API를 모두 지원하지 않는다.

## 프로토콜

ASCII 1바이트 명령: `F` 전진, `B` 후진, `L` / `R` 평행이동, `Q` / `E` 제자리 회전, `S` 정지, `0`–`9` 속도.
버튼을 누르고 있는 동안 100 ms마다 반복 전송하고, 떼면 `S`를 보낸다. 펌웨어는 300 ms 동안 명령이 없으면 정지한다.

## 키보드

방향키 이동 · `Q` / `E` 회전 · `Space` 정지 · `0`–`9` 속도

## 로컬 실행

```sh
python3 -m http.server 8765   # http://localhost:8765
```
