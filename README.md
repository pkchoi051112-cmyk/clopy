<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Clofy 클로파이 - AI 계약서 검토 및 독소 조항 분석 플랫폼</title>
  <!-- Tailwind CSS 로드 -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Noto Sans KR & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&family=Noto+Sans+KR:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Noto Sans KR"', 'Inter', 'sans-serif'],
          },
          colors: {
            navy: {
              800: '#1E293B',
              900: '#0F172A',
            },
            emerald: {
              50: '#ECFDF5',
              100: '#D1FAE5',
              600: '#059669',
              700: '#047857',
            }
          }
        }
      }
    }
  </script>
  <style>
    /* 부드러운 스크롤 및 커스텀 스크롤바 */
    html { scroll-behavior: smooth; }
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #F1F5F9; }
    ::-webkit-scrollbar-thumb { background: #CBD5E1; border-radius: 9999px; }
    ::-webkit-scrollbar-thumb:hover { background: #94A3B8; }

    /* 조항 하이라이트 애니메이션 */
    .clause-highlight-active {
      box-shadow: 0 0 0 2px #059669;
      transform: translateY(-1px);
    }
    @keyframes pulse-ring {
      0% { transform: scale(0.95); opacity: 0.8; }
      50% { transform: scale(1.02); opacity: 1; }
      100% { transform: scale(0.95); opacity: 0.8; }
    }
    .animate-soft-pulse {
      animation: pulse-ring 2.5s infinite ease-in-out;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased flex flex-col min-h-screen">

  <!-- 상단 내비게이션 바 -->
  <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-slate-200 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
      <!-- 브랜드 로고 -->
      <div class="flex items-center gap-3 cursor-pointer" onclick="switchView('home')">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-navy-800 to-emerald-600 flex items-center justify-center text-white shadow-sm">
          <!-- 방패 + 문서 아이콘 SVG -->
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
          </svg>
        </div>
        <div>
          <span class="text-xl font-extrabold tracking-tight text-navy-900">Clofy</span>
          <span class="text-sm font-bold text-emerald-600 ml-1">클로파이</span>
        </div>
      </div>

      <!-- 중앙 메뉴 탭 -->
      <nav class="hidden md:flex items-center space-x-1 bg-slate-100 p-1 rounded-xl">
        <button id="nav-home" onclick="switchView('home')" class="nav-btn px-4 py-1.5 rounded-lg text-sm font-semibold transition bg-white text-navy-900 shadow-sm">
          계약서 업로드
        </button>
        <button id="nav-analysis" onclick="switchView('analysis')" class="nav-btn px-4 py-1.5 rounded-lg text-sm font-semibold transition text-slate-600 hover:text-navy-900 flex items-center gap-1.5">
          <span>AI 분석 리포트</span>
          <span class="px-1.5 py-0.5 text-[10px] font-bold bg-emerald-100 text-emerald-700 rounded-md">시연 화면</span>
        </button>
        <button id="nav-library" onclick="switchView('library')" class="nav-btn px-4 py-1.5 rounded-lg text-sm font-semibold transition text-slate-600 hover:text-navy-900">
          표준계약서 라이브러리
        </button>
        <button id="nav-vault" onclick="switchView('vault')" class="nav-btn px-4 py-1.5 rounded-lg text-sm font-semibold transition text-slate-600 hover:text-navy-900">
          내 계약서 보관함
        </button>
      </nav>

      <!-- 우측 보안 안심 배지 -->
      <div class="flex items-center gap-2">
        <div class="hidden sm:flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-emerald-50 border border-emerald-200 text-emerald-700 text-xs font-semibold">
          <svg class="w-3.5 h-3.5 text-emerald-600" fill="currentColor" viewBox="0 0 20 20">
            <path fill-rule="evenodd" d="M5 9V7a5 5 0 0110 0v2a2 2 0 012 2v5a2 2 0 01-2 2H5a2 2 0 01-2-2v-5a2 2 0 012-2zm8-2v2H7V7a3 3 0 016 0z" clip-rule="evenodd" />
          </svg>
          <span>개인정보 자동 비식별화 · 즉시 파기</span>
        </div>
      </div>
    </div>

    <!-- 모바일 전용 하단 탭 바 -->
    <div class="flex md:hidden border-t border-slate-100 bg-white px-2 py-1.5 justify-around text-xs font-semibold">
      <button onclick="switchView('home')" class="px-2 py-1 text-navy-900">홈/업로드</button>
      <button onclick="switchView('analysis')" class="px-2 py-1 text-emerald-600">AI 분석뷰어</button>
      <button onclick="switchView('library')" class="px-2 py-1 text-slate-600">표준계약서</button>
      <button onclick="switchView('vault')" class="px-2 py-1 text-slate-600">보관함</button>
    </div>
  </header>

  <!-- 메인 콘텐츠 컨테이너 -->
  <main class="flex-1">

    <!-- ===================================================================== -->
    <!-- VIEW 1: 메인 랜딩 및 계약서 업로드 화면 (홈) -->
    <!-- ===================================================================== -->
    <section id="view-home" class="view-section max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-10 sm:py-14">
      <!-- 히어로 타이틀 -->
      <div class="text-center max-w-3xl mx-auto mb-10">
        <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-navy-800 text-white text-xs font-semibold mb-4 shadow-sm">
          <span class="w-2 h-2 rounded-full bg-emerald-400 animate-ping"></span>
          <span>사회초년생 · 프리랜서 · 소상공인을 위한 AI 계약 안전장치</span>
        </div>
        <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold text-navy-900 tracking-tight leading-tight mb-4">
          어려운 계약서 도장 찍기 전,<br />
          <span class="text-emerald-600">독소 조항과 내 권리</span>를 3분 만에 확인하세요
        </h1>
        <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
          복잡한 법률 용어를 쉬운 일상 언어로 번역하고, 나에게 불리한 조항을 가장 먼저 알려드립니다.
        </p>
      </div>

      <!-- 업로드 메인 카드 -->
      <div class="bg-white rounded-3xl shadow-lg border border-slate-200/80 p-6 sm:p-10 max-w-4xl mx-auto mb-14">
        <!-- 1단계: 계약 유형 선택 탭 -->
        <div class="mb-6">
          <label class="block text-xs font-bold uppercase tracking-wider text-slate-500 mb-3">
            STEP 1. 검토할 계약서 분야를 선택하세요
          </label>
          <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5" id="contract-type-tabs">
            <button type="button" onclick="selectContractType(this, '프리랜서 용역')" class="type-tab active-type flex items-center justify-center gap-2 py-3 px-4 rounded-xl border-2 border-emerald-600 bg-emerald-50/70 text-emerald-800 font-bold text-sm transition">
              <span>💻 프리랜서 용역</span>
            </button>
            <button type="button" onclick="selectContractType(this, '근로계약서')" class="type-tab flex items-center justify-center gap-2 py-3 px-4 rounded-xl border border-slate-200 bg-white text-slate-600 hover:border-slate-300 font-semibold text-sm transition">
              <span>💼 근로계약서</span>
            </button>
            <button type="button" onclick="selectContractType(this, '부동산 임대차')" class="type-tab flex items-center justify-center gap-2 py-3 px-4 rounded-xl border border-slate-200 bg-white text-slate-600 hover:border-slate-300 font-semibold text-sm transition">
              <span>🏠 부동산 임대차</span>
            </button>
            <button type="button" onclick="selectContractType(this, '소상공인·상거래')" class="type-tab flex items-center justify-center gap-2 py-3 px-4 rounded-xl border border-slate-200 bg-white text-slate-600 hover:border-slate-300 font-semibold text-sm transition">
              <span>🏪 소상공인·B2B</span>
            </button>
          </div>
        </div>

        <!-- 2단계: 드래그 앤 드롭 업로드 존 -->
        <div class="mb-6">
          <label class="block text-xs font-bold uppercase tracking-wider text-slate-500 mb-3">
            STEP 2. 계약서 파일 업로드 (PDF, DOCX, JPG/PNG 스캔본 지원)
          </label>
          <div onclick="startDemoAnalysis()" class="group relative border-2 border-dashed border-slate-300 hover:border-emerald-500 bg-slate-50/70 hover:bg-emerald-50/30 rounded-2xl p-8 sm:p-12 text-center cursor-pointer transition-all">
            <div class="w-16 h-16 mx-auto mb-4 rounded-2xl bg-white shadow-sm border border-slate-200 flex items-center justify-center text-emerald-600 group-hover:scale-105 transition-transform">
              <svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M7 16a4 4 0 01-.88-7.903A5 5 0 1115.9 6L16 6a5 5 0 011 9.9M15 13l-3-3m0 0l-3 3m3-3v12" />
              </svg>
            </div>
            <p class="text-lg font-bold text-navy-900 mb-1">
              계약서 파일을 이곳에 끌어다 놓거나 클릭하여 선택하세요
            </p>
            <p class="text-sm text-slate-500 mb-5">
              업로드 즉시 주민등록번호·계좌번호 등 민감 개인정보는 자동으로 마스킹 처리됩니다.
            </p>
            <div class="flex flex-col sm:flex-row items-center justify-center gap-3">
              <span class="px-5 py-2.5 rounded-xl bg-navy-800 text-white text-sm font-bold shadow-sm group-hover:bg-navy-900 transition">
                내 파일 불러오기
              </span>
              <button type="button" onclick="event.stopPropagation(); startDemoAnalysis();" class="px-5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-bold shadow-sm transition flex items-center gap-1.5">
                <span>⚡ 샘플 계약서로 바로 체험하기</span>
              </button>
            </div>
          </div>
        </div>

        <!-- 하단 보안 안내 바 -->
        <div class="flex flex-wrap items-center justify-between gap-3 pt-4 border-t border-slate-100 text-xs text-slate-500">
          <div class="flex items-center gap-2">
            <span class="inline-block w-2 h-2 rounded-full bg-emerald-500"></span>
            <span>종단간 암호화(E2EE) 전송 적용</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="inline-block w-2 h-2 rounded-full bg-emerald-500"></span>
            <span>AI 모델 학습에 고객 계약서 데이터 미사용 원칙</span>
          </div>
          <div class="flex items-center gap-2">
            <span class="inline-block w-2 h-2 rounded-full bg-emerald-500"></span>
            <span>검토 완료 후 원클릭 영구 파기 지원</span>
          </div>
        </div>
      </div>

      <!-- 클로파이 4대 핵심 행동규범 & 가치 카드 -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
        <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-sm">
          <div class="w-10 h-10 rounded-xl bg-red-50 text-red-600 flex items-center justify-center font-bold text-lg mb-4">🚨</div>
          <h3 class="font-bold text-navy-900 mb-2">불리한 조항 최우선 알림</h3>
          <p class="text-sm text-slate-600 leading-relaxed">
            이용자의 입장에서 금전적 손실이나 권리 침해가 우려되는 독소 조항을 가장 먼저 찾아 경고합니다.
          </p>
        </div>
        <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-sm">
          <div class="w-10 h-10 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center font-bold text-lg mb-4">💬</div>
          <h3 class="font-bold text-navy-900 mb-2">쉬운 일상 언어 번역기</h3>
          <p class="text-sm text-slate-600 leading-relaxed">
            어려운 한자어와 법률 용어를 누구나 이해할 수 있는 일상 언어로 풀고 실질적 영향을 알려줍니다.
          </p>
        </div>
        <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-sm">
          <div class="w-10 h-10 rounded-xl bg-blue-50 text-blue-600 flex items-center justify-center font-bold text-lg mb-4">⚖️</div>
          <h3 class="font-bold text-navy-900 mb-2">투명한 근거 및 전문가 연결</h3>
          <p class="text-sm text-slate-600 leading-relaxed">
            판단 근거와 AI의 한계를 명확히 밝히고, 심층 검토가 필요한 부분은 제휴 법조회사로 즉시 연결합니다.
          </p>
        </div>
        <div class="bg-white p-6 rounded-2xl border border-slate-200/80 shadow-sm">
          <div class="w-10 h-10 rounded-xl bg-slate-100 text-navy-800 flex items-center justify-center font-bold text-lg mb-4">🔒</div>
          <h3 class="font-bold text-navy-900 mb-2">철저한 개인정보 보호</h3>
          <p class="text-sm text-slate-600 leading-relaxed">
            민감한 계약 정보와 개인정보를 자동 비식별화하고 엄격한 보안 원칙에 따라 안전하게 보호합니다.
          </p>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- VIEW 2: AI 계약서 분석 및 좌우 분할 비교 뷰어 (핵심 화면) -->
    <!-- ===================================================================== -->
    <section id="view-analysis" class="view-section hidden max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6">
      <!-- 상단 리포트 요약 헤더 -->
      <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-5 mb-5">
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4 pb-4 border-b border-slate-100">
          <div>
            <div class="flex items-center gap-2 mb-1">
              <span class="px-2.5 py-0.5 rounded-md bg-emerald-100 text-emerald-800 text-xs font-bold">프리랜서 용역</span>
              <span class="text-xs text-slate-400">검토 완료 · 개인정보 4건 자동 마스킹됨</span>
            </div>
            <h2 class="text-xl sm:text-2xl font-extrabold text-navy-900 flex items-center gap-2">
              <span>📄 2026_웹사이트_UI디자인_용역계약서.pdf</span>
            </h2>
          </div>

          <!-- 종합 안전도 게이지 카드 -->
          <div class="flex items-center gap-4 bg-amber-50/80 border border-amber-200 rounded-xl px-4 py-3">
            <div>
              <div class="text-xs font-bold text-amber-800">계약서 종합 안전도</div>
              <div class="flex items-baseline gap-1.5">
                <span class="text-2xl font-extrabold text-amber-600">58점</span>
                <span class="text-xs font-semibold text-slate-500">/ 100점</span>
                <span class="ml-1 px-2 py-0.5 rounded bg-amber-200/80 text-amber-900 text-xs font-bold">주의 필요</span>
              </div>
            </div>
            <div class="w-24 sm:w-32 bg-amber-200/60 h-2.5 rounded-full overflow-hidden">
              <div class="bg-amber-500 h-full rounded-full" style="width: 58%"></div>
            </div>
          </div>
        </div>

        <!-- 최우선 알림 배너 (행동규범 반영) -->
        <div class="mt-4 bg-red-50 border border-red-200 rounded-xl p-3.5 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div class="flex items-start sm:items-center gap-2.5">
            <span class="text-lg">🚨</span>
            <div class="text-sm text-red-900">
              <strong class="font-extrabold">최우선 알림:</strong> 을(프리랜서)에게 일방적으로 불리한 <span class="underline font-bold">독소 조항 2건(지식재산권 포괄 양도, 과도한 위약벌)</span>이 발견되었습니다. 서명 전 반드시 수정을 요청하세요.
            </div>
          </div>
          <button onclick="filterClauses('danger')" class="shrink-0 px-3 py-1.5 rounded-lg bg-red-600 hover:bg-red-700 text-white text-xs font-bold transition">
            위험 조항만 보기 →
          </button>
        </div>
      </div>

      <!-- 좌우 분할 메인 뷰어 (Split View) -->
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        
        <!-- 좌측 패널: 계약서 원문 뷰어 (5컬럼) -->
        <div class="lg:col-span-5 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="bg-navy-800 text-white px-5 py-3.5 flex items-center justify-between">
            <span class="text-sm font-bold flex items-center gap-2">
              <svg class="w-4 h-4 text-emerald-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
              </svg>
              <span>계약서 원문 (하이라이트 클릭 시 상세 이동)</span>
            </span>
            <span class="text-[11px] bg-slate-700 px-2 py-0.5 rounded text-slate-200">비식별화 완료</span>
          </div>

          <div class="p-6 space-y-5 text-sm leading-relaxed text-slate-700 max-h-[680px] overflow-y-auto bg-[#FFFEFA]">
            <div class="text-center border-b border-slate-200 pb-4">
              <h3 class="text-lg font-extrabold text-navy-900">웹사이트 UI/UX 디자인 용역 계약서</h3>
              <p class="text-xs text-slate-500 mt-1">발주자 (주)OOO컴퍼니(이하 "갑")와 수급인 김*수(주민번호: 990101-1******)(이하 "을")는 다음과 같이 계약을 체결한다.</p>
            </div>

            <!-- 제1조 (안전) -->
            <div id="doc-clause-1" onclick="focusClause(1)" class="p-3 rounded-xl border border-transparent hover:border-slate-200 cursor-pointer transition">
              <p class="font-bold text-navy-900 mb-1">제1조 (계약의 목적 및 범위)</p>
              <p>본 계약은 "갑"이 의뢰하는 신규 모바일 웹페이지 UI/UX 디자인 시안 제작 및 산출물 납품에 관한 제반 사항을 규정함을 목적으로 한다.</p>
            </div>

            <!-- 제2조 (주의 - 노란색 하이라이트) -->
            <div id="doc-clause-2" onclick="focusClause(2)" class="p-3.5 rounded-xl bg-amber-50/90 border-l-4 border-amber-500 cursor-pointer transition">
              <div class="flex items-center justify-between mb-1">
                <p class="font-bold text-amber-950">제2조 (수정 요청 및 검수)</p>
                <span class="text-[11px] font-bold px-2 py-0.5 rounded bg-amber-200 text-amber-900">주의 조항</span>
              </div>
              <p class="text-slate-800">
                "을"은 "갑"의 최종 검수가 완료될 때까지 <mark class="bg-amber-200/80 px-1 rounded font-semibold">횟수의 제한 없이 무상으로 디자인 수정 요청에 응하여야 하며</mark>, "갑"이 검수를 보류할 경우 잔금 지급 기한은 자동 연장된다.
              </p>
            </div>

            <!-- 제3조 (안전) -->
            <div id="doc-clause-3" onclick="focusClause(3)" class="p-3 rounded-xl border border-transparent hover:border-slate-200 cursor-pointer transition">
              <p class="font-bold text-navy-900 mb-1">제3조 (용역 대금 및 지급 방법)</p>
              <p>총 용역 대금은 금 4,000,000원(부가세 별도)으로 하며, 계약 체결 시 선금 50%(2,000,000원), 최종 산출물 납품 후 7일 이내 잔금 50%(2,000,000원)를 "을"의 계좌(110-***-******)로 지급한다.</p>
            </div>

            <!-- 제4조 (위험 - 빨간색 하이라이트) -->
            <div id="doc-clause-4" onclick="focusClause(4)" class="p-3.5 rounded-xl bg-red-50/90 border-l-4 border-red-600 cursor-pointer transition">
              <div class="flex items-center justify-between mb-1">
                <p class="font-bold text-red-950">제4조 (지식재산권 및 저작권의 귀속)</p>
                <span class="text-[11px] font-bold px-2 py-0.5 rounded bg-red-600 text-white">독소 조항 (위험)</span>
              </div>
              <p class="text-slate-800">
                본 용역 수행 과정에서 생성된 최종 산출물은 물론 <mark class="bg-red-200/90 px-1 rounded font-semibold">미채택 시안 및 모든 중간 작업물의 저작재산권, 2차적저작물작성권은 대금 지급 여부와 무관하게 작성 즉시 "갑"에게 원시적으로 귀속</mark>되며, "을"은 포트폴리오 등 어떠한 용도로도 이를 활용할 수 없다.
              </p>
            </div>

            <!-- 제5조 (위험 - 빨간색 하이라이트) -->
            <div id="doc-clause-5" onclick="focusClause(5)" class="p-3.5 rounded-xl bg-red-50/90 border-l-4 border-red-600 cursor-pointer transition">
              <div class="flex items-center justify-between mb-1">
                <p class="font-bold text-red-950">제5조 (계약 해지 및 손해배상)</p>
                <span class="text-[11px] font-bold px-2 py-0.5 rounded bg-red-600 text-white">독소 조항 (위험)</span>
              </div>
              <p class="text-slate-800">
                "을"의 귀책사유로 납품이 1일이라도 지연될 경우 "갑"은 즉시 계약을 해지할 수 있으며, 이 경우 <mark class="bg-red-200/90 px-1 rounded font-semibold">"을"은 기수령한 선금 전액 반환은 물론 총 계약금액의 300%에 해당하는 위약벌을 즉시 배상</mark>하여야 한다.
              </p>
            </div>
          </div>
        </div>

        <!-- 우측 패널: AI 조항별 쉬운 언어 풀이 & 수정 제안 카드 리스트 (7컬럼) -->
        <div class="lg:col-span-7 space-y-4">
          <!-- 필터 버튼 바 -->
          <div class="bg-white rounded-2xl border border-slate-200 p-3 flex flex-wrap items-center justify-between gap-2 shadow-sm">
            <div class="flex flex-wrap items-center gap-1.5" id="filter-pills">
              <button onclick="filterClauses('all')" class="filter-pill active-pill px-3.5 py-1.5 rounded-xl text-xs font-bold bg-navy-800 text-white transition">
                전체 조항 (5)
              </button>
              <button onclick="filterClauses('danger')" class="filter-pill px-3.5 py-1.5 rounded-xl text-xs font-bold bg-red-50 text-red-700 hover:bg-red-100 transition">
                🚨 위험 · 독소 조항 (2)
              </button>
              <button onclick="filterClauses('warning')" class="filter-pill px-3.5 py-1.5 rounded-xl text-xs font-bold bg-amber-50 text-amber-700 hover:bg-amber-100 transition">
                ⚠️ 주의 필요 (1)
              </button>
              <button onclick="filterClauses('safe')" class="filter-pill px-3.5 py-1.5 rounded-xl text-xs font-bold bg-emerald-50 text-emerald-700 hover:bg-emerald-100 transition">
                ✅ 안전 조항 (2)
              </button>
            </div>
            <span class="text-xs text-slate-400 px-2">위험도순 자동 정렬됨</span>
          </div>

          <!-- 분석 카드 컨테이너 -->
          <div id="analysis-cards-container" class="space-y-4 max-h-[620px] overflow-y-auto pr-1">
            
            <!-- 카드 1: 제4조 (위험) -->
            <article id="card-clause-4" data-level="danger" onclick="focusClause(4)" class="analysis-card bg-white rounded-2xl border-2 border-red-200 p-5 shadow-sm transition cursor-pointer">
              <div class="flex items-center justify-between gap-2 mb-3">
                <div class="flex items-center gap-2">
                  <span class="px-2.5 py-1 rounded-lg bg-red-600 text-white text-xs font-extrabold">위험 · 독소 조항</span>
                  <h4 class="font-extrabold text-navy-900 text-base">제4조 (지식재산권 및 저작권의 귀속)</h4>
                </div>
                <span class="text-xs font-semibold text-red-600">우선 확인 #1</span>
              </div>

              <!-- 일상 언어 번역 박스 -->
              <div class="bg-slate-50 rounded-xl p-4 mb-3 border border-slate-200/80">
                <div class="text-xs font-extrabold text-emerald-700 mb-1 flex items-center gap-1">
                  <span>💬 쉬운 일상 언어 풀이</span>
                </div>
                <p class="text-sm text-slate-800 font-medium leading-relaxed">
                  "회사가 돈을 아직 안 줬더라도, 내가 만든 디자인은 물론 <strong>탈락한 시안까지 모든 저작권이 회사로 넘어갑니다.</strong> 심지어 내 개인 포트폴리오에도 이 작업을 올릴 수 없게 막아놓은 조항이에요."
                </p>
              </div>

              <!-- 판단 근거 및 실질적 영향 -->
              <div class="mb-4 text-xs text-slate-600 space-y-1">
                <p><strong class="text-navy-900">• 불이익 영향:</strong> 잔금 미지급 시에도 저작권을 주장할 수 없으며, 프리랜서의 핵심 영업 자산인 포트폴리오 활용이 원천 차단됩니다.</p>
                <p><strong class="text-navy-900">• AI 판단 근거:</strong> 문화체육관광부 「창작물 표준계약서」 제10조(잔금 지급 완료 시 저작권 이전 및 포트폴리오 활용 허용 원칙) 위배</p>
              </div>

              <!-- 수정 권고 문구 & 복사 버튼 -->
              <div class="bg-emerald-50/70 border border-emerald-200 rounded-xl p-3.5">
                <div class="flex items-center justify-between mb-1.5">
                  <span class="text-xs font-bold text-emerald-800">✨ 클로파이 추천 수정 문구</span>
                  <button type="button" onclick="event.stopPropagation(); copySuggestedText('suggest-4');" class="px-2.5 py-1 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold transition flex items-center gap-1">
                    <span>📋 문구 복사</span>
                  </button>
                </div>
                <p id="suggest-4" class="text-xs text-slate-700 leading-relaxed font-medium">
                  "최종 채택된 산출물의 저작재산권은 '갑'이 용역 대금 전액을 지급한 시점에 '갑'에게 이전된다. 미채택 시안의 권리는 '을'에게 유보되며, '을'은 본인의 포트폴리오 목적으로 산출물을 활용할 수 있다."
                </p>
              </div>
            </article>

            <!-- 카드 2: 제5조 (위험) -->
            <article id="card-clause-5" data-level="danger" onclick="focusClause(5)" class="analysis-card bg-white rounded-2xl border-2 border-red-200 p-5 shadow-sm transition cursor-pointer">
              <div class="flex items-center justify-between gap-2 mb-3">
                <div class="flex items-center gap-2">
                  <span class="px-2.5 py-1 rounded-lg bg-red-600 text-white text-xs font-extrabold">위험 · 독소 조항</span>
                  <h4 class="font-extrabold text-navy-900 text-base">제5조 (계약 해지 및 손해배상)</h4>
                </div>
                <span class="text-xs font-semibold text-red-600">우선 확인 #2</span>
              </div>

              <div class="bg-slate-50 rounded-xl p-4 mb-3 border border-slate-200/80">
                <div class="text-xs font-extrabold text-emerald-700 mb-1">💬 쉬운 일상 언어 풀이</div>
                <p class="text-sm text-slate-800 font-medium leading-relaxed">
                  "마감이 <strong>단 하루만 늦어져도 계약이 바로 취소</strong>되고, 받은 선금을 돌려주는 것은 물론 <strong>총 계약금의 3배(1,200만 원)를 벌금으로 물어내야</strong> 하는 매우 위험한 조항입니다."
                </p>
              </div>

              <div class="mb-4 text-xs text-slate-600 space-y-1">
                <p><strong class="text-navy-900">• 불이익 영향:</strong> 실제 손해액 입증 없이 계약금의 300%라는 과도한 위약벌을 부과하여 심각한 금전적 피해를 초래할 수 있습니다.</p>
                <p><strong class="text-navy-900">• AI 판단 근거:</strong> 민법 제398조(손해배상액의 예정 감액 기준) 및 공정거래위원회 불공정약관 심사지침(통상 지체상금률 1일당 0.1~0.3% 수준) 초과</p>
              </div>

              <div class="bg-emerald-50/70 border border-emerald-200 rounded-xl p-3.5">
                <div class="flex items-center justify-between mb-1.5">
                  <span class="text-xs font-bold text-emerald-800">✨ 클로파이 추천 수정 문구</span>
                  <button type="button" onclick="event.stopPropagation(); copySuggestedText('suggest-5');" class="px-2.5 py-1 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold transition flex items-center gap-1">
                    <span>📋 문구 복사</span>
                  </button>
                </div>
                <p id="suggest-5" class="text-xs text-slate-700 leading-relaxed font-medium">
                  "'을'의 귀책사유로 납품이 지연될 경우 지체일수 1일당 총 계약금액의 0.2%에 해당하는 지체상금을 부과하며, 시정 최고 기간(7일) 경과 후에도 이행되지 않을 시 계약을 해지할 수 있다."
                </p>
              </div>
            </article>

            <!-- 카드 3: 제2조 (주의) -->
            <article id="card-clause-2" data-level="warning" onclick="focusClause(2)" class="analysis-card bg-white rounded-2xl border border-amber-300 p-5 shadow-sm transition cursor-pointer">
              <div class="flex items-center justify-between gap-2 mb-3">
                <div class="flex items-center gap-2">
                  <span class="px-2.5 py-1 rounded-lg bg-amber-500 text-white text-xs font-extrabold">주의 필요</span>
                  <h4 class="font-extrabold text-navy-900 text-base">제2조 (수정 요청 및 검수)</h4>
                </div>
                <span class="text-xs font-semibold text-amber-700">수정 권장</span>
              </div>

              <div class="bg-slate-50 rounded-xl p-4 mb-3 border border-slate-200/80">
                <div class="text-xs font-extrabold text-emerald-700 mb-1">💬 쉬운 일상 언어 풀이</div>
                <p class="text-sm text-slate-800 font-medium leading-relaxed">
                  "회사가 마음에 든다고 할 때까지 <strong>추가 비용 없이 무한정 디자인을 수정</strong>해 줘야 하고, 회사가 검수를 미루면 잔금 받는 날도 계속 뒤로 밀립니다."
                </p>
              </div>

              <div class="bg-emerald-50/70 border border-emerald-200 rounded-xl p-3.5">
                <div class="flex items-center justify-between mb-1.5">
                  <span class="text-xs font-bold text-emerald-800">✨ 클로파이 추천 수정 문구</span>
                  <button type="button" onclick="event.stopPropagation(); copySuggestedText('suggest-2');" class="px-2.5 py-1 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold transition">
                    <span>📋 문구 복사</span>
                  </button>
                </div>
                <p id="suggest-2" class="text-xs text-slate-700 leading-relaxed font-medium">
                  "무상 수정은 기본 3회 이내로 제한하며, 초과 수정 및 기획 변경 시 별도 협의된 추가 비용을 지급한다. 납품 후 5영업일 이내 이의 제기가 없으면 검수가 완료된 것으로 본다."
                </p>
              </div>
            </article>

            <!-- 카드 4 & 5: 제1조, 제3조 (안전) -->
            <article id="card-clause-3" data-level="safe" onclick="focusClause(3)" class="analysis-card bg-white rounded-2xl border border-slate-200 p-5 shadow-sm transition cursor-pointer">
              <div class="flex items-center gap-2 mb-2">
                <span class="px-2.5 py-1 rounded-lg bg-emerald-100 text-emerald-800 text-xs font-extrabold">안전 조항</span>
                <h4 class="font-extrabold text-navy-900 text-base">제3조 (용역 대금 및 지급 방법)</h4>
              </div>
              <p class="text-sm text-slate-600">
                선금(50%)과 잔금(50%) 비율 및 납품 후 7일 이내 지급 기한이 명확히 기재되어 있어 표준적인 거래 조건에 부합합니다.
              </p>
            </article>

            <article id="card-clause-1" data-level="safe" onclick="focusClause(1)" class="analysis-card bg-white rounded-2xl border border-slate-200 p-5 shadow-sm transition cursor-pointer">
              <div class="flex items-center gap-2 mb-2">
                <span class="px-2.5 py-1 rounded-lg bg-emerald-100 text-emerald-800 text-xs font-extrabold">안전 조항</span>
                <h4 class="font-extrabold text-navy-900 text-base">제1조 (계약의 목적 및 범위)</h4>
              </div>
              <p class="text-sm text-slate-600">
                용역의 대상과 목적물이 구체적으로 명시되어 있어 추후 과업 범위 분쟁 소지가 낮습니다.
              </p>
            </article>

          </div>

          <!-- 하단 전문가 연결 CTA & AI 한계 명시 박스 (행동규범 필수 반영) -->
          <div class="bg-navy-900 text-white rounded-2xl p-5 shadow-md">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
              <div>
                <div class="text-xs font-bold text-emerald-400 mb-1">불확실한 내용은 전문가 확인을 안내합니다</div>
                <h4 class="text-base font-bold">법적 효력이 있는 계약서 수정·검토가 필요하신가요?</h4>
                <p class="text-xs text-slate-300 mt-0.5">클로파이 제휴 법조회사(변호사·노무사)가 현재 리포트를 바탕으로 1:1 심층 자문을 제공합니다.</p>
              </div>
              <button onclick="openExpertModal()" class="shrink-0 px-5 py-3 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white text-sm font-extrabold shadow transition">
                ⚖️ 제휴 법조회사 상담 연결
              </button>
            </div>
            <div class="mt-4 pt-3 border-t border-slate-700/80 text-[11px] text-slate-400 leading-relaxed">
              ※ <strong>AI 분석 한계 안내:</strong> 본 검토 결과는 표준계약서 및 판례 데이터를 학습한 AI가 계약 당사자의 이해를 돕기 위해 제공하는 참고 자료이며, 변호사법상 공식 법률 자문이나 법적 효력을 대신하지 않습니다.
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- VIEW 3: 표준계약서 라이브러리 -->
    <!-- ===================================================================== -->
    <section id="view-library" class="view-section hidden max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
      <div class="mb-8">
        <h2 class="text-2xl sm:text-3xl font-extrabold text-navy-900 mb-2">표준계약서 라이브러리</h2>
        <p class="text-slate-600 text-sm sm:text-base">정부 부처(고용노동부·법무부·문체부·공정위) 공식 표준계약서 양식과 계약 전 필수 체크포인트를 확인하세요.</p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-3">
              <span class="px-3 py-1 rounded-full bg-blue-50 text-blue-700 text-xs font-bold">고용노동부 표준</span>
              <span class="text-xs text-slate-400">2026 최신 개정판</span>
            </div>
            <h3 class="text-lg font-extrabold text-navy-900 mb-2">표준근로계약서 (단시간·아르바이트 포함)</h3>
            <p class="text-sm text-slate-600 mb-4">사회초년생과 대학생을 위한 필수 양식입니다. 최저임금 준수 여부, 주휴수당 포함 여부, 휴게시간 명시를 반드시 확인하세요.</p>
          </div>
          <div class="flex items-center justify-between pt-4 border-t border-slate-100">
            <span class="text-xs font-semibold text-emerald-700">✓ 독소 조항 0% 안전 검증 양식</span>
            <button onclick="showToast('표준근로계약서(HWP/PDF) 양식이 다운로드되었습니다.')" class="px-4 py-2 rounded-xl bg-navy-800 hover:bg-navy-900 text-white text-xs font-bold transition">
              양식 다운로드
            </button>
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-3">
              <span class="px-3 py-1 rounded-full bg-emerald-50 text-emerald-700 text-xs font-bold">문화체육관광부 표준</span>
              <span class="text-xs text-slate-400">1인 사업자 추천</span>
            </div>
            <h3 class="text-lg font-extrabold text-navy-900 mb-2">프리랜서(창작·디자인·IT) 용역 표준계약서</h3>
            <p class="text-sm text-slate-600 mb-4">무제한 수정 요구 방지, 잔금 지급 시 저작권 이전 원칙, 합리적인 지체상금 상한선이 반영된 공정 계약서입니다.</p>
          </div>
          <div class="flex items-center justify-between pt-4 border-t border-slate-100">
            <span class="text-xs font-semibold text-emerald-700">✓ 독소 조항 0% 안전 검증 양식</span>
            <button onclick="showToast('프리랜서 용역 표준계약서 양식이 다운로드되었습니다.')" class="px-4 py-2 rounded-xl bg-navy-800 hover:bg-navy-900 text-white text-xs font-bold transition">
              양식 다운로드
            </button>
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-3">
              <span class="px-3 py-1 rounded-full bg-amber-50 text-amber-700 text-xs font-bold">법무부·국토부 표준</span>
              <span class="text-xs text-slate-400">전월세 사기 예방</span>
            </div>
            <h3 class="text-lg font-extrabold text-navy-900 mb-2">주택임대차표준계약서 (전세·월세 특약 포함)</h3>
            <p class="text-sm text-slate-600 mb-4">선순위 권리관계 확인, 전세보증보험 가입 특약, 임대인 국세·지방세 완납 증명 특약이 포함된 안전 양식입니다.</p>
          </div>
          <div class="flex items-center justify-between pt-4 border-t border-slate-100">
            <span class="text-xs font-semibold text-emerald-700">✓ 전세사기 예방 필수 특약 수록</span>
            <button onclick="showToast('주택임대차표준계약서 양식이 다운로드되었습니다.')" class="px-4 py-2 rounded-xl bg-navy-800 hover:bg-navy-900 text-white text-xs font-bold transition">
              양식 다운로드
            </button>
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-3">
              <span class="px-3 py-1 rounded-full bg-purple-50 text-purple-700 text-xs font-bold">공정거래위원회 표준</span>
              <span class="text-xs text-slate-400">소상공인·B2B</span>
            </div>
            <h3 class="text-lg font-extrabold text-navy-900 mb-2">소상공인 물품공급 및 가맹사업 표준계약서</h3>
            <p class="text-sm text-slate-600 mb-4">일방적인 계약 해지 통보 제한, 필수품목 강매 금지, 영업지역 보호 조항이 담긴 소상공인 보호 표준 양식입니다.</p>
          </div>
          <div class="flex items-center justify-between pt-4 border-t border-slate-100">
            <span class="text-xs font-semibold text-emerald-700">✓ 소상공인 불공정 거래 방지</span>
            <button onclick="showToast('소상공인 표준계약서 양식이 다운로드되었습니다.')" class="px-4 py-2 rounded-xl bg-navy-800 hover:bg-navy-900 text-white text-xs font-bold transition">
              양식 다운로드
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- ===================================================================== -->
    <!-- VIEW 4: 마이페이지 (내 계약서 보관함 및 원클릭 영구 파기) -->
    <!-- ===================================================================== -->
    <section id="view-vault" class="view-section hidden max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-8">
        <div>
          <h2 class="text-2xl sm:text-3xl font-extrabold text-navy-900 mb-1">내 계약서 보관함 (보안 금고)</h2>
          <p class="text-sm text-slate-600">모든 문서는 암호화 및 개인정보 마스킹 상태로 보관되며, 언제든 원클릭으로 영구 파기할 수 있습니다.</p>
        </div>
        <button onclick="switchView('home')" class="px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-bold shadow-sm transition">
          + 새 계약서 검토하기
        </button>
      </div>

      <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-slate-50 border-b border-slate-200 text-xs font-bold text-slate-500 uppercase">
                <th class="py-3.5 px-5">계약서 파일명</th>
                <th class="py-3.5 px-4">분야</th>
                <th class="py-3.5 px-4">안전도 점수</th>
                <th class="py-3.5 px-4">보안 처리</th>
                <th class="py-3.5 px-5 text-right">리포트 및 데이터 파기</th>
              </tr>
            </thead>
            <tbody id="vault-table-body" class="divide-y divide-slate-100 text-sm">
              <tr id="vault-row-1" class="hover:bg-slate-50/80 transition">
                <td class="py-4 px-5 font-bold text-navy-900">2026_웹사이트_UI디자인_용역계약서.pdf</td>
                <td class="py-4 px-4"><span class="px-2.5 py-1 rounded-md bg-emerald-50 text-emerald-700 text-xs font-bold">프리랜서 용역</span></td>
                <td class="py-4 px-4"><span class="font-extrabold text-amber-600">58점</span> <span class="text-xs text-slate-400">(독소 2건)</span></td>
                <td class="py-4 px-4 text-xs text-emerald-700 font-semibold">🔒 비식별화 완료</td>
                <td class="py-4 px-5 text-right space-x-2">
                  <button onclick="switchView('analysis')" class="px-3 py-1.5 rounded-lg bg-navy-800 text-white text-xs font-bold hover:bg-navy-900">리포트 보기</button>
                  <button onclick="deleteVaultRow('vault-row-1')" class="px-3 py-1.5 rounded-lg bg-red-50 text-red-600 border border-red-200 text-xs font-bold hover:bg-red-100">즉시 영구 파기</button>
                </td>
              </tr>
              <tr id="vault-row-2" class="hover:bg-slate-50/80 transition">
                <td class="py-4 px-5 font-bold text-navy-900">안산시_상록구_원룸_월세임대차계약서.pdf</td>
                <td class="py-4 px-4"><span class="px-2.5 py-1 rounded-md bg-blue-50 text-blue-700 text-xs font-bold">부동산 임대차</span></td>
                <td class="py-4 px-4"><span class="font-extrabold text-emerald-600">92점</span> <span class="text-xs text-slate-400">(안전)</span></td>
                <td class="py-4 px-4 text-xs text-emerald-700 font-semibold">🔒 비식별화 완료</td>
                <td class="py-4 px-5 text-right space-x-2">
                  <button onclick="switchView('analysis')" class="px-3 py-1.5 rounded-lg bg-navy-800 text-white text-xs font-bold hover:bg-navy-900">리포트 보기</button>
                  <button onclick="deleteVaultRow('vault-row-2')" class="px-3 py-1.5 rounded-lg bg-red-50 text-red-600 border border-red-200 text-xs font-bold hover:bg-red-100">즉시 영구 파기</button>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

  </main>

  <!-- ===================================================================== -->
  <!-- 공통 푸터 (행동규범 AI 한계 고지 상시 노출) -->
  <!-- ===================================================================== -->
  <footer class="bg-white border-t border-slate-200 py-8 mt-12">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-start md:items-center justify-between gap-4 text-xs text-slate-500">
      <div>
        <div class="font-extrabold text-navy-900 text-sm mb-1">Clofy 클로파이 | 누구나 계약을 명확히 이해하고 권리를 지키는 플랫폼</div>
        <p>※ 본 서비스의 AI 분석 결과는 계약 당사자의 이해를 돕기 위한 참고용 정보이며, 변호사법상 공식 법률 자문을 대신하지 않습니다.</p>
      </div>
      <div class="flex items-center gap-4 shrink-0 font-semibold">
        <span>개인정보처리방침</span>
        <span>보안 원칙 안내</span>
        <span>제휴 법조회사 안내</span>
      </div>
    </div>
  </footer>

  <!-- ===================================================================== -->
  <!-- 로딩 오버레이 모달 (AI 분석 시뮬레이션) -->
  <!-- ===================================================================== -->
  <div id="loading-overlay" class="fixed inset-0 z-50 hidden bg-navy-900/70 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-8 text-center shadow-2xl">
      <div class="w-16 h-16 mx-auto mb-5 rounded-2xl bg-emerald-50 text-emerald-600 flex items-center justify-center animate-soft-pulse">
        <svg class="w-9 h-9 animate-spin" fill="none" viewBox="0 0 24 24">
          <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
          <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4z"></path>
        </svg>
      </div>
      <h3 class="text-xl font-extrabold text-navy-900 mb-2">AI가 계약서를 정밀 분석하고 있습니다</h3>
      <p id="loading-step-text" class="text-sm text-emerald-700 font-semibold mb-4">1/3 단계: 주민번호·계좌번호 자동 비식별화 처리 중...</p>
      <div class="w-full bg-slate-100 h-2 rounded-full overflow-hidden">
        <div id="loading-bar" class="bg-emerald-600 h-full rounded-full transition-all duration-500" style="width: 30%"></div>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- 제휴 법조회사 1:1 상담 연결 모달 -->
  <!-- ===================================================================== -->
  <div id="expert-modal" class="fixed inset-0 z-50 hidden bg-navy-900/70 backdrop-blur-sm flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-lg w-full p-6 sm:p-8 shadow-2xl">
      <div class="flex items-center justify-between mb-4">
        <span class="px-3 py-1 rounded-full bg-emerald-50 text-emerald-700 text-xs font-bold">제휴 법조회사 원스톱 연계</span>
        <button onclick="closeExpertModal()" class="text-slate-400 hover:text-slate-700 font-bold text-lg">✕</button>
      </div>
      <h3 class="text-xl font-extrabold text-navy-900 mb-2">전문 변호사·노무사 1:1 심층 검토 신청</h3>
      <p class="text-sm text-slate-600 mb-5">
        AI가 탐지한 <strong>독소 조항 2건</strong> 리포트를 제휴 법조회사 전문가에게 전달하여, 법적 효력이 있는 수정 계약서 검토를 받으실 수 있습니다.
      </p>
      <div class="space-y-3 mb-6">
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">희망 상담 분야</label>
          <select class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm font-medium focus:outline-none focus:border-emerald-600">
            <option>IT·디자인 프리랜서 용역/저작권 전문 변호사</option>
            <option>임금체불·근로계약 전문 공인노무사</option>
            <option>부동산 임대차·전세보증 전문 변호사</option>
          </select>
        </div>
        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">연락받으실 이메일 또는 휴대폰 번호</label>
          <input type="text" placeholder="예: clofy_user@example.com" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:border-emerald-600" />
        </div>
      </div>
      <div class="flex gap-2.5">
        <button onclick="closeExpertModal()" class="flex-1 py-3 rounded-xl border border-slate-200 text-slate-600 text-sm font-bold hover:bg-slate-50">취소</button>
        <button onclick="submitExpertRequest()" class="flex-1 py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-sm font-extrabold shadow">상담 신청 완료</button>
      </div>
    </div>
  </div>

  <!-- ===================================================================== -->
  <!-- 알림 토스트 메시지 (alert() 대체용) -->
  <!-- ===================================================================== -->
  <div id="toast-box" class="fixed bottom-6 right-6 z-50 hidden transform transition-all duration-300">
    <div class="bg-navy-900 text-white px-5 py-3.5 rounded-2xl shadow-xl border border-slate-700 flex items-center gap-2.5 text-sm font-semibold">
      <span class="text-emerald-400">✓</span>
      <span id="toast-message">알림 메시지</span>
    </div>
  </div>

  <!-- 인터랙션 스크립트 -->
  <script>
    // 뷰 전환 함수
    function switchView(viewName) {
      document.querySelectorAll('.view-section').forEach(el => el.classList.add('hidden'));
      const target = document.getElementById('view-' + viewName);
      if (target) target.classList.remove('hidden');

      // 상단 네비게이션 버튼 스타일 동기화
      document.querySelectorAll('.nav-btn').forEach(btn => {
        btn.classList.remove('bg-white', 'text-navy-900', 'shadow-sm');
        btn.classList.add('text-slate-600');
      });
      const activeNav = document.getElementById('nav-' + viewName);
      if (activeNav) {
        activeNav.classList.add('bg-white', 'text-navy-900', 'shadow-sm');
        activeNav.classList.remove('text-slate-600');
      }
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // 계약 유형 탭 선택
    function selectContractType(btn, typeName) {
      document.querySelectorAll('.type-tab').forEach(tab => {
        tab.classList.remove('border-2', 'border-emerald-600', 'bg-emerald-50/70', 'text-emerald-800', 'font-bold');
        tab.classList.add('border', 'border-slate-200', 'bg-white', 'text-slate-600', 'font-semibold');
      });
      btn.classList.remove('border', 'border-slate-200', 'bg-white', 'text-slate-600', 'font-semibold');
      btn.classList.add('border-2', 'border-emerald-600', 'bg-emerald-50/70', 'text-emerald-800', 'font-bold');
      showToast(`'${typeName}' 기준 AI 검토 엔진이 선택되었습니다.`);
    }

    // 샘플 계약서 AI 분석 로딩 시뮬레이션 후 뷰어 전환
    function startDemoAnalysis() {
      const overlay = document.getElementById('loading-overlay');
      const stepText = document.getElementById('loading-step-text');
      const bar = document.getElementById('loading-bar');

      overlay.classList.remove('hidden');
      stepText.textContent = '1/3 단계: 주민번호·계좌번호 자동 비식별화 처리 중...';
      bar.style.width = '35%';

      setTimeout(() => {
        stepText.textContent = '2/3 단계: 표준계약서 및 판례 데이터 기반 독소 조항 탐지 중...';
        bar.style.width = '75%';
      }, 650);

      setTimeout(() => {
        stepText.textContent = '3/3 단계: 어려운 법률 용어를 일상 언어로 번역 완료!';
        bar.style.width = '100%';
      }, 1300);

      setTimeout(() => {
        overlay.classList.add('hidden');
        switchView('analysis');
        showToast('AI 계약서 분석이 완료되었습니다. 독소 조항 2건을 확인하세요.');
      }, 1750);
    }

    // 좌측 원문 조항 <-> 우측 AI 분석 카드 하이라이트 연동
    function focusClause(clauseNum) {
      document.querySelectorAll('[id^="doc-clause-"], [id^="card-clause-"]').forEach(el => {
        el.classList.remove('clause-highlight-active');
      });

      const docEl = document.getElementById('doc-clause-' + clauseNum);
      const cardEl = document.getElementById('card-clause-' + clauseNum);

      if (docEl) {
        docEl.classList.add('clause-highlight-active');
        docEl.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
      }
      if (cardEl) {
        cardEl.classList.remove('hidden');
        cardEl.classList.add('clause-highlight-active');
        cardEl.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
      }
    }

    // 우측 조항 위험도 필터링
    function filterClauses(level) {
      document.querySelectorAll('.analysis-card').forEach(card => {
        if (level === 'all' || card.dataset.level === level) {
          card.classList.remove('hidden');
        } else {
          card.classList.add('hidden');
        }
      });
    }

    // 추천 수정 문구 클립보드 복사 (iFrame 호환 execCommand 사용)
    function copySuggestedText(elementId) {
      const text = document.getElementById(elementId).innerText;
      const tempTextarea = document.createElement('textarea');
      tempTextarea.value = text;
      document.body.appendChild(tempTextarea);
      tempTextarea.select();
      document.execCommand('copy');
      document.body.removeChild(tempTextarea);
      showToast('수정 권고 문구가 클립보드에 복사되었습니다!');
    }

    // 전문가 상담 모달 제어
    function openExpertModal() {
      document.getElementById('expert-modal').classList.remove('hidden');
    }
    function closeExpertModal() {
      document.getElementById('expert-modal').classList.add('hidden');
    }
    function submitExpertRequest() {
      closeExpertModal();
      showToast('제휴 법조회사 1:1 심층 상담 신청이 접수되었습니다.');
    }

    // 보관함 문서 즉시 영구 파기 시연
    function deleteVaultRow(rowId) {
      const row = document.getElementById(rowId);
      if (row) {
        row.style.opacity = '0';
        setTimeout(() => {
          row.remove();
          showToast('선택한 계약서와 개인정보 데이터가 서버에서 영구 파기되었습니다.');
        }, 250);
      }
    }

    // 토스트 알림 표시
    let toastTimer;
    function showToast(msg) {
      const box = document.getElementById('toast-box');
      const msgEl = document.getElementById('toast-message');
      msgEl.textContent = msg;
      box.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        box.classList.add('hidden');
      }, 3000);
    }
  </script>
</body>
</html>
