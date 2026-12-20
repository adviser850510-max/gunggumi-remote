# 궁구미 원격 (gunggumi-remote) — 프로젝트 노트

RustDesk(AGPL-3.0) 포크로 만드는 궁구미컴퓨터 고객 원격 프로그램. 시트롤 대체가 목표.
원본: https://github.com/rustdesk/rustdesk · 우리 저장소: https://github.com/adviser850510-max/gunggumi-remote (공개 유지 — AGPL)

## 정한 것
- 서버: 가게 시놀로지 NAS DS415+(DSM 7.1.1)의 Docker에 RustDesk OSS 서버(hbbs/hbbr). 주소는 gunggumi.iptime.org(ipTIME 공유기 포트포워딩 21115~21119). DS415+는 Atom C2538 결함 위험이 있어 **시험 서버로만** 쓴다.
- 서버 공개키는 NAS `docker/rustdesk-server/id_ed25519.pub`. 빌드에는 GitHub 비밀값 `RENDEZVOUS_SERVER`, `RS_PUB_KEY`로 들어간다.
- 빌드: GitHub Actions "Flutter Nightly Build"(workflow_dispatch) → Releases의 `nightly` 태그에 올라감. 쓰는 건 Windows x86_64 exe/msi.
- 이름·회사명·아이콘은 RDGen(https://github.com/bryangerlach/rdgen, generator-windows.yml)이 바꾸는 파일 목록을 그대로 따른다: 이름 GunggumiRemote, 회사 Gunggumi Computer, 아이콘은 PC 지킴이 방패(초록 #3fb27f, 어두운 바탕 #1c1f26).
- 고객 화면 디자인: **B안(구미 안내형)** 확정 — 단계 막대(번호 알려 주기 → 연결 허용 → 기사님이 해결) + 구미 말풍선. 화면 4개: 첫 화면 / 연결 허용(초록 "허용"·"거절", 시안에 없어 연결 중 화면 틀로 만듦) / 연결 중(경과 시간·할 수 있는 일·빨간 "원격 끝내기") / 끝난 화면. 시안: https://claude.ai/artifact/3bgxoMjNvYMgXspx5z3zkc (색: 바탕 #111318, 카드 #1c1f26, 선 #2b303b, 글자 #e9ecf2, 보조 #9aa3b2, 강조 #3fb27f)
- 접속번호: **6자리 숫자**(예: 482 913), 1회용 비밀번호도 **숫자 6자리**. 근거: rustdesk-server는 6자 미만 ID를 거절(rendezvous_server.rs `id.len() < 6`), 번호는 PC uuid에 묶임. 숫자 비밀번호는 원래 옵션 `allow-numeric-one-time-password` + `temporary-password-length`.
- **비밀번호 접속 없음 (대표 결정 2026-12-04):** 고객용 custom_.txt override-settings에 `approve-mode=click` 고정 → 번호로 들어오면 늘 고객이 "허용"해야 연결(비밀번호를 알아도 바로 못 붙음, connection.rs ApproveMode::Click). 고객 첫 화면·기사님 접속 화면의 비밀번호 칸 없앰, 지킴이 모드 상태 파일 password는 늘 "". 1회용 비밀번호는 원본 코드가 내부에서 계속 만들지만 쓰이지 않음.
- 기사님 쪽은 원래 RustDesk 화면 그대로.
- 앱 이름·기본 설정은 RDGen 방식 `custom_.txt`(exe 옆, base64 JSON)로 넣는다: app-name=GunggumiRemote, conn-type=incoming(받기 전용=고객용), default-settings(temporary-password-length=6, allow-numeric-one-time-password=Y). 서명 검사는 `.github/gunggumi/patch_gunggumi.py`가 빌드 때 지움(RDGen allowCustom.py와 같음).
- 화면 문장 속 "RustDesk"는 `src/lang.rs` translate()가 APP_NAME으로 바꿔 준다 → 언어 파일은 원본 그대로 둔다.
- 접속번호 6자리: patch_gunggumi.py가 hbb_common `get_auto_id()`·`update_id()`를 무작위 100000~999999로 바꿈. 서버가 UUID_MISMATCH를 보내면 원래 코드(rendezvous_mediator.rs handle_uuid_mismatch)가 update_id()로 새 번호를 뽑는다.
- B안 화면: `flutter/lib/desktop/widgets/gunggumi_ui.dart`. 첫 화면은 desktop_home_page.dart(받기 전용일 때), 연결 중·끝난 화면은 연결 관리(CM) 창 server_page.dart. CM 창은 Windows에서 별도 프로세스(--cm)라 연결 상태는 CM 창에서만 안다.
- 빌드는 Windows x64만(flutter-build.yml에서 다른 작업 if: false). 결과 파일 이름 GunggumiRemote-<버전>-x86_64.exe/.msi.
- 시험 방법: 직원 PC에서 exe 실행 → `%AppData%\GunggumiRemote\log\GunggumiRemote_rCURRENT.log`에 "start rendezvous mediator of gunggumi.iptime.org"와 Latency 줄, 설정 `GunggumiRemote.toml`의 key_confirmed = true 확인. 기사님 쪽은 서버가 박힌 이전 빌드 rustdesk-1.5.3-x86_64.exe를 `--connect <번호> --password <비밀번호>`로 실행.

- PC 지킴이 모드(src/gg_embedded.rs): 고객 화면에는 지킴이 창 하나만. 궁구미 원격은 창 없이 뒤에서 원격만, 보이는 화면은 지킴이 앱이 그림(운영자가 앱 쪽 담당).
  - 켜기: 관리자 권한으로 **안쪽 exe**(%LocalAppData%\gunggumiremote\GunggumiRemote.exe — 바깥 exe를 한 번 실행하면 풀림)를 `--server --gg-embedded`로 실행. 원본 `--server`(창 없는 서버) + 같은 프로세스 안 창 없는 CM(원본 ui_cm_interface::start_ipc에 GgCm 끼움) + 포터블 서비스(관리자일 때).
  - 상태: %AppData%\GunggumiRemote\gg_state.json — id, password, state(waiting/requested/connected/ended, state_ko 대기/요청 옴/연결됨/끊김), technician, technician_id, conn_id, connected_at(유닉스 초), permissions(view/input/file/clipboard), connections. 임시 파일 → 이름 바꾸기.
  - 여러 기사님 동시 접속(2026-12-04, 빌드 run 47302885551 성공·시험 안 함): 한 고객 PC에 기사님 여러 분. 허용 단추 방식이라 한 분씩 허용. 상태 파일에 `technicians` 목록(conn_id·name·technician_id·state·kind·connected_at·permissions)과 requested_count·connected_count. 맨 위 대표 항목은 '요청 온 기사님' 먼저. 명령 뒤에 conn_id를 붙이면 그 기사님만(`--gg-cmd accept 12`), 없으면 해당 전부. 일반 모드 고객 창: 탭 이름 "기사님 <번호 끝 4자리>", 원격 시간은 첫 연결부터 하나로, 한 분이 나가도 다른 분이 남으면 끝난 화면 안 뜸, "원격 끝내기"는 모든 기사님 연결을 끊음. 시험 안 함.
  - 명령: 안쪽 exe `--gg-cmd accept|reject|close|new-password [conn_id]`, 종료 코드 0 처리됨 / 1 할 것 없음·모르는 명령 / 2 못 붙음(권한 없음 포함). 파이프 _ggcmd는 SDDL D:P(A;;GA;;;SY)(A;;GA;;;BA) → 관리자 권한 프로세스만. 바깥 exe로 부르면 종료 코드가 안 돌아옴(포터블 묶음이 기다리지 않음) → 안쪽 exe로 부를 것.
  - GitHub에는 궁구미 원격만. 지킴이는 별도 exe로 실행·파일·명령으로만 주고받음(AGPL 결합 아님 — 정식 배포 전 확인).

## 실패한 것과 원인
- 12/21 빌드가 4분 만에 멈춤(run 50646764152, "flutter is not recognized") → 원인: 깃허브 windows-2022 이미지 20261213 판에서 unzip 이 빠져 Flutter 가 안 풀림(우리 코드와 상관없음). 해결: 원본 RustDesk 5a22fc24c 의 "Ensure unzip is available for Flutter" 단계를 그대로 가져옴.
- 12/21 첫 접속이 30초에 끊김 → '새 번호라서'가 아니라, 같은 번호인데 서버에 등록된 열쇠와 손님 PC의 열쇠가 다를 때 생김. 기사용 앱이 '보안되지 않은 연결' 창에서 [계속]/[연결 해제]를 기다리고(`client.rs` confirm_insecure_connection), 그 사이 손님 쪽이 30초 Timeout. 손님 화면에는 요청이 안 뜸. 손님 쪽은 그때 열쇠를 다시 등록하므로(기록 `Force to update pk` → 3~9초 뒤 `register_pk`) 다시 접속하면 정상. 이 PC에서는 앱 셸의 설정 사본과 실제 설정이 번호는 같고 열쇠가 달라서 생겼다(파일 시각이 끊긴 때와 맞음). 샌드박스에서 key_pair만 지워 재현함. 실제 손님 PC에서 얼마나 생기는지는 모름.
- GitHub 비밀값만 넣으면 서버가 박힌다고 봤음 → 공용 서버(rs-ny.rustdesk.com)에 붙음 → 지금 소스는 그 값을 읽지 않음(playground.yml만 사용). 해결: flutter-build.yml Windows 작업에 "Set Gunggumi server" 단계 추가(libs/hbb_common/src/config.rs를 sed로 교체, 커밋 023719e).
- master에 push하면 CI·Full Flutter CI가 저절로 돌아 실행 칸을 잡아먹음 → push 직후 그 두 run을 취소한다.
- nightly는 맥·안드로이드·리눅스까지 다 빌드해서 Windows가 늦게 시작됨 → Windows x64만 남김(커밋 b8c19aa). 그래도 한 번에 약 55분(vcpkg·Rust 컴파일이 대부분).
- 언어 파일을 sed `s|RustDesk|..|`(줄당 첫 번째)로 바꿈 → 번역 키 쪽이 먼저 바뀌어 번역이 안 나옴("Show RustDesk" 키가 사라짐) → 원인: 키와 값이 같은 줄. 해결: 언어 파일은 원본으로 되돌리고 APP_NAME만 바꿈(translate()가 치환).
- 하단 "자신만의 서버를 설정해 주세요"로 서버 연결을 판정함 → 서버를 박아도 계속 뜸 → 원인: using_public_server()가 custom-rendezvous-server 옵션만 봄. 해결: RDGen처럼 안내를 끄고(connection_page.dart), 서버 확인은 로그·key_confirmed로 한다.
- B안 끝난 화면을 고객 "원격 끝내기" 때만 띄움 → 기사님 쪽이 끊으면 CM 창이 6초 뒤 그냥 꺼짐 → 원인: 기사님이 끊으면 연결이 '끊김 표시'가 아니라 목록에서 삭제(close=true)됨. 1차 수정: server_model.dart onClientRemove에서 허용된 연결이 지워질 때 GgSession.ended() → run 45229788572에서 다시 실패(창이 바로 꺼짐). 진짜 원인: server_page.dart `onRemoveId()`가 탭이 0개가 되면 즉시 windowManager.close(). 2회 실패 후 운영자가 (가) 선택 → onRemoveId()에서 GgSession.showingEnded면 닫지 않게 함(커밋 1236461) → run 45291778873에서 해결 확인.
- 같은 PC에서 기사님 쪽으로 자기 자신에 접속해 시험하면 내 마우스가 원격 입력으로 되돌아가 CM 창이 "원격 조작 차단"(buildRemoteBlock)에 걸림 → 해결: 기사님 창을 최소화(ShowWindow 6)한 뒤 CM 단추를 누르면 됨(run 45291778873). 누르기 전 WindowFromPoint로 그 자리 창 주인이 CM인지 확인한다. 또 2026-11-24 시험 때 접속 직후 "Windows 보안"(PickerHost) 투명 창이 CM 창 위를 덮고 있었음(원인 미확인).
- 켤 때마다 관리자 실행(바깥 exe manifest requireAdministrator, run 45316315690) → 관리자 실행·설치 카드 숨김은 됨. 하지만 포터블 서비스(UAC 창 조작용)가 안 켜짐: portable-service 로그 "Failed to run as system (os error 3)" → impersonate_system(winlogon 토큰 → CreateProcessWithTokenW)이 이 PC(직원 PC)에서 실패. D:\시험 폴더·다운로드 폴더 두 번 모두 같음. seclogon 서비스는 실행 중. 원인 확인(관리자 cmd로 안쪽 exe --elevate 실행): 관리자 권한·SeDebugPrivilege는 있음, 마지막 단계(SYSTEM 권한으로 새 프로세스 만들기)에서 "경로를 찾을 수 없음"으로 실패. Defender 탐지 기록은 없음. → 다른 직원 PC에서 같은 exe(run 45316315690)는 포터블 서비스 정상(운영자 확인, 2026-11-24). 즉 이 개발 PC 환경 문제(운영자: 이 PC는 UAC 보안 단계를 낮춰 둠) — 관리자 실행 유지. 포터블 서비스 시험은 이 PC에서 하지 말 것.
- 이전 공용 빌드를 돌린 PC는 %AppData%\RustDesk에 rs-ny 설정이 남아 시작 직후 NAT 검사가 rs-ny로 감 → 앱 이름을 바꿔 설정 폴더가 새로 생기면서 사라짐.

## 지켜야 할 규칙
- 바꾸기 전에 RDGen·원본 소스에서 해당 위치를 먼저 찾고, 같은 방식으로 바꾼다.
- "됩니다"는 실제 빌드 exe를 받아 확인한 뒤에만 말한다(파일 정보·실행 화면·서버 연결).
- 서버 연결 판정은 하단 문구가 아니라 로그(gunggumi.iptime.org 등록·Latency)와 key_confirmed = true로 한다.
- 언어 파일(src/lang/*.rs)은 건드리지 않는다. 이름은 APP_NAME(custom_.txt app-name)으로만 바꾼다.
- Flutter 코드는 이 PC에서 컴파일 검사가 안 됨(Flutter SDK 없음) → 화면 변경은 따로 커밋·빌드해서 다른 작업 확인을 막지 않게 한다.
- 비밀번호·키 값은 이 노트·커밋에 적지 않는다(비밀값 이름만).
- 빌드는 약 40분 → 고칠 것을 모아 한 번에 고치고 빌드·시험도 한 번에(운영자 지시 2026-11-24). 빌드 전에 이번 묶음 목록을 운영자에게 보여 준다.
- CM 창(B안) 단추는 Material 기본 단추(OutlinedButton 등) 대신 색을 직접 지정해 그린다 — CM 테마가 바탕색을 덮어쓴다.
- AGPL: 저장소는 공개 유지.

## 확인된 것 (exe 받아 실행)
- 12/21 지킴이 두 앱(feat/remote-multi: 공통 cd27142 · PC 8907e02 · 게임 0f8a5df)과 12/09 원격, 샌드박스(윈도우 11 22621, UAC 꺼짐): 기사님 2명 접속·한 명 나가도 나머지 유지·끝내기로 둘 다 끝남, 두 앱 통과. `--gg-cmd accept <conn_id>`·`reject <conn_id>` 는 그 요청만 처리함. 증거 `D:\궁구미_원격\시험\기사님여러명_1221`.
- 12/20 게임 지킴이 0.3.26 서명 설치 파일(705250b7b0a8, 커밋 c087106, 샌드박스): 0.3.25 설치(624df361) → 옛 원격 켜고 끝내기 → 0.3.26 조용한 업데이트 10초 → GunggumiRemote.exe ed567790 → 도움 화면 단추로 켜기·거절·다시 대기·허용·연결·끝내기 됨, 남은 원격 0. 옛 원격이 번호 대기로 켜진 채 업데이트해도 원격이 꺼지고 새 판으로 바뀜(재부팅 필요 없음). 단독 파일(015501e9e080)은 빈 폴더에서 창이 뜸. 시험 안 함: 연결 중(기사님 붙은 채) 업데이트, 앱 안의 업데이트 단추, UAC 확인 창(샌드박스는 꺼져 있음). 증거: 시험\게임접속_1220\서명판_업데이트. 그 뒤 창 크기만 고쳐 다시 만든 판(설치 94a8d15ebb63, 커밋 8dba87a)도 0.3.25→0.3.26 업데이트·앱 다시 켜짐·원격 ed567790 확인(접속은 다시 안 함). 마지막 판(설치 e951b79e7bf2, 커밋 88cfcf6)도 같은 확인 통과(증거: 서명판_88cfcf6)
- 12/20 게임 지킴이 0.3.26 Release(커밋 2605513, exe 34c006851db4, 샌드박스)의 화면 단추로 한 바퀴: 원격 시작 → 번호 → 요청 → 거절 → 대기 → 허용 → 연결 → 두 번째 기사님 요청(허용 화면이 다시 뜨고 '원격 끝내기'는 안 보임) → 거절하면 첫 기사님 유지, 허용하면 2명 연결 → 원격 끝내기 → 둘 다 끝·남은 원격 0 → 다시 시작 됨. 끝낸 뒤 바로 다시 시작하면 아직 열려 있는 기사님 창이 저절로 재요청함(허용은 손님이 눌러야 함). 발견(지킴이 쪽): WebView2 없는 PC의 기본 창은 연결 중에 끝내기 단추가 없음. 샌드박스는 UAC가 꺼져 있어 관리자 확인 창은 시험 못 함. 증거: 시험\게임접속_1220\화면단추
- 12/20 게임 지킴이 0.3.26(커밋 2605513, Debug 빌드)에 12/09 손님용 원격(ed567790…)을 넣고 윈도우 샌드박스(손님) ↔ 이 PC 기사님 exe로 시험: 대기 → 요청 → 거절 → 다시 대기 → 재요청 → 허용 → 연결 → 기사님 쪽 닫기 → 끝 됨 / 지킴이 쪽에서 끝내기 됨 / 끝난 뒤 남은 원격 프로세스 0·remote_GameGuard 폴더 지워짐 / 11/25판(624df361…)을 쓴 자리에 새 파일 덮어쓰기 → 안쪽 exe·dll 새 판으로 바뀜 / 앱 옆에 옛 원격이 남아도 앱 안 새 사본을 씀 / PC 지킴이 연결 중 게임 지킴이 시작은 막히고 연결 유지, 반대도 같음 / 도우미 없는 예전 방식은 옛 %LocalAppData%\gunggumiremote 가 새 판으로 바뀌고 번호 뜸(접속은 안 해 봄). 증거: D:\궁구미_원격\시험\게임접속_1220. 시험 안 함: 일반 권한 사용자의 UAC 확인 창.
- 12/19 이 PC 한 대 시험(12/09 빌드, 손님용 안쪽 exe를 탐색기로 일반 권한 실행 → 기사님 exe로 자기 번호 접속): 원격 중 창 하나만 됨(허용 화면이 첫 화면 자리에 뜨고 첫 화면은 접힘 → "원격 끝내기" → "연결이 안전하게 끊겼어요" → "닫기" → 번호 첫 화면이 같은 자리에 다시) / 기사님 화면 맞춤(adaptive) 됨(손님 화면 전체가 창에 맞춰 보임) / 기사님 쪽 끝 안내 "손님이 원격을 끝냈어요". **끌어다 놓기는 시험 안 함**(자동 조작 도구가 탐색기 끌기를 막음 — 사람이 탐색기 파일을 원격 화면에 끌어 놓아 봐야 함). 주의: 관리자 셸에서 띄운 손님 창은 자동 클릭이 안 되니 일반 권한(탐색기 경유)으로 띄울 것.
- 12/19 지킴이 모드 한 바퀴(12/09 빌드 손님용 sha256 ed567790…, 이 PC, 관리자 셸에서 안쪽 exe `--server --gg-embedded`): gg_state.json waiting(번호 910698) → 기사님 접속 → requested(technician "궁구미 기사님", technicians 1명) → 일반 권한(Medium, 탐색기로 실행) `--gg-cmd accept` 종료 코드 2·상태 그대로 → 관리자 `accept` 코드 0 → connected(connected_count 1) → `close` 코드 0 → ended(connections 0) → 다시 `close` 코드 1(nothing). 주의: 새 번호는 첫 접속이 "pk mismatch"·key not confirmed로 30초 시간 초과될 수 있음 → 등록 뒤 다시 접속하면 됨.
- 12/19 여러 기사님 동시 접속(기사님 exe 12/09 빌드 sha 44ec6b89…, 손님은 직원 PC 401363의 PC 지킴이 안 원격): 기사님 A 접속·허용 → 기사님 B 접속·허용 → 둘 다 연결(B 화면 시계로 실시간 확인) / A 창 닫음 → B 10분 넘게 유지 / 지킴이 "원격 지원 종료" → A·B 둘 다 끊기고 "손님 PC와 연결할 수 없어요… 다시 켜 달라고 해 주세요" 표시(B는 잠깐 "연결 중" 뒤 같은 안내). 시험 방법: 한 PC에서 기사님 두 명은 풀린 폴더를 복사해 custom_.txt app-name만 GunggumiTech2로 바꿔 실행(설정·번호 따로). 주의: 최소화된 원격 창은 Get-Process 창 제목에 안 나와 끊긴 것으로 잘못 볼 수 있음 — EnumWindows로 창 목록을 볼 것. 남은 것: 지킴이 화면은 기사님 카드 하나만 보임(gg_state.json technicians 목록을 지킴이가 아직 안 씀 — 지킴이 쪽 일).
- run 45210416802: GunggumiRemote-1.5.3-x86_64.exe, 설정 폴더 %AppData%\GunggumiRemote, 접속번호 6자리, 숫자 6자리 1회용 비밀번호, gunggumi.iptime.org 등록(key_confirmed), 방패 아이콘, 안내 문장 속 이름 GunggumiRemote.
- run 45221407440: B안 첫 화면, 연결 중 화면(경과 시간·할 수 있는 일·빨간 단추) 표시. 기사님 쪽 접속(rustdesk --connect) 성공.
- run 45291778873: 끝난 화면 됨 — ① 기사님이 끊으면 CM 창에 끝난 화면이 남고 "닫기"로 창이 닫힘(홈 창은 남음) ② 고객 "원격 끝내기" → 연결 끊김(로그 "Connection closed: connection manager") → 끝난 화면 → "닫기"로 닫힘. 연결이 끝나면 1회용 비밀번호가 새로 바뀜. 허용 전에 끊긴 연결은 끝난 화면 없이 닫힘(의도대로).

- run 45303839665: B안 연결 허용 화면(GgApproveView) — 틀린 비밀번호 접속 시 표시, "허용" → 연결 중 화면, "거절" → 연결 끊김(로그 "connection manager")·창 닫힘. 끝난 화면 "원격 시간 1분 미만". (run 45298497880에선 "거절"이 흰 바탕이었음 → CM 테마가 OutlinedButton을 덮어씀 → Material+InkWell로 직접 그려 해결)

- run 45309674792: 어두운 테마 고정(custom_.txt override-settings theme=dark) → 첫 화면 제목 막대·CM 탭 막대 어두움. 설치 안내는 B안 둥근 카드(GgNoticeCard). 창 모서리는 Windows 11이 원래 둥글게 그림(화면 캡처 CopyFromScreen으로 확인 — PrintWindow 캡처는 모서리가 안 보임).

## 다음 할 일
- 첫 접속 30초 끊김 고치기(기사용 앱): 12/21 가지 `fix/first-connect-retry`(폴더 gunggumi-remote-retry)에 코드만 준비. 열쇠가 안 맞으면 닫고 12초 뒤 다시 접속, 최대 2번, 그래도 안 맞으면 지금 경고 창 그대로(암호화 안 된 채로 저절로 이어 가지 않음). 떼어 낸 코드 시험 8가지 통과, 전체 빌드·실제 접속은 시험 안 함. 빌드는 대표님이 정한 뒤.
0. (보류, 2026-11-24 운영자 결정) 기사님 쪽 현황판 — 설치된 고객 PC·켜진 PC·연결 중 PC 목록. 지금 OSS 서버엔 없음. 후보: 오픈소스 관리 서버(lejianwen/rustdesk-api, NAS에서 되는지 조사 필요) / RustDesk Pro(유료) / hbbs sqlite 읽는 자체 페이지.
1. (완료) UAC 조작: 다른 직원 PC(관리자 실행판 run 45316315690)에 기사님 쪽으로 접속 → 그 PC에서 관리자 창을 띄우자 UAC 확인 창(어두운 보안 화면)이 기사님 화면에 보였고, 원격으로 "아니요"를 누르니 닫힘. 그 PC가 모니터 2개면 기사님 도구 막대 화면 번호로 바꿔 봐야 함.
   설치 파일(MSI)·앱 안 설치는 만들지 않기로 함(포터블만, disable-installation=Y).
1-0. (완료, run 45330883876) exe 2개: 고객용 GunggumiRemote(받기 전용·관리자 실행·비밀번호 4자리·"번호만 불러 주세요") / 기사님용 GunggumiTech(보내기 전용·관리자 실행 없음·B안 기사용 접속 화면·display-name 궁구미 기사님). 확인: 기사님 exe에서 번호만 → 고객 허용 화면에 "궁구미 기사님"·"976 024" → 거절로 끊김 / 4자리 비밀번호 → 바로 연결 / 최근 접속 목록 켜짐 표시·다시 접속. 두 PC(이 PC 기사님 exe → 644188 고객 exe) 확인: 글자 입력·클립보드 붙여넣기 됨(사람이 직접 친 키), 파일 전송(번개 메뉴 → 파일 전송, 비밀번호 다시 입력) 보내기·원격 삭제 됨. 프로그램으로 만든 가짜 키(SendKeys)는 원격에 안 넘어감 — 자동화 때는 번개 메뉴 "클립보드 키 입력 보내기"를 시험해 볼 것. 마우스 클릭은 넘어감.
   파일 복사·붙여넣기(이 PC 탐색기 Ctrl+C → 원격 바탕화면 Ctrl+V) 됨(운영자 확인). 원격 화면 위에 바로 끌어다 놓기는 원본에 없음(DropTarget은 파일 전송 창에만).
   이번 묶음 빌드 성공(run 45344089253, 2026-11-24 16:37, 컴파일 통과·시험 안 함): ⑤ PC 지킴이 모드. 시험 순서: 지킴이 모드 실행 → gg_state.json "waiting" → GunggumiTech으로 접속 → "requested"+기사님 이름 → `--gg-cmd accept` → "connected" → `--gg-cmd close` → "ended". 일반 권한에서 `--gg-cmd accept`가 종료 코드 2로 막히는지도 확인.
   묶음 나머지: ① 원격 화면 끌어다 놓기(놓으면 CF_HDROP로 클립보드 → 놓은 곳 클릭 → Ctrl+V, 커밋 7bdba30) ② 기사님 view_style=adaptive ③ 기사님 화면 바탕색 채우기 ④ 원격 중 궁구미 원격 창 하나만(첫 화면 창 접기·연결 창을 그 자리로, 커밋 613a62a). PC 지킴이 안내 창은 운영자가 앱 쪽에서 고침.
1-1. (완료, run 45324771858) 연결 창 탭 이름 "궁구미 원격", 첫 화면 "프로그램 끄기"(원래 받기 전용 "종료" 단추를 B안 모양으로).
1-2. 비밀번호 없앰 묶음(2026-12-04, run 47262509683 성공, 고객 exe sha256 d5cbfd86…, 기사님 exe 67e9cb40…). **확인함(이 PC):** 풀린 custom_.txt에 approve-mode=click / 고객 첫 화면에 비밀번호 상자 없음("번호만") / 기사님 접속 화면 비밀번호 칸 없음("고객이 '허용'을 누르면 연결돼요") / 기사님 `--connect <번호> --password 4321` → 기사님 쪽 "원격 측에서 세션 요청을 수락할 때까지 기다려주세요"(No Password Access 안내, 비밀번호 틀림 안내 아님), 고객 쪽 B안 허용 화면("궁구미 기사님"·허용/거절). **못 해 봄:** 실제 1회용 비밀번호를 넣은 접속(값을 볼 수 없음 — 코드상 Click 판정이 비밀번호 확인보다 먼저라 같은 길), 허용 → 연결(고객 창이 관리자 권한이라 자동 클릭 불가), 파일 전송 창, 지킴이 모드. 남은 시험 목록: 기사님 exe 번호만 → "상대가 허용하기를 기다려요" → 고객 허용 → 연결 / 예전 비밀번호를 넣어도 바로 연결 안 됨 / 파일 전송 창도 허용으로 열리는지 / 지킴이 모드 incoming → accept.
2. 허용 화면에서 "수락 및 권한 상승" 단추를 뺌 — UAC 화면 조작이 필요하면 기사님 쪽 권한 상승 요청으로 되는지 시험 안 함.
3. 직원 PC 두 대로 실제 원격 시험 — 고객 배포는 아직 안 함. 코드 서명 없음(NotSigned).
