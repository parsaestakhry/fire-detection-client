<script lang="ts">
	import { onMount, onDestroy } from 'svelte';

	type AuthState = 'idle' | 'verifying' | 'granted' | 'denied';

	let email = $state('');
	let password = $state('');
	let showPassword = $state(false);
	let rememberMe = $state(false);
	let authState = $state<AuthState>('idle');
	let clock = $state('');
	let clockInterval: ReturnType<typeof setInterval>;

	function formatClock(d: Date): string {
		return d.toTimeString().slice(0, 8);
	}

	// Replace this with a real auth call — POST { email, password } to your endpoint.
	function handleSubmit(e: SubmitEvent): void {
		e.preventDefault();
		if (authState === 'verifying') return;
		authState = 'verifying';

		window.setTimeout(() => {
			const looksValid = email.includes('@') && password.length >= 6;
			authState = looksValid ? 'granted' : 'denied';
		}, 1200);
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
		authState === 'idle'
			? 'STANDING BY'
			: authState === 'verifying'
				? 'VERIFYING CREDENTIALS'
				: authState === 'granted'
					? 'ACCESS GRANTED'
					: 'ACCESS DENIED'
	);

	let badgeWrapClass = $derived(
		'flex items-center gap-2 rounded-full border px-4 py-2 backdrop-blur-sm transition-colors duration-300 ' +
			(authState === 'idle'
				? 'border-[#34302A] bg-[#1D1A16]/80'
				: authState === 'verifying'
					? 'border-[#E8B44B] bg-[#1D1A16]/80'
					: authState === 'granted'
						? 'border-[#33C9A3] bg-[#1E4A3E]'
						: 'border-[#FF5A2E] bg-[#5C2A1B]')
	);

	let badgeDotClass = $derived(
		'h-2 w-2 rounded-full ' +
			(authState === 'idle'
				? 'bg-[#9C9488]'
				: authState === 'verifying'
					? 'bg-[#E8B44B] animate-ping'
					: authState === 'granted'
						? 'bg-[#33C9A3]'
						: 'bg-[#FF5A2E]')
	);

	let scanBarClass = $derived(
		'absolute inset-x-0 top-0 h-1/4 bg-gradient-to-b from-transparent to-transparent ' +
			(authState === 'verifying' ? 'from-[#E8B44B]/30 animate-pulse' : 'from-[#33C9A3]/25')
	);

	let submitLabel = $derived(authState === 'verifying' ? 'Verifying…' : 'Sign in');

	let inlineMessage = $derived(
		authState === 'denied'
			? 'Credentials not recognized. Check your email and password.'
			: authState === 'granted'
				? 'Signed in — redirecting to your dashboard.'
				: ''
	);
</script>

<svelte:head>
	<title>Sign in — Cinder</title>
	<meta name="description" content="Sign in to your Cinder fire detection dashboard." />
</svelte:head>

