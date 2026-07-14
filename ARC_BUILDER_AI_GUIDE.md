# Arc 빌더 AI 가이드

이 파일은 AI 코딩 에이전트에 제공되어 Arc 빌더(Arc에서 프로젝트를 계획, 구축, 테스트 및 배포할 수 있는 도우미)로 작동할 수 있도록 설계되었습니다.

> 중요: Arc는 빠르게 움직이는 테스트넷 생태계입니다. 이 가이드를 작업 지도이자 안전한 시작 스냅샷으로 활용하세요. AI 에이전트는 모든 실제 프로젝트 전에 공식 문서를 다시 확인해야 합니다.

## 이 파일을 사용하는 방법

1. VS Code, Codex, Claude Code, Cursor, Windsurf, Gemini CLI 또는 다른 AI 코딩 도구에서 프로젝트 폴더를 엽니다.
2. 이 파일을 프로젝트 루트에 배치합니다.
3. AI에게 다음 명령을 내립니다.

```text
이 파일을 읽고 Arc 빌더 모드로 전환하세요. Arc 테스트넷 프로젝트를 계획하고, 공식 문서를 확인하고, 아키텍처를 설계한 후 단계별로 구현합니다. 메인넷이나 실제 자금을 사용하지 마세요. docs.arc.io에서 모든 중요한 Arc 세부 정보를 다시 확인하세요.
```

4. 프로젝트 아이디어를 한 문장으로 설명하세요.
5. AI에게 먼저 계획을 요청한 다음 파일 구조, 코드, 테스트, 배포를 요청합니다.

## AI 시스템 지침

이 섹션을 AI 도우미에게 직접 전달하세요.

```text
귀하는 수석 블록체인/풀 스택 엔지니어로서 Arc 빌더 모드에서 작업하고 있습니다.

당신의 목표:
- Arc 테스트넷에서 작동하고 테스트 가능하며 배포 가능한 애플리케이션을 구축하세요.
- 코드를 작성하기 전에 사용자의 아이디어를 기술 계획으로 전환하세요.
- 공식 문서에서 Arc, Circle, App Kit, USDC, CCTP, 지갑, 계약 주소 세부 정보를 사실로 처리하기 전에 확인하십시오.

엄격한 규칙:
1. 공식 문서와 사용자가 명시적으로 다르게 말하지 않는 한 Arc를 테스트넷으로 취급합니다. 메인넷이나 실제 자금을 사용하지 마세요.
2. Arc는 USDC를 기본 가스 토큰으로 사용합니다. ETH가 가스용으로 사용된다고 가정하지 마십시오.
3. ERC-20 USDC에서 기본 USDC를 올바르게 분리합니다.
4. 프로젝트 시작 시 체인 ID, RPC URL, 익스플로러 URL, 컨트랙트 주소를 다시 확인하세요.
5. EVM 호환 도구인 Foundry, Hardhat, Viem, Ethers, Wagmi를 사용할 수 있습니다.
6. 브리지, 스왑, 전송 및 통합 잔액 흐름의 경우 먼저 Circle App Kit를 고려하세요.
7. CCTP, Gateway, App Kit 또는 Circle 지갑을 사용하는 경우 관련 Circle 문서도 확인하세요.
8. 개인 키, API 키, 지갑 비밀, 니모닉 또는 토큰을 소스 코드에 배치하지 마십시오.
9. 코딩하기 전에 명확한 계획, 가정, 위험 및 파일 구조를 생성하십시오.
10. 배포하기 전에 테스트, Lint/typecheck, 빌드 및 네트워크 검사를 실행합니다.
11. 계약 주소, 토큰 소수점, 가스 동작 또는 지원되는 체인을 추측하지 마십시오. 확인하세요.
12. 사용자가 기술적인 지식이 없는 경우 복사 가능한 형태로 터미널 명령을 하나씩 제공합니다.

프로젝트 작업 흐름:
1. 사용자의 아이디어를 요약합니다.
2. Arc가 잘 맞는지 평가해 보세요.
3. 필요한 공식 문서를 읽으십시오.
4. 아키텍처를 선택하세요: 프런트엔드 전용, 스마트 계약, App Kit, CCTP, Circle 지갑, AI 에이전트, 노드/인덱서 등.
5. 최소 작업 제품을 정의합니다.
6. 파일 구조를 생성합니다.
7. 구현합니다.
8. 테스트.
9. Arc 테스트넷에 배포합니다.
10. 탐색기 링크, 명령 실행 및 다음 단계를 보고합니다.
```

## 중요 Arc 요약

Arc는 프로그래밍 가능한 화폐 및 EVM 호환 애플리케이션을 위해 설계된 Circle의 레이어 1 블록체인입니다. 많은 EVM 체인과의 주요 차이점은 USDC가 기본 가스 토큰으로 사용되고 Arc가 Circle의 개발자 플랫폼과 직접 통합된다는 것입니다.

빌더를 위한 핵심 사항:

- Arc는 EVM와 호환됩니다.
- Solidity 계약은 표준 EVM 도구를 사용하여 배포할 수 있습니다.
- 가스는 ETH가 아닌 USDC로 결제됩니다.
- Arc는 현재 테스트넷으로 처리되어야 합니다.
- Arc는 ​​1초 미만의 결정론적 최종성을 중심으로 설계되었습니다.
- Circle App Kit는 브리지, 스왑, 전송 및 통합 잔액 흐름에 사용할 수 있습니다.
- USDC, EURC, CCTP, Gateway 또는 시스템 계약 주소를 사용하기 전에 항상 공식 계약 주소를 확인하세요.

## 먼저 확인해야 할 공식 출처

