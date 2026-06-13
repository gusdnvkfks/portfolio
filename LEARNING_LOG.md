# Portfolio Project Learning Log

## 2026-06-13

### Goal

React, Express, MySQL을 사용해서 포트폴리오 웹사이트와 관리자 페이지를 천천히 만들어간다.

### Step 1. 프로젝트 폴더 생성

실행한 명령어:

```powershell
New-Item -ItemType Directory -Force -Path C:\dev\portfolio
```

무엇을 했는가:

- `C:\dev` 폴더 안에 `portfolio` 프로젝트 폴더를 만들었다.
- 이 폴더가 앞으로 React 프론트엔드, Express 백엔드, MySQL 연결 코드를 담는 최상위 프로젝트 폴더가 된다.

명령어 의미:

- `New-Item`: 새 파일이나 폴더를 만드는 PowerShell 명령어
- `-ItemType Directory`: 만들 대상이 폴더라는 뜻
- `-Force`: 폴더가 이미 있어도 에러 없이 넘어가라는 뜻
- `-Path C:\dev\portfolio`: 만들 폴더의 위치

현재 프로젝트 구조:

```text
C:\dev\portfolio\
```

### Step 2. React + TypeScript 프론트엔드 프로젝트 생성

실행한 명령어:

```powershell
cd C:\dev\portfolio
npm create vite@latest client -- --template react
```

터미널에서 선택한 항목:

```text
Select a framework: React
Select a variant: TypeScript
Install with npm and start now?: Yes
```

무엇을 했는가:

- `C:\dev\portfolio\client` 폴더에 React 프로젝트를 생성했다.
- TypeScript 템플릿을 선택해서 React 코드를 `.tsx`, `.ts` 파일로 작성할 수 있게 했다.
- npm이 React, Vite, TypeScript 관련 의존성을 설치했다.
- 설치 후 Vite 개발 서버가 자동으로 실행되었다.

현재 실행 중인 개발 서버:

```text
http://localhost:5173/
```

명령어 의미:

- `npm create vite@latest`: 최신 Vite 생성 도구를 실행한다.
- `client`: 프론트엔드 프로젝트 폴더 이름이다.
- `--template react`: React 프로젝트로 만들겠다는 뜻이다.
- `TypeScript`: JavaScript에 타입을 추가해서 더 안전하게 코드를 작성하게 해주는 언어다.
- `Install with npm and start now?: Yes`: 의존성을 설치하고 바로 개발 서버를 실행한다는 뜻이다.

현재 프로젝트 구조:

```text
C:\dev\portfolio\
  client\
    node_modules\
    public\
    src\
    index.html
    package.json
    tsconfig.json
    vite.config.ts
  LEARNING_LOG.md
```
