# Arc 빌더 가이드

애플리케이션 구축, 테스트, 배포를 위한 실용적인 AI 가이드
**Arc 테스트넷**.

이 저장소에는 [`ARC_BUILDER_AI_GUIDE.md`](./ARC_BUILDER_AI_GUIDE.md)가 포함되어 있습니다.
Codex, Claude Code와 같은 AI 코딩 에이전트를 위한 즉시 사용 가능한 지침 파일,
Cursor, Windsurf, Gemini CLI 및 유사한 도구.

목표는 간단합니다. AI 에이전트가 계획을 세울 수 있는 **Arc Builder**로 작동하도록 돕는 것입니다.
프로젝트, 공식 Arc 및 Circle 문서 확인, 올바른 선택
아키텍처, 코드 작성, 테스트 및 배포를 안전하게 준비합니다.

## Arc 빌더란 무엇입니까?

Arc Builder는 Arc, Circle에서 애플리케이션을 생성하기 위한 워크플로입니다.
프로그래밍 가능한 화폐를 위한 EVM 호환 레이어 1 블록체인입니다.

이 가이드는 다음과 관련된 프로젝트를 위해 설계되었습니다.

- Arc 테스트넷 dApp
- USDC 결제 앱
- 지갑 및 잔액 도구
- 스마트 계약
- 에스크로 및 마켓플레이스 흐름
- 브리지, 스왑 및 통합 잔액 흐름
- Circle App Kit 통합
- CCTP, Gateway 및 Circle 지갑
- AI 에이전트 및 일자리 정착 프로젝트
- 노드, 인덱서 및 인프라 도구

## 중요한 Arc 규칙

Arc는 빠르게 움직이는 테스트넷 생태계입니다. 항상 공식 문서를 다시 확인하세요.
구축하거나 배포하기 전에.

가이드의 핵심 가정:

- Arc는 공식 문서와 사용자가 없는 한 **테스트넷**으로 취급되어야 합니다.
  명시적으로 다르게 말하세요.
- Arc는 EVM와 호환됩니다.
- 가스는 ETH가 아닌 **기본 USDC**로 지불됩니다.
- 기본 가스 USDC는 **소수점 18자리**를 사용합니다.
- ERC-20 USDC는 **소수점 6자리**를 사용합니다.
- 네이티브 USDC와 ERC-20 USDC는 별도로 처리해야 합니다.
- 계약 주소, RPC URL, 체인 ID, 가스 동작을 확인해야 합니다.
  사용하기 전에 공식 문서에서.
- 개인 키, API 키, 니모닉, 지갑 비밀은 절대로 커밋해서는 안 됩니다.

## 현재 Arc 테스트넷 스냅샷

이 값은 가이드에 스냅샷으로 포함되어 있으므로 다시 확인해야 합니다.
사용 전:

| 필드 | 가치 |
| --- | --- |
| 네트워크 | Arc 테스트넷 |
| 체인 ID | `5042002` |
| 체인 ID 16진수 | `0x4CEF52` |
| RPC URL | `https://rpc.testnet.arc.network` |
| WebSocket URL | `wss://rpc.testnet.arc.network` |
| 블록 탐색기 | `https://testnet.arcscan.app` |
| Faucet | `https://faucet.circle.com` |
| 네이티브 가스 토큰 | USDC |
| 네이티브 가스 소수 자릿수 | `18` |
| ERC-20 USDC 십진수 | `6` |
| CCTP 도메인 | `36` |

## 사용방법

1. AI 코딩 도구에서 프로젝트 폴더를 엽니다.
2. 프로젝트 루트에 `ARC_BUILDER_AI_GUIDE.md`를 추가합니다.
3. AI에게 파일을 읽고 Arc 빌더 모드로 전환하도록 요청합니다.
4. 프로젝트 아이디어를 한 문장으로 설명하세요.
5. 코드를 작성하기 전에 계획을 물어보세요.
6. AI가 확인할 아키텍처, 위험, 파일 구조 및 문서를 검토하세요.
7. 가장 작은 작업 버전을 먼저 빌드하십시오.
8. 배포 전에 테스트, Lint, 유형 확인 및 빌드 확인을 실행합니다.

예시 프롬프트:

```text
ARC_BUILDER_AI_GUIDE.md를 읽고 Arc 빌더 모드로 전환합니다.

내 프로젝트 아이디어:
[여기에 아이디어를 적어주세요]

아직 코드를 작성하지 마세요. 먼저 나에게 :
1. 이 아이디어가 Arc에 맞는지,
2. 어떤 Arc/Circle 문서를 확인할지,
3. MVP 범위,
4. 기술 아키텍처,
5. 위험,
6. 파일 구조.
```

## 권장 빌더 흐름

가이드는 AI 에이전트에게 다음 워크플로를 따르도록 지시합니다.

1. 사용자의 아이디어를 요약합니다.
2. Arc가 잘 맞는지 평가해 보세요.
3. 필요한 공식 문서를 읽으십시오.
4. 아키텍처를 선택합니다.
5. MVP를 정의합니다.
6. 파일 구조를 생성합니다.
7. 단계별로 구현하세요.
8. 철저히 테스트하십시오.
9. Arc 테스트넷에 배포합니다.
10. 명령, 테스트 결과, 탐색기 링크, 제한 사항 및 다음 단계를 보고합니다.

## 권장 스택

프런트엔드 전용 앱의 경우:

- Vite 또는 Next.js
- Viem
- Wagmi
- Circle App Kit
- 호스팅된 프런트엔드 배포

스마트 계약 앱의 경우:

- Foundry 또는 Hardhat
- Solidity
- OpenZeppelin
- Viem 또는 Ethers
- 익스플로러 검증 확인

전체 스택 앱의 경우:

- Next.js
- API 경로 또는 서버 작업
- PostgreSQL 또는 SQLite
- 환경 변수
- App Kit 또는 Circle SDK

## 확인해야 할 공식 문서

다음으로 시작하세요:

- https://docs.arc.io/
- https://docs.arc.io/llms.txt
- https://docs.arc.io/arc/references/connect-to-arc
- https://docs.arc.io/arc/references/contract-addresses
- https://docs.arc.io/arc/references/gas-and-fees
- https://docs.arc.io/arc/references/evm-compatibility
- https://docs.arc.io/arc/tutorials/deploy-on-arc
- https://docs.arc.io/app-kit
- https://developers.circle.com/llms.txt

## 보안 체크리스트

배포 전:

- `.env`를 커밋하지 마세요.
- `.env.example`에 비밀이 없도록 유지하세요.
- 테스트넷 지갑만 사용하세요.
- 프런트엔드 코드에 개인 키를 넣지 마세요.
- API 키를 서버측에 보관하세요.
- 계약 소유권 및 관리자 역할을 확인합니다.
- 테스트 허용, 승인, 외부 호출 및 재진입 감지 논리.
- 브리지, 스왑 및 트랜잭션 실패에 대한 복구 상태를 표시합니다.

## 포함된 가이드

여기에서 전체 AI 가이드를 읽어보세요.

- [`ARC_BUILDER_AI_GUIDE.md`](./ARC_BUILDER_AI_GUIDE.md)

## 상태


Arc 및 Circle 툴링은 빠르게 변경될 수 있습니다. 이 저장소를 안전한 저장소로 취급하십시오.
최신 공식 문서를 확인하는 것을 대체할 수는 없습니다.