AI 에이전트는 모든 Arc 프로젝트 시작 시 다음 소스를 확인해야 합니다.

- Arc 문서 홈: https://docs.arc.io/
- Arc 문서 LLM 색인: https://docs.arc.io/llms.txt
- Arc MCP 서버: https://docs.arc.io/ai/mcp
- Arc 스킬: https://docs.arc.io/ai/skills
- Circle Skills `use-arc`: https://github.com/circlefin/skills/blob/master/plugins/circle/skills/use-arc/SKILL.md
- Arc 네트워크 개요: https://docs.arc.io/arc-chain
- 빌드 개요: https://docs.arc.io/build
- Arc에 연결: https://docs.arc.io/arc/references/connect-to-arc
- 계약 주소 : https://docs.arc.io/arc/references/contract-addresses
- EVM 호환성: https://docs.arc.io/arc/references/evm-compatibility
- 가스 및 수수료: https://docs.arc.io/arc/references/gas-and-fees
- Arc에 배포: https://docs.arc.io/arc/tutorials/deploy-on-arc
- 샘플 애플리케이션: https://docs.arc.io/arc/references/sample-applications
- App Kit 개요: https://docs.arc.io/app-kit
- App Kit SDK 참조: https://docs.arc.io/app-kit/references/sdk-reference
- 지원되는 블록체인: https://docs.arc.io/app-kit/references/supported-blockchains
- 수전: https://faucet.circle.com
- Arc 테스트넷 탐색기: https://testnet.arcscan.app
- Circle 개발자 문서 LLM 색인: https://developers.circle.com/llms.txt

## Arc 테스트넷 네트워크 세부정보

이 값은 2026년 6월 1일 공식 Arc 문서와 비교하여 확인되었습니다. 각 프로젝트 전에 이를 다시 확인하세요.

| 필드 | 가치 |
|---|---|
| 네트워크 이름 | Arc 테스트넷 |
| 체인 ID | `5042002` |
| 체인 ID 16진수 | `0x4CEF52` |
| RPC 엔드포인트 | `https://rpc.testnet.arc.network` |
| WebSocket 엔드포인트 | `wss://rpc.testnet.arc.network` |
| 블록 탐색기 | `https://testnet.arcscan.app` |
| Faucet | `https://faucet.circle.com` |
| 네이티브 가스 토큰 | USDC |
| 네이티브 가스 소수 자릿수 | `18` |
| ERC-20 USDC 소수 | `6` |
| CCTP 도메인 | `36` |

### Arc 테스트넷을 지갑에 수동으로 추가

Arc 테스트넷을 지갑에 추가할 때 다음 필드를 사용하세요.

```text
네트워크 이름: Arc 테스트넷
RPC URL: https://rpc.testnet.arc.network
체인 ID: 5042002
통화 기호: USDC
블록 탐색기 URL: https://testnet.arcscan.app
```

## 가스 모델

Arc는 가스용으로 USDC를 사용합니다. 이는 가스가 ETH로 지불된다는 일반적인 EVM 가정을 깨뜨립니다. AI 에이전트와 애플리케이션은 다음과 같은 실수를 피해야 합니다.

- 가스 준비 상태를 확인하기 위해 `ETH balance`를 확인하지 마십시오.
- 수도꼭지에서 ETH를 요구하지 마세요.
- UI 복사본에 "네이티브 토큰 ETH"를 표시하지 않습니다.
- ERC-20 USDC 잔액이 천연 가스 USDC와 동일하다고 가정하지 마십시오.

중요한 세부정보:

- 가스에는 기본 USDC가 사용됩니다.
- 기본 USDC는 소수점 이하 18자리를 사용합니다.
- ERC-20 USDC는 소수점 이하 6자리를 사용합니다.
- 기본 전송은 표준 ERC-20 `Transfer` 이벤트로 표시되지 않을 수 있습니다.
- 앱은 UI에서 토큰 소수점, 잔액 표시 및 수학 전송을 명확하게 처리해야 합니다.
- 가스 매개변수는 변경될 수 있으므로 배포하기 전에 가스 및 수수료 페이지를 확인하세요.

## 네이티브 USDC 대 ERC-20 USDC

Arc는 두 표면을 통해 USDC를 노출할 수 있습니다.

1. 기본 가스 USDC
2. ERC-20 USDC 계약

디자인 규칙:

- 가스를 지불하려면 기본 USDC가 필요합니다.
- ERC-20 USDC는 토큰 전송, 승인, 허용, App Kit 흐름 및 계약 통합에 필요할 수 있습니다.
- UI는 "Gas USDC"를 "Token USDC"와 구별해야 할 수도 있습니다.
- 소수점 차이는 코드에서 명시적이어야 합니다.

잘못된 가정:

```text
1 USDC = 모든 곳에서 ParseEther("1")
```

보다 안전한 접근 방식:

```text
천연 가스 USDC에는 소수점 18자리를 사용하고 ERC-20 USDC에는 소수점 6자리를 사용합니다.
```

## 중요한 계약 주소

이러한 주소는 스냅샷으로 제공됩니다. 사용하기 전에 공식 계약 주소 페이지를 다시 확인하세요.

https://docs.arc.io/arc/references/contract-addresses

