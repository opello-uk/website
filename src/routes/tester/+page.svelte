<script lang="ts">
	import Wordmark from '#lib/components/Wordmark.svelte';

	// Submissions land on the Opello tester service (Postgres-backed).
	const ENDPOINT = 'https://webbie-at-blubridge-cvqap.skydive.app/opello/api/tester';
	const EMAIL_RE = /^[^\s@]+@[^\s@]+\.[a-z]{2,}$/i;

	type Platform = 'iphone' | 'android' | '';
	type SendState = 'idle' | 'sending' | 'error' | 'done';

	let step = $state(1);
	const LAST = 5;

	let name = $state('');
	let email = $state('');
	let platform = $state<Platform>('');
	let device = $state('');
	let identifier = $state('');
	let willing = $state<boolean | null>(null);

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
		if (step === 1) return nameOk && emailOk;
		if (step === 2) return platform !== '';
		if (step === 4) return identifierOk;
		if (step === 5) return willing === true;
		return true;
	});

	function next() {
		if (step === 1 && !touched) touched = true;
		if (!canNext) return;
		if (step === LAST) {
			submit();
			return;
		}
		step = Math.min(step + 1, LAST);
	}

	function back() {
		step = Math.max(step - 1, 1);
	}

	async function submit() {
		sendState = 'sending';
		try {
			const res = await fetch(ENDPOINT, {
				method: 'POST',
				headers: { 'content-type': 'application/json' },
				body: JSON.stringify({
					name: name.trim(),
					email: email.trim(),
					platform,
					device_make_model: device.trim(),
					identifier_type: platform === 'iphone' ? 'udid' : 'play_store_email',
					identifier: identifier.trim(),
					willing_feedback: willing === true
				})
			});
			if (res.status === 429) {
				sendState = 'error';
				sendError = "We're receiving a lot of registrations right now. Give it a moment and try again.";
				return;
			}
			if (!res.ok) throw new Error(String(res.status));
			sendState = 'done';
		} catch {
			sendState = 'error';
			sendError =
				'We could not reach the server. Check your connection and try again in a moment.';
		}
	}
</script>

<svelte:head>
	<title>Opello — Tester registration</title>
	<meta name="robots" content="noindex, nofollow" />
	<meta name="googlebot" content="noindex, nofollow" />
</svelte:head>

