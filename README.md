# AIUS Static Landing Page

정적 랜딩 페이지 실행 방법:

## 1) Node.js로 실행 (권장)
```bash
node server.js
```

브라우저에서 아래 주소로 접속:
- http://localhost:4173
- 또는 http://127.0.0.1:4173

## 2) Python으로 실행
```bash
python3 -m http.server 4173
```

브라우저에서 아래 주소로 접속:
- http://localhost:4173/index.html

## 문제 해결 ("localhost에서 연결을 거부")
- 서버 명령을 실행하지 않았거나, 실행 후 터미널을 닫아 프로세스가 종료된 경우입니다.
- 서버가 실제로 떠 있는지 확인:
```bash
curl -I http://localhost:4173
```
- 200 응답이 나오면 정상입니다.