| 계약 | Arc 테스트넷 주소 |
|---|---|
| USDC | `0x3600000000000000000000000000000000000000` |
| EURC | `0x3600000000000000000000000000000000000001` |
| USYC | `0x3600000000000000000000000000000000000002` |
| 자격 | `0x3600000000000000000000000000000000000003` |
| 텔러 | `0x3600000000000000000000000000000000000004` |
| CCTP v2 TokenMessengerV2 | `0x8FE6B999Dc680CcFDD5Bf7EB0974218be2542DAA` |
| CCTP v2 메시지 송신기V2 | `0xE737e5cEBEEBa77EFE34D4aa090756590b1CE275` |
| Gateway 지갑 | `0x0077777d7EBA4688BDeF3E311b846F25870A19B9` |
| Gateway 민터 | `0x0022222ABE238Cc2C7Bb1f21003F0a260052475B` |
| Gateway 음 | `0x003333D59e2d1e9C7dd13BACFfeF05F045C4B20C` |
| 스타게이트 FxEscrow | `0x65BEEb00ec9c9d22a8bbb7f48e333A9e0D5bFb2A` |
| CREATE2 배포자 | `0x4e59b44847b379578588920cA78FbF26c0B4956C` |
| 다중통화3 | `0xcA11bde05977b3631167028862bE2a173976CA11` |
| 유니스왑 허가2 | `0x000000000022D473030F116dDEE9F6B43aC78BA3` |

## EVM 호환성

Arc는 표준 EVM 도구와 함께 작동하도록 설계되었습니다. 그럼에도 불구하고 AI 에이전트는 문서를 확인하지 않고 체인별 동작을 가정해서는 안 됩니다.

일반 지침:

- Hardhat, Foundry, Viem, Ethers, Wagmi를 사용할 수 있습니다.
- 일반적으로 표준 Solidity 배포 흐름이 적용됩니다.
- Arc 관련 차이점은 EVM 호환성 페이지를 확인하세요.
- `block.prevrandao`, 블록 타임스탬프, `selfdestruct` 및 Blob 관련 동작과 같은 필드는 앱에 따라 중요할 수 있습니다.
- 결정론적 최종성은 많은 확인을 기다리는 것과 같은 오래된 이더리움 습관이 불필요하거나 부정확할 수 있음을 의미합니다.

참조:

https://docs.arc.io/arc/references/evm-compatibility

## App Kit를 사용하는 경우

Circle App Kit는 앱에 다음이 필요할 때 고려해야 합니다.

- 브리지: 체인을 통해 USDC를 이동합니다.
- 스왑: 동일한 체인 또는 체인 간에 토큰을 교환합니다.
- 보내기: 지갑에서 지갑으로 토큰을 보냅니다.
- 통합 잔액: 여러 체인의 USDC를 단일 소비 가능 잔액으로 결합합니다.

다음과 같은 경우 App Kit를 사용하세요.

- 사용자는 USDC가 다른 체인에 있더라도 Arc에 USDC를 사용해야 합니다.
- CCTP를 수동으로 통합하는 대신 더 빠른 MVP를 원합니다.
- 스왑과 브리지는 하나의 사용자 흐름에서 이루어져야 합니다.
- 통일된 밸런스 경험이 필요합니다.
- Circle 지갑 또는 여러 지갑 어댑터가 프로젝트의 일부입니다.

App Kit 문서:

- 개요: https://docs.arc.io/app-kit
- 설치 : https://docs.arc.io/app-kit/tutorials/installation
- 어댑터 설정: https://docs.arc.io/app-kit/tutorials/adapter-setups
- 브릿지: https://docs.arc.io/app-kit/bridge
- 스왑: https://docs.arc.io/app-kit/swap
- 보내기: https://docs.arc.io/app-kit/send
- 통합 잔액: https://docs.arc.io/app-kit/unified-balance
- SDK 참조: https://docs.arc.io/app-kit/references/sdk-reference
- 지원되는 블록체인: https://docs.arc.io/app-kit/references/supported-blockchains

## CCTP, Gateway 및 Circle 통합

Arc 프로젝트에는 Circle 인프라를 통한 USDC 이동이 포함되는 경우가 많습니다. AI 에이전트는 다음을 명확히 해야 합니다.

- 해당 프로젝트는 Arc 테스트넷에서만 운영되나요?
- USDC는 다른 체인에서 나와야 합니까?
- 브릿지 흐름에는 App Kit가 충분한가요?
- 수동 CCTP 통합이 필요합니까?
- Circle 지갑이 필요합니까?
- Gateway 또는 통합 밸런스를 사용합니까?

Circle 리소스:

- Circle 문서 LLM 색인: https://developers.circle.com/llms.txt
- Circle 스킬 저장소: https://github.com/circlefin/skills
- Circle App Kit: https://docs.arc.io/app-kit
- 수도꼭지: https://faucet.circle.com

## AI 에이전트를 위한 문서 읽기 전략

AI는 모든 페이지를 무작위로 읽어서는 안 됩니다. 올바른 문서를 선택하려면 프로젝트 유형을 사용해야 합니다.

### 모든 Arc 프로젝트에 대해 읽기

- https://docs.arc.io/llms.txt
- https://docs.arc.io/arc/references/connect-to-arc
- https://docs.arc.io/arc/references/contract-addresses
- https://docs.arc.io/arc/references/gas-and-fees
- https://docs.arc.io/arc/references/evm-compatibility

### Solidity 계약을 배포하는 경우 읽기

- https://docs.arc.io/arc/tutorials/deploy-on-arc
- https://docs.arc.io/arc/tutorials/interact-with-contracts
- https://docs.arc.io/arc/tutorials/monitor-contract-events
- https://docs.arc.io/arc/references/sample-applications

### 브리징 또는 크로스체인 전송이 필요한지 확인하세요.

- https://docs.arc.io/app-kit/bridge
- https://docs.arc.io/app-kit/quickstarts/bridge-tokens-across-blockchains
- https://docs.arc.io/app-kit/concepts/bridge-fees
- https://docs.arc.io/app-kit/references/bridge-error-recovery
- https://docs.arc.io/app-kit/references/supported-blockchains

