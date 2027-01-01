# NovNoX 프로그램

[English](README.md) | 한국어 | [홈페이지](https://novnox.dev/ko/)

Windows용 프로그램을 무료로 공유합니다. 개인과 기업 모두 무료로 사용할 수 있습니다. 무설치(Portable) ZIP 파일, 한국어·영어.

> 이 저장소에는 **다운로드용 파일만** 있습니다. 프로그램은 무료이지만 소스 코드는 공개하지 않습니다.

| 프로그램 | 종류 | 다운로드 |
|---|---|---|
| **NoxEdit** | 텍스트 편집기 | [NoxEdit 1.2.1](https://github.com/novnox-dev/novnox-apps/releases/tag/noxedit-1.2.1) |
| **Mosaix** | 데이터베이스 클라이언트 | [Mosaix 1.2.0](https://github.com/novnox-dev/novnox-apps/releases/tag/mosaix-1.2.0) |
| **NoxChecker** | PC 상태, 디스크, 파일 점검 프로그램 | [NoxChecker 1.2.1](https://github.com/novnox-dev/novnox-apps/releases/tag/noxchecker-1.2.1) |

## NoxEdit

메모장처럼 간단히 쓰는 텍스트 편집기. SQL, JSON, XML, CSV, Markdown 과 코드 편집. CSV·TSV 표 보기, 인코딩 유지(UTF-8, UTF-16, CP949), 파일에서 찾기, 두 파일 비교, 서로 연결되는 노트(`[[위키 링크]]`).

![NoxEdit](images/noxedit-ko-1-main.webp)

[자세히](https://novnox.dev/ko/noxedit/) · [사용 설명서](https://github.com/novnox-dev/novnox-apps/releases/download/noxedit-1.2.1/NoxEdit-manual-ko.html) · [라이선스](licenses/NoxEdit-EULA.txt)

## Mosaix

MySQL, MariaDB, SQL Server, PostgreSQL, SQLite, Access, Oracle, ODBC 를 한 프로그램에서 조회하고 편집. 컬럼 자동 완성, CSV·.sql 내보내기, 읽기 전용 모드.

![Mosaix](images/mosaix-ko-2-dark.webp)

[자세히](https://novnox.dev/ko/apps/) · [사용 설명서](https://github.com/novnox-dev/novnox-apps/releases/download/mosaix-1.2.0/Mosaix-manual-ko.html) · [라이선스](licenses/Mosaix-EULA.txt)

## NoxChecker

PC 상태를 한눈에 체크: CPU·메모리 사용량, 드라이브 남은 공간, 디스크 부족 알림, 바탕 화면의 작은 상태 창. 폴더 용량과 지난 검사보다 늘어난 곳, 이벤트 로그의 부팅·업데이트·오류를 설명과 함께 표시, 파일 해시.

![NoxChecker](images/noxchecker-ko-2-problems.webp)

[자세히](https://novnox.dev/ko/apps/) · [사용 설명서](https://github.com/novnox-dev/novnox-apps/releases/download/noxchecker-1.2.1/NoxChecker-manual-ko.html) · [라이선스](licenses/NoxChecker-EULA.txt)

## 다운로드 전에

- Windows 10 또는 11 과 .NET Framework 4.7.2 이상. 요즘 Windows 에는 이미 들어 있습니다.
- 설치 없이 ZIP 을 풀어 실행합니다. 설정은 Windows 사용자 폴더에 저장되며, Mosaix 는 프로그램 폴더에 저장하기도 합니다.
- 아직 코드 서명을 하지 않아 "Windows의 PC 보호" 창이 나올 수 있습니다. 릴리스 페이지의 SHA-256 과 비교한 뒤(`certutil -hashfile "파일명.zip" SHA256`) [추가 정보], [실행]을 누르세요.
- ZIP 파일은 수정하지 않은 원본 그대로 무료로 나누어 줄 수 있습니다. 자세한 조건은 프로그램별 라이선스를 보세요.

## 의견

[의견 게시판](https://novnox.dev/ko/feedback/)에 남겨 주세요.

Copyright © 2026 NovNoX. All rights reserved.
