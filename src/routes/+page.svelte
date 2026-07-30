<script lang="ts">
	import { onMount, onDestroy } from 'svelte';

	type ScanState = 'idle' | 'scanning' | 'clear' | 'fire';

	interface DetectionResult {
		id: number;
		status: 'clear' | 'fire';
		confidence: number;
		timestamp: string;
	}

	let scanState = $state<ScanState>('idle');
	let results = $state<DetectionResult[]>([]);
	let clock = $state('');
	let clockInterval: ReturnType<typeof setInterval>;
	let resultId = 0;

	const steps: { label: string; title: string; body: string }[] = [
		{
			label: '01',
			title: 'Capture the frame',
			body: 'Every feed — a mounted camera, a drone pass, an uploaded still — is sampled continuously and queued for analysis.'
		},
		{
			label: '02',
			title: 'Analyze the signal',
			body: 'A vision model trained on flame, smoke, and heat-haze patterns scores each frame in under 200ms.'
		},
		{
			label: '03',
			title: 'Return a verdict',
			body: 'Fire detected or not — plus a confidence score — is pushed to your dashboard, webhook, or pager instantly.'
		}
	];

	const stats: { value: string; label: string }[] = [
		{ value: '180ms', label: 'median response time' },
		{ value: '99.2%', label: 'detection accuracy in field trials' },
		{ value: '24/7', label: 'continuous feed monitoring' }
	];

	function formatClock(d: Date): string {
		return d.toTimeString().slice(0, 8);
	}

	// Replace this with a real API call — see the shape of DetectionResult above.
	function runScan(): void {
		if (scanState === 'scanning') return;
		scanState = 'scanning';

		window.setTimeout(() => {
			const isFire = Math.random() < 0.32;
			const confidence = isFire
				? Math.floor(Math.random() * 9) + 90
				: Math.floor(Math.random() * 6) + 94;

			const result: DetectionResult = {
				id: resultId++,
				status: isFire ? 'fire' : 'clear',
				confidence,
				timestamp: formatClock(new Date())
			};

			results = [result, ...results].slice(0, 5);
			scanState = result.status;
		}, 1400);
	}

	onMount(() => {
		clock = formatClock(new Date());
		clockInterval = setInterval(() => {
			clock = formatClock(new Date());
		}, 1000);
	});

	onDestroy(() => {
		if (clockInterval) clearInterval(clockInterval);
	});

	let badgeText = $derived(
		scanState === 'idle'
			? 'STANDING BY'
			: scanState === 'scanning'
				? 'ANALYZING FEED'
				: scanState === 'fire'
					? 'FIRE DETECTED'
					: 'NO FIRE DETECTED'
	);

	let scanBarClass = $derived(
		'absolute inset-x-0 top-0 h-1/4 bg-gradient-to-b from-transparent to-transparent ' +
			(scanState === 'scanning' ? 'from-[#FF7A4D]/30 animate-pulse' : 'from-[#33C9A3]/25')
	);

	let badgeWrapClass = $derived(
		'flex items-center gap-2 rounded-full border px-4 py-2 backdrop-blur-sm transition-colors duration-300 ' +
			(scanState === 'idle'
				? 'border-[#34302A] bg-[#1D1A16]/80'
				: scanState === 'scanning'
					? 'border-[#E8B44B] bg-[#1D1A16]/80'
					: scanState === 'fire'
						? 'border-[#FF5A2E] bg-[#5C2A1B]'
						: 'border-[#33C9A3] bg-[#1E4A3E]')
	);

	function logDotClass(status: 'clear' | 'fire'): string {
		return 'h-2 w-2 rounded-full ' + (status === 'fire' ? 'bg-[#FF5A2E]' : 'bg-[#33C9A3]');
	}

	let badgeDotClass = $derived(
		'h-2 w-2 rounded-full ' +
			(scanState === 'idle'
				? 'bg-[#9C9488]'
				: scanState === 'scanning'
					? 'bg-[#E8B44B] animate-ping'
					: scanState === 'fire'
						? 'bg-[#FF5A2E]'
						: 'bg-[#33C9A3]')
	);
</script>

<svelte:head>
	<title>Cinder — Fire Detection</title>
	<meta
		name="description"
		content="Real-time fire detection for camera feeds. Returns fire detected or not, with a confidence score."
	/>
</svelte:head>

