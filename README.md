<!DOCTYPE html>

<html class="scroll-smooth" lang="en"><head>
<meta charset="utf-8"/>
<meta content="width=device-width, initial-scale=1.0" name="viewport"/>
<title>Digital &amp; Tech Services — Instant M-Pesa Ordering</title>
<link href="https://fonts.googleapis.com" rel="preconnect"/>
<link crossorigin="" href="https://fonts.gstatic.com" rel="preconnect"/>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&amp;family=Plus+Jakarta+Sans:wght@600;700&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=swap" rel="stylesheet"/>
<script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
<script id="tailwind-config">
    tailwind.config = {
      darkMode: "class",
      theme: {
        extend: {
          "colors": {
            "surface-container-high": "#e2e7ff",
            "inverse-on-surface": "#eef0ff",
            "surface-dim": "#d2d9f4",
            "surface": "#faf8ff",
            "secondary-fixed": "#cce5ff",
            "primary": "#006d38",
            "on-background": "#131b2e",
            "primary-container": "#00a859",
            "on-primary-container": "#003317",
            "surface-container-low": "#f2f3ff",
            "secondary": "#006398",
            "tertiary": "#a93249",
            "tertiary-fixed-dim": "#ffb2b9",
            "on-surface-variant": "#3d4a3f",
            "on-tertiary-fixed-variant": "#891833",
            "primary-fixed-dim": "#59df89",
            "on-error": "#ffffff",
            "outline-variant": "#bccabc",
            "surface-container": "#eaedff",
            "on-secondary": "#ffffff",
            "error-container": "#ffdad6",
            "on-error-container": "#93000a",
            "surface-container-highest": "#dae2fd",
            "tertiary-container": "#ed657a",
            "outline": "#6d7b6e",
            "background": "#faf8ff",
            "inverse-primary": "#59df89",
            "error": "#ba1a1a",
            "primary-fixed": "#77fca3",
            "on-surface": "#131b2e",
            "surface-bright": "#faf8ff",
            "secondary-container": "#5bb8fe",
            "on-primary-fixed-variant": "#005228",
            "on-secondary-fixed-variant": "#004b73",
            "tertiary-fixed": "#ffdadc",
            "on-tertiary": "#ffffff",
            "surface-container-lowest": "#ffffff",
            "on-tertiary-container": "#5d001b",
            "on-secondary-container": "#00476e",
            "inverse-surface": "#283044",
            "on-secondary-fixed": "#001d31",
            "on-primary": "#ffffff",
            "secondary-fixed-dim": "#93ccff",
            "on-primary-fixed": "#00210d",
            "surface-variant": "#dae2fd",
            "on-tertiary-fixed": "#400010",
            "surface-tint": "#006d38"
          },
          "borderRadius": {
            "DEFAULT": "0.25rem",
            "lg": "0.5rem",
            "xl": "0.75rem",
            "full": "9999px"
          },
          "spacing": {
            "margin": "1rem",
            "space-xs": "0.25rem",
            "space-sm": "0.5rem",
            "gutter": "1rem",
            "space-xl": "2rem",
            "space-md": "1rem",
            "space-lg": "1.5rem"
          },
          "fontFamily": {
            "body-sm": [
              "Inter"
            ],
            "headline-md": [
              "Plus Jakarta Sans"
            ],
            "body-lg": [
              "Inter"
            ],
            "headline-sm": [
              "Plus Jakarta Sans"
            ],
            "headline-lg-mobile": [
              "Plus Jakarta Sans"
            ],
            "label-lg": [
              "Inter"
            ],
            "body-md": [
              "Inter"
            ],
            "label-md": [
              "Inter"
            ],
            "title-md": [
              "Inter"
            ],
            "title-lg": [
              "Plus Jakarta Sans"
            ],
            "label-sm": [
              "Inter"
            ],
            "headline-lg": [
              "Plus Jakarta Sans"
            ]
          },
          "fontSize": {
            "body-sm": [
              "13px",
              {
                "lineHeight": "18px",
                "fontWeight": "400"
              }
            ],
            "headline-md": [
              "24px",
              {
                "lineHeight": "32px",
                "letterSpacing": "-0.015em",
                "fontWeight": "700"
              }
            ],
            "body-lg": [
              "16px",
              {
                "lineHeight": "24px",
                "fontWeight": "400"
              }
            ],
            "headline-sm": [
              "20px",
              {
                "lineHeight": "28px",
                "letterSpacing": "-0.01em",
                "fontWeight": "600"
              }
            ],
            "headline-lg-mobile": [
              "26px",
              {
                "lineHeight": "34px",
                "letterSpacing": "-0.02em",
                "fontWeight": "700"
              }
            ],
            "label-lg": [
              "14px",
              {
                "lineHeight": "20px",
                "fontWeight": "600"
              }
            ],
            "body-md": [
              "14px",
              {
                "lineHeight": "20px",
                "fontWeight": "400"
              }
            ],
            "label-md": [
              "12px",
              {
                "lineHeight": "16px",
                "letterSpacing": "0.02em",
                "fontWeight": "600"
              }
            ],
            "title-md": [
              "16px",
              {
                "lineHeight": "24px",
                "fontWeight": "600"
              }
            ],
            "title-lg": [
              "18px",
              {
                "lineHeight": "26px",
                "fontWeight": "600"
              }
            ],
            "label-sm": [
              "11px",
              {
                "lineHeight": "14px",
                "letterSpacing": "0.03em",
                "fontWeight": "500"
              }
            ],
            "headline-lg": [
              "32px",
              {
                "lineHeight": "40px",
                "letterSpacing": "-0.02em",
                "fontWeight": "700"
              }
            ]
          }
        },
      },
    }
  </script>