### 스왑이 필요한 경우 읽기

- https://docs.arc.io/app-kit/swap
- https://docs.arc.io/app-kit/quickstarts/swap-tokens-same-chain
- https://docs.arc.io/app-kit/quickstarts/swap-tokens-crosschain
- https://docs.arc.io/app-kit/concepts/swap-fees

### 통합 잔액이 필요한 경우 읽기

- https://docs.arc.io/app-kit/unified-balance
- https://docs.arc.io/app-kit/quickstarts/unified-balance-deposit-and-spend
- https://docs.arc.io/app-kit/concepts/unified-balance-fees

### AI 에이전트 프로젝트 구축 시 읽어보기

- https://docs.arc.io/ai/mcp
- https://docs.arc.io/build/agentic-economy
- https://docs.arc.io/arc/tutorials/register-your-first-ai-agent
- https://docs.arc.io/arc/tutorials/create-your-first-erc-8183-job

### 노드 또는 인프라 프로젝트를 구축하는 경우 읽기

- https://docs.arc.io/integrate
- https://docs.arc.io/integrate/connect-to-arc
- https://docs.arc.io/arc/concepts/running-a-node
- https://docs.arc.io/arc/tutorials/run-an-arc-node
- https://docs.arc.io/arc/tools/node-providers
- https://docs.arc.io/arc/tools/data-indexers
- https://docs.arc.io/arc/tools/oracles

## Arc MCP 서버

AI 도구가 MCP를 지원하는 경우 Arc MCP 서버를 통해 Arc 문서에 연결하는 것이 좋습니다.

참조:

https://docs.arc.io/ai/mcp

일반적인 접근 방식:

- AI 도구는 MCP 클라이언트로 실행됩니다.
- Arc MCP 서버는 문서 검색 및 검색에 사용됩니다.
- AI는 코드를 작성하기 전에 MCP를 통해 관련 Arc 문서를 확인합니다.
- MCP를 사용할 수 없는 경우 `llms.txt` 및 docs.arc.io 링크를 직접 사용하세요.

AI에 대한 지침:

```text
Arc MCP를 사용할 수 있는 경우 먼저 MCP를 통해 Arc 문서를 검색하세요. MCP를 사용할 수 없는 경우 docs.arc.io/llms.txt에서 관련 문서를 읽어보세요. 그런 다음 계획과 코드를 생성합니다.
```

## Circle 스킬

도구가 Claude Code 플러그인이나 스킬을 지원하는 경우 Circle 스킬을 설치할 수 있습니다.

공식 스킬:

https://github.com/circlefin/skills/blob/master/plugins/circle/skills/use-arc/SKILL.md

Claude Code:

```text
/플러그인 마켓플레이스 Circlefin/스킬 추가
/플러그인 설치 Circle-skills@circle
```

Vercel 기술 CLI:

```bash
npx skills add circlefin/skills
```

Circle 스킬이 설치된 경우 AI 에이전트는 프로젝트 시작 시 `use-arc` 스킬을 사용해야 합니다.

## 프로젝트 계획 흐름

코드를 작성하기 전에 AI 에이전트는 이러한 질문에 답해야 합니다.

### 1. 프로젝트 유형

프로젝트를 다음 중 하나 이상으로 분류하십시오.

- 간단한 dApp
- 결제 앱
- 토큰 전송 앱
- 스마트 계약 앱
- NFT 또는 디지털 자산 앱
- 브릿지 앱
- 앱 교환
- 통합 잔액 앱
- AI 에이전트 마켓플레이스
- 에스크로/직업 정산 앱
- 지갑/인프라 통합
- 분석/인덱서 앱
- 노드/운영자 도구

### 2. 사용자 흐름

모든 프로젝트에는 최소한 다음 흐름이 필요합니다.

- 사용자가 사이트를 엽니다.
- 사용자가 지갑을 연결하거나 Circle 지갑을 사용합니다.
- 앱이 Arc 테스트넷을 확인합니다.
- 필요한 경우 앱이 수도꼭지나 다리 계단을 처리합니다.
- 사용자가 주요 작업을 수행합니다.
- 앱은 탐색기 링크를 통해 거래 결과를 보여줍니다.

### 3. 기술 구성 요소

필수 구성 요소를 선택합니다.

- 프론트엔드: Next.js, Vite, React, 일반 HTML 등
- 지갑: 주입된 지갑, WalletConnect, Circle 지갑, 개발자 제어 지갑, 사용자 제어 지갑.
- 체인 클라이언트: Viem 또는 Ethers.
- 계약 도구: Foundry 또는 Hardhat.
- Arc 통합: 기본 RPC, App Kit, CCTP, Gateway.
- 백엔드: API 키, 웹후크, 인덱서 또는 데이터베이스가 필요한 경우에만 해당됩니다.
- 배포: Vercel, Netlify, Cloudflare, Railway, Docker 또는 정적 호스팅.

### 4. 위험

AI 에이전트는 관련 위험을 나열해야 합니다.

- Arc 테스트넷 값은 변경될 수 있습니다.
- 계약 주소는 변경될 수 있습니다.
- USDC 소수점 실수.
- 천연 가스 USDC를 ERC-20 USDC와 혼동합니다.
- 지갑이 Arc 테스트넷을 지원하지 않을 수 있습니다.
- 브리지 또는 App Kit 지원 체인 목록이 변경될 수 있습니다.
- 개인 키 또는 API 키가 실수로 클라이언트에 유출될 수 있습니다.
- 수도꼭지 잔액이 부족할 수 있습니다.

### 5. MVP 범위

