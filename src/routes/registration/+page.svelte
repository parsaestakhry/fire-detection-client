<script lang="ts">
	import { onMount, onDestroy } from 'svelte';

	type RegistrationState = 'idle' | 'submitting' | 'success' | 'error';

	// Matches the Prisma User model (id and Predictions_ are server-assigned, not collected here).
	interface RegistrationPayload {
		first_name: string;
		last_name: string;
		username: string;
		email: string;
		password: string;
		user_tier: number;
	}

	const tiers: { value: number; label: string; blurb: string }[] = [
		{ value: 1, label: 'Free', blurb: '1 camera feed, email alerts' },
		{ value: 2, label: 'Pro', blurb: 'Up to 10 feeds, SMS + webhook alerts' },
		{ value: 3, label: 'Enterprise', blurb: 'Unlimited feeds, dedicated support' }
	];

	let firstName = $state('');
	let lastName = $state('');
	let username = $state('');
	let email = $state('');
	let password = $state('');
	let confirmPassword = $state('');
	let userTier = $state(1);
	let showPassword = $state(false);

	let registrationState = $state<RegistrationState>('idle');
	let errorMessage = $state('');
	let clock = $state('');
	let clockInterval: ReturnType<typeof setInterval>;

	function formatClock(d: Date): string {
		return d.toTimeString().slice(0, 8);
	}

	// Replace this with a real API call — POST the payload below to your registration endpoint,
	// which should hash the password server-side into password_hash before storing it.
	function handleSubmit(e: SubmitEvent): void {
		e.preventDefault();
		if (registrationState === 'submitting') return;

		if (password !== confirmPassword) {
			registrationState = 'error';
			errorMessage = 'Passwords do not match.';
			return;
		}
		if (password.length < 8) {
			registrationState = 'error';
			errorMessage = 'Password must be at least 8 characters.';
			return;
		}
		if (username.length > 40 || firstName.length > 40 || lastName.length > 40) {
			registrationState = 'error';
			errorMessage = 'Name and username fields must be 40 characters or fewer.';
			return;
		}

		registrationState = 'submitting';
		errorMessage = '';

		const payload: RegistrationPayload = {
			first_name: firstName,
			last_name: lastName,
			username,
			email,
			password,
			user_tier: userTier
		};

		window.setTimeout(() => {
			// Mock success — swap for: await fetch('/api/register', { method: 'POST', body: JSON.stringify(payload) })
			console.log('Registration payload', payload);
			registrationState = 'success';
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
		registrationState === 'idle'
			? 'STANDING BY'
			: registrationState === 'submitting'
				? 'CREATING ACCOUNT'
				: registrationState === 'success'
					? 'ACCOUNT CREATED'
					: 'REGISTRATION FAILED'
	);

	let badgeWrapClass = $derived(
		'flex items-center gap-2 rounded-full border px-4 py-2 backdrop-blur-sm transition-colors duration-300 ' +
			(registrationState === 'idle'
				? 'border-[#34302A] bg-[#1D1A16]/80'
				: registrationState === 'submitting'
					? 'border-[#E8B44B] bg-[#1D1A16]/80'
					: registrationState === 'success'
						? 'border-[#33C9A3] bg-[#1E4A3E]'
						: 'border-[#FF5A2E] bg-[#5C2A1B]')
	);

	let badgeDotClass = $derived(
		'h-2 w-2 rounded-full ' +
			(registrationState === 'idle'
				? 'bg-[#9C9488]'
				: registrationState === 'submitting'
					? 'bg-[#E8B44B] animate-ping'
					: registrationState === 'success'
						? 'bg-[#33C9A3]'
						: 'bg-[#FF5A2E]')
	);

	let scanBarClass = $derived(
		'absolute inset-x-0 top-0 h-1/4 bg-gradient-to-b from-transparent to-transparent ' +
			(registrationState === 'submitting' ? 'from-[#E8B44B]/30 animate-pulse' : 'from-[#33C9A3]/25')
	);

	let submitLabel = $derived(
		registrationState === 'submitting' ? 'Creating account…' : 'Create account'
	);
</script>

<svelte:head>
	<title>Create your account — Cinder</title>
	<meta name="description" content="Register for a Cinder fire detection account." />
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
				Already have an account?
				<a
					href="/login"
					class="text-[#F2EFE9] underline decoration-[#34302A] underline-offset-4 transition hover:text-[#FF5A2E]"
				>
					Sign in
				</a>
			</p>
		</div>
	</header>

	<!-- Registration -->
	<section class="mx-auto grid max-w-6xl gap-12 px-6 py-20 sm:py-28 lg:grid-cols-2 lg:items-start">
		<div class="mx-auto w-full max-w-sm">
			<p class="font-mono text-xs uppercase tracking-[0.25em] text-[#9C9488]">Get started</p>
			<h1 class="mt-5 font-serif text-3xl font-semibold leading-[1.05] tracking-tight sm:text-4xl">
				Create your account
			</h1>
			<p class="mt-4 text-sm leading-relaxed text-[#9C9488]">
				Set up monitoring for your first camera feed in a few minutes.
			</p>

			<form onsubmit={handleSubmit} class="mt-10 space-y-5">
				<div class="grid grid-cols-2 gap-4">
					<div>
						<label
							for="first_name"
							class="block text-xs font-medium uppercase tracking-widest text-[#9C9488]"
						>
							First name
						</label>
						<input
							id="first_name"
							type="text"
							bind:value={firstName}
							required
							maxlength="40"
							placeholder="Ada"
							class="mt-2 w-full rounded-lg border border-[#34302A] bg-[#1D1A16] px-4 py-3 text-sm text-[#F2EFE9] placeholder-[#9C9488]/60 outline-none transition focus:border-[#FF5A2E]"
						/>
					</div>
					<div>
						<label
							for="last_name"
							class="block text-xs font-medium uppercase tracking-widest text-[#9C9488]"
						>
							Last name
						</label>
						<input
							id="last_name"
							type="text"
							bind:value={lastName}
							required
							maxlength="40"
							placeholder="Lovelace"
							class="mt-2 w-full rounded-lg border border-[#34302A] bg-[#1D1A16] px-4 py-3 text-sm text-[#F2EFE9] placeholder-[#9C9488]/60 outline-none transition focus:border-[#FF5A2E]"
						/>
					</div>
				</div>

				<div>
					<label
						for="username"
						class="block text-xs font-medium uppercase tracking-widest text-[#9C9488]"
					>
						Username
					</label>
					<input
						id="username"
						type="text"
						bind:value={username}
						required
						maxlength="40"
						placeholder="ada.lovelace"
						class="mt-2 w-full rounded-lg border border-[#34302A] bg-[#1D1A16] px-4 py-3 text-sm text-[#F2EFE9] placeholder-[#9C9488]/60 outline-none transition focus:border-[#FF5A2E]"
					/>
				</div>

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
						maxlength="50"
						placeholder="you@company.com"
						class="mt-2 w-full rounded-lg border border-[#34302A] bg-[#1D1A16] px-4 py-3 text-sm text-[#F2EFE9] placeholder-[#9C9488]/60 outline-none transition focus:border-[#FF5A2E]"
					/>
				</div>

				<div>
					<label
						for="password"
						class="block text-xs font-medium uppercase tracking-widest text-[#9C9488]"
					>
						Password
					</label>
					<div class="relative mt-2">
						<input
							id="password"
							type={showPassword ? 'text' : 'password'}
							bind:value={password}
							required
							minlength="8"
							placeholder="At least 8 characters"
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

				<div>
					<label
						for="confirm_password"
						class="block text-xs font-medium uppercase tracking-widest text-[#9C9488]"
					>
						Confirm password
					</label>
					<input
						id="confirm_password"
						type={showPassword ? 'text' : 'password'}
						bind:value={confirmPassword}
						required
						minlength="8"
						placeholder="Re-enter your password"
						class="mt-2 w-full rounded-lg border border-[#34302A] bg-[#1D1A16] px-4 py-3 text-sm text-[#F2EFE9] placeholder-[#9C9488]/60 outline-none transition focus:border-[#FF5A2E]"
					/>
				</div>

				<fieldset>
					<legend class="block text-xs font-medium uppercase tracking-widest text-[#9C9488]"
						>Plan</legend
					>
					<div class="mt-2 space-y-2">
						{#each tiers as tier}
							<label
								class={'flex cursor-pointer items-center justify-between rounded-lg border px-4 py-3 transition ' +
									(userTier === tier.value
										? 'border-[#FF5A2E] bg-[#1D1A16]'
										: 'border-[#34302A] bg-[#1D1A16] hover:border-[#9C9488]/50')}
							>
								<span class="flex items-center gap-3">
									<input
										type="radio"
										name="user_tier"
										value={tier.value}
										bind:group={userTier}
										class="accent-[#FF5A2E]"
									/>
									<span>
										<span class="block text-sm font-medium text-[#F2EFE9]">{tier.label}</span>
										<span class="block text-xs text-[#9C9488]">{tier.blurb}</span>
									</span>
								</span>
							</label>
						{/each}
					</div>
				</fieldset>

				<button
					type="submit"
					disabled={registrationState === 'submitting'}
					class="w-full rounded-full bg-[#FF5A2E] px-6 py-3 text-sm font-medium text-[#14120F] transition hover:bg-[#FF7A4D] disabled:cursor-not-allowed disabled:opacity-60"
				>
					{submitLabel}
				</button>

				{#if registrationState === 'error'}
					<p class="text-center text-sm text-[#FF5A2E]" role="status">{errorMessage}</p>
				{:else if registrationState === 'success'}
					<p class="text-center text-sm text-[#33C9A3]" role="status">
						Account created — check your email to verify your address.
					</p>
				{/if}
			</form>
		</div>

		<!-- Signature: sensor / viewfinder panel, repurposed for registration status -->
		<div class="relative mx-auto w-full max-w-md lg:sticky lg:top-20">
			<div
				class="relative aspect-4/3 overflow-hidden rounded-2xl border border-[#34302A] bg-[#1D1A16] bg-[linear-gradient(rgba(242,239,233,0.06)_1px,transparent_1px),linear-gradient(90deg,rgba(242,239,233,0.06)_1px,transparent_1px)] bg-[length:28px_28px]"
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
					NEW_USER · onboarding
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
				Your password is hashed before it ever touches our database.
			</p>
		</div>
	</section>
</div>