</head>
<body class="bg-background text-on-background font-body-md text-body-md antialiased min-h-screen flex flex-col">
<!-- TopAppBar -->
<header class="docked full-width top-0 sticky z-50 border-b border-outline-variant bg-surface-container-lowest">
<div class="flex justify-between items-center w-full px-4 py-3 max-w-7xl mx-auto">
<a class="flex items-center gap-2.5 active:scale-[0.98] transition-all duration-150" href="#">
<span class="material-symbols-outlined text-primary text-[24px]">design_services</span>
<span class="text-title-lg font-title-lg font-bold text-on-surface tracking-tight">Digital &amp; Tech Services</span>
</a>
<button class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-primary-container/10 text-primary font-label-md text-label-md tabular-nums hover:bg-primary-container/20 active:scale-[0.98] transition-all duration-150" onclick="copyTillNumber()" title="Click to copy Till Number" type="button">
<span class="material-symbols-outlined text-[16px]">verified</span>
<span>Till: 6992828</span>
</button>
</div>
</header>
<main class="flex-1 w-full max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8 space-y-8">
<!-- Hero / Intro Banner -->
<section class="bg-surface-container-lowest border border-outline-variant rounded-xl p-5 sm:p-8">
<div class="max-w-3xl space-y-3">
<div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-primary-container/10 text-primary font-label-md text-label-md">
<span class="material-symbols-outlined text-[16px]">bolt</span>
<span>Instant M-Pesa Checkout</span>
</div>
<h1 class="font-headline-lg-mobile text-headline-lg-mobile sm:font-headline-lg sm:text-headline-lg text-on-surface">
          Order Your Service &amp; Pay Instantly
        </h1>
<p class="font-body-lg text-body-lg text-on-surface-variant">
          Select any service below to open My OneApp with the exact amount pre-filled, or scan the M-Pesa Till QR code.
        </p>
</div>
<!-- Quick Category Jump Pills -->
<div aria-label="Service Categories" class="mt-6 flex flex-wrap items-center gap-2" role="tablist">
<button class="filter-pill px-4 py-2 rounded-full font-label-lg text-label-lg bg-primary-container text-on-primary transition-all duration-150 active:scale-[0.98]" data-filter="all" onclick="filterServices('all')" type="button">
          All Services
        </button>
<button class="filter-pill px-4 py-2 rounded-full font-label-lg text-label-lg bg-surface-container-low text-on-surface-variant border border-outline-variant hover:bg-surface-container transition-all duration-150 active:scale-[0.98]" data-filter="design" onclick="filterServices('design')" type="button">
          Design &amp; Branding
        </button>