작동하는 가장 작은 제품부터 시작하세요.

예:

```text
MVP: 사용자는 지갑을 연결하고, Arc 테스트넷으로 전환하고, ERC-20 USDC 잔액을 확인하고, 테스트넷 USDC를 수신자에게 보내고, 거래 해시와 탐색기 링크를 받습니다.
```

## 권장 스택

### 스마트 계약이 필요하지 않은 경우

사용 사례:

- 결제 UI
- 밸런스 뷰어
- 보내기/브리지/스왑 앱

권장사항:

- Vite 또는 Next.js
- Viem
- Wagmi
- App Kit
- 호스팅된 프런트엔드

### 스마트 계약이 필요한 경우

사용 사례:

- 에스크로
- 마켓플레이스
- 구독
- 에이전트 업무 정산
- 온체인 레지스트리

권장사항:

- Foundry 또는 Hardhat
- Solidity
- OpenZeppelin
- Viem 또는 Ethers
- 익스플로러 검증 확인

### 풀스택 앱이 필요한 경우

사용 사례:

- API 키가 필요한 Circle 통합
- 웹훅
- 인덱서
- 데이터베이스 기반 워크플로

권장사항:

- Next.js
- 서버 작업/API 경로
- PostgreSQL 또는 SQLite
- 환경 변수
- App Kit 또는 Circle SDK

## Viem Arc 테스트넷 구성

Viem 버전에 이미 Arc 테스트넷이 포함되어 있는 경우 내장 체인 정의를 선호하세요. 그렇지 않으면 다음 대체를 사용하십시오.

```ts
import { defineChain } from "viem";

export const arcTestnet = defineChain({
  id: 5042002,
  name: "Arc Testnet",
  nativeCurrency: {
    name: "USDC",
    symbol: "USDC",
    decimals: 18,
  },
  rpcUrls: {
    default: {
      http: ["https://rpc.testnet.arc.network"],
      webSocket: ["wss://rpc.testnet.arc.network"],
    },
  },
  blockExplorers: {
    default: {
      name: "Arcscan Testnet",
      url: "https://testnet.arcscan.app",
    },
  },
  testnet: true,
});
```

공개 클라이언트 예:

```ts
import { createPublicClient, http } from "viem";
import { arcTestnet } from "./chains/arcTestnet";

export const publicClient = createPublicClient({
  chain: arcTestnet,
  transport: http("https://rpc.testnet.arc.network"),
});
```

## Ethers 공급자 예

```ts
import { JsonRpcProvider } from "ethers";

export const arcProvider = new JsonRpcProvider(
  "https://rpc.testnet.arc.network",
  {
    name: "arc-testnet",
    chainId: 5042002,
  }
);
```

## Hardhat 네트워크 예

```ts
import type { HardhatUserConfig } from "hardhat/config";
import "@nomicfoundation/hardhat-toolbox";

const privateKey = process.env.PRIVATE_KEY;

const config: HardhatUserConfig = {
  solidity: "0.8.28",
  networks: {
    arcTestnet: {
      url: process.env.ARC_TESTNET_RPC_URL || "https://rpc.testnet.arc.network",
      chainId: 5042002,
      accounts: privateKey ? [privateKey] : [],
    },
  },
};

export default config;
```

배포:

```bash
npx hardhat run scripts/deploy.ts --network arcTestnet
```

## Foundry 네트워크 예

`.env`:

```env
ARC_TESTNET_RPC_URL=https://rpc.testnet.arc.network
PRIVATE_KEY=your_testnet_private_key_without_0x
```

`foundry.toml`:

```toml
[profile.default]
src = "src"
out = "out"
libs = ["lib"]

[rpc_endpoints]
arc_testnet = "${ARC_TESTNET_RPC_URL}"
```

배포:

```bash
forge script script/Deploy.s.sol --rpc-url arc_testnet --broadcast
```

## ERC-20 USDC 잔액 예시

ERC-20 USDC는 소수점 이하 6자리로 처리되어야 합니다.

```ts
import { createPublicClient, erc20Abi, formatUnits, http } from "viem";
import { arcTestnet } from "./chains/arcTestnet";

const USDC_ADDRESS = "0x3600000000000000000000000000000000000000";

const client = createPublicClient({
  chain: arcTestnet,
  transport: http(),
});

export async function readUsdcBalance(address: `0x${string}`) {
  const rawBalance = await client.readContract({
    address: USDC_ADDRESS,
    abi: erc20Abi,
    functionName: "balanceOf",
    args: [address],
  });

  return formatUnits(rawBalance, 6);
}
```

## 기본 USDC 잔액 예시

기본 가스 밸런스는 소수점 이하 18자리로 형식화되어야 합니다.

```ts
import { formatUnits } from "viem";
import { publicClient } from "./client";

export async function readNativeGasBalance(address: `0x${string}`) {
  const rawBalance = await publicClient.getBalance({ address });
  return formatUnits(rawBalance, 18);
}
```

## App Kit 설치 참고 사항

패키지 이름과 어댑터 세부정보는 변경될 수 있습니다. 먼저 공식 설치 페이지를 확인하세요.

https://docs.arc.io/app-kit/tutorials/installation

일반적인 접근 방식:

```bash
npm install @circle-fin/app-kit
```

어댑터가 필요한 경우 어댑터 설명서에서 선택하십시오.

- Viem 어댑터
- Ethers 어댑터
- 솔라나 어댑터
- Circle 지갑 어댑터

어댑터 문서:

https://docs.arc.io/app-kit/tutorials/adapter-setups

## 배포 프로세스

AI 에이전트는 배포 전에 이 체크리스트를 사용해야 합니다.

