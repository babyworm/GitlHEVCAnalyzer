# GitlHEVCAnalyzer 한국어 문서

GitlHEVCAnalyzer 프로젝트의 한국어 기술 문서입니다. 이 문서들은 코드베이스를 분석하여 주제별로 정리되었으며, Mermaid 다이어그램을 활용하여 시각적으로 이해하기 쉽게 작성되었습니다.

## 문서 목록

### 📚 [01. 개요](./01-개요.md)
프로젝트의 전반적인 소개와 주요 기능을 설명합니다.

**주요 내용**:
- 프로젝트 소개
- 주요 기능 (CU/PU/TU 시각화, 예측 모드 분석, 비트 소비 분석 등)
- 기술 스택 (C++11, Qt 5, HM 디코더)
- 지원 형식 (HEVC/H.265, YUV420 8-bit)
- 사용 사례 (학술 연구, 개발 및 테스트, 교육)

### 🏗️ [02. 아키텍처](./02-아키텍처.md)
전체 시스템 아키텍처와 설계 패턴을 설명합니다.

**주요 내용**:
- MVC (Model-View-Controller) 패턴
- Command 패턴
- Singleton 패턴 (ModelLocator)
- Plugin 패턴 (필터 시스템)
- 핵심 컴포넌트 (Model, Parser, Plugin Layer)
- 데이터 흐름 (비트스트림 열기, 프레임 탐색, 필터 적용)
- 이벤트 시스템 (Qt 신호/슬롯)

### 📦 [03. 데이터 모델](./03-데이터모델.md)
HEVC 데이터 구조를 상세히 설명합니다.

**주요 내용**:
- HEVC 계층 구조 (Sequence → Frame → CU → PU/TU)
- ComSequence (비디오 시퀀스)
- ComFrame (프레임)
- ComCU (Coding Unit) - 쿼드트리 구조
- ComPU (Prediction Unit) - 예측 모드 및 파티션
- ComMV (Motion Vector)
- ComTU (Transform Unit) - 변환 및 CBF
- ComTile (타일)
- 인트라 예측 모드 (35가지)
- 비트 할당 데이터

### 🔍 [04. 파싱 시스템](./04-파싱시스템.md)
비트스트림 파싱 메커니즘을 설명합니다.

**주요 내용**:
- BitstreamParser (메인 파서)
- HM 디코더 실행 (QProcess)
- DecoderGeneralParser (SPS 파싱)
- CUPUParser (CU/PU 구조 파싱)
- MVParser (움직임 벡터 파싱)
- IntraParser (인트라 모드 파싱)
- TUParser (변환 단위 파싱)
- MergeParser (병합 모드 파싱)
- BitParser (비트 소비량 파싱)
- TileParser (타일 파싱)
- TSysuAnalyzer (HM 통합 출력 모듈)

### 🎨 [05. 렌더링 엔진](./05-렌더링엔진.md)
시각화 엔진의 구조와 동작 방식을 설명합니다.

**주요 내용**:
- DrawEngine 클래스 구조
- 재귀적 CU/PU/TU 렌더링
- 좌표 변환 (화면 좌표 ↔ CU 좌표)
- 줌 및 패닝
- FilterLoader (필터 관리)
- 렌더링 최적화 (Dirty Region, 더블 버퍼링, 뷰포트 컬링, LOD)
- QPainter 활용 (기본 드로잉, 반투명 오버레이, 화살표, 그라디언트)
- 이벤트 처리 (마우스, 키보드)
- 렌더링 파이프라인

### 🔌 [06. 플러그인 시스템](./06-플러그인시스템.md)
필터 플러그인 개발 가이드입니다.

**주요 내용**:
- AbstractFilter 인터페이스
- 플러그인 개발 가이드 (헤더, 구현, .pro 파일)
- 내장 필터 플러그인 8종
  - CUDisplayFilter (CU 표시)
  - MVDisplayFilter (움직임 벡터)
  - IntraDisplayFilter (인트라 모드)
  - TUDisplayFilter (TU 표시)
  - PredDisplayFilter (예측 모드)
  - MergeDisplayFilter (병합 모드)
  - BitDisplayFilter (비트 히트맵)
  - TileDisplayFilter (타일)
- FilterLoader (플러그인 로딩)
- 고급 기능 (상태 저장/복원, 이벤트 처리, 설정 UI)
- 플러그인 디버깅 및 배포

### 🖥️ [07. 사용자 인터페이스](./07-사용자인터페이스.md)
Qt 기반 UI 구조를 설명합니다.

**주요 내용**:
- MainWindow 구조 (메뉴, 툴바, 도킹 위젯)
- FrameView (프레임 뷰) - 중앙 렌더링 위젯
- TimelineView (타임라인) - 프레임 탐색
- SequenceListView (시퀀스 목록)
- FilterConfigWidget (필터 설정)
- CUInfoWidget (CU 정보)
- 다이얼로그들 (BitstreamVersionSelector, BusyDialog, FilterConfigDialog, PreferencesDialog)
- 이벤트 흐름
- 키보드 단축키
- 테마 시스템 (다크/라이트)
- 반응형 레이아웃
- 상태 저장/복원

### ⚙️ [08. 빌드 가이드](./08-빌드가이드.md)
빌드 및 설치 방법을 상세히 설명합니다.