<button class="filter-pill px-4 py-2 rounded-full font-label-lg text-label-lg bg-surface-container-low text-on-surface-variant border border-outline-variant hover:bg-surface-container transition-all duration-150 active:scale-[0.98]" data-filter="tech" onclick="filterServices('tech')" type="button">
          Website &amp; Tech
        </button>
</div>
</section>
<!-- Section 1: Design & Branding Services -->
<section class="service-section space-y-4" data-category="design" id="design-branding">
<div class="flex items-center justify-between">
<div class="flex items-center gap-2">
<span class="material-symbols-outlined text-primary">palette</span>
<h2 class="font-headline-sm text-headline-sm sm:font-headline-md sm:text-headline-md text-on-surface">
            Design &amp; Branding Services
          </h2>
</div>
<span class="font-label-md text-label-md text-on-surface-variant">7 services</span>
</div>
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
<!-- 1. Poster Design -->
<article class="bg-surface-container-lowest border border-outline-variant rounded-xl p-5 flex flex-col justify-between gap-4 hover:border-primary-container transition-colors">
<div class="flex items-start justify-between gap-3">
<h3 class="font-title-lg text-title-lg text-on-surface">Poster Design</h3>
<span class="shrink-0 px-3 py-1 rounded-full bg-primary-container/10 text-primary font-title-md text-title-md tabular-nums">Ksh 350</span>
</div>
<button class="w-full min-h-[48px] px-4 py-2.5 rounded-lg bg-primary-container hover:bg-primary text-on-primary font-label-lg text-label-lg inline-flex items-center justify-center gap-2 active:scale-[0.98] transition-all duration-150" onclick="openPaymentModal('Poster Design', 350)" type="button">
<span>Order &amp; Pay</span>
<span class="material-symbols-outlined text-[18px]">arrow_forward</span>
</button>
</article>
<!-- 2. Business Logo Design -->
<article class="bg-surface-container-lowest border border-outline-variant rounded-xl p-5 flex flex-col justify-between gap-4 hover:border-primary-container transition-colors">
<div class="flex items-start justify-between gap-3">
<h3 class="font-title-lg text-title-lg text-on-surface">Business Logo Design</h3>
<span class="shrink-0 px-3 py-1 rounded-full bg-primary-container/10 text-primary font-title-md text-title-md tabular-nums">Ksh 550</span>
</div>
<button class="w-full min-h-[48px] px-4 py-2.5 rounded-lg bg-primary-container hover:bg-primary text-on-primary font-label-lg text-label-lg inline-flex items-center justify-center gap-2 active:scale-[0.98] transition-all duration-150" onclick="openPaymentModal('Business Logo Design', 550)" type="button">
<span>Order &amp; Pay</span>
<span class="material-symbols-outlined text-[18px]">arrow_forward</span>
</button>
</article>
<!-- 3. Invitation Cards -->
<article class="bg-surface-container-lowest border border-outline-variant rounded-xl p-5 flex flex-col justify-between gap-4 hover:border-primary-container transition-colors">
<div class="flex items-start justify-between gap-3">
<h3 class="font-title-lg text-title-lg text-on-surface">Invitation Cards</h3>
<span class="shrink-0 px-3 py-1 rounded-full bg-primary-container/10 text-primary font-title-md text-title-md tabular-nums">Ksh 250</span>
</div>
<button class="w-full min-h-[48px] px-4 py-2.5 rounded-lg bg-primary-container hover:bg-primary text-on-primary font-label-lg text-label-lg inline-flex items-center justify-center gap-2 active:scale-[0.98] transition-all duration-150" onclick="openPaymentModal('Invitation Cards', 250)" type="button">
<span>Order &amp; Pay</span>
<span class="material-symbols-outlined text-[18px]">arrow_forward</span>
</button>
</article>
<!-- 4. Business Cards -->
<article class="bg-surface-container-lowest border border-outline-variant rounded-xl p-5 flex flex-col justify-between gap-4 hover:border-primary-container transition-colors">
<div class="flex items-start justify-between gap-3">
<h3 class="font-title-lg text-title-lg text-on-surface">Business Cards</h3>
<span class="shrink-0 px-3 py-1 rounded-full bg-primary-container/10 text-primary font-title-md text-title-md tabular-nums">Ksh 350</span>
</div>
<button class="w-full min-h-[48px] px-4 py-2.5 rounded-lg bg-primary-container hover:bg-primary text-on-primary font-label-lg text-label-lg inline-flex items-center justify-center gap-2 active:scale-[0.98] transition-all duration-150" onclick="openPaymentModal('Business Cards', 350)" type="button">
<span>Order &amp; Pay</span>
<span class="material-symbols-outlined text-[18px]">arrow_forward</span>
</button>
</article>
<!-- 5. Social Media Posters -->
<article class="bg-surface-container-lowest border border-outline-variant rounded-xl p-5 flex flex-col justify-between gap-4 hover:border-primary-container transition-colors">
<div class="flex items-start justify-between gap-3">
<h3 class="font-title-lg text-title-lg text-on-surface">Social Media Posters</h3>
<span class="shrink-0 px-3 py-1 rounded-full bg-primary-container/10 text-primary font-title-md text-title-md tabular-nums">Ksh 250</span>
</div>
<button class="w-full min-h-[48px] px-4 py-2.5 rounded-lg bg-primary-container hover:bg-primary text-on-primary font-label-lg text-label-lg inline-flex items-center justify-center gap-2 active:scale-[0.98] transition-all duration-150" onclick="openPaymentModal('Social Media Posters', 250)" type="button">
<span>Order &amp; Pay</span>
<span class="material-symbols-outlined text-[18px]">arrow_forward</span>
</button>
</article>
<!-- 6. WhatsApp Status Design -->
<article class="bg-surface-container-lowest border border-outline-variant rounded-xl p-5 flex flex-col justify-between gap-4 hover:border-primary-container transition-colors">
<div class="flex items-start justify-between gap-3">
<h3 class="font-title-lg text-title-lg text-on-surface">WhatsApp Status Design</h3>
<span class="shrink-0 px-3 py-1 rounded-full bg-primary-container/10 text-primary font-title-md text-title-md tabular-nums">Ksh 200</span>
</div>
<button class="w-full min-h-[48px] px-4 py-2.5 rounded-lg bg-primary-container hover:bg-primary text-on-primary font-label-lg text-label-lg inline-flex items-center justify-center gap-2 active:scale-[0.98] transition-all duration-150" onclick="openPaymentModal('WhatsApp Status Design', 200)" type="button">
<span>Order &amp; Pay</span>
<span class="material-symbols-outlined text-[18px]">arrow_forward</span>
</button>
</article>
<!-- 7. Birthday Posters -->
<article class="bg-surface-container-lowest border border-outline-variant rounded-xl p-5 flex flex-col justify-between gap-4 hover:border-primary-container transition-colors">
<div class="flex items-start justify-between gap-3">
<h3 class="font-title-lg text-title-lg text-on-surface">Birthday Posters</h3>
<span class="shrink-0 px-3 py-1 rounded-full bg-primary-container/10 text-primary font-title-md text-title-md tabular-nums">Ksh 300</span>
</div>
<button class="w-full min-h-[48px] px-4 py-2.5 rounded-lg bg-primary-container hover:bg-primary text-on-primary font-label-lg text-label-lg inline-flex items-center justify-center gap-2 active:scale-[0.98] transition-all duration-150" onclick="openPaymentModal('Birthday Posters', 300)" type="button">
<span>Order &amp; Pay</span>
<span class="material-symbols-outlined text-[18px]">arrow_forward</span>
</button>
</article>
</div>
</section>
<!-- Section 2: Website & Technology Services -->
<section class="service-section space-y-4" data-category="tech" id="website-tech">
<div class="flex items-center justify-between">
<div class="flex items-center gap-2">
<span class="material-symbols-outlined text-primary">devices</span>
<h2 class="font-headline-sm text-headline-sm sm:font-headline-md sm:text-headline-md text-on-surface">
            Website &amp; Technology Services
          </h2>
