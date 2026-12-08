# CLAUDE.md — Antigravity → Claude Code 인수인계 문서

- **작성일**: 2026-12-09
- **총 대화 수 / 스텝 수**: 1건 / 9스텝
- **최근 작업일**: 2026-01-15 (Git 최근 커밋일: 2026-01-12)
- **원격 저장소**: `https://github.com/roboticsware/EduBlocks` (`origin`, 업스트림 기반: `AllAboutCode/EduBlocks`)

---

## 1. 프로젝트 개요

### 목적
- **EduBlocks**는 블록 기반 드래그 앤 드롭 프로그래밍을 통해 Python 등 텍스트 기반 코딩으로의 전환을 돕는 오픈소스 교육용 에디터(v0.0.5-connect / 서브패키지 v3.0.0)입니다.
- Python 3, BBC micro:bit, Raspberry Pi, CircuitPython 등 다양한 하드웨어/웹 모드를 지원하며, 블록에 대응되는 Python 코드를 표시하고 Python 텍스트 뷰로 전환할 수 있습니다.

### 기술 스택
- **Server (`server/`)**: Node.js, TypeScript (`^5.3.3`), Express (`^4.14.1`), `express-ws`, `socket.io` (`^4.7.0`), `node-pty` (`^1.1.0`), `serialport` (`^12.0.0`)
- **UI (`ui/`)**: Preact (`^8.4.2`), TypeScript (`^3.2.2`), Browserify / Watchify (`brfs`, `folderify`), `term.js`, 커스텀 빌드된 Blockly (`ui/blockly/`) 및 Closure Library (`ui/closure-library/`)

### 연관 레포지토리 / 워크스페이스 맥락
- 상위 디렉토리(`/Users/comseong/dev/vue/`) 내 사용자 프로젝트인 **`pico-editor`**(Vue 3 + Vite + TypeScript + `blockly` npm 패키지 v12.3.1 기반 Raspberry Pi Pico 에디터) 개발 시 **구조 및 기능 이식 참고용 레포지토리**로 활용되었습니다.
- Antigravity 대화에서는 `EduBlocks` 자체 수정보다 `pico-editor`로 블록/미디어/UI 기능을 Vue 3 및 최신 Blockly API에 맞게 마이그레이션하기 위한 레퍼런스 분석이 수행되었습니다.

---

## 2. 디렉토리 구조 및 핵심 파일

```text
EduBlocks/
├── package.json              # 루트 메타 정보 (edublocks 0.0.5-connect)
├── README.md                 # 프로젝트 소개 및 로컬 실행/빌드 가이드
├── Dockerfile                # 컨테이너 빌드 설정
├── tarball-create.sh         # 배포용 tarball 생성 스크립트
├── install-connect.sh / install-deps-connect.sh / auto-installer-connect.sh
├── node-gyp-arm.sh           # ARM 환경용 node-gyp 빌드 스크립트
├── server/                   # Express + WebSocket/Socket.IO + PTY/Serial 백엔드
│   ├── package.json          # edublocks-server 3.0.0 (tsc, node-pty rebuild 등)
│   ├── tsconfig.json
│   ├── tslint.json
│   ├── src/                  # index.ts, process.ts 등 TypeScript 소스
│   └── build/                # 컴파일된 JS 출력
├── ui/                       # Preact + Blockly 기반 프론트엔드
│   ├── package.json          # edublocks-ui 3.0.0 (tsc + browserify/watchify)
│   ├── tsconfig.json
│   ├── index.html
│   ├── src/                  # TypeScript UI 소스
│   ├── blockly/              # 직접 포함된 Blockly 리소스 및 컴파일본
│   ├── closure-library/      # Google Closure Library
│   ├── dist/                 # browserify 번들 출력 (dist/main.js)
│   └── build/                # tsc 컴파일 출력
├── assets/                   # node-pty.tar.gz 등 에셋
├── tools/                    # dev-start.sh 등 개발 실행 스크립트
├── scripts/ / script-includes/
└── misc/                     # 로고 및 문서용 이미지
```

---

## 3. Antigravity 주요 작업 이력

