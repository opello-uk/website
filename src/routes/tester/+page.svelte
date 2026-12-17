<script lang="ts">
	import Wordmark from '#lib/components/Wordmark.svelte';
	// Illustrative screenshots of the UDID flow (generated, iOS 17 style).
	import udidStep1 from '#lib/assets/tester/udid-step1.jpg';
	import udidStep2 from '#lib/assets/tester/udid-step2.jpg';
	import udidStep3 from '#lib/assets/tester/udid-step3.jpg';

	// Submissions go to the Opello tester API (Neon-backed, forwards to the Ops
	// Zapier hook). POSTed form-encoded, not JSON: avoids the CORS preflight.
	const ENDPOINT = 'https://opello-tester-api.onrender.com/api/tester';
	const EMAIL_RE = /^[^\s@]+@[^\s@]+\.[a-z]{2,}$/i;

	type Platform = 'iphone' | 'android' | '';
	type SendState = 'idle' | 'sending' | 'error' | 'done';

	let step = $state(0);
	const LAST = 5; // numbered steps (the welcome screen is step 0, not counted)
	// Step 1 is the device gate: only continue on the device you'll test with.
	// bind:group on radios yields the radio's string value, not a boolean ('yes'/'no').
	let onDevice = $state<'yes' | 'no' | ''>('');
	let qrShown = $state(false);

	let name = $state('');
	let email = $state('');
	let platform = $state<Platform>('');
	let device = $state('');
	let identifier = $state('');
	let willing = $state<boolean | null>(null);
	let privacyOk = $state(false);

	let sendState = $state<SendState>('idle');
	let sendError = $state('');
	let touched = $state(false);

	const emailOk = $derived(EMAIL_RE.test(email.trim()));
	const nameOk = $derived(name.trim().length > 0);
	const identifierOk = $derived(identifier.trim().length > 0);

	// Loose UDID check: never blocks, only reassures. Accepts the old 40-hex
	// form, the newer 00007030-XXXXXXXXXXXX form, and close variants.
	const udidClean = $derived(identifier.replace(/[\s-]/g, ''));
	const udidLooksValid = $derived(
		/^[0-9a-fA-F]{40}$/.test(udidClean) ||
			/^[0-9a-fA-F]{8}-[0-9a-fA-F]{10,20}$/.test(identifier.trim()) ||
			/^[0-9a-fA-F]{20,45}$/.test(udidClean)
	);

	const canNext = $derived.by(() => {
		if (step === 0) return privacyOk === true;
		if (step === 1) return onDevice !== '';
		if (step === 2) return platform !== '';
		if (step === 3) return nameOk && emailOk;
		if (step === 4) return identifierOk;
		if (step === 5) return willing === true;
		return true;
	});

	function next() {
		if (step === 1 && !touched) touched = true;
		if (!canNext) return;
		if (step === 1 && onDevice === 'no') {
			qrShown = true;
			return;
		}
		if (step === LAST) {
			submit();
			return;
		}
		step = Math.min(step + 1, LAST);
	}

	function back() {
		if (qrShown) {
			qrShown = false;
			return;
		}
		step = Math.max(step - 1, 1);
	}

	const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));

	async function submit() {
		sendState = 'sending';
		const body = () =>
			new URLSearchParams({
				name: name.trim(),
				email: email.trim(),
				platform,
				device_make_model: device.trim(),
				identifier_type: platform === 'iphone' ? 'udid' : 'play_store_email',
				identifier: identifier.trim(),
				willing_feedback: String(willing === true),
				registered_at: new Date().toISOString()
			});
		// The API is on a free Render plan and cold-starts after idle — retry for
		// ~2 minutes so a waking service still lands the registration.
		const deadline = Date.now() + 120_000;
		for (;;) {
			try {
				const res = await fetch(ENDPOINT, { method: 'POST', body: body() });
				if (res.status === 429) {
					sendState = 'error';
					sendError =
						"We're receiving a lot of registrations right now. Give it a moment and try again.";
					return;
				}
				if (res.ok) {
					sendState = 'done';
					return;
				}
			} catch {
				// network hiccup or cold start — fall through to the retry check
			}
			if (Date.now() > deadline) break;
			await sleep(8_000);
		}
		sendState = 'error';
		sendError =
			'We could not reach the server. Check your connection and try again in a moment.';
	}
</script>

<svelte:head>
	<title>Opello — Tester registration</title>
	<meta name="robots" content="noindex, nofollow" />
	<meta name="googlebot" content="noindex, nofollow" />
</svelte:head>