</div>
<span class="font-label-md text-label-md text-on-surface-variant">7 services</span>
</div>
<div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
<!-- 1. Basic Website Design -->
<article class="bg-surface-container-lowest border border-outline-variant rounded-xl p-5 flex flex-col justify-between gap-4 hover:border-primary-container transition-colors">
<div class="flex items-start justify-between gap-3">
<h3 class="font-title-lg text-title-lg text-on-surface">Basic Website Design</h3>
<span class="shrink-0 px-3 py-1 rounded-full bg-primary-container/10 text-primary font-title-md text-title-md tabular-nums">Ksh 3,050</span>
</div>
<button class="w-full min-h-[48px] px-4 py-2.5 rounded-lg bg-primary-container hover:bg-primary text-on-primary font-label-lg text-label-lg inline-flex items-center justify-center gap-2 active:scale-[0.98] transition-all duration-150" onclick="openPaymentModal('Basic Website Design', 3050)" type="button">
<span>Order &amp; Pay</span>
<span class="material-symbols-outlined text-[18px]">arrow_forward</span>
</button>
</article>
<!-- 2. Business Website -->
<article class="bg-surface-container-lowest border border-outline-variant rounded-xl p-5 flex flex-col justify-between gap-4 hover:border-primary-container transition-colors">
<div class="flex items-start justify-between gap-3">
<h3 class="font-title-lg text-title-lg text-on-surface">Business Website</h3>
<span class="shrink-0 px-3 py-1 rounded-full bg-primary-container/10 text-primary font-title-md text-title-md tabular-nums">Ksh 5,050</span>
</div>
<button class="w-full min-h-[48px] px-4 py-2.5 rounded-lg bg-primary-container hover:bg-primary text-on-primary font-label-lg text-label-lg inline-flex items-center justify-center gap-2 active:scale-[0.98] transition-all duration-150" onclick="openPaymentModal('Business Website', 5050)" type="button">
<span>Order &amp; Pay</span>
<span class="material-symbols-outlined text-[18px]">arrow_forward</span>
</button>
</article>
<!-- 3. Website Updates -->
<article class="bg-surface-container-lowest border border-outline-variant rounded-xl p-5 flex flex-col justify-between gap-4 hover:border-primary-container transition-colors">
<div class="flex items-start justify-between gap-3">
<h3 class="font-title-lg text-title-lg text-on-surface">Website Updates</h3>
<span class="shrink-0 px-3 py-1 rounded-full bg-primary-container/10 text-primary font-title-md text-title-md tabular-nums">Ksh 550</span>
</div>
<button class="w-full min-h-[48px] px-4 py-2.5 rounded-lg bg-primary-container hover:bg-primary text-on-primary font-label-lg text-label-lg inline-flex items-center justify-center gap-2 active:scale-[0.98] transition-all duration-150" onclick="openPaymentModal('Website Updates', 550)" type="button">
<span>Order &amp; Pay</span>
<span class="material-symbols-outlined text-[18px]">arrow_forward</span>
</button>
</article>
<!-- 4. Email Setup -->
<article class="bg-surface-container-lowest border border-outline-variant rounded-xl p-5 flex flex-col justify-between gap-4 hover:border-primary-container transition-colors">
<div class="flex items-start justify-between gap-3">
<h3 class="font-title-lg text-title-lg text-on-surface">Email Setup</h3>
<span class="shrink-0 px-3 py-1 rounded-full bg-primary-container/10 text-primary font-title-md text-title-md tabular-nums">Ksh 250</span>
</div>
<button class="w-full min-h-[48px] px-4 py-2.5 rounded-lg bg-primary-container hover:bg-primary text-on-primary font-label-lg text-label-lg inline-flex items-center justify-center gap-2 active:scale-[0.98] transition-all duration-150" onclick="openPaymentModal('Email Setup', 250)" type="button">
<span>Order &amp; Pay</span>
<span class="material-symbols-outlined text-[18px]">arrow_forward</span>
</button>
</article>
<!-- 5. Basic Computer Troubleshooting -->
<article class="bg-surface-container-lowest border border-outline-variant rounded-xl p-5 flex flex-col justify-between gap-4 hover:border-primary-container transition-colors">
<div class="flex items-start justify-between gap-3">
<h3 class="font-title-lg text-title-lg text-on-surface">Basic Computer Troubleshooting</h3>
<span class="shrink-0 px-3 py-1 rounded-full bg-primary-container/10 text-primary font-title-md text-title-md tabular-nums">Ksh 350</span>
</div>
<button class="w-full min-h-[48px] px-4 py-2.5 rounded-lg bg-primary-container hover:bg-primary text-on-primary font-label-lg text-label-lg inline-flex items-center justify-center gap-2 active:scale-[0.98] transition-all duration-150" onclick="openPaymentModal('Basic Computer Troubleshooting', 350)" type="button">
<span>Order &amp; Pay</span>
<span class="material-symbols-outlined text-[18px]">arrow_forward</span>
</button>
</article>
<!-- 6. Software Installation -->
<article class="bg-surface-container-lowest border border-outline-variant rounded-xl p-5 flex flex-col justify-between gap-4 hover:border-primary-container transition-colors">
<div class="flex items-start justify-between gap-3">
<h3 class="font-title-lg text-title-lg text-on-surface">Software Installation</h3>
<span class="shrink-0 px-3 py-1 rounded-full bg-primary-container/10 text-primary font-title-md text-title-md tabular-nums">Ksh 250</span>
</div>
<button class="w-full min-h-[48px] px-4 py-2.5 rounded-lg bg-primary-container hover:bg-primary text-on-primary font-label-lg text-label-lg inline-flex items-center justify-center gap-2 active:scale-[0.98] transition-all duration-150" onclick="openPaymentModal('Software Installation', 250)" type="button">
<span>Order &amp; Pay</span>
<span class="material-symbols-outlined text-[18px]">arrow_forward</span>
</button>
</article>
<!-- 7. Windows Installation -->
<article class="bg-surface-container-lowest border border-outline-variant rounded-xl p-5 flex flex-col justify-between gap-4 hover:border-primary-container transition-colors">
<div class="flex items-start justify-between gap-3">
<h3 class="font-title-lg text-title-lg text-on-surface">Windows Installation</h3>
<span class="shrink-0 px-3 py-1 rounded-full bg-primary-container/10 text-primary font-title-md text-title-md tabular-nums">Ksh 550</span>
</div>
<button class="w-full min-h-[48px] px-4 py-2.5 rounded-lg bg-primary-container hover:bg-primary text-on-primary font-label-lg text-label-lg inline-flex items-center justify-center gap-2 active:scale-[0.98] transition-all duration-150" onclick="openPaymentModal('Windows Installation', 550)" type="button">
<span>Order &amp; Pay</span>
<span class="material-symbols-outlined text-[18px]">arrow_forward</span>
</button>
</article>
</div>
</section>
<!-- Section 3: Payment Method (M-Pesa Buy Goods) -->
<section class="bg-surface-container-lowest border border-outline-variant rounded-xl p-5 sm:p-8" id="mpesa-pay">
<div class="grid grid-cols-1 md:grid-cols-12 gap-6 items-center">
<div class="md:col-span-6 space-y-4">
<div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-primary-container/10 text-primary font-label-md text-label-md">
<span class="material-symbols-outlined text-[16px]">payments</span>
<span>M-Pesa Buy Goods</span>
</div>
<h2 class="font-headline-sm text-headline-sm sm:font-headline-md sm:text-headline-md text-on-surface">
            Lipa na M-Pesa — Buy Goods
          </h2>