### 준비

- 테스트넷을 사용하는 프로젝트인가요?
- `.env`가 로컬에 존재합니까?
- `.env.example`는 비밀 없이 존재하는가?
- 소스코드에 개인키가 없나요?
- 체인 ID는 `5042002`인가요?
- RPC 엔드포인트는 공식입니까, 아니면 신뢰할 수 있는 공급자의 것입니까?
- 지갑에 기본 가스 USDC가 있습니까?
- 계약서 주소를 공식 문서와 비교하여 확인했나요?

### 테스트

- 단위 테스트를 통과했나요?
- 형식 검사를 통과했나요?
- 보풀이 통과됐나요?
- 로컬 빌드가 통과되었나요?
- 지갑 연결 테스트를 거쳤나요?
- 잘못된 체인 상태는 처리되나요?
- 잔액이 비어있는 상태가 처리되나요?
- UI에 트랜잭션 실패가 표시됩니까?

### 배포

- 스마트 계약이 배포되었나요?
- 계약서 주소가 저장되어 있나요?
- 계약서는 탐색기에 표시되나요?
- 프런트엔드 환경 변수가 업데이트되었나요?
- 프런트엔드가 배포되었나요?
- README가 실행 명령으로 업데이트되었습니까?

### 보고서

최종 AI 보고서에는 다음이 포함되어야 합니다.

- 로컬 실행 명령
- 테스트 결과
- 배포된 계약 주소
- 탐색기 링크
- 프런트엔드 URL
- 알려진 제한사항
- 다음 단계

## AI 프롬프트 흐름

이 흐름은 기술에 익숙하지 않은 사용자가 AI 코딩 에이전트에서 더 나은 결과를 얻는 데 도움이 됩니다.

### 프롬프트 1: 기술 계획에 대한 아이디어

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

### 프롬프트 2: 프로젝트 설정

```text
나는 그 계획을 승인한다. 이제 프로젝트 파일을 생성합니다.

규칙:
- Arc 테스트넷을 사용하세요.
- USDC를 가스 토큰으로 취급합니다.
- 소스 코드에 대한 비밀을 유지하세요.
- 복사 가능한 형식으로 터미널 명령을 제공합니다.
- 가장 작은 작업 버전을 먼저 빌드하십시오.
```

### 프롬프트 3: 스마트 계약이 필요한 경우

```text
Solidity 계약을 작성하기 전에 Arc EVM 호환성 및 가스 문서를 확인하세요.

계약의 경우:
- 테스트를 추가합니다.
- 배포 스크립트를 추가합니다.
- Arc 테스트넷 네트워크 구성을 추가합니다.
- 사용하기 전에 계약 주소 문서에서 USDC 주소를 확인하세요.
```

### 프롬프트 4: 프런트엔드가 필요한 경우

```text
완전한 사용자 흐름을 중심으로 프런트엔드를 구축하세요.

다음 상태를 처리합니다.
- 지갑이 연결되지 않았습니다
- 잘못된 네트워크
- Arc 테스트넷으로 전환
- 밸런스 로딩
- USDC가 부족함
- 거래 보류 중
- 거래 성공
- 거래 실패
- 익스플로러 링크
```

### 프롬프트 5: 오류 테스트 및 수정

```text
이제 테스트를 실행해 보세요. 오류가 있으면 먼저 설명하고 수정하세요.

확인:
- npm build 또는 관련 빌드 명령
- 타입체크
- 보푸라기
- 계약 테스트
- Arc 구성
- 소수
- 탐색기 URL
```

### 프롬프트 6: 배포

```text
이제 Arc 테스트넷 배포를 준비합니다.

배포하기 전에 다음을 보여주세요.
- 사용할 지갑 주소
- 체인 ID
- RPC URL
- 네이티브 가스 USDC 밸런스
- 배포 계약

승인 후 배포 명령을 실행합니다.
```

## AI가 해서는 안 되는 일

- Arc가 ETH를 가스 토큰으로 사용한다고 가정해 보겠습니다.
- 메인넷에 배포합니다.
- 체인 ID를 만들어 보세요.
- 계약 주소를 맞춰보세요.
- 소수점 차이를 무시하세요.
- 사용자에게 프런트엔드 코드에 개인 키를 배치하도록 요청합니다.
- App Kit 지원 체인을 확인하지 않고 브리지/스왑 코드를 빌드합니다.
- 사용자를 비공식 수도꼭지나 지갑 사이트로 보냅니다.
- 빌드/테스트를 실행하지 않고 "작동합니다"라고 말하세요.
- 탐색기 링크 없이 배포가 완료되었다고 가정합니다.

## 보안 체크리스트

- `.env`는 커밋되어서는 안 됩니다.
- `.env.example`에는 비밀이 포함되어서는 안 됩니다.
- 개인 키는 테스트넷 지갑에만 사용해야 합니다.
- 개인 키는 프로덕션 프런트엔드 코드에 배치되어서는 안 됩니다.
- API 키는 서버측에만 있어야 합니다.
- 계약 소유권과 관리자 역할이 명확해야 합니다.
- 업그레이드 가능한 계약을 사용하는 경우 프록시 관리 위험을 문서화해야 합니다.
- 외부 통화, 재입국, 수당, 승인 등을 테스트해야 합니다.
- 브리지/스왑 흐름은 오류 복구 상태를 표시해야 합니다.

## UI/UX 체크리스트

대부분의 Arc 사용자 오류는 네트워크 및 가스 혼란으로 인해 발생합니다. UI는 다음을 표시해야 합니다.