### 대화 이력 (총 1건)
- **Project Structure Analysis** (`1ea52cfb-e607-4eac-9d8b-6b90639816d4`, 최근 수정: `2026-01-15 12:00:23`, 9스텝)
  - 사용자 프로젝트 `pico-editor`와 참고용 `EduBlocks`의 파일 트리 및 기술 스택을 비교·분석함.
  - `EduBlocks`가 `server/`와 `ui/`로 분리되어 있으며, `ui/blockly/`에 커스텀/사전 빌드된 Blockly(`blockly_compressed.js`, `python_compressed.js`)와 `ui/blockly/media` 정적 파일이 포함되어 있음을 확인함.
  - 향후 기능 이식 시 단순 복사가 아닌 `pico-editor`의 Vue 3 + 최신 `blockly` npm 패키지 및 `public/`/`src/assets/` 경로 체계에 맞춰 재작성하는 방향을 수립함.
  - 생성된 아티팩트 없음.

### Git 최근 커밋 이력 (`master`)
- `90f2277` (2026-01-12): `Add a rebuild process of node-pyt for server` (`README.md`, `server/package.json`, `server/src/index.ts` 수정)
- `001beb7` (2026-01-12): `Migrate Modern Dev Env for Server` (`server/package.json`, `server/tsconfig.json`, `server/src/index.ts`, `server/src/process.ts`, `server/yarn.lock` 등 업데이트)
- 이전 커밋: `c39d607` (2022-05-30) 등 레거시 커밋 다수 포함.

---

## 4. 현재 상태 및 이어서 할 작업

- **현재 브랜치**: `master` (`origin/master`와 동기화됨)
- **Working Tree 상태**: clean (uncommitted 변경사항 없음)
- **미완료 항목 / 알려진 이슈**:
  - 본 레포지토리 자체에 진행 중이던 미완성 작업이나 uncommitted 변경사항은 없습니다.
  - 최근 커밋(`001beb7`, `90f2277`)에서 `server/`의 TypeScript/의존성 현대화 및 `node-pty` rebuild 절차가 추가되었으나, `ui/`는 여전히 구형 TypeScript(`^3.2.2`) 및 Browserify/Preact 8 기반이므로 레거시 빌드 환경 제약이 존재합니다.
- **다음 단계 (참고)**:
  - `EduBlocks`를 수정할 필요가 없다면, `pico-editor` 작업 시 블록 정의 및 하드웨어/에디터 동작의 레퍼런스 코드(`ui/src/`, `server/src/`)를 참조하는 용도로 활용하면 됩니다.

---

## 5. 개발·빌드·테스트 명령어 및 작업 컨벤션

> **참고**: 루트 `package.json`의 `test` 스크립트는 미구현 상태(`"Error: no test specified"`)이며, 실행 및 빌드는 `server/`와 `ui/` 각각에서 수행합니다.

### Server (`cd server`)
- 의존성 설치: `yarn`
- 네이티브 모듈(`node-pty`) 재빌드: `yarn run rebuild` (전역 `node-gyp` 필요 시 `yarn add -g node-gyp`)
- 빌드: `yarn run build` (`tsc`)
- 개발 실행 (빌드 후 실행): `yarn run watch` (`tsc && node build/index.js`)
- 프로덕션 실행: `yarn start` (`node build/index.js`)
- 린트: `yarn run lint` (`tslint src/**/*.ts`)
- 클린 재빌드: `yarn run clean-rebuild`

### UI (`cd ui`)
- 의존성 설치: `yarn`
- 빌드: `yarn run build` (`tsc && browserify -t brfs -t folderify build/main.js -o dist/main.js`)
- 개발 워치: `yarn run watch` (`parallel watchify tsc-watch`)
- 린트: `yarn run lint` (`tslint src/**/*.ts`)
- 빌드 산출물 정리: `yarn run clean` (`rm -rf build`)

### 통합 실행 및 패키징 (루트)
- 로컬 개발 서버 확인 URL (README 기준): `http://localhost:8081/` (`tools/dev-start.sh` 또는 `server`·`ui` 터미널 분리 실행)
- 배포용 tarball 생성: `./tarball-create.sh`
- 주의사항: `README.md`의 구형 가이드(Node 6.10.3 / Python 2.7)와 달리, 최근 커밋(`001beb7`)으로 `server/`는 TypeScript 5.3.3 및 `@types/node` 16 환경으로 전환되었으므로 네이티브 모듈(`node-pty`, `serialport`) 빌드 시 현재 로컬 Node 버전에 맞는 `node-gyp` 환경이 필요합니다.