<div class="p-4 rounded-xl bg-primary-container/5 border border-primary-container/30 flex flex-wrap items-center justify-between gap-4">
<div>
<p class="font-label-md text-label-md text-on-surface-variant">Till Number</p>
<p class="font-headline-md text-headline-md text-primary tabular-nums">6992828</p>
</div>
<button class="min-h-[44px] px-4 py-2 rounded-lg bg-surface-container-lowest border border-outline-variant text-on-surface font-label-lg text-label-lg inline-flex items-center gap-2 hover:bg-surface-container-low active:scale-[0.98] transition-all duration-150" onclick="copyTillNumber()" type="button">
<span class="material-symbols-outlined text-[18px] text-primary">content_copy</span>
<span>Copy Till Number</span>
</button>
</div>
<p class="font-body-md text-body-md text-on-surface-variant">
            Pay via MY ONEAPP or Dial *126# • Works from any network (Safaricom, Airtel, T-Kash).
          </p>
<a class="w-full sm:w-auto min-h-[48px] px-6 py-3 rounded-lg bg-primary-container hover:bg-primary text-on-primary font-label-lg text-label-lg inline-flex items-center justify-center gap-2 active:scale-[0.98] transition-all duration-150" href="#pay-6992828" onclick="openPaymentModal('Custom Service Payment', 0)">
<span class="material-symbols-outlined text-[20px]">smartphone</span>
<span>Open My OneApp to Pay</span>
</a>
</div>
<div class="md:col-span-6">
<div class="bg-surface-container-lowest border border-outline-variant rounded-xl p-3 sm:p-4">
<img alt="Lipa na M-Pesa Buy Goods Till 6992828" class="w-full h-auto rounded-lg object-contain" src="https://lh3.googleusercontent.com/aida-public/AB6AXuBWqjNVI2hrnk0Hf4jPX01VtuxBKq6NXk-rgGsIHjliFPh4D9nx-13i87kOZTzUGGMlqcWch6G68cjnBfStehOO6PzfGvVPUEeJiP45OaCvIrjOrCt6LrDMgKoMtn3cmnSGP4WkiSzMpTY5n0h9EZSkmW7TglaIu4qjmwsF5p0mPbOyVOPbeyltCixtpR-GFMywVCEnXPcFfHRv43VBLixVbrNElhgFN0QPKpLUieybScS7kElwcp3y1g"/>
</div>
</div>
</div>
</section>
</main>
<!-- Footer -->
<footer class="docked full-width bottom border-t border-outline-variant bg-surface-container-low mt-12">
<div class="flex flex-col sm:flex-row justify-between items-center w-full px-4 py-6 max-w-7xl mx-auto gap-4">
<div class="text-center sm:text-left space-y-1">
<p class="font-body-sm text-body-sm text-on-surface-variant">
          Need help with your order? Contact support after payment with your M-Pesa confirmation message.
        </p>
