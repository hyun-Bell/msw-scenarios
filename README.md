# msw-scenarios

<p align="center">
  <img src="https://github.com/user-attachments/assets/b67bbc6f-bb2b-46ec-8e4a-76652a777f04" alt="msw-scenarios Logo" width="400" style="border-radius: 15px;"/>
</p>

<div align="center">

[![npm version](https://badge.fury.io/js/@msw-scenarios%2Fcore.svg)](https://www.npmjs.com/package/@msw-scenarios/core)
[![TypeScript](https://img.shields.io/badge/%3C%2F%3E-TypeScript-%230074c1.svg)](http://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![pnpm](https://img.shields.io/badge/maintained%20with-pnpm-cc00ff.svg)](https://pnpm.io/)

</div>

[MSW (Mock Service Worker) 2.x](https://mswjs.io/) 기반의 타입 안전한 시나리오 모킹 라이브러리입니다. API별 프리셋을 정의하고, 여러 API 응답을 조합한 프로필(시나리오) 단위로 화면 상태를 전환할 수 있습니다.

> WOOWACON 2023 발표 [프론트엔드 모킹 환경에 감칠맛 더하기](https://youtu.be/uiBCcmlJG4U?si=fZFCeQbxCCArA06a)에서 아이디어를 얻어 설계했습니다.

## 패키지 구성

- **[@msw-scenarios/core](./packages/core)** ([npm](https://www.npmjs.com/package/@msw-scenarios/core)): 기존 MSW 핸들러를 깨지 않고 `.presets()`로 확장하는 프레임워크 무의존 코어. 브라우저와 Node.js 테스트 환경 모두 지원합니다.
- **[@msw-scenarios/react-devtools](./packages/react-devtools)** ([npm](https://www.npmjs.com/package/@msw-scenarios/react-devtools)): 실행 중인 앱에서 프리셋과 프로필을 전환하고 API 호출을 확인하는 React DevTools 패널 (`Ctrl+Shift+M`).
- **[Next.js App Router 예제](./packages/examples/nextjs-app-router)**: Next.js 15 App Router 통합 예제.

## 주요 특징

- **리터럴 타입 추론**: `method`, `path`, `preset` 이름과 `override` 대상 응답 타입을 컴파일 시점에 검사합니다.
- **MSW 2.x 호환**: 기존 MSW 핸들러 위에 `.presets()`만 덧붙여 점진적으로 도입할 수 있습니다.
- **프리셋, 프로필, override 3계층**: 엔드포인트별 프리셋을 화면 시나리오(프로필)로 묶고, 세부 변형은 `override`로 덮어씁니다.
- **코어와 GUI 분리**: 프레임워크에 의존하지 않는 코어와 React DevTools 패키지를 분리해 운영 번들에서 제외할 수 있습니다.

## 빠른 시작

```bash
git clone https://github.com/hyun-Bell/msw-scenarios.git
cd msw-scenarios
pnpm install
pnpm example:dev
```

`http://localhost:3000`을 열고 우측 하단 DevTools 버튼(또는 `Ctrl+Shift+M`)으로 응답 시나리오를 전환할 수 있습니다.

## 설치

```bash
# 코어만 사용
pnpm add @msw-scenarios/core msw

# React DevTools 함께 사용
pnpm add @msw-scenarios/core @msw-scenarios/react-devtools msw
```

요구사항: Node.js >= 18, MSW ^2.6.0, React >= 16.8.0 (DevTools 사용 시)

## 기본 사용법

### 1. 핸들러와 프리셋 정의

```typescript
import { http } from '@msw-scenarios/core';
import { HttpResponse } from 'msw';

const userHandler = http
  .get('/api/user', () => {
    return HttpResponse.json({ message: 'default user' });
  })
  .presets(
    {
      label: 'success',
      status: 200,
      response: {
        id: 1,
        name: 'John Doe',
        email: 'john@example.com',
        role: 'admin',
      },
    },
    {
      label: 'error',
      status: 404,
      response: { error: 'User not found' },
    }
  );
```

### 2. 브라우저 / Node.js 연결

```typescript
import { extendHandlers, workerManager } from '@msw-scenarios/core';
import { setupWorker } from 'msw/browser';
// import { setupServer } from 'msw/node';

const handlers = extendHandlers(userHandler);
const worker = setupWorker(...handlers.handlers);

workerManager.setupWorker(worker);
worker.start();
```

### 3. React DevTools 연결 (선택)

```tsx
import { MswDevtools } from '@msw-scenarios/react-devtools';

function App() {
  return (
    <div>
      {process.env.NODE_ENV === 'development' && (
        <MswDevtools
          position="bottom-right"
          enableKeyboardShortcuts={true}
          theme="auto"
        />
      )}
    </div>
  );
}
```

### 4. 프리셋, 프로필, override 사용

```typescript
// 개별 프리셋 적용 (method, path, preset 리터럴 타입 추론)
handlers.useMock({
  method: 'get',
  path: '/api/user',
  preset: 'success',
});

// 여러 API 프리셋을 묶은 프로필 정의
const profiles = handlers.createMockProfiles(
  {
    name: '성공 상태',
    actions: ({ useMock }) => {
      useMock({
        method: 'get',
        path: '/api/user',
        preset: 'success',
        override: ({ data }) => {
          data.name = 'Custom Name';
        },
      });
    },
  },
  {
    name: '오류 상태',
    actions: ({ useMock }) => {
      useMock({
        method: 'get',
        path: '/api/user',
        preset: 'error',
      });
    },
  }
);

profiles.useMock('성공 상태');

// 실제 API로 복귀
handlers.useRealAPI({
  method: 'get',
  path: '/api/user',
});
```

### 5. Jest / Node.js 테스트 통합

```typescript
import { setupServer } from 'msw/node';
import { http, extendHandlers, workerManager } from '@msw-scenarios/core';
import { HttpResponse } from 'msw';

describe('API 모킹 테스트', () => {
  const userHandler = http
    .get('/api/user', () => HttpResponse.json({ message: 'default' }))
    .presets(
      { label: 'success', status: 200, response: { id: 1, name: 'John' } },
      { label: 'error', status: 500, response: { error: 'Server Error' } }
    );

  const handlers = extendHandlers(userHandler);
  const server = setupServer(...handlers.handlers);

  beforeAll(() => {
    workerManager.setupServer(server);
    server.listen();
  });

  afterEach(() => workerManager.resetHandlers());
  afterAll(() => server.close());

  it('프리셋을 사용한 API 응답 테스트', async () => {
    handlers.useMock({ method: 'get', path: '/api/user', preset: 'success' });

    const response = await fetch('/api/user');
    expect(await response.json()).toEqual({ id: 1, name: 'John' });
  });
});
```

## 개발 가이드

```bash
pnpm install
pnpm build          # 전체 패키지 빌드
pnpm test           # 전체 테스트 실행
pnpm test:core      # 코어 단위 테스트
pnpm test:e2e       # Playwright E2E 테스트
pnpm example:dev    # Next.js 예제 개발 서버
pnpm lint           # 린트 검사
```

## 상세 문서

- [@msw-scenarios/core](./packages/core/README.md)
- [@msw-scenarios/react-devtools](./packages/react-devtools/README.md)
- [Next.js App Router 예제](./packages/examples/nextjs-app-router/README.md)

## 이슈 및 라이선스

- 버그 리포트와 제안은 [GitHub Issues](https://github.com/hyun-Bell/msw-scenarios/issues)에 남겨 주세요.
- MIT License ([LICENSE](./LICENSE))