<main class="page">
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
			<div class="progress" aria-hidden="true">
				{#each Array(LAST) as _, i (i)}
					<span class="dot" class:done={i + 1 < step} class:current={i + 1 === step}></span>
				{/each}
				<span class="bar" style="width:{((step - 1) / (LAST - 1)) * 100}%"></span>
			</div>
			<p class="step-count">Step {step} of {LAST}</p>

			<form class="card" onsubmit={(e) => { e.preventDefault(); next(); }} novalidate>
				{#if step === 1}
					<h1>Let's start with you</h1>
					<p class="lede">Your name and email, so we know who to invite.</p>
					<div class="f">
						<label for="t-name">Full name</label>
						<input id="t-name" type="text" autocomplete="name" bind:value={name} />
					</div>
					<div class="f">
						<label for="t-email">Email</label>
						<input
							id="t-email"
							type="email"
							inputmode="email"
							autocomplete="email"
							aria-invalid={touched && !emailOk}
							aria-describedby="t-email-note"
							bind:value={email}
						/>
						{#if touched && email.trim() && !emailOk}
							<p class="hint warn" id="t-email-note">That email address doesn't look quite right.</p>
						{/if}
					</div>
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
				{:else if step === 3 && platform === 'iphone'}
					<h1>Get your UDID</h1>
					<p class="lede">
						Your UDID is a code that identifies your iPhone. It lets us build a test version of the
						app just for your device. It takes about two minutes.
					</p>
					<ol class="steps">
						<li>
							Open a <strong>new browser window or tab</strong> in Safari on this phone, so you can
							switch back to this form afterwards.
						</li>
						<li>
							Go to a UDID lookup tool, such as <strong>udid.io</strong> (or your preferred one), and
							tap <strong>Get My UDID</strong>.
						</li>
						<li>
							Allow the configuration profile to download, then install it via
							<strong>Settings &gt; Profile Downloaded</strong> (or
							<strong>General &gt; VPN &amp; Device Management</strong>).
						</li>
						<li>The UDID is then displayed. <strong>Copy it</strong> and switch back to this form.</li>
					</ol>
					<p class="aside">
						On a computer instead? Connect your iPhone and find the UDID in <strong>Finder</strong> on
						Mac, or the <strong>Apple Devices app</strong> on Windows. You can remove the profile from
						Settings afterwards if you'd like.
					</p>
				{:else if step === 3}
					<h1>Find your Play Store email</h1>
					<p class="lede">
						We send the test version of the app through Google Play, so we need the Google account
						your phone uses.
					</p>
					<ol class="steps">
						<li>Open the <strong>Play Store</strong> on this phone.</li>
						<li>Tap your <strong>profile icon</strong> (top corner).</li>
						<li>
							Check which <strong>Gmail account</strong> you're signed into. That address is what
							you'll enter next.
						</li>
					</ol>
				{:else if step === 4}
					{#if platform === 'iphone'}
						<h1>Paste your UDID</h1>
						<p class="lede">Paste the code you copied from the lookup tool.</p>
						<div class="f">
							<label for="t-id">UDID</label>
							<textarea
								id="t-id"
								rows="3"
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
					{:else}
						<h1>Your Play Store email</h1>
						<p class="lede">The Gmail address your phone uses for the Play Store.</p>
						<div class="f">
							<label for="t-id">Play Store email</label>
							<input
								id="t-id"
								type="email"
								inputmode="email"
								autocomplete="email"
								bind:value={identifier}
							/>
						</div>
					{/if}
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
		background:
			radial-gradient(48% 46% at 100% 0%, rgba(245, 136, 81, 0.26) 0%, rgba(245, 136, 81, 0.06) 48%, transparent 76%),
			radial-gradient(70% 64% at 78% 30%, rgba(0, 96, 148, 0.45) 0%, rgba(0, 83, 133, 0.14) 48%, transparent 78%),
			radial-gradient(60% 60% at 0% 100%, rgba(1, 10, 24, 0.7) 0%, transparent 70%),
			linear-gradient(200deg, #0d3554 0%, #04203a 42%, #021429 100%);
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
		color: rgba(233, 228, 224, 0.45);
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
		background: rgba(233, 228, 224, 0.22);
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
		background: rgba(233, 228, 224, 0.05);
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
		color: rgba(233, 228, 224, 0.4);
	}
	input[type='text'],
	input[type='email'],
	textarea {
		width: 100%;
		box-sizing: border-box;
		background: rgba(0, 0, 0, 0.22);
		border: 1px solid rgba(233, 228, 224, 0.22);
		border-radius: 12px;
		color: var(--clay);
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
		color: rgba(233, 228, 224, 0.55);
	}
	.hint.ok {
		color: #9fd8b4;
	}
	.hint.warn {
		color: #f3a183;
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
		border: 1px solid rgba(233, 228, 224, 0.22);
		border-radius: 14px;
		padding: 14px 16px;
		cursor: pointer;
		transition: border-color 200ms var(--ease), background 200ms var(--ease);
	}
	.choice:hover {
		border-color: rgba(233, 228, 224, 0.45);
	}
	.choice.sel {
		border-color: var(--peach);
		background: rgba(245, 136, 81, 0.08);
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
		color: rgba(233, 228, 224, 0.55);
	}
	.sr {
		position: absolute;
		width: 1px;
		height: 1px;
		overflow: hidden;
		clip: rect(0 0 0 0);
		white-space: nowrap;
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
		color: rgba(233, 228, 224, 0.85);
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
		color: var(--clay);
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
		color: rgba(233, 228, 224, 0.7);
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
		border: 1px solid rgba(233, 228, 224, 0.28);
		color: var(--muted);
	}
	.ghost:hover:not(:disabled) {
		border-color: rgba(233, 228, 224, 0.55);
		color: var(--clay);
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