<p class="font-body-sm text-body-sm text-on-surface-variant">
          © 2025 StudioTech Kenya. All rights reserved.
        </p>
</div>
<nav aria-label="Footer Navigation" class="flex flex-wrap items-center justify-center gap-4 sm:gap-6">
<a class="font-label-md text-label-md text-on-surface-variant hover:text-primary transition-colors" href="#design-branding">Services</a>
<a class="font-label-md text-label-md text-on-surface-variant hover:text-primary transition-colors" href="#mpesa-pay">M-Pesa Pay</a>
<a class="font-label-md text-label-md text-on-surface-variant hover:text-primary transition-colors" href="#mpesa-pay">Terms</a>
<a class="font-label-md text-label-md text-on-surface-variant hover:text-primary transition-colors" href="#mpesa-pay">Support</a>
</nav>
</div>
</footer>
<!-- Interactive My OneApp Payment Modal -->
<div aria-labelledby="modal-title" aria-modal="true" class="fixed inset-0 z-50 hidden items-center justify-center bg-on-background/50 p-4" id="payment-modal" role="dialog">
<div class="bg-surface-container-lowest border border-outline-variant rounded-xl max-w-md w-full p-6 space-y-5 shadow-lg">
<div class="flex items-start justify-between gap-4">
<div>
<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full bg-primary-container/10 text-primary font-label-md text-label-md mb-2">
            My OneApp • Till 6992828
          </span>