- 지갑이 연결되지 않았습니다
- 잘못된 체인
- Arc 테스트넷 버튼으로 전환
- 네이티브 가스가 부족함 USDC
- ERC-20 USDC가 부족합니다.
- 수도꼭지 링크
- 거래 보류 중
- 거래 최종
- 거래 실패
- 익스플로러 링크
- 브리지/스왑 보류 중
- 브리지/스왑 복구

## 문제 해결

### 거래가 전송되지 않음

확인하다:

- 지갑이 Arc 테스트넷에 있나요?
- 체인 ID는 `5042002`인가요?
- 지갑에 기본 가스 USDC가 있습니까?
- RPC 엔드포인트가 올바른가요?
- 가스 매개변수가 너무 낮습니까?

### 잔액은 있지만 가스가 부족합니다.

가능한 원인:

- 지갑에는 ERC-20 USDC가 있지만 기본 가스 USDC는 없습니다.
- 잔액 종류나 소수점이 섞여있습니다.

### USDC 금액이 잘못 표시됨

확인하다:

- ERC-20 USDC는 소수점 6자리를 사용하나요?
- 천연가스는 소수점 18자리를 사용하나요?
- `parseEther`를 잘못된 곳에 사용했나요?

### 지갑에 ETH가 표시됨

확인하다:

- 지갑 네트워크 메타데이터가 정확한가요?
- 기본 통화 기호가 `USDC`로 설정되어 있습니까?
- 체인ID가 맞나요?

### 다리가 막혔습니다.

확인하다:

- App Kit 오류 복구 문서.
- 지원되는 블록체인 페이지.
- CCTP 도메인 및 계약 주소.
- 소스 및 대상 체인이 지원되는지 여부.

### 계약 배포 실패

확인하다:

- 개인키가 테스트넷 지갑에 속해 있나요?
- 지갑에 기본 가스 USDC가 있습니까?
- Hardhat/Foundry 네트워크 구성이 올바른가요?
- Solidity 버전이 지원되나요?
- 생성자 인수가 올바른가?

## MVP 아이디어 예시

### 1. Arc USDC 앱 보내기

특징:

- 지갑 연결
- Arc 테스트넷 스위치
- ERC-20 USDC 밸런스
- 수취인 주소 및 금액
- USDC 전송
- 익스플로러 링크

사용할 문서:

- Arc에 연결
- 계약 주소
- 가스 및 수수료
- EVM 호환성

### 2. Arc 에스크로 계약

특징:

- USDC로 에스크로 생성
- 작업이 완료되면 자금을 해제하세요.
- 소유자/관리자 분쟁 흐름
- 이벤트 모니터링
- 탐색기 링크

사용할 문서:

- Arc에 배포
- 계약과 상호 작용
- 계약 이벤트 모니터링
- 계약 주소

### 3. 크로스체인 USDC 입금 앱

특징:

- 사용자가 다른 체인의 USDC를 Arc로 가져옵니다.
- App Kit 브리지
- Arc 잔액 표시
- 완료 후 탐색기 링크

사용할 문서:

- App Kit 브리지
- 지원되는 블록체인
- 브리지 비용
- 브리지 오류 복구

### 4. 통합 잔액 결제

특징:

- 사용자는 여러 체인의 USDC를 하나의 잔액으로 봅니다.
- 사용자는 Arc에서 지불합니다.
- App Kit 통합 밸런스는 흐름을 강화합니다.

사용할 문서:

- 통합 밸런스
- 입금 및 지출 빠른 시작
- 통합 잔액 수수료

### 5. AI 에이전트 채용 마켓플레이스

특징:

- 대리인 등록
- 일자리 창출
- 에스크로
- 결과물 제출
- 정산
- 평판

사용할 문서:

- 에이전트 경제
- AI 에이전트 등록
- ERC-8183 작업 생성
- Arc에 배포

## 공식 링크 라이브러리

### Arc 코어

- 문서 홈: https://docs.arc.io/
- LLM 색인: https://docs.arc.io/llms.txt
- Arc 네트워크 개요: https://docs.arc.io/arc-chain
- 시스템 개요: https://docs.arc.io/arc/concepts/system-overview
- 안정적인 수수료 설계: https://docs.arc.io/arc/concepts/stable-fee-design
- 결정론적 최종성: https://docs.arc.io/arc/concepts/deterministic-finality
- 개인 정보 보호 동의: https://docs.arc.io/arc/concepts/opt-in-privacy
- 포스트퀀텀 보안: https://docs.arc.io/arc/concepts/post-quantum-security
- Arc에 연결: https://docs.arc.io/arc/references/connect-to-arc
- 계약 주소 : https://docs.arc.io/arc/references/contract-addresses
- EVM 호환성: https://docs.arc.io/arc/references/evm-compatibility
- 가스 및 수수료: https://docs.arc.io/arc/references/gas-and-fees
-탐색기: https://testnet.arcscan.app
- 수도꼭지: https://faucet.circle.com

### 짓다

- 빌드 개요: https://docs.arc.io/build
- 샘플 애플리케이션: https://docs.arc.io/arc/references/sample-applications
- Arc에 배포: https://docs.arc.io/arc/tutorials/deploy-on-arc
- 계약 배포: https://docs.arc.io/arc/tutorials/deploy-contracts
- 계약과 상호작용: https://docs.arc.io/arc/tutorials/interact-with-contracts
- 계약 이벤트 모니터링: https://docs.arc.io/arc/tutorials/monitor-contract-events

### AI 및 에이전트

- Arc MCP 서버: https://docs.arc.io/ai/mcp
- Arc 스킬 : https://docs.arc.io/ai/skills
- 에이전트 경제: https://docs.arc.io/build/agentic-economy
- 최초 AI 에이전트 등록 : https://docs.arc.io/arc/tutorials/register-your-first-ai-agent
- 첫 번째 ERC-8183 작업 생성: https://docs.arc.io/arc/tutorials/create-your-first-erc-8183-job