<main class="page tester-light">
	<div class="ground" aria-hidden="true"></div>

	<header>
		<span class="brand"><Wordmark /></span>
		<p class="status">Early access</p>
	</header>

	{#if sendState === 'done'}
		<div class="complete" role="status">
			<svg class="rings" viewBox="0 0 120 120" aria-hidden="true" focusable="false">
				<circle class="r1" cx="60" cy="60" r="46" fill="none" stroke="#F58851" stroke-width="2.5" stroke-linecap="round" />
				<ellipse class="r2" cx="60" cy="60" rx="18" ry="46" fill="none" stroke="#F58851" stroke-width="2.5" stroke-linecap="round" transform="rotate(30 60 60)" />
				<ellipse class="r3" cx="60" cy="60" rx="18" ry="46" fill="none" stroke="#F58851" stroke-width="2.5" stroke-linecap="round" transform="rotate(-30 60 60)" />
			</svg>
			<h1>Thanks for registering as an Opello tester.</h1>
			<p>
				You will receive an email with further instructions once you're officially added to the
				testing list.
			</p>
		</div>
	{:else}
		<div class="shell">
			{#if step > 0}
			<div class="progress" aria-hidden="true">
				{#each Array(LAST) as _, i (i)}
					<span class="dot" class:done={i + 1 < step} class:current={i + 1 === step}></span>
				{/each}
				<span class="bar" style="width:{((step - 1) / (LAST - 1)) * 100}%"></span>
			</div>
			<p class="step-count">Step {step} of {LAST}</p>
			{/if}

			<form class="card" onsubmit={(e) => { e.preventDefault(); next(); }} novalidate>
				{#if step === 0}
					<h1>Welcome to the Opello tester registration</h1>
					<p class="lede">
						Thank you for helping us test Opello before it reaches the app stores. This
						short registration takes about two minutes.
					</p>
					<ul class="intro-points">
						<li>
							<strong>What we'll collect:</strong> your name, email address and, for
							iPhone testers, your device's UDID. Android testers just confirm the
							Google&nbsp;Play email on their device.
						</li>
						<li>
							<strong>What a UDID is:</strong> a random string of letters and numbers
							that identifies the <em>device model</em>, not you. It looks like
							<code>00007030-00183X021E8402E</code>. It contains no personal
							information whatsoever.
						</li>
						<li>
							<strong>What we can't do:</strong> see your photos, messages, apps or
							anything else on your phone. The UDID does one job only - it lets our
							technology partner build a pre-app-store version of the app that is
							licensed to install on your exact device. That's all it's for.
						</li>
					</ul>
					<label class="privacy" for="t-privacy">
						<input id="t-privacy" type="checkbox" bind:checked={privacyOk} />
						<span>
							I have read and agree to the Opello
							<a href="/privacy/" target="_blank" rel="noopener">privacy policy</a>.
						</span>
					</label>
				{:else if step === 1 && qrShown}
					<h1>Switch to your test device</h1>
					<p class="lede">
						Scan this code with the device you'll be testing with. It opens this same
						form there, and everything continues on that device.
					</p>
					<div class="qr-wrap qr-center">
						<svg class="qr" viewBox="0 0 33 33" xmlns="http://www.w3.org/2000/svg" shape-rendering="crispEdges" role="img" aria-label="QR code linking to this form"><rect width="33" height="33" fill="#ffffff"/><g fill="#001431"><rect x="2" y="2" width="1" height="1"/><rect x="3" y="2" width="1" height="1"/><rect x="4" y="2" width="1" height="1"/><rect x="5" y="2" width="1" height="1"/><rect x="6" y="2" width="1" height="1"/><rect x="7" y="2" width="1" height="1"/><rect x="8" y="2" width="1" height="1"/><rect x="10" y="2" width="1" height="1"/><rect x="12" y="2" width="1" height="1"/><rect x="14" y="2" width="1" height="1"/><rect x="17" y="2" width="1" height="1"/><rect x="18" y="2" width="1" height="1"/><rect x="19" y="2" width="1" height="1"/><rect x="20" y="2" width="1" height="1"/><rect x="24" y="2" width="1" height="1"/><rect x="25" y="2" width="1" height="1"/><rect x="26" y="2" width="1" height="1"/><rect x="27" y="2" width="1" height="1"/><rect x="28" y="2" width="1" height="1"/><rect x="29" y="2" width="1" height="1"/><rect x="30" y="2" width="1" height="1"/><rect x="2" y="3" width="1" height="1"/><rect x="8" y="3" width="1" height="1"/><rect x="10" y="3" width="1" height="1"/><rect x="12" y="3" width="1" height="1"/><rect x="13" y="3" width="1" height="1"/><rect x="14" y="3" width="1" height="1"/><rect x="18" y="3" width="1" height="1"/><rect x="21" y="3" width="1" height="1"/><rect x="22" y="3" width="1" height="1"/><rect x="24" y="3" width="1" height="1"/><rect x="30" y="3" width="1" height="1"/><rect x="2" y="4" width="1" height="1"/><rect x="4" y="4" width="1" height="1"/><rect x="5" y="4" width="1" height="1"/><rect x="6" y="4" width="1" height="1"/><rect x="8" y="4" width="1" height="1"/><rect x="10" y="4" width="1" height="1"/><rect x="11" y="4" width="1" height="1"/><rect x="13" y="4" width="1" height="1"/><rect x="17" y="4" width="1" height="1"/><rect x="18" y="4" width="1" height="1"/><rect x="21" y="4" width="1" height="1"/><rect x="22" y="4" width="1" height="1"/><rect x="24" y="4" width="1" height="1"/><rect x="26" y="4" width="1" height="1"/><rect x="27" y="4" width="1" height="1"/><rect x="28" y="4" width="1" height="1"/><rect x="30" y="4" width="1" height="1"/><rect x="2" y="5" width="1" height="1"/><rect x="4" y="5" width="1" height="1"/><rect x="5" y="5" width="1" height="1"/><rect x="6" y="5" width="1" height="1"/><rect x="8" y="5" width="1" height="1"/><rect x="11" y="5" width="1" height="1"/><rect x="13" y="5" width="1" height="1"/><rect x="18" y="5" width="1" height="1"/><rect x="19" y="5" width="1" height="1"/><rect x="24" y="5" width="1" height="1"/><rect x="26" y="5" width="1" height="1"/><rect x="27" y="5" width="1" height="1"/><rect x="28" y="5" width="1" height="1"/><rect x="30" y="5" width="1" height="1"/><rect x="2" y="6" width="1" height="1"/><rect x="4" y="6" width="1" height="1"/><rect x="5" y="6" width="1" height="1"/><rect x="6" y="6" width="1" height="1"/><rect x="8" y="6" width="1" height="1"/><rect x="10" y="6" width="1" height="1"/><rect x="11" y="6" width="1" height="1"/><rect x="14" y="6" width="1" height="1"/><rect x="16" y="6" width="1" height="1"/><rect x="17" y="6" width="1" height="1"/><rect x="18" y="6" width="1" height="1"/><rect x="19" y="6" width="1" height="1"/><rect x="21" y="6" width="1" height="1"/><rect x="24" y="6" width="1" height="1"/><rect x="26" y="6" width="1" height="1"/><rect x="27" y="6" width="1" height="1"/><rect x="28" y="6" width="1" height="1"/><rect x="30" y="6" width="1" height="1"/><rect x="2" y="7" width="1" height="1"/><rect x="8" y="7" width="1" height="1"/><rect x="11" y="7" width="1" height="1"/><rect x="14" y="7" width="1" height="1"/><rect x="17" y="7" width="1" height="1"/><rect x="18" y="7" width="1" height="1"/><rect x="20" y="7" width="1" height="1"/><rect x="22" y="7" width="1" height="1"/><rect x="24" y="7" width="1" height="1"/><rect x="30" y="7" width="1" height="1"/><rect x="2" y="8" width="1" height="1"/><rect x="3" y="8" width="1" height="1"/><rect x="4" y="8" width="1" height="1"/><rect x="5" y="8" width="1" height="1"/><rect x="6" y="8" width="1" height="1"/><rect x="7" y="8" width="1" height="1"/><rect x="8" y="8" width="1" height="1"/><rect x="10" y="8" width="1" height="1"/><rect x="12" y="8" width="1" height="1"/><rect x="14" y="8" width="1" height="1"/><rect x="16" y="8" width="1" height="1"/><rect x="18" y="8" width="1" height="1"/><rect x="20" y="8" width="1" height="1"/><rect x="22" y="8" width="1" height="1"/><rect x="24" y="8" width="1" height="1"/><rect x="25" y="8" width="1" height="1"/><rect x="26" y="8" width="1" height="1"/><rect x="27" y="8" width="1" height="1"/><rect x="28" y="8" width="1" height="1"/><rect x="29" y="8" width="1" height="1"/><rect x="30" y="8" width="1" height="1"/><rect x="13" y="9" width="1" height="1"/><rect x="15" y="9" width="1" height="1"/><rect x="17" y="9" width="1" height="1"/><rect x="18" y="9" width="1" height="1"/><rect x="2" y="10" width="1" height="1"/><rect x="5" y="10" width="1" height="1"/><rect x="6" y="10" width="1" height="1"/><rect x="7" y="10" width="1" height="1"/><rect x="8" y="10" width="1" height="1"/><rect x="9" y="10" width="1" height="1"/><rect x="10" y="10" width="1" height="1"/><rect x="11" y="10" width="1" height="1"/><rect x="12" y="10" width="1" height="1"/><rect x="15" y="10" width="1" height="1"/><rect x="19" y="10" width="1" height="1"/><rect x="23" y="10" width="1" height="1"/><rect x="26" y="10" width="1" height="1"/><rect x="28" y="10" width="1" height="1"/><rect x="29" y="10" width="1" height="1"/><rect x="30" y="10" width="1" height="1"/><rect x="2" y="11" width="1" height="1"/><rect x="10" y="11" width="1" height="1"/><rect x="13" y="11" width="1" height="1"/><rect x="14" y="11" width="1" height="1"/><rect x="15" y="11" width="1" height="1"/><rect x="18" y="11" width="1" height="1"/><rect x="21" y="11" width="1" height="1"/><rect x="22" y="11" width="1" height="1"/><rect x="25" y="11" width="1" height="1"/><rect x="26" y="11" width="1" height="1"/><rect x="28" y="11" width="1" height="1"/><rect x="29" y="11" width="1" height="1"/><rect x="2" y="12" width="1" height="1"/><rect x="5" y="12" width="1" height="1"/><rect x="6" y="12" width="1" height="1"/><rect x="8" y="12" width="1" height="1"/><rect x="12" y="12" width="1" height="1"/><rect x="13" y="12" width="1" height="1"/><rect x="15" y="12" width="1" height="1"/><rect x="17" y="12" width="1" height="1"/><rect x="18" y="12" width="1" height="1"/><rect x="19" y="12" width="1" height="1"/><rect x="24" y="12" width="1" height="1"/><rect x="25" y="12" width="1" height="1"/><rect x="26" y="12" width="1" height="1"/><rect x="28" y="12" width="1" height="1"/><rect x="3" y="13" width="1" height="1"/><rect x="4" y="13" width="1" height="1"/><rect x="7" y="13" width="1" height="1"/><rect x="9" y="13" width="1" height="1"/><rect x="10" y="13" width="1" height="1"/><rect x="11" y="13" width="1" height="1"/><rect x="13" y="13" width="1" height="1"/><rect x="14" y="13" width="1" height="1"/><rect x="15" y="13" width="1" height="1"/><rect x="18" y="13" width="1" height="1"/><rect x="19" y="13" width="1" height="1"/><rect x="20" y="13" width="1" height="1"/><rect x="21" y="13" width="1" height="1"/><rect x="24" y="13" width="1" height="1"/><rect x="27" y="13" width="1" height="1"/><rect x="30" y="13" width="1" height="1"/><rect x="4" y="14" width="1" height="1"/><rect x="5" y="14" width="1" height="1"/><rect x="8" y="14" width="1" height="1"/><rect x="9" y="14" width="1" height="1"/><rect x="11" y="14" width="1" height="1"/><rect x="15" y="14" width="1" height="1"/><rect x="17" y="14" width="1" height="1"/><rect x="18" y="14" width="1" height="1"/><rect x="22" y="14" width="1" height="1"/><rect x="24" y="14" width="1" height="1"/><rect x="25" y="14" width="1" height="1"/><rect x="30" y="14" width="1" height="1"/><rect x="2" y="15" width="1" height="1"/><rect x="3" y="15" width="1" height="1"/><rect x="9" y="15" width="1" height="1"/><rect x="10" y="15" width="1" height="1"/><rect x="12" y="15" width="1" height="1"/><rect x="13" y="15" width="1" height="1"/><rect x="15" y="15" width="1" height="1"/><rect x="16" y="15" width="1" height="1"/><rect x="18" y="15" width="1" height="1"/><rect x="20" y="15" width="1" height="1"/><rect x="24" y="15" width="1" height="1"/><rect x="25" y="15" width="1" height="1"/><rect x="26" y="15" width="1" height="1"/><rect x="27" y="15" width="1" height="1"/><rect x="28" y="15" width="1" height="1"/><rect x="29" y="15" width="1" height="1"/><rect x="30" y="15" width="1" height="1"/><rect x="2" y="16" width="1" height="1"/><rect x="3" y="16" width="1" height="1"/><rect x="4" y="16" width="1" height="1"/><rect x="5" y="16" width="1" height="1"/><rect x="6" y="16" width="1" height="1"/><rect x="7" y="16" width="1" height="1"/><rect x="8" y="16" width="1" height="1"/><rect x="9" y="16" width="1" height="1"/><rect x="10" y="16" width="1" height="1"/><rect x="13" y="16" width="1" height="1"/><rect x="15" y="16" width="1" height="1"/><rect x="18" y="16" width="1" height="1"/><rect x="21" y="16" width="1" height="1"/><rect x="22" y="16" width="1" height="1"/><rect x="25" y="16" width="1" height="1"/><rect x="26" y="16" width="1" height="1"/><rect x="28" y="16" width="1" height="1"/><rect x="30" y="16" width="1" height="1"/><rect x="2" y="17" width="1" height="1"/><rect x="6" y="17" width="1" height="1"/><rect x="10" y="17" width="1" height="1"/><rect x="13" y="17" width="1" height="1"/><rect x="17" y="17" width="1" height="1"/><rect x="23" y="17" width="1" height="1"/><rect x="25" y="17" width="1" height="1"/><rect x="26" y="17" width="1" height="1"/><rect x="28" y="17" width="1" height="1"/><rect x="30" y="17" width="1" height="1"/><rect x="2" y="18" width="1" height="1"/><rect x="6" y="18" width="1" height="1"/><rect x="8" y="18" width="1" height="1"/><rect x="9" y="18" width="1" height="1"/><rect x="10" y="18" width="1" height="1"/><rect x="11" y="18" width="1" height="1"/><rect x="12" y="18" width="1" height="1"/><rect x="16" y="18" width="1" height="1"/><rect x="18" y="18" width="1" height="1"/><rect x="23" y="18" width="1" height="1"/><rect x="25" y="18" width="1" height="1"/><rect x="27" y="18" width="1" height="1"/><rect x="2" y="19" width="1" height="1"/><rect x="3" y="19" width="1" height="1"/><rect x="5" y="19" width="1" height="1"/><rect x="7" y="19" width="1" height="1"/><rect x="15" y="19" width="1" height="1"/><rect x="16" y="19" width="1" height="1"/><rect x="18" y="19" width="1" height="1"/><rect x="19" y="19" width="1" height="1"/><rect x="21" y="19" width="1" height="1"/><rect x="22" y="19" width="1" height="1"/><rect x="26" y="19" width="1" height="1"/><rect x="28" y="19" width="1" height="1"/><rect x="29" y="19" width="1" height="1"/><rect x="2" y="20" width="1" height="1"/><rect x="3" y="20" width="1" height="1"/><rect x="5" y="20" width="1" height="1"/><rect x="6" y="20" width="1" height="1"/><rect x="8" y="20" width="1" height="1"/><rect x="11" y="20" width="1" height="1"/><rect x="12" y="20" width="1" height="1"/><rect x="14" y="20" width="1" height="1"/><rect x="17" y="20" width="1" height="1"/><rect x="20" y="20" width="1" height="1"/><rect x="21" y="20" width="1" height="1"/><rect x="22" y="20" width="1" height="1"/><rect x="25" y="20" width="1" height="1"/><rect x="26" y="20" width="1" height="1"/><rect x="27" y="20" width="1" height="1"/><rect x="30" y="20" width="1" height="1"/><rect x="2" y="21" width="1" height="1"/><rect x="3" y="21" width="1" height="1"/><rect x="4" y="21" width="1" height="1"/><rect x="5" y="21" width="1" height="1"/><rect x="7" y="21" width="1" height="1"/><rect x="11" y="21" width="1" height="1"/><rect x="12" y="21" width="1" height="1"/><rect x="16" y="21" width="1" height="1"/><rect x="20" y="21" width="1" height="1"/><rect x="24" y="21" width="1" height="1"/><rect x="26" y="21" width="1" height="1"/><rect x="27" y="21" width="1" height="1"/><rect x="28" y="21" width="1" height="1"/><rect x="2" y="22" width="1" height="1"/><rect x="3" y="22" width="1" height="1"/><rect x="5" y="22" width="1" height="1"/><rect x="6" y="22" width="1" height="1"/><rect x="8" y="22" width="1" height="1"/><rect x="9" y="22" width="1" height="1"/><rect x="11" y="22" width="1" height="1"/><rect x="12" y="22" width="1" height="1"/><rect x="13" y="22" width="1" height="1"/><rect x="15" y="22" width="1" height="1"/><rect x="16" y="22" width="1" height="1"/><rect x="17" y="22" width="1" height="1"/><rect x="18" y="22" width="1" height="1"/><rect x="19" y="22" width="1" height="1"/><rect x="20" y="22" width="1" height="1"/><rect x="22" y="22" width="1" height="1"/><rect x="23" y="22" width="1" height="1"/><rect x="24" y="22" width="1" height="1"/><rect x="25" y="22" width="1" height="1"/><rect x="26" y="22" width="1" height="1"/><rect x="27" y="22" width="1" height="1"/><rect x="28" y="22" width="1" height="1"/><rect x="29" y="22" width="1" height="1"/><rect x="10" y="23" width="1" height="1"/><rect x="14" y="23" width="1" height="1"/><rect x="16" y="23" width="1" height="1"/><rect x="19" y="23" width="1" height="1"/><rect x="20" y="23" width="1" height="1"/><rect x="22" y="23" width="1" height="1"/><rect x="26" y="23" width="1" height="1"/><rect x="27" y="23" width="1" height="1"/><rect x="2" y="24" width="1" height="1"/><rect x="3" y="24" width="1" height="1"/><rect x="4" y="24" width="1" height="1"/><rect x="5" y="24" width="1" height="1"/><rect x="6" y="24" width="1" height="1"/><rect x="7" y="24" width="1" height="1"/><rect x="8" y="24" width="1" height="1"/><rect x="10" y="24" width="1" height="1"/><rect x="12" y="24" width="1" height="1"/><rect x="14" y="24" width="1" height="1"/><rect x="16" y="24" width="1" height="1"/><rect x="21" y="24" width="1" height="1"/><rect x="22" y="24" width="1" height="1"/><rect x="24" y="24" width="1" height="1"/><rect x="26" y="24" width="1" height="1"/><rect x="27" y="24" width="1" height="1"/><rect x="2" y="25" width="1" height="1"/><rect x="8" y="25" width="1" height="1"/><rect x="10" y="25" width="1" height="1"/><rect x="11" y="25" width="1" height="1"/><rect x="12" y="25" width="1" height="1"/><rect x="14" y="25" width="1" height="1"/><rect x="16" y="25" width="1" height="1"/><rect x="17" y="25" width="1" height="1"/><rect x="19" y="25" width="1" height="1"/><rect x="22" y="25" width="1" height="1"/><rect x="26" y="25" width="1" height="1"/><rect x="30" y="25" width="1" height="1"/><rect x="2" y="26" width="1" height="1"/><rect x="4" y="26" width="1" height="1"/><rect x="5" y="26" width="1" height="1"/><rect x="6" y="26" width="1" height="1"/><rect x="8" y="26" width="1" height="1"/><rect x="10" y="26" width="1" height="1"/><rect x="12" y="26" width="1" height="1"/><rect x="13" y="26" width="1" height="1"/><rect x="15" y="26" width="1" height="1"/><rect x="16" y="26" width="1" height="1"/><rect x="19" y="26" width="1" height="1"/><rect x="20" y="26" width="1" height="1"/><rect x="21" y="26" width="1" height="1"/><rect x="22" y="26" width="1" height="1"/><rect x="23" y="26" width="1" height="1"/><rect x="24" y="26" width="1" height="1"/><rect x="25" y="26" width="1" height="1"/><rect x="26" y="26" width="1" height="1"/><rect x="27" y="26" width="1" height="1"/><rect x="2" y="27" width="1" height="1"/><rect x="4" y="27" width="1" height="1"/><rect x="5" y="27" width="1" height="1"/><rect x="6" y="27" width="1" height="1"/><rect x="8" y="27" width="1" height="1"/><rect x="10" y="27" width="1" height="1"/><rect x="14" y="27" width="1" height="1"/><rect x="19" y="27" width="1" height="1"/><rect x="20" y="27" width="1" height="1"/><rect x="23" y="27" width="1" height="1"/><rect x="25" y="27" width="1" height="1"/><rect x="29" y="27" width="1" height="1"/><rect x="2" y="28" width="1" height="1"/><rect x="4" y="28" width="1" height="1"/><rect x="5" y="28" width="1" height="1"/><rect x="6" y="28" width="1" height="1"/><rect x="8" y="28" width="1" height="1"/><rect x="12" y="28" width="1" height="1"/><rect x="13" y="28" width="1" height="1"/><rect x="17" y="28" width="1" height="1"/><rect x="19" y="28" width="1" height="1"/><rect x="22" y="28" width="1" height="1"/><rect x="23" y="28" width="1" height="1"/><rect x="25" y="28" width="1" height="1"/><rect x="26" y="28" width="1" height="1"/><rect x="28" y="28" width="1" height="1"/><rect x="29" y="28" width="1" height="1"/><rect x="30" y="28" width="1" height="1"/><rect x="2" y="29" width="1" height="1"/><rect x="8" y="29" width="1" height="1"/><rect x="11" y="29" width="1" height="1"/><rect x="13" y="29" width="1" height="1"/><rect x="15" y="29" width="1" height="1"/><rect x="18" y="29" width="1" height="1"/><rect x="19" y="29" width="1" height="1"/><rect x="20" y="29" width="1" height="1"/><rect x="24" y="29" width="1" height="1"/><rect x="25" y="29" width="1" height="1"/><rect x="27" y="29" width="1" height="1"/><rect x="28" y="29" width="1" height="1"/><rect x="30" y="29" width="1" height="1"/><rect x="2" y="30" width="1" height="1"/><rect x="3" y="30" width="1" height="1"/><rect x="4" y="30" width="1" height="1"/><rect x="5" y="30" width="1" height="1"/><rect x="6" y="30" width="1" height="1"/><rect x="7" y="30" width="1" height="1"/><rect x="8" y="30" width="1" height="1"/><rect x="10" y="30" width="1" height="1"/><rect x="12" y="30" width="1" height="1"/><rect x="13" y="30" width="1" height="1"/><rect x="14" y="30" width="1" height="1"/><rect x="15" y="30" width="1" height="1"/><rect x="16" y="30" width="1" height="1"/><rect x="17" y="30" width="1" height="1"/><rect x="19" y="30" width="1" height="1"/><rect x="21" y="30" width="1" height="1"/><rect x="22" y="30" width="1" height="1"/><rect x="24" y="30" width="1" height="1"/></g></svg>
					</div>
					<p class="qr-hint">
						Once you're on your other device, that copy of the form is the one that
						counts - this one can be closed.
					</p>
				{:else if step === 1}
					<h1>First things first</h1>
					<p class="lede">
						Are you currently using the device you'll be testing with? Android and iOS are
						both in scope.
					</p>
					<fieldset class="choices">
						<legend class="sr">Using your test device now?</legend>
						<label class="choice" class:sel={onDevice === 'yes'}>
							<input type="radio" name="ondevice" value="yes" bind:group={onDevice} />
							<span class="c-title">Yes, I'm on it</span>
							<span class="c-sub">Let's continue on this device</span>
						</label>
						<label class="choice" class:sel={onDevice === 'no'}>
							<input type="radio" name="ondevice" value="no" bind:group={onDevice} />
							<span class="c-title">No, another device</span>
							<span class="c-sub">I'll switch over</span>
						</label>
					</fieldset>
					
				{:else if step === 2}
					<h1>Your phone</h1>
					<p class="lede">What are you testing on?</p>
					<fieldset class="choices">
						<legend class="sr">Device platform</legend>
						<label class="choice" class:sel={platform === 'iphone'}>
							<input type="radio" name="platform" value="iphone" bind:group={platform} />
							<span class="c-title">iPhone</span>
							<span class="c-sub">iPad works the same way</span>
						</label>
						<label class="choice" class:sel={platform === 'android'}>
							<input type="radio" name="platform" value="android" bind:group={platform} />
							<span class="c-title">Android</span>
							<span class="c-sub">Any make or model</span>
						</label>
					</fieldset>
					<div class="f">
						<label for="t-device">Device make and model <span class="opt">optional</span></label>
						<input id="t-device" type="text" placeholder="e.g. iPhone 15 Pro" bind:value={device} />
					</div>
				{:else if step === 3}
					<h1>Let's start with you</h1>
					<p class="lede">
						Your name and the email we should send the invite to.
						{#if platform === 'iphone'}
							Make sure it's the address associated with your <strong>Apple&nbsp;ID</strong>.
						{:else if platform === 'android'}
							Make sure it's the <strong>Google&nbsp;Play&nbsp;Store email</strong> on your phone.
						{/if}
					</p>
					<div class="f">
						<label for="t-name">Full name</label>
						<input id="t-name" type="text" autocomplete="name" bind:value={name} />
					</div>
					<div class="f">
						<label for="t-email">
							{#if platform === 'iphone'}Email (your Apple ID email){:else if platform === 'android'}Email (your Play Store email){:else}Email{/if}
						</label>
						<input
							id="t-email"
							type="email"
							inputmode="email"
							autocomplete="email"
							aria-invalid={touched && !emailOk}
							aria-describedby="t-email-note"
							bind:value={email}
						/>
						<p class="hint" id="t-email-note">
							{#if platform === 'iphone'}Check in Settings: tap your name at the top - the email under Apple ID is the one to use.{:else if platform === 'android'}Open the Play Store and tap your profile icon - the Gmail shown is the one to use.{:else}The address we send the test invite to.{/if}
						</p>
						{#if touched && email.trim() && !emailOk}
							<p class="hint warn">That email address doesn't look quite right.</p>
						{/if}
					</div>
				{:else if step === 4 && platform === 'iphone'}
					<h1>Get your UDID</h1>
					<p class="lede">
						Your UDID is a code that identifies your iPhone. It lets us build a test version of the
						app just for your device. It takes about two minutes.
					</p>
					<ol class="steps">
						<li>
							Open a <strong>new browser window or tab</strong> in Safari on this phone, so you can
							switch back to this form afterwards. <em>Safari is required - other browsers cannot
							install the profile.</em>
						</li>
						<li>
							Click on this site below, and then tap <strong>Get My UDID</strong>:
							<a class="udid-link" href="https://udid.io" target="_blank" rel="noopener noreferrer">udid.io</a>
						</li>
						<li>
							Safari asks to allow a <strong>configuration profile</strong> to download. Tap
							<strong>Allow</strong>.
							<img class="shot" src={udidStep1} alt="iOS dialog: this website is trying to download a configuration profile, with Ignore and Allow buttons" loading="lazy" width="360" height="540" />
						</li>
						<li>
							Open <strong>Settings &gt; General &gt; VPN &amp; Device Management</strong> (on older
							iPhones: <strong>Profiles &amp; Device Management</strong>), tap the downloaded profile,
							then tap <strong>Install</strong> in the top-right corner and enter your passcode.
							<img class="shot" src={udidStep2} alt="iOS Settings screen showing the UDID Device Profile with an Install button" loading="lazy" width="360" height="540" />
						</li>
						<li>
							Once you see the UDID displayed, <strong>copy it and paste it in the box below</strong>.
							<img class="shot" src={udidStep3} alt="Safari showing Your UDID with the code and a Copy button" loading="lazy" width="360" height="540" />
						</li>
					</ol>
					<div class="f paste-box">
						<label for="t-id">Your UDID</label>
						<textarea
							id="t-id"
							rows="2"
							autocapitalize="off"
							autocomplete="off"
							spellcheck="false"
							bind:value={identifier}
						></textarea>
						{#if identifier.trim() && udidLooksValid}
							<p class="hint ok">Looks like a valid UDID.</p>
						{:else if identifier.trim()}
							<p class="hint">We'll check the format on our side — paste it as it is.</p>
						{/if}
					</div>
					<p class="aside">
						On a computer instead? Connect your iPhone and find the UDID in <strong>Finder</strong> on
						Mac, or the <strong>Apple Devices app</strong> on Windows. You can remove the profile from
						Settings afterwards if you'd like.
					</p>
				{:else if step === 4 && platform === 'android'}
					<h1>Find your Play Store email</h1>
					<p class="lede">
						We send the test version of the app through Google Play, so we need the Google account
						your phone uses.
					</p>
					<ol class="steps">
						<li>Open the <strong>Play Store</strong> on this phone.</li>
						<li>Tap your <strong>profile icon</strong> (top corner).</li>
						<li>
							Check which <strong>Gmail account</strong> you're signed into, then enter it in the
							box below.
						</li>
					</ol>
					<div class="f paste-box">
						<label for="t-id">Play Store email</label>
						<input
							id="t-id"
							type="email"
							inputmode="email"
							autocomplete="email"
							bind:value={identifier}
						/>
					</div>
				{:else if step === 5}
					<h1>One last thing</h1>
					<p class="lede">A quick word about feedback.</p>
					<div class="consent-q">
						<p>
							Are you willing to share feedback and test results with the Opello team to help
							improve the product?
						</p>
					</div>
					<fieldset class="choices">
						<legend class="sr">Share feedback</legend>
						<label class="choice" class:sel={willing === true}>
							<input type="radio" name="willing" value={true} bind:group={willing} />
							<span class="c-title">Yes</span>
							<span class="c-sub">Happy to share feedback and results</span>
						</label>
						<label class="choice" class:sel={willing === false}>
							<input type="radio" name="willing" value={false} bind:group={willing} />
							<span class="c-title">No</span>
							<span class="c-sub">Prefer not to</span>
						</label>
					</fieldset>
					{#if willing === false}
						<div class="no-thanks" role="status">
							<p class="no-title">No problem — thanks for your interest.</p>
							<p class="no-sub">You can close this page now.</p>
						</div>
					{/if}
				{/if}
			</form>

			{#if sendState === 'error'}
				<p class="send-error" role="alert">{sendError}</p>
			{/if}

			{#if !(step === 5 && willing === false)}
				<div class="nav">
					<button type="button" class="ghost" onclick={back} disabled={step === 1 || sendState === 'sending'}>
						Back
					</button>
					<button type="button" class="primary" onclick={next} disabled={!canNext || sendState === 'sending'}>
						{sendState === 'sending' ? 'Sending…' : step === LAST ? 'Submit' : 'Next'}
					</button>
				</div>
			{/if}
		</div>
	{/if}

	<footer>
		<span>opello.co.uk</span>
		<span class="foot-right"><span>Opello Ltd</span><span>Tester registration</span></span>
	</footer>
</main>

<style>
	/* Light theme overrides for the shared tokens (Vinay, 2026-11-30): the global
	   :root values are tuned for dark pages; this page redefines the neutral pair. */
	:global(.tester-light) {
		--rule: rgb(0 20 49 / 0.12);
		--muted: rgb(0 20 49 / 0.55);
		color: var(--deep);
	}
	/* Light-theme literals: every remaining light-on-dark tint flips to navy-on-paper. */
	.tester-light :global(h1),
	.tester-light h1 {
		color: var(--deep);
	}

	.page {
		position: relative;
		min-height: 100svh;
		display: grid;
		grid-template-rows: auto 1fr auto;
		padding: clamp(20px, 3.2vw, 44px) clamp(20px, 4vw, 56px);
		isolation: isolate;
		overflow: clip;
	}

	.ground {
		position: absolute;
		inset: 0;
		z-index: -1;
		pointer-events: none;
		/* Light theme (Vinay, 2026-11-30): warm paper, soft peach glow top-right,
		   faint clay wash bottom-left. Dark navy reserved for the completion screen. */
		background:
			radial-gradient(52% 48% at 100% 0%, rgba(245, 136, 81, 0.20) 0%, rgba(245, 136, 81, 0.05) 48%, transparent 76%),
			radial-gradient(64% 58% at 0% 100%, rgba(233, 228, 224, 0.5) 0%, transparent 70%),
			linear-gradient(200deg, #fffdfb 0%, #f7f2ee 55%, #f3ece6 100%);
	}

	header,
	footer {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 12px;
	}
	.brand {
		display: inline-flex;
		width: min(128px, 34vw);
	}
	.brand :global(svg) {
		display: block;
		width: 100%;
		height: auto;
	}
	.status {
		margin: 0;
		font-size: 11px;
		letter-spacing: 0.2em;
		text-transform: uppercase;
		color: var(--muted);
	}
	footer {
		margin-top: 34px;
		font-size: 12px;
		color: rgba(0, 20, 49, 0.5);
	}
	.foot-right {
		display: inline-flex;
		gap: 18px;
	}

	.shell {
		width: 100%;
		max-width: 34rem;
		justify-self: center;
		align-self: center;
		margin-top: clamp(28px, 6vh, 56px);
	}

	.progress {
		position: relative;
		display: flex;
		justify-content: space-between;
		max-width: 9rem;
		margin-bottom: 10px;
	}
	.dot {
		position: relative;
		z-index: 1;
		width: 9px;
		height: 9px;
		border-radius: 50%;
		background: rgb(0 20 49 / 0.18);
		transition: background 300ms var(--ease), transform 300ms var(--ease);
	}
	.dot.current {
		background: var(--peach);
		transform: scale(1.25);
	}
	.dot.done {
		background: rgba(245, 136, 81, 0.55);
	}
	.bar {
		position: absolute;
		left: 0;
		top: 50%;
		height: 1px;
		background: rgba(245, 136, 81, 0.55);
		transform: translateY(-50%);
		transition: width 420ms var(--ease);
	}
	.step-count {
		margin: 0 0 18px;
		font-size: 11px;
		letter-spacing: 0.2em;
		text-transform: uppercase;
		color: var(--muted);
	}

	.card {
		background: #ffffff;
		box-shadow: 0 10px 30px rgb(0 20 49 / 0.07);
		border: 1px solid var(--rule);
		border-radius: 20px;
		padding: clamp(22px, 5vw, 34px);
	}
	.card h1 {
		margin: 0 0 8px;
		font-size: clamp(1.45rem, 5.4vw, 1.8rem);
		line-height: 1.15;
		letter-spacing: -0.015em;
	}
	.lede {
		margin: 0 0 22px;
		font-size: 0.98rem;
		line-height: 1.55;
		color: var(--muted);
	}

	.f {
		margin-bottom: 18px;
	}
	.f label {
		display: block;
		font-size: 11px;
		letter-spacing: 0.18em;
		text-transform: uppercase;
		color: var(--muted);
		margin-bottom: 9px;
	}
	.opt {
		letter-spacing: 0.08em;
		text-transform: none;
		color: rgb(0 20 49 / 0.45);
	}
	input[type='text'],
	input[type='email'],
	textarea {
		width: 100%;
		box-sizing: border-box;
		background: #ffffff;
		border: 1px solid rgb(0 20 49 / 0.16);
		border-radius: 12px;
		color: var(--deep);
		font: inherit;
		font-size: 1rem;
		padding: 12px 14px;
		outline: none;
		transition: border-color 200ms var(--ease);
	}
	input:focus,
	textarea:focus {
		border-color: var(--peach);
	}
	input[aria-invalid='true'] {
		border-color: rgba(243, 161, 131, 0.75);
	}
	textarea {
		resize: vertical;
		min-height: 84px;
		font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
		font-size: 0.92rem;
		word-break: break-all;
	}

	.hint {
		margin: 9px 0 0;
		font-size: 12.5px;
		line-height: 1.5;
		color: rgb(0 20 49 / 0.6);
	}
	.hint.ok {
		color: #9fd8b4;
	}
	.hint.warn {
		color: #f3a183;
	}

	.qr-center {
		margin-top: 20px;
		place-items: center;
	}
	.qr-hint {
		margin: 16px 0 0;
		font-size: 0.85rem;
		line-height: 1.55;
		color: var(--muted);
		text-align: center;
	}
	.qr-wrap {
		margin-top: 18px;
		padding: 18px;
		background: #ffffff;
		border: 1px solid rgb(0 20 49 / 0.1);
		border: 1px solid rgb(245 136 81 / 0.35);
		border-radius: 16px;
		display: grid;
		place-items: center;
		gap: 12px;
		animation: qr-in 320ms var(--ease, ease);
	}
	.qr {
		width: 190px;
		height: 190px;
		border-radius: 12px;
	}
	.qr-lede {
		margin: 0;
		font-size: 13px;
		line-height: 1.55;
		text-align: center;
		max-width: 34ch;
		opacity: 0.85;
	}
	@keyframes qr-in {
		from { opacity: 0; transform: translateY(6px); }
		to { opacity: 1; transform: none; }
	}
	@media (prefers-reduced-motion: reduce) {
		.qr-center {
		margin-top: 20px;
		place-items: center;
	}
	.qr-hint {
		margin: 16px 0 0;
		font-size: 0.85rem;
		line-height: 1.55;
		color: var(--muted);
		text-align: center;
	}
	.qr-wrap { animation: none; }
	}
	.intro-points {
		margin: 14px 0 4px;
		padding: 0;
		list-style: none;
		display: grid;
		gap: 10px;
	}
	.intro-points li {
		font-size: 0.9rem;
		line-height: 1.55;
		padding: 10px 12px;
		background: rgb(0 20 49 / 0.03);
		border-radius: 12px;
		color: var(--deep);
	}
	.intro-points strong {
		font-weight: 600;
	}
	.intro-points code {
		font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
		font-size: 0.78rem;
		background: rgb(0 20 49 / 0.06);
		border-radius: 6px;
		padding: 1px 5px;
		word-break: break-all;
	}
	.privacy {
		margin-top: 14px;
		display: flex;
		gap: 10px;
		align-items: flex-start;
		font-size: 0.88rem;
		line-height: 1.5;
		color: var(--deep);
		cursor: pointer;
	}
	.privacy input {
		accent-color: var(--peach);
		width: 18px;
		height: 18px;
		margin-top: 2px;
		flex: none;
	}
	.privacy a {
		color: var(--deep);
		text-decoration: underline;
		text-underline-offset: 2px;
	}
	.choices {
		display: grid;
		gap: 10px;
		margin: 0 0 20px;
		padding: 0;
		border: 0;
	}
	.choice {
		display: grid;
		grid-template-columns: auto 1fr;
		grid-template-rows: auto auto;
		column-gap: 12px;
		align-items: center;
		border: 1px solid rgb(0 20 49 / 0.22);
		border-radius: 14px;
		padding: 14px 16px;
		cursor: pointer;
		transition: border-color 200ms var(--ease), background 200ms var(--ease);
	}
	.choice:hover {
		border-color: rgba(0, 20, 49, 0.5);
	}
	.choice.sel {
		border-color: var(--peach);
		background: rgba(245, 136, 81, 0.1);
	}
	.choice input {
		grid-row: 1 / span 2;
		accent-color: var(--peach);
		width: 18px;
		height: 18px;
		margin: 0;
	}
	.c-title {
		font-size: 1.02rem;
	}
	.c-sub {
		grid-column: 2;
		font-size: 12.5px;
		color: rgb(0 20 49 / 0.6);
	}
	.sr {
		position: absolute;
		width: 1px;
		height: 1px;
		overflow: hidden;
		clip: rect(0 0 0 0);
		white-space: nowrap;
	}

	.paste-box {
		margin-top: 16px;
		padding: 14px;
		background: rgb(0 20 49 / 0.03);
		border: 1px solid rgb(0 20 49 / 0.12);
		border-radius: 14px;
	}
	.shot {
		display: block;
		margin: 10px auto 2px;
		width: 190px;
		height: auto;
		border-radius: 16px;
		border: 1px solid rgb(0 20 49 / 0.12);
		box-shadow: 0 6px 16px rgb(0 20 49 / 0.08);
	}
	.udid-link {
		display: inline-flex;
		align-items: center;
		gap: 8px;
		margin-top: 8px;
		background: var(--peach);
		color: var(--deep);
		font-weight: 600;
		font-size: 0.95rem;
		padding: 12px 22px;
		border-radius: 999px;
		text-decoration: none;
		transition: transform 200ms var(--ease), box-shadow 200ms var(--ease);
	}
	@media (hover: hover) and (pointer: fine) {
		.udid-link:hover {
			transform: translateY(-1px);
			box-shadow: 0 8px 18px rgb(245 136 81 / 0.35);
		}
	}
	.steps {
		margin: 0 0 18px;
		padding: 0;
		list-style: none;
		counter-reset: s;
	}
	.steps li {
		position: relative;
		counter-increment: s;
		padding: 0 0 14px 40px;
		font-size: 0.96rem;
		line-height: 1.55;
		color: rgb(0 20 49 / 0.85);
	}
	.steps li::before {
		content: counter(s);
		position: absolute;
		left: 0;
		top: 1px;
		width: 26px;
		height: 26px;
		border-radius: 50%;
		border: 1px solid rgba(245, 136, 81, 0.6);
		color: var(--peach);
		display: grid;
		place-items: center;
		font-size: 12px;
	}
	.steps strong {
		color: var(--deep);
		font-weight: 500;
	}
	.aside {
		margin: 0;
		padding: 14px 16px;
		border-left: 2px solid rgba(245, 136, 81, 0.6);
		background: rgba(245, 136, 81, 0.06);
		border-radius: 0 12px 12px 0;
		font-size: 13px;
		line-height: 1.55;
		color: rgb(0 20 49 / 0.7);
	}

	.consent-q {
		margin: 0 0 18px;
		padding: 16px 18px;
		background: rgba(0, 0, 0, 0.18);
		border: 1px solid var(--rule);
		border-radius: 14px;
	}
	.consent-q p {
		margin: 0;
		font-size: 0.98rem;
		line-height: 1.55;
	}

	.no-thanks {
		margin: 20px 0 4px;
		border-left: 2px solid var(--peach);
		padding-left: 16px;
	}
	.no-title {
		margin: 0;
		font-size: 1.05rem;
	}
	.no-sub {
		margin: 6px 0 0;
		font-size: 0.9rem;
		color: var(--muted);
	}

	.send-error {
		margin: 14px 0 0;
		font-size: 13.5px;
		line-height: 1.5;
		color: #f3a183;
	}

	.nav {
		display: flex;
		justify-content: space-between;
		gap: 12px;
		margin-top: 22px;
	}
	.ghost,
	.primary {
		font: inherit;
		font-size: 13px;
		letter-spacing: 0.1em;
		text-transform: uppercase;
		cursor: pointer;
		border-radius: 999px;
		padding: 13px 26px;
		transition: opacity 180ms var(--ease), transform 180ms var(--ease);
	}
	.ghost {
		background: transparent;
		border: 1px solid rgb(0 20 49 / 0.28);
		color: var(--muted);
	}
	.ghost:hover:not(:disabled) {
		border-color: rgb(0 20 49 / 0.6);
		color: var(--deep);
	}
	.primary {
		background: var(--peach);
		border: 0;
		color: var(--deep);
		font-weight: 500;
	}
	.primary:hover:not(:disabled) {
		transform: translateY(-1px);
	}
	.ghost:disabled,
	.primary:disabled {
		opacity: 0.4;
		cursor: default;
		transform: none;
	}

	.complete {
		width: 100%;
		max-width: 30rem;
		justify-self: center;
		align-self: center;
		text-align: center;
		margin-top: clamp(28px, 6vh, 56px);
	}
	.rings {
		width: 104px;
		height: 104px;
		margin: 0 auto 26px;
		display: block;
	}
	.r1,
	.r2,
	.r3 {
		stroke-dasharray: 300;
		stroke-dashoffset: 300;
		animation: draw 900ms var(--ease) forwards;
	}
	.r2 {
		animation-delay: 350ms;
	}
	.r3 {
		animation-delay: 650ms;
	}
	@keyframes draw {
		to {
			stroke-dashoffset: 0;
		}
	}
	.complete h1 {
		margin: 0 0 12px;
		font-size: clamp(1.35rem, 5vw, 1.7rem);
		line-height: 1.2;
		letter-spacing: -0.015em;
	}
	.complete p {
		margin: 0;
		font-size: 0.98rem;
		line-height: 1.6;
		color: var(--muted);
	}

	@media (max-width: 480px) {
		.choice {
			padding: 13px 14px;
		}
		.nav {
			flex-direction: column-reverse;
		}
		.ghost,
		.primary {
			width: 100%;
			padding: 14px;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		.dot,
		.bar,
		.ghost,
		.primary {
			transition: none;
		}
		.r1,
		.r2,
		.r3 {
			animation: none;
			stroke-dashoffset: 0;
		}
	}
</style>