<h3 class="font-headline-sm text-headline-sm text-on-surface" id="modal-title">Confirm Service Order</h3>
</div>
<button aria-label="Close modal" class="p-1.5 rounded-lg text-on-surface-variant hover:bg-surface-container-low" onclick="closePaymentModal()" type="button">
<span class="material-symbols-outlined">close</span>
</button>
</div>
<div class="p-4 rounded-xl bg-surface-container-low border border-outline-variant space-y-2">
<div class="flex justify-between items-center gap-2">
<span class="font-body-md text-body-md text-on-surface-variant">Service</span>
<span class="font-title-md text-title-md text-on-surface text-right" id="modal-service-name">Poster Design</span>
</div>
<div class="flex justify-between items-center gap-2 pt-2 border-t border-dashed border-outline-variant">
<span class="font-body-md text-body-md text-on-surface-variant">Amount</span>
<span class="font-headline-sm text-headline-sm text-primary tabular-nums" id="modal-service-amount">Ksh 350</span>
</div>
</div>
<div class="space-y-3">
<a class="w-full min-h-[48px] px-4 py-3 rounded-lg bg-primary-container hover:bg-primary text-on-primary font-label-lg text-label-lg inline-flex items-center justify-center gap-2 active:scale-[0.98] transition-all duration-150" href="#pay-6992828" id="oneapp-deep-link" onclick="handleOneAppLaunch()">
<span class="material-symbols-outlined text-[20px]">smartphone</span>
<span>Pay via OneApp</span>
</a>
<button class="w-full min-h-[44px] px-4 py-2.5 rounded-lg bg-surface-container-lowest border border-outline-variant text-on-surface font-label-lg text-label-lg inline-flex items-center justify-center gap-2 hover:bg-surface-container-low active:scale-[0.98] transition-all duration-150" onclick="copyTillNumber()" type="button">
<span class="material-symbols-outlined text-[18px] text-primary">content_copy</span>
<span>Copy Till 6992828</span>
</button>
</div>
</div>
</div>
<!-- Toast Notification -->
<div class="fixed bottom-4 left-1/2 -translate-x-1/2 z-50 hidden px-4 py-2.5 rounded-full bg-on-surface text-surface font-label-lg text-label-lg shadow-md items-center gap-2" id="toast">
<span class="material-symbols-outlined text-[18px] text-primary-fixed-dim">check_circle</span>
<span id="toast-message">Till number 6992828 copied!</span>
</div>
<script>
    function filterServices(category) {
      const sections = document.querySelectorAll('.service-section');
      const pills = document.querySelectorAll('.filter-pill');

      pills.forEach(pill => {
        const isActive = pill.getAttribute('data-filter') === category;
        if (isActive) {
          pill.className = 'filter-pill px-4 py-2 rounded-full font-label-lg text-label-lg bg-primary-container text-on-primary transition-all duration-150 active:scale-[0.98]';
        } else {
          pill.className = 'filter-pill px-4 py-2 rounded-full font-label-lg text-label-lg bg-surface-container-low text-on-surface-variant border border-outline-variant hover:bg-surface-container transition-all duration-150 active:scale-[0.98]';
        }
      });

      sections.forEach(section => {
        if (category === 'all' || section.getAttribute('data-category') === category) {
          section.classList.remove('hidden');
        } else {
          section.classList.add('hidden');
        }
      });
    }

    function openPaymentModal(serviceName, amount) {
      const modal = document.getElementById('payment-modal');
      document.getElementById('modal-service-name').textContent = serviceName;
      document.getElementById('modal-service-amount').textContent = amount > 0 ? 'Ksh ' + amount.toLocaleString() : 'Enter Amount in App';
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closePaymentModal() {
      const modal = document.getElementById('payment-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function handleOneAppLaunch() {
      showToast('Opening My OneApp for Till 6992828...');
      setTimeout(closePaymentModal, 800);
    }

    function copyTillNumber() {
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText('6992828').then(() => {
          showToast('Till number 6992828 copied!');
        });
      } else {
        showToast('Till number: 6992828');
      }
    }

    let toastTimeout;
    function showToast(message) {
      const toast = document.getElementById('toast');
      document.getElementById('toast-message').textContent = message;
      toast.classList.remove('hidden');
      toast.classList.add('inline-flex');
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        toast.classList.add('hidden');
        toast.classList.remove('inline-flex');
      }, 2500);
    }
  </script>
</body></html>