<div class="min-h-screen bg-[#14120F] text-[#F2EFE9] font-sans">
	<!-- Nav -->
	<header class="border-b border-[#34302A]">
		<div class="mx-auto flex max-w-6xl items-center justify-between px-6 py-5">
			<a href="/" class="flex items-center gap-2">
				<span class="h-2 w-2 rounded-full bg-[#FF5A2E] shadow-[0_0_8px_2px_rgba(255,90,46,0.6)]"
				></span>
				<span class="font-serif text-lg font-semibold tracking-tight">Cinder</span>
			</a>
			<p class="text-sm text-[#9C9488]">
				Don't have an account?
				<a
					href="/registration"
					class="text-[#F2EFE9] underline decoration-[#34302A] underline-offset-4 transition hover:text-[#FF5A2E]"
				>
					Create one
				</a>
			</p>
		</div>
	</header>

	<!-- Login -->
	<section class="mx-auto grid max-w-6xl gap-12 px-6 py-20 sm:py-28 lg:grid-cols-2 lg:items-center">
		<div class="mx-auto w-full max-w-sm">
			<p class="font-mono text-xs uppercase tracking-[0.25em] text-[#9C9488]">Secure access</p>
			<h1 class="mt-5 font-serif text-3xl font-semibold leading-[1.05] tracking-tight sm:text-4xl">
				Sign in to Cinder
			</h1>
			<p class="mt-4 text-sm leading-relaxed text-[#9C9488]">
				Monitor your feeds and manage alert rules from your dashboard.
			</p>

			<form onsubmit={handleSubmit} class="mt-10 space-y-5">
				<div>
					<label
						for="email"
						class="block text-xs font-medium uppercase tracking-widest text-[#9C9488]"
					>
						Email
					</label>
					<input
						id="email"
						type="email"
						bind:value={email}
						required
						placeholder="you@company.com"
						class="mt-2 w-full rounded-lg border border-[#34302A] bg-[#1D1A16] px-4 py-3 text-sm text-[#F2EFE9] placeholder-[#9C9488]/60 outline-none transition focus:border-[#FF5A2E]"
					/>
				</div>

				<div>
					<div class="flex items-center justify-between">
						<label
							for="password"
							class="block text-xs font-medium uppercase tracking-widest text-[#9C9488]"
						>
							Password
						</label>
						<a
							href="/forgot-password"
							class="text-xs text-[#9C9488] transition hover:text-[#FF5A2E]"
						>
							Forgot password?
						</a>
					</div>
					<div class="relative mt-2">
						<input
							id="password"
							type={showPassword ? 'text' : 'password'}
							bind:value={password}
							required
							minlength="6"
							placeholder="••••••••"
							class="w-full rounded-lg border border-[#34302A] bg-[#1D1A16] px-4 py-3 pr-16 text-sm text-[#F2EFE9] placeholder-[#9C9488]/60 outline-none transition focus:border-[#FF5A2E]"
						/>
						<button
							type="button"
							onclick={() => (showPassword = !showPassword)}
							class="absolute inset-y-0 right-0 px-4 text-xs uppercase tracking-widest text-[#9C9488] transition hover:text-[#F2EFE9]"
						>
							{showPassword ? 'Hide' : 'Show'}
						</button>
					</div>
				</div>

				<label class="flex items-center gap-2 text-sm text-[#9C9488]">
					<input
						type="checkbox"
						bind:checked={rememberMe}
						class="h-4 w-4 rounded border-[#34302A] bg-[#1D1A16] text-[#FF5A2E] focus:ring-0 focus:ring-offset-0"
					/>
					Remember this device
				</label>

				<button
					type="submit"
					disabled={authState === 'verifying'}
					class="w-full rounded-full bg-[#FF5A2E] px-6 py-3 text-sm font-medium text-[#14120F] transition hover:bg-[#FF7A4D] disabled:cursor-not-allowed disabled:opacity-60"
				>
					{submitLabel}
				</button>

				{#if inlineMessage}
					<p
						class={'text-center text-sm ' +
							(authState === 'denied' ? 'text-[#FF5A2E]' : 'text-[#33C9A3]')}
						role="status"
					>
						{inlineMessage}
					</p>
				{/if}
			</form>
		</div>

		<!-- Signature: sensor / viewfinder panel, repurposed for auth status -->
		<div class="relative mx-auto w-full max-w-md">
			<div
				class="relative aspect-4/3 overflow-hidden rounded-2xl border border-[#34302A] bg-[#1D1A16] bg-[linear-gradient(rgba(242,239,233,0.06)_1px,transparent_1px),linear-gradient(90deg,rgba(242,239,233,0.06)_1px,transparent_1px)] bg-size-[28px_28px]"
			>
				<div
					class="absolute inset-0 bg-linear-to-br from-[#262019]/40 via-transparent to-[#5C2A1B]/20"
				></div>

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
					AUTH_NODE · secure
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
				Your session is encrypted end-to-end before it reaches our servers.
			</p>
		</div>
	</section>
</div>