**주요 내용**:
- 시스템 요구사항
- 의존성 설치 (Ubuntu/Debian, Fedora/CentOS, Windows, macOS)
- 소스 코드 받기 (Git Clone, 서브모듈)
- 빌드 프로세스
  - Linux 빌드
  - Windows 빌드 (Qt Creator, 명령줄)
  - macOS 빌드
- 빌드 설정 (.pro 파일, Release/Debug)
- HM 디코더 빌드
- 문제 해결 (일반 오류, 플랫폼별 이슈)
- 설치 방법
- 개발 환경 설정 (Qt Creator, 디버깅)
- CI/CD (Travis CI, GitHub Actions)
- 빌드 스크립트
- 성능 최적화

## 문서 구조

```mermaid
graph TB
    A[01. 개요] --> B[02. 아키텍처]
    B --> C[03. 데이터 모델]
    B --> D[04. 파싱 시스템]
    B --> E[05. 렌더링 엔진]
    E --> F[06. 플러그인 시스템]
    B --> G[07. 사용자 인터페이스]
    A --> H[08. 빌드 가이드]

    style A fill:#e1f5ff
    style B fill:#fff3e0
    style C fill:#f3e5f5
    style D fill:#e8f5e9
    style E fill:#fff9c4
    style F fill:#fce4ec
    style G fill:#e1bee7
    style H fill:#b3e5fc
```

## 권장 읽기 순서

### 초보자를 위한 순서

1. **[01. 개요](./01-개요.md)** - 프로젝트 전체 이해
2. **[08. 빌드 가이드](./08-빌드가이드.md)** - 프로젝트 빌드 및 실행
3. **[07. 사용자 인터페이스](./07-사용자인터페이스.md)** - UI 사용법 익히기
4. **[02. 아키텍처](./02-아키텍처.md)** - 전체 구조 파악
5. **[03. 데이터 모델](./03-데이터모델.md)** - HEVC 데이터 구조 이해

### 개발자를 위한 순서

1. **[02. 아키텍처](./02-아키텍처.md)** - 설계 패턴 이해
2. **[03. 데이터 모델](./03-데이터모델.md)** - 데이터 구조 파악
3. **[04. 파싱 시스템](./04-파싱시스템.md)** - 파싱 로직 이해
4. **[05. 렌더링 엔진](./05-렌더링엔진.md)** - 렌더링 메커니즘
5. **[06. 플러그인 시스템](./06-플러그인시스템.md)** - 필터 개발 방법
6. **[07. 사용자 인터페이스](./07-사용자인터페이스.md)** - UI 확장 방법

### 연구자를 위한 순서

1. **[01. 개요](./01-개요.md)** - 프로젝트 소개
2. **[03. 데이터 모델](./03-데이터모델.md)** - HEVC 구조 상세
3. **[04. 파싱 시스템](./04-파싱시스템.md)** - 데이터 추출 방법
4. **[05. 렌더링 엔진](./05-렌더링엔진.md)** - 시각화 방법
5. **[06. 플러그인 시스템](./06-플러그인시스템.md)** - 커스텀 분석 도구 개발

## 다이어그램 정보

이 문서들은 [Mermaid](https://mermaid-js.github.io/)를 사용하여 다양한 다이어그램을 포함하고 있습니다:

- **플로우차트**: 프로세스 흐름
- **시퀀스 다이어그램**: 객체 간 상호작용
- **클래스 다이어그램**: 클래스 구조
- **상태 다이어그램**: 상태 전이
- **ER 다이어그램**: 데이터 관계
- **간트 차트**: 타임라인

### GitHub에서 보기

GitHub는 Mermaid 다이어그램을 자동으로 렌더링합니다. 각 `.md` 파일을 GitHub에서 열면 다이어그램이 시각적으로 표시됩니다.

### 로컬에서 보기

로컬에서 Markdown을 보려면 Mermaid를 지원하는 뷰어를 사용하세요:

- **VS Code**: [Markdown Preview Mermaid Support](https://marketplace.visualstudio.com/items?itemName=bierner.markdown-mermaid) 확장 설치
- **Chrome**: [Markdown Viewer](https://chrome.google.com/webstore/detail/markdown-viewer/) + Mermaid 지원
- **Typora**: 네이티브 Mermaid 지원
- **GitBook**: 자동 렌더링

## 기여 방법

문서 개선에 기여하고 싶으시다면:

1. 오타나 오류 발견 시 Issue 생성
2. 추가 설명이 필요한 부분 제안
3. Pull Request로 문서 수정 제출

## 관련 링크

- **원본 프로젝트**: [GitlHEVCAnalyzer GitHub](https://github.com/lheric/GitlHEVCAnalyzer)
- **HEVC 표준**: [ITU-T H.265](https://www.itu.int/rec/T-REC-H.265)
- **HM Reference Software**: [HM GitHub](https://github.com/VideoLAN/x265)
- **Qt Documentation**: [Qt 5 Docs](https://doc.qt.io/qt-5/)

## 라이선스

이 문서들은 GitlHEVCAnalyzer 프로젝트와 동일한 라이선스를 따릅니다 (Modified Apache License 2.0).

## 문서 버전

- **작성일**: 2025년
- **대상 버전**: GitlHEVCAnalyzer (최신 커밋 기준)
- **작성 도구**: Claude Code (Anthropic)

---

**즐거운 코딩 되세요! 🚀**
