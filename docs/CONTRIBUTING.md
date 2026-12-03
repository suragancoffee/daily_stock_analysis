<div align="center">

# 📈 주식 스마트 분석 시스템

[![GitHub stars](https://img.shields.io/github/stars/ZhuLinsen/daily_stock_analysis?style=social)](https://github.com/ZhuLinsen/daily_stock_analysis/stargazers)
[![arXiv](https://img.shields.io/badge/arXiv-2608.26990-b31b1b.svg)](https://arxiv.org/abs/2608.26990)
[![CI](https://github.com/ZhuLinsen/daily_stock_analysis/actions/workflows/ci.yml/badge.svg)](https://github.com/ZhuLinsen/daily_stock_analysis/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-Ready-2088FF?logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/zhulinsen/daily_stock_analysis)

<p align="center">
  <a href="https://trendshift.io/repositories/18527?utm_source=repository-badge&amp;utm_medium=badge&amp;utm_campaign=badge-repository-18527" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/repositories/18527" alt="ZhuLinsen%2Fdaily_stock_analysis | Trendshift" width="250" height="55"/></a>&nbsp;
  <a href="https://www.star-history.com/zhulinsen/daily_stock_analysis">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/badge?repo=ZhuLinsen/daily_stock_analysis&amp;type=rank&amp;theme=dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/badge?repo=ZhuLinsen/daily_stock_analysis&amp;type=rank" />
      <img alt="Star History Rank" src="https://api.star-history.com/badge?repo=ZhuLinsen/daily_stock_analysis&amp;type=rank" height="55" />
    </picture>
  </a>
</p>

> 🤖 AI 대형 언어 모델 기반의 A주/홍콩/미국/일본/한국/대만 관심종목 스마트 분석 시스템. 매일 자동으로 분석하여 「의사결정 대시보드」를 WeCom(企业微信)/Feishu(飞书)/Telegram/Discord/Slack/이메일로 전송합니다.

[**제품 미리보기**](#-제품-미리보기) · [**주요 기능**](#-주요-기능) · [**빠른 시작**](#-빠른-시작) · [**푸시 예시**](#-푸시-예시) · [**문서 센터**](docs/INDEX.md) · [**전체 가이드**](docs/full-guide.md)

简体中文 | [English](docs/README_EN.md) | [繁體中文](docs/README_CHT.md)

</div>

> [!TIP]
> 🔎 **어떤 종목을 골라야 할지 모르겠나요?** 오픈소스 종목 선별 도구 [AlphaSift](https://github.com/ZhuLinsen/alphasift)가 매일 종목을 선별하고 전략을 추적합니다 → [**설치 없이 온라인에서 오늘의 선별 종목 보기**](https://alphasift.zhulinsen.tech/?lang=zh&utm_source=dsa_readme)

<details open>
<summary><strong>💖 스폰서 (Sponsors)</strong></summary>
<table>
  <tr><td align="center"><a href="https://modelflare.dev/sign-up?utm_source=github&amp;utm_campaign=daily_stock_analysis"><img src="./docs/assets/modelflare_banner_zh.png" alt="Modelflare" width="720"></a><br><strong>Modelflare</strong>의 후원에 감사드립니다! 미국 Havenbyte LLC가 운영하며, 풀스펙 모델을 안정적으로(희석 없이) 제공하고, 낮은 비용으로 GPT, Claude, Gemini, Grok 및 40개 이상의 이미지/동영상 모델을 이용할 수 있으며, 중국 본토 정식 비즈니스 협력을 지원합니다. 지정 OpenAI 그룹은 <strong>65% / 75% / 85% 일일 캐시 적중률 보장</strong>을 제공하며, 1회 충전 <strong>US$20로 GPT 0.015x</strong>, <strong>US$50로 Claude 0.03x</strong> 요금이 적용됩니다. <a href="https://modelflare.dev/sign-up?utm_source=github&amp;utm_campaign=daily_stock_analysis">전용 링크로 가입</a></td></tr>
  <tr><td align="center"><a href="https://console.x6pro.io/register?code=zJ2qSdns"><img src="./docs/assets/x6ai_banner.png" alt="x6.ai" width="720" height="187"></a><br>100개 이상 모델을 월 $5로, Claude 81% 할인(1.9折), GPT 91% 할인(0.9折), DeepSeek 42% 할인(5.8折), 첫 충전 20% 즉시 할인. <a href="https://console.x6pro.io/register?code=zJ2qSdns">전용 링크로 가입</a></td></tr>
  <tr><td align="center"><a href="https://serpapi.com/github-daily-stock-analysis" target="_blank"><img src="./docs/assets/serpapi_banner_zh.png" alt="검색 엔진의 실시간 금융 뉴스 데이터를 손쉽게 수집 - SerpApi" width="300" height="141" style="width: 300px; height: 141px; object-fit: contain;"></a></td></tr>
</table>
</details>


## 🖥️ 제품 미리보기

<p align="center">
  <a href="docs/assets/readme_workspace_tour_20260510.gif"><img src="docs/assets/readme_workspace_preview.gif" alt="DSA 웹 워크스페이스 데모" width="640"></a><br>
  <sub>GIF를 클릭하면 전체 데모를 볼 수 있습니다</sub>
</p>

## ✨ 주요 기능

| 기능 | 내용 |
|------|------|
| AI 의사결정 리포트 | 핵심 결론, 점수, 추세, 매수·매도 가격대, 리스크 경보, 촉매 요인, 매매 체크리스트 |
| 다중 시장 데이터 통합 | A주, 홍콩, 미국, 일본, 한국, 대만 및 ETF 지원. 시세, 캔들(K선), 기술 지표, 뉴스, 공시, 펀더멘털 및 리포트 보조 데이터를 지원합니다. 시장별 데이터 소스와 기능 범위는 [시장 지원 범위](docs/market-support.md)를 참고하세요 |
| 웹 / 데스크톱 워크스페이스 | 수동 분석, 작업 진행 상황, 과거 리포트, 전체 Markdown, 백테스트, 보유 종목, 설정 관리, 라이트/다크 테마 |
| Agent 전략 문답 | 다중 턴 후속 질문 지원. 이동평균, 찬론(缠论), 파동, 추세, 퀀트 팩터, 핫이슈, 이벤트, 성장, 기대치 등 20가지 내장 전략을 Web/Bot/API에서 사용할 수 있습니다 |
| 스마트 가져오기 및 자동완성 | 이미지, CSV/Excel, 클립보드 가져오기; 종목 코드/이름/병음/별칭 자동완성 |
| 자동화 및 푸시 | GitHub Actions, Docker, 로컬 예약 작업, FastAPI 서비스 및 WeCom/Feishu/Telegram/Discord/Slack/이메일 푸시 |

> 기능 세부 사항, 필드 규약, 펀더멘털 P0 타임아웃 의미, 매매 원칙, 데이터 소스 우선순위, Web/API 동작은 [전체 설정 및 배포 가이드](docs/full-guide.md)를 참고하세요.

### 기술 스택 및 데이터 출처

| 유형 | 지원 |
|------|------|
| AI 모델 | [Modelflare](https://modelflare.dev/sign-up?utm_source=github&utm_campaign=daily_stock_analysis), [x6.ai](https://console.x6pro.io/register?code=zJ2qSdns), Gemini, OpenAI 호환, DeepSeek, 통의천문(Qwen), Claude, Ollama 로컬 모델 등 |
| 시세 데이터 | [TickPlus (권장)](http://www.tickplus.org/register?reg=5433cf922395), AkShare, Tushare, Pytdx, Baostock, YFinance, Longbridge |
| 뉴스 검색 | [SerpAPI](https://serpapi.com/github-daily-stock-analysis), Tavily, Bocha, Brave, MiniMax, SearXNG |
| 소셜 여론 | Stock Sentiment API (Reddit / X / Polymarket, 미국 주식 전용, 선택 사항) |

> 프로젝트에는 AkShare, Baostock, YFinance 등 무료 시세 소스가 기본 내장되어 있어 별도 설정 없이 실행할 수 있습니다. 무료 소스는 상위 서비스의 호출 제한, 인터페이스 변경, 네트워크 변동의 영향을 받으므로 안정성이 보장되지 않습니다. 장기 예약 실행, 대량 분석, 또는 더 안정적인 시세가 필요하다면 Tushare, Longbridge 등 토큰 기반 데이터 소스를 설정하는 것을 권장합니다. 적용 시장, Actions 매핑, fallback 규칙은 [데이터 소스 설정](docs/full-guide.md#数据源配置)을 참고하세요.

## 🚀 빠른 시작

### 방법 1: [GitHub Actions (권장)](https://www.bilibili.com/video/BV11FEb66EXG/)

> 5분 만에 배포 완료, 비용 0원, 서버 불필요.


#### 1. 저장소 Fork

오른쪽 상단의 `Fork` 버튼을 클릭하세요 (Star⭐도 하나 눌러 응원해 주세요).

#### 2. Secrets 설정

`Settings` → `Secrets and variables` → `Actions` → `New repository secret`

**AI 모델 설정 (최소 하나 필수)**

우선 모델 서비스 제공업체를 하나 선택하고 API Key를 입력하세요. 다중 모델, 이미지 인식, 로컬 모델, 고급 라우팅이 필요하면 [LLM 설정 가이드](docs/LLM_CONFIG_GUIDE.md)를 참고하세요.

| Secret 이름 | 설명 | 필수 |
|------------|------|:----:|
| `MODELFLARE_KEY` | [Modelflare](https://modelflare.dev/sign-up?utm_source=github&utm_campaign=daily_stock_analysis) API Key, 저렴한 비용으로 전 세계 인기 대형 모델 이용 | **권장** |
| `LLM_X6AI_API_KEY` | [x6.ai](https://console.x6pro.io/register?code=zJ2qSdns) API Key, 저렴한 비용으로 Claude, GPT 등 100개 이상 모델 이용 | **권장** |
| `GEMINI_API_KEY` | Google Gemini API Key | 선택 |
| `ANTHROPIC_API_KEY` | Anthropic Claude API Key | 선택 |
| `OPENAI_API_KEY` | OpenAI 호환 API Key (DeepSeek, 통의천문 등 지원) | 선택 |
| `OPENAI_BASE_URL` / `OPENAI_MODEL` | OpenAI 호환 서비스를 사용할 때 입력 | 선택 |

> Ollama는 로컬 / Docker 배포에 더 적합하며, GitHub Actions에서는 클라우드 API 사용을 권장합니다.

**알림 채널 설정 (최소 하나 필수)**

| Secret 이름 | 설명 |
|------------|------|
| `WECHAT_WEBHOOK_URL` | WeCom(企业微信) 봇 |
| `FEISHU_WEBHOOK_URL` | Feishu(飞书) 봇 |
| `TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID` | Telegram |
| `DISCORD_WEBHOOK_URL` | Discord Webhook |
| `SLACK_BOT_TOKEN` + `SLACK_CHANNEL_ID` | Slack Bot |
| `EMAIL_SENDER` + `EMAIL_PASSWORD` | 이메일 푸시 |

더 많은 채널, 서명 검증, 그룹 메일, Markdown 이미지 변환 등의 설정은 [알림 채널 상세 설정](docs/full-guide.md#通知渠道详细配置)을 참고하세요.

**관심종목 설정 (필수)**

| Secret 이름 | 설명 | 필수 |
|------------|------|:----:|
| `STOCK_LIST` | 관심종목 코드. 예: `600519,hk00700,AAPL,7203.T,005930.KS,2330.TW`. 등록된 지수의 명시적 코드(예: `sh000016`, `930606.CSI`)는 일회성 `--stocks` 또는 GitHub Actions 진입점을 통해 지원되며, 규칙은 [지수 관심종목 설정](docs/full-guide.md#指数自选股配置)을 참고하세요 | ✅ |

**뉴스 소스 설정 (권장)**

뉴스 소스는 여론, 공시, 이벤트, 촉매 요인의 품질에 큰 영향을 미치므로 최소 하나의 검색 서비스를 설정하는 것을 권장합니다.

| Secret 이름 | 설명 | 필수 |
|------------|------|:----:|
| `SERPAPI_API_KEYS` | [SerpAPI](https://serpapi.com/github-daily-stock-analysis): 검색 엔진 결과 보강, 실시간 금융 뉴스에 적합 | **권장** |
| `TAVILY_API_KEYS` | Tavily: 범용 뉴스 검색 API | 선택 |
| `BOCHA_API_KEYS` | Bocha 검색: 중국어 검색에 최적화, AI 요약 지원 | 선택 |
| `BRAVE_API_KEYS` | Brave Search: 프라이버시 우선, 미국 주식 정보 보강 | 선택 |
| `MINIMAX_API_KEYS` | MiniMax: 구조화된 검색 결과 | 선택 |
| `SEARXNG_BASE_URLS` | SearXNG 자체 호스팅 인스턴스: 할당량 제한 없는 대체 수단, 프라이빗 배포에 적합 | 선택 |

더 많은 검색 소스, 소셜 여론, 강등(fallback) 규칙은 [검색 서비스 설정](docs/full-guide.md#搜索服务配置)을 참고하세요.

**시세 데이터 소스 설정 (선택)**

> 기본적으로 AkShare, Baostock, YFinance 등 무료 데이터 소스를 사용하며, 로그에 "설정되지 않음"이라는 안내가 보여도 실행에는 영향이 없습니다.
> 더 안정적인 시세가 필요하면 시장별로 아래 Secret을 설정하세요.

| Secret 이름 | 적용 시장 | 설명 |
|------------|:--------:|------|
| `TICKPLUS_API_KEY` | A주 / ETF | [TickPlus (권장)](http://www.tickplus.org/register?reg=5433cf922395), 일봉, 실시간 시세 및 종목명 조회 |
| `TUSHARE_TOKEN` | A주 | 과거 시세의 안정성 향상 |
| `LONGBRIDGE_OAUTH_CLIENT_ID` + `LONGBRIDGE_OAUTH_TOKEN_CACHE_B64` | 홍콩/미국 | 거래량 비율, 회전율, PER 등 필드 보완 |

> 자세한 내용은 [데이터 소스 설정](docs/full-guide.md#数据源配置)을 참고하세요.

#### 3. Actions 활성화

`Actions` 탭 → `I understand my workflows, go ahead and enable them`

#### 4. 수동 테스트

`Actions` → `每日股票分析`(일일 주식 분석) → `Run workflow` → `Run workflow`

#### 완료

기본적으로 **평일 18:00(베이징 시간)**에 자동 실행되며, 수동으로 실행할 수도 있습니다. 기본적으로 비거래일(A/H/US 공휴일 포함)에는 실행되지 않습니다. 강제 실행, 거래일 확인, 중단 지점부터 재개 등의 규칙은 [전체 가이드](docs/full-guide.md#定时任务配置)를 참고하세요.

### 방법 2: [클라이언트 설정 튜토리얼](https://www.bilibili.com/video/BV11FEb66Eyr/) / 로컬 실행 / Docker 배포

Windows에서 소스 설치 시 `C:\dsa`처럼 짧은 프로젝트 경로를 사용하는 것을 권장합니다. 의존성 경로가 너무 길어 오류가 발생하면 [설치 문제 해결](docs/FAQ.md#windows-依赖安装路径过长)을 참고하세요.

```bash
# 프로젝트 클론
git clone https://github.com/ZhuLinsen/daily_stock_analysis.git && cd daily_stock_analysis

# 의존성 설치
pip install -r requirements.txt

# 환경 변수 설정
cp .env.example .env && vim .env

# 분석 실행
python main.py
```

자주 쓰는 명령어:

```bash
python main.py --debug
python main.py --dry-run
python main.py --stocks 600519,hk00700,AAPL,2330.TW
python main.py --market-review
python main.py --schedule
python main.py --serve-only
```

> Docker 배포, 예약 작업, 클라우드 서버 접속은 [전체 가이드](docs/full-guide.md)를, 데스크톱 클라이언트 패키징은 [데스크톱 패키징 설명](docs/desktop-package.md)을 참고하세요.

### Agent 플러그인으로 설치

이 저장소는 에이전트 비종속(agent-agnostic) 마켓플레이스 진입점 [`.agents/plugins/marketplace.json`](.agents/plugins/marketplace.json)을 제공하며, 플러그인 디렉터리는 [`plugin/`](plugin/)입니다. `stock_analyzer` 스킬은 **이미 배포 및 설정이 완료된 DSA 체크아웃**(또는 실행 중인 DSA 서비스)을 구동하며, 자체적으로 `src/` 런타임을 포함하지 않습니다. 플러그인 설치 캐시에는 보통 `plugin/`만 들어 있습니다. 스킬 본문은 `plugin/skills/stock_analyzer/SKILL.md`에 있고, 루트의 `SKILL.md`는 그 일반 파일 사본입니다(`core.symlinks=false` / OpenClaw 등 루트 경로 가져오기 호환). 저장소 유지보수용 스킬(`analyze-issue` 등)은 플러그인에 포함되지 않습니다.

**Codex:**

```bash
codex plugin marketplace add ZhuLinsen/daily_stock_analysis
codex plugin add daily-stock-analysis@daily-stock-analysis
```

**Claude Code:**

```bash
/plugin marketplace add ZhuLinsen/daily_stock_analysis
/plugin install daily-stock-analysis@daily-stock-analysis
```

로컬 체크아웃: `codex plugin marketplace add /path/to/daily_stock_analysis`. 스킬을 사용하기 전에 먼저 [전체 가이드](docs/full-guide.md)에 따라 DSA를 배포하고 설정하거나, `DSA_REPO_ROOT` / 사용자에게 문의하는 방식으로 기존 체크아웃을 찾은 뒤 분석 예시를 호출하세요(예시는 체크아웃 루트 디렉터리로 `chdir`하여 Web과 상대 경로 `DATABASE_PATH` / 시황 복기 잠금을 공유합니다). 대화 내 시황 복기(`send_notification=False`)는 체크아웃이 해당 매개변수를 지원해야 합니다. v3.35.0 같은 구버전 체크아웃만 있다면 `TypeError`나 의도치 않은 푸시를 피하기 위해 먼저 업데이트하세요. HTTP 연동은 [OpenClaw 통합](docs/openclaw-skill-integration.md) / [Grok Bot 연동](docs/grok-bot-integration.md)을 참고하세요(대화 내 개별 종목은 `"notify": false`, 시황 복기는 `"send_notification": false` 필수). 읽기 전용 MCP(`python -m src.mcp_server`, 선택적 의존성 `mcp>=1.0.0,<2`) 역시 전체 저장소 체크아웃에서 [전체 가이드](docs/full-guide.md#只读-mcp-stdio-服务可选)에 따라 수동으로 설정해야 하며, 플러그인 매니페스트에는 기록되지 않습니다.

## 📱 푸시 예시

### 의사결정 대시보드
```
🎯 2026-02-08 의사결정 대시보드
총 3개 종목 분석 | 🟢매수:0 🟡관망:2 🔴매도:1

📊 분석 결과 요약
⚪ 중텅가오신(中钨高新)(000657): 관망 | 점수 65 | 강세
⚪ 융딩구펀(永鼎股份)(600105): 관망 | 점수 48 | 횡보
🟡 신라이잉차이(新莱应材)(300260): 매도 | 점수 35 | 약세

⚪ 중텅가오신 (000657)
📰 주요 정보 한눈에 보기
💭 여론 심리: 시장이 AI 속성과 실적 고성장에 주목하며 심리는 긍정적이나, 단기 차익 실현 물량과 주력 자금 유출 압력을 소화해야 함.
📊 실적 기대: 여론 정보에 따르면 회사의 2025년 1~3분기 실적이 전년 대비 대폭 증가했으며, 펀더멘털이 탄탄해 주가를 뒷받침함.

🚨 리스크 경보:

리스크 1: 2월 5일 주력 자금이 3.63억 위안 순매도, 단기 매도 압력 경계 필요.
리스크 2: 매물대 집중도가 35.15%에 달해 매물이 분산되어 있음을 시사하며, 상승 시 저항이 클 수 있음.
리스크 3: 여론에서 회사의 과거 위반 이력 및 구조조정 관련 리스크 공지가 언급되어 지속적인 관심 필요.
✨ 호재 촉매:

호재 1: 회사가 AI 서버 HDI 핵심 공급업체로 자리매김하여 AI 산업 발전의 수혜를 입음.
호재 2: 2025년 1~3분기 비경상손익 제외 순이익이 전년 대비 407.52% 급증하여 실적이 강력함.
📢 최신 동향: 【최신 소식】여론에 따르면 회사는 AI PCB 마이크로 드릴 분야의 선두 기업으로, 글로벌 상위 PCB/기판 업체와 깊이 결합되어 있음. 2월 5일 주력 자금이 3.63억 위안 순매도했으므로 이후 자금 흐름에 주목 필요.

---
생성 시각: 18:00
```

### 시황 복기
```
🎯 2026-01-10 시황 복기

📊 주요 지수
- 상하이종합지수: 3250.12 (🟢+0.85%)
- 선전성분지수: 10521.36 (🟢+1.02%)
- 촹예반지수(ChiNext): 2156.78 (🟢+1.35%)

📈 시장 개요
상승: 3920 | 하락: 1349 | 상한가: 155 | 하한가: 3

🔥 업종 동향
상승 주도: 인터넷 서비스, 문화 미디어, 소금속
하락 주도: 보험, 항공·공항, 태양광 설비
```

## ⚙️ 설정 안내

전체 환경 변수, 모델 채널, 알림 채널, 데이터 소스 우선순위, 매매 원칙, 펀더멘털 P0 의미, 배포 안내는 [전체 설정 가이드](docs/full-guide.md)를 참고하세요.

## 🖥️ 웹 인터페이스

웹 워크스페이스는 설정 관리, 작업 모니터링, 수동 분석, 과거 리포트, 전체 Markdown 리포트, Agent 문답, 백테스트, 보유 종목 관리, 스마트 가져오기, 라이트/다크 테마를 제공합니다. 실행 방법:

```bash
python main.py --webui
python main.py --webui-only
```

`http://127.0.0.1:8000`에 접속하면 사용할 수 있습니다. 인증, 스마트 가져오기, 검색 자동완성, 과거 리포트 복사, 클라우드 서버 접속 등의 세부 사항은 [로컬 WebUI 관리 인터페이스](docs/full-guide.md#本地-webui-管理界面)를 참고하세요.

## 🤖 Agent 전략 문답

사용 가능한 AI API Key를 하나라도 설정하면 웹 `/chat` 페이지에서 전략 문답을 사용할 수 있습니다. 명시적으로 끄려면 `AGENT_MODE=false`로 설정하세요.

- 이동평균 골든크로스, 찬론(缠论), 파동 이론, 상승 추세, 핫 테마, 이벤트 드리븐, 성장 품질, 기대치 재평가 등 내장 전략 지원
- 실시간 시세, 캔들, 기술 지표, 뉴스, 리스크 정보 호출 지원
- 다중 턴 후속 질문, 대화 내보내기, 알림 채널로 전송, 백그라운드 실행 지원
- 사용자 정의 전략 파일 및 다중 Agent 오케스트레이션 지원 (실험적)

> Agent의 구체적인 매개변수, `skill` 명명 호환성, 다중 Agent 모드, 예산 가드레일은 [전체 가이드](docs/full-guide.md#本地-webui-管理界面)와 [LLM 설정 가이드](docs/LLM_CONFIG_GUIDE.md)를 참고하세요.

## 📬 연락 및 협력

<table>
  <tr>
    <td width="92" valign="top"><strong>협력 이메일</strong></td>
    <td valign="top">
      <a href="mailto:zhuls345@gmail.com">zhuls345@gmail.com</a><br>
      프로젝트 문의, 배포 지원 및 기능 확장
    </td>
    <td align="center" rowspan="3" valign="middle" width="148">
      <a href="http://xhslink.com/m/tU520DWCKT" target="_blank"><img src="./docs/assets/xiaohongshu_tick.jpg" width="112" alt="샤오홍슈 QR코드"></a><br>
      <sub>QR코드를 스캔해 샤오홍슈 팔로우</sub>
    </td>
  </tr>
  <tr>
    <td width="92" valign="top"><strong>샤오홍슈</strong></td>
    <td valign="top"><a href="http://xhslink.com/m/tU520DWCKT">샤오홍슈 팔로우 환영</a></td>
  </tr>
  <tr>
    <td width="92" valign="top"><strong>문제 제보</strong></td>
    <td valign="top"><a href="https://github.com/ZhuLinsen/daily_stock_analysis/issues">Issue 등록</a></td>
  </tr>
</table>

## 📄 라이선스

[MIT License](LICENSE) © 2026 ZhuLinsen

2차 개발이나 인용 시 이 저장소를 출처로 밝혀 주시면 감사하겠습니다. 프로젝트가 계속 유지될 수 있도록 응원해 주셔서 감사합니다.

## ⚠️ 면책 조항

이 프로젝트는 학습 및 연구 목적으로만 제공되며, 어떠한 투자 조언도 구성하지 않습니다. 주식 시장에는 위험이 따르므로 투자에 신중하시기 바랍니다. 작성자는 이 프로젝트를 사용하여 발생한 어떠한 손실에 대해서도 책임지지 않습니다.

---