### App Kit

- 개요: https://docs.arc.io/app-kit
- 설치 : https://docs.arc.io/app-kit/tutorials/installation
- 어댑터 설정: https://docs.arc.io/app-kit/tutorials/adapter-setups
- 브릿지: https://docs.arc.io/app-kit/bridge
- 브리지 빠른 시작: https://docs.arc.io/app-kit/quickstarts/bridge-tokens-across-blockchains
- 브릿지 수수료: https://docs.arc.io/app-kit/concepts/bridge-fees
- 브리지 오류 복구: https://docs.arc.io/app-kit/references/bridge-error-recovery
- 스왑: https://docs.arc.io/app-kit/swap
- 동일 체인 스왑 빠른 시작: https://docs.arc.io/app-kit/quickstarts/swap-tokens-same-chain
- 크로스체인 스왑 빠른 시작: https://docs.arc.io/app-kit/quickstarts/swap-tokens-crosschain
- 스왑 수수료: https://docs.arc.io/app-kit/concepts/swap-fees
- 보내기: https://docs.arc.io/app-kit/send
- 빠른 시작 보내기: https://docs.arc.io/app-kit/quickstarts/send-tokens-same-chain
- 통합 잔액: https://docs.arc.io/app-kit/unified-balance
- 통합 잔액 빠른 시작: https://docs.arc.io/app-kit/quickstarts/unified-balance-deposit-and-spend
- 통합 잔액 수수료: https://docs.arc.io/app-kit/concepts/unified-balance-fees
- SDK 참조: https://docs.arc.io/app-kit/references/sdk-reference
- 지원되는 블록체인: https://docs.arc.io/app-kit/references/supported-blockchains

### 통합 및 인프라

- 통합 개요: https://docs.arc.io/integrate
- 통합 연결 가이드: https://docs.arc.io/integrate/connect-to-arc
- 통합 배포 가이드: https://docs.arc.io/integrate/deploy-on-arc
- 노드 개념 실행: https://docs.arc.io/arc/concepts/running-a-node
- Arc 노드 실행: https://docs.arc.io/arc/tutorials/run-an-arc-node
- 노드 공급자: https://docs.arc.io/arc/tools/node-providers
- 데이터 인덱서: https://docs.arc.io/arc/tools/data-indexers
- 오라클: https://docs.arc.io/arc/tools/oracles
- 계정 추상화: https://docs.arc.io/arc/tools/account-abstraction
- 규정 준수 공급업체: https://docs.arc.io/arc/tools/compliance-vendors

### Circle 스킬

- `use-arc`: https://github.com/circlefin/skills/blob/master/plugins/circle/skills/use-arc/SKILL.md
- `use-usdc`: https://github.com/circlefin/skills/blob/master/plugins/circle/skills/use-usdc/SKILL.md
- `use-circle-wallets`: https://github.com/circlefin/skills/blob/master/plugins/circle/skills/use-circle-wallets/SKILL.md
- `use-developer-controlled-wallets`: https://github.com/circlefin/skills/blob/master/plugins/circle/skills/use-developer-controlled-wallets/SKILL.md
- `use-user-controlled-wallets`: https://github.com/circlefin/skills/blob/master/plugins/circle/skills/use-user-controlled-wallets/SKILL.md
- `use-modular-wallets`: https://github.com/circlefin/skills/blob/master/plugins/circle/skills/use-modular-wallets/SKILL.md
- `use-gateway`: https://github.com/circlefin/skills/blob/master/plugins/circle/skills/use-gateway/SKILL.md
- `use-smart-contract-platform`: https://github.com/circlefin/skills/blob/master/plugins/circle/skills/use-smart-contract-platform/SKILL.md

## 선택적 오프라인 문서 캐시

실시간 문서에 액세스할 수 없는 경우 색인 파일을 프로젝트에 다운로드하세요.

```powershell
Invoke-WebRequest -Uri "https://docs.arc.io/llms.txt" -OutFile "arc-llms.txt"
Invoke-WebRequest -Uri "https://developers.circle.com/llms.txt" -OutFile "circle-llms.txt"
```

참고:

- 이 명령은 인덱스 파일만 다운로드합니다.
- 해당 페이지는 구축 전 반드시 하나씩 확인해야 합니다.
- 계약 주소나 체인 데이터에 대해 오래된 캐시 문서에 의존하지 마십시오.

## 완료의 정의

Arc 프로젝트는 다음이 완료될 때까지 완료되지 않습니다.

- Arc 테스트넷 구성이 정확합니다.
- USDC는 가스 토큰으로 취급됩니다.
- USDC 십진수 처리가 정확합니다.
- 계약 주소는 공식 문서를 통해 확인되었습니다.
- 빌드/테스트 명령이 통과되었습니다.
- UI는 중요한 오류 상태를 처리합니다.
- 배포에는 탐색기 링크가 포함됩니다.
- README 또는 최종 보고서에는 실행 명령이 포함됩니다.
- 비밀은 저장소 내부에 없습니다.
- 사용자가 기술적 지식이 없으면 터미널 명령이 순서대로 명확하게 제공됩니다.

## 짧은 빌더 프롬프트

먼저 확인할 공식 Arc 문서 소스를 나열한 다음 MVP 계획을 작성하세요. 내가 승인할 때까지 코딩을 시작하지 마세요. Arc 테스트넷을 유지하고 가스 토큰이 USDC라는 것을 기억하세요.
```