<div class="min-h-screen bg-[#14120F] text-[#F2EFE9] font-sans">
	<!-- Nav -->
	<header class="border-b border-[#34302A]">
		<div class="mx-auto flex max-w-6xl items-center justify-between px-6 py-5">
			<div class="flex items-center gap-2">
				<span class="h-2 w-2 rounded-full bg-[#FF5A2E] shadow-[0_0_8px_2px_rgba(255,90,46,0.6)]"
				></span>
				<span class="font-serif text-lg font-semibold tracking-tight">Cinder</span>
			</div>
			<nav class="hidden gap-8 text-sm text-[#9C9488] sm:flex">
				<a href="#how" class="transition hover:text-[#F2EFE9]">How it works</a>
				<a href="#demo" class="transition hover:text-[#F2EFE9]">Live demo</a>
				<a href="#specs" class="transition hover:text-[#F2EFE9]">Specs</a>
			</nav>
			<a
				href="#demo"
				class="rounded-full border border-[#34302A] px-4 py-2 text-sm transition hover:border-[#FF5A2E] hover:text-[#FF5A2E]"
			>
				Try a scan
			</a>
		</div>
	</header>

	<!-- Hero -->
	<section class="mx-auto grid max-w-6xl gap-12 px-6 py-20 sm:py-28 lg:grid-cols-2 lg:items-center">
		<div>
			<p class="font-mono text-xs uppercase tracking-[0.25em] text-[#9C9488]">
				Frame-by-frame fire detection
			</p>
			<h1 class="mt-5 font-serif text-4xl font-semibold leading-[1.05] tracking-tight sm:text-5xl">
				It watches every frame
				<span class="text-[#FF5A2E]">so no one has to.</span>
			</h1>
			<p class="mt-6 max-w-md text-base leading-relaxed text-[#9C9488]">
				Point Cinder at any camera feed and it returns one thing, fast: fire detected, or not — with
				a confidence score you can act on before a fire spreads.
			</p>
			<div class="mt-8 flex flex-wrap items-center gap-4">
				<a
					href="#demo"
					class="rounded-full bg-[#FF5A2E] px-6 py-3 text-sm font-medium text-[#14120F] transition hover:bg-[#FF7A4D]"
				>
					Run a live scan
				</a>
				<a href="#how" class="text-sm text-[#9C9488] transition hover:text-[#F2EFE9]"
					>See how detection works →</a
				>
			</div>

			<dl class="mt-14 grid grid-cols-3 gap-6 border-t border-[#34302A] pt-8">
				{#each stats as stat}
					<div>
						<dt class="font-serif text-2xl font-semibold">{stat.value}</dt>
						<dd class="mt-1 text-xs leading-snug text-[#9C9488]">{stat.label}</dd>
					</div>
				{/each}
			</dl>
		</div>

		<!-- Signature: sensor / viewfinder panel -->
		<div class="relative">
			<div
				class="relative aspect-[4/3] overflow-hidden rounded-2xl border border-[#34302A] bg-[#1D1A16] bg-[linear-gradient(rgba(242,239,233,0.06)_1px,transparent_1px),linear-gradient(90deg,rgba(242,239,233,0.06)_1px,transparent_1px)] bg-[length:28px_28px]"
			>
				<div
					class="absolute inset-0 bg-gradient-to-br from-[#262019]/40 via-transparent to-[#5C2A1B]/20"
				></div>

				<!-- scanning indicator: built-in Tailwind animate-pulse, no custom keyframes -->
				<div class={scanBarClass}></div>

				<div class="absolute left-4 top-4 h-5 w-5 border-l-2 border-t-2 border-[#9C9488]/40"></div>
				<div class="absolute right-4 top-4 h-5 w-5 border-r-2 border-t-2 border-[#9C9488]/40"></div>
				<div
					class="absolute bottom-4 left-4 h-5 w-5 border-b-2 border-l-2 border-[#9C9488]/40"
				></div>
				<div
					class="absolute bottom-4 right-4 h-5 w-5 border-b-2 border-r-2 border-[#9C9488]/40"
				></div>

				<div
					class="absolute left-4 top-4 ml-7 font-mono text-[10px] uppercase tracking-widest text-[#9C9488]"
				>
					CAM_04 · ridge-north
				</div>
				<div class="absolute right-4 top-4 mr-7 font-mono text-[10px] tabular-nums text-[#9C9488]">
					{clock}
				</div>

				<div class="absolute inset-0 flex items-center justify-center">
					<div class={badgeWrapClass}>
						<span class={badgeDotClass}></span>
						<span class="font-mono text-xs uppercase tracking-widest">{badgeText}</span>
					</div>
				</div>
			</div>
			<p class="mt-3 text-center text-xs text-[#9C9488]">
				Simulated feed — press "Run a live scan" below to try detection.
			</p>
		</div>
	</section>

	<!-- How it works -->
	<section id="how" class="border-t border-[#34302A]">
		<div class="mx-auto max-w-6xl px-6 py-20">
			<h2 class="font-serif text-2xl font-semibold tracking-tight sm:text-3xl">
				From frame to verdict, in three steps
			</h2>
			<div class="mt-12 grid gap-10 sm:grid-cols-3">
				{#each steps as step}
					<div class="border-t border-[#34302A] pt-5">
						<span class="font-mono text-xs text-[#FF5A2E]">{step.label}</span>
						<h3 class="mt-3 font-serif text-lg font-semibold">{step.title}</h3>
						<p class="mt-2 text-sm leading-relaxed text-[#9C9488]">{step.body}</p>
					</div>
				{/each}
			</div>
		</div>
	</section>

	<!-- Live demo -->
	<section id="demo" class="border-t border-[#34302A] bg-[#1D1A16]/40">
		<div class="mx-auto max-w-6xl px-6 py-20">
			<div class="grid gap-12 lg:grid-cols-[1fr_1.2fr]">
				<div>
					<h2 class="font-serif text-2xl font-semibold tracking-tight sm:text-3xl">
						Try the detector
					</h2>
					<p class="mt-4 max-w-sm text-sm leading-relaxed text-[#9C9488]">
						This runs a simulated scan against a sample feed so you can see the response shape — a
						status, a confidence score, and a timestamp — exactly what your integration receives.
					</p>
					<button
						on:click={runScan}
						disabled={scanState === 'scanning'}
						class="mt-8 rounded-full bg-[#FF5A2E] px-6 py-3 text-sm font-medium text-[#14120F] transition hover:bg-[#FF7A4D] disabled:cursor-not-allowed disabled:opacity-60"
					>
						{scanState === 'scanning' ? 'Analyzing…' : 'Run a live scan'}
					</button>
				</div>

				<div class="rounded-2xl border border-[#34302A] bg-[#1D1A16] p-6">
					<h3 class="font-mono text-xs uppercase tracking-widest text-[#9C9488]">Detection log</h3>
					{#if results.length === 0}
						<p class="mt-6 text-sm text-[#9C9488]">
							No scans yet. Run one to see results appear here.
						</p>
					{:else}
						<ul class="mt-4 divide-y divide-[#34302A]">
							{#each results as result (result.id)}
								<li class="flex items-center justify-between py-3">
									<div class="flex items-center gap-3">
										<span class={logDotClass(result.status)}></span>
										<span class="font-mono text-sm">
											{result.status === 'fire' ? 'FIRE DETECTED' : 'NO FIRE DETECTED'}
										</span>
									</div>
									<div class="flex items-center gap-4 text-xs text-[#9C9488]">
										<span class="font-mono">{result.confidence}% confidence</span>
										<span class="font-mono">{result.timestamp}</span>
									</div>
								</li>
							{/each}
						</ul>
					{/if}
				</div>
			</div>
		</div>
	</section>

	<!-- Specs / footer -->
	<section id="specs" class="border-t border-[#34302A]">
		<div class="mx-auto max-w-6xl px-6 py-16 sm:flex sm:items-center sm:justify-between">
			<div>
				<h2 class="font-serif text-xl font-semibold">Ready to wire it into your feeds?</h2>
				<p class="mt-2 max-w-md text-sm text-[#9C9488]">
					Cinder plugs into RTSP streams, drone footage, and still-image uploads through a single
					endpoint.
				</p>
			</div>
			<a
				href="#demo"
				class="mt-6 inline-block rounded-full border border-[#34302A] px-6 py-3 text-sm transition hover:border-[#FF5A2E] hover:text-[#FF5A2E] sm:mt-0"
			>
				Read the integration docs
			</a>
		</div>
		<div class="border-t border-[#34302A]">
			<div class="mx-auto max-w-6xl px-6 py-6 text-xs text-[#9C9488]">
				© {new Date().getFullYear()} Cinder Detection
			</div>
		</div>
	</section>
</div>
