# toGmail — 개발 종료, 메일팡으로 이전했습니다

> **이 저장소는 보관(Archive)되었습니다.** toGmail은 **v1.9**가 마지막 버전입니다.
> 이후 개발은 **메일팡 세트**에서 이어집니다 → **https://github.com/gomclass/mailpang**

## 지금 toGmail을 쓰고 있다면

- **그대로 계속 써도 됩니다.** 메일 이관은 지금처럼 동작합니다.
- 자동 업데이트(`AUTO_UPDATE = 'yes'`)는 이 저장소의 v1.9를 확인하고 "업데이트 없음"으로 넘어갑니다. 오류나 동작 변화는 없습니다.
- 다만 앞으로 버그 수정이나 새 기능은 toGmail에 나오지 않습니다.

## 메일팡 세트로 옮기면 좋은 점

**메일팡 세트**는 toGmail을 이어받아 **받기와 보내기**를 함께 맡습니다.

| 구성 | 하는 일 |
|---|---|
| **메일팡 데몬** | toGmail의 뒤를 잇는 서버 프로그램. 여러 IMAP 계정의 메일을 Gmail로 이관하고, 메일팡이 표시한 초안을 내 SMTP로 발송 |
| **메일팡** (크롬 확장) | Gmail 작성창에서 **내 회사·네이버·카카오 등 SMTP로 보내기**. Gmail "다른 주소에서 메일 보내기"(제3자 계정) 중단(2027-01)에 대비 |
| **메일팡 터널** | 서버 IP가 SMTP에서 막힐 때 쓰는 중계(선택) |

- 설치: [메일팡 INSTALL.md](https://github.com/gomclass/mailpang/blob/main/INSTALL.md)
- 메일팡(크롬 확장): [크롬 웹 스토어](https://chromewebstore.google.com/detail/mailpang/pijncpfhjmomifhkceifadejabpnefhp)

옮길 때는 같은 서버에서 **toGmail과 메일팡 데몬을 동시에 돌리지 마세요.** 같은 메일을 두 번 이관할 수 있습니다. toGmail의 cron을 먼저 지운 뒤 메일팡 데몬을 설치하세요.
