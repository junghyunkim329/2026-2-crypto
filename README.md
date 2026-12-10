# 2026-2-crypto

브라우저에서 메시지를 암호화하고 WebSocket 서버가 암호문을 중계하는 1:1 채팅 프로그램입니다.

## 사용 방법

1. [채팅 페이지](https://sch-crypto-e2ee.vercel.app/)를 엽니다. 서버 주소는 `wss://crypto-e2ee-chat.onrender.com/ws`로 자동 입력됩니다.
2. 각자 다른 닉네임을 입력하고 해당 닉네임의 공개 인증서(`.pem` 또는 `.crt`)를 선택합니다. **안전 번호 직접 비교**를 선택한 상태에서 **접속**을 누릅니다.
3. 두 사람 모두 접속하면 상대를 선택하고 전화나 대면 등 신뢰할 수 있는 별도 경로로 각자 화면에 표시된 안전 번호를 비교합니다. 일치하면 상대 화면의 번호를 각자 입력하고 채팅을 시작합니다.

### 공개 인증서 만들기

OpenSSL 3이 설치된 터미널에서 아래 명령을 실행합니다. `alice`를 본인의 영문 닉네임으로 모두 바꿉니다.

```sh
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -noenc -days 30 -subj "/CN=alice" -addext "subjectAltName=URI:urn:e2ee-chat:user:alice" -keyout alice.key -out alice.pem
```

접속 화면에서는 `alice.pem`을 선택합니다. `alice.key`는 개인키이므로 공유하지 않습니다.

신뢰 목록으로 상대를 확인하는 방법은 [클라이언트 설계 문서](docs/client-design.md#14-신뢰-목록과-인증서-서명)를 참고하세요.
