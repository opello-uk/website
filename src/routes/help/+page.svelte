<script lang="ts">
	import Wordmark from '#lib/components/Wordmark.svelte';
	import { resolve } from '$app/paths';

	type QA = { q: string; a: string };
	type Category = { id: string; label: string; blurb: string; icon: string; qas: QA[] };

	const categories: Category[] = [
		{
			id: 'getting-started',
			label: 'Getting started',
			blurb: 'What Opello is, who can join and what you need to sign up.',
			icon: 'M12 3l7 7-7 7-7-7z M12 8l2.5 2.5L12 13l-2.5-2.5z',
			qas: [
				{
					q: 'What is Opello?',
					a: 'Opello is a money app for people whose lives span countries. You get a GBP account for everyday spending, payments and international transfers — all from your phone. We are launching soon; join the waitlist on our homepage to hear first.'
				},
				{
					q: 'Who can open an account?',
					a: 'You need to be 18 or over and live in the UK, UAE or Türkiye. We will confirm the full eligibility list at launch.'
				},
				{
					q: 'What do I need to sign up?',
					a: 'A valid photo ID (passport, driving licence or residence permit), your phone number for SMS verification, and a few minutes. We verify your identity in the app with a photo of your ID and a quick selfie.'
				},
				{
					q: 'How long does verification take?',
					a: 'Most checks finish in a few minutes. If we need to look at something manually it can take up to one working day — we will message you either way.'
				},
				{
					q: 'How do I refer a friend?',
					a: 'Once your account is open, your personal QR code is in the app under Refer a friend. They scan it to join from your invite.'
				}
			]
		},
		{
			id: 'your-account',
			label: 'Your account',
			blurb: 'Logging in, codes, details and closing your account.',
			icon: 'M12 12a4 4 0 100-8 4 4 0 000 8z M4 20c0-4 4-6 8-6s8 2 8 6',
			qas: [
				{
					q: 'How do I log in?',
					a: 'Open the app and enter your email address. We send a confirmation to check it is you — tap the link or enter the code and you are in. It should arrive within a couple of minutes.'
				},
				{
					q: 'My SMS code has not arrived',
					a: 'Check your phone number is right, give it a minute, then tap Resend code. If it still does not come through, contact support and we will get you in another way.'
				},
				{
					q: 'How do I change my details?',
					a: 'Your name, address and contact details are under Profile in the app. Some changes — like your legal name — may ask for a fresh document so we can keep your record accurate.'
				},
				{
					q: 'How do I close my account?',
					a: 'Message us in the in-app chat or email us and we will help you close it. Make sure your balance and savings pots are empty first — we will move any leftover money to a UK account you nominate.'
				}
			]
		},
		{
			id: 'payments-transfers',
			label: 'Payments & transfers',
			blurb: 'Sending GBP at home and abroad, timings and fees.',
			icon: 'M4 12h13 M13 6l6 6-6 6 M4 6h4 M4 18h4',
			qas: [
				{
					q: 'How do I send money in the UK?',
					a: 'Add a payee with their sort code and account number, or pay someone straight from your contacts. GBP payments to UK accounts typically arrive within seconds.'
				},
				{
					q: 'Can I send money abroad?',
					a: 'Yes — you can send GBP internationally to supported countries. You enter the amount in pounds, we show you exactly what arrives and what it costs before you confirm.'
				},
				{
					q: 'How long do international transfers take?',
					a: 'It depends on the destination. Most arrive within 1–3 working days. The estimate is shown on the confirmation screen before you send.'
				},
				{
					q: 'What are the fees?',
					a: 'Every cost is shown upfront before you confirm a payment — no hidden charges. The full fees list will be published on this site at launch.'
				}
			]
		},
		{
			id: 'cards',
			label: 'Cards',
			blurb: 'Your virtual Mastercard, freezing and spending controls.',
			icon: 'M3 7h18v10H3z M3 10h18 M7 15h4',
			qas: [
				{
					q: 'Do I get a card with my account?',
					a: 'Yes — a virtual Mastercard, ready in the app the moment your account is open. Use it for online and in-app spending anywhere Mastercard is accepted.'
				},
				{
					q: 'Can I get a physical card, Apple Pay or Google Pay?',
					a: 'Not at launch. The virtual card is what ships on day one — we will announce more ways to pay as they are confirmed.'
				},
				{
					q: 'How do I freeze my card?',
					a: 'Tap the card in the app and hit Freeze — it stops working instantly. Unfreeze the same way when you are ready. If it is gone for good, tell us and we will issue a new one.'
				},
				{
					q: 'Where can I see my card details?',
					a: 'In the app under Card — number, expiry and CVV are behind an extra verification step. Never share them over email or chat.'
				}
			]
		},
		{
			id: 'savings-pots',
			label: 'Savings pots',
			blurb: 'Setting money aside, separate from your balance.',
			icon: 'M12 3v18 M7 8c0-2 2.5-3 5-3s5 1 5 3-2.5 3-5 3-5 1-5 3 2.5 3 5 3 5-1 5-3',
			qas: [
				{
					q: 'What are savings pots?',
					a: 'Pots let you set money aside from your main balance — for a goal, a bill, or just because. Money in a pot cannot be spent by accident, and you can move it back any time.'
				},
				{
					q: 'How do I create a pot?',
					a: 'In the app tap Savings, then New pot. Name it, pick an amount to move in, done. You can have several pots running at once.'
				}
			]
		},
		{
			id: 'security',
			label: 'Security & privacy',
			blurb: 'Keeping your money and your data safe.',
			icon: 'M12 3l7 3v5c0 5-3 8-7 10-4-2-7-5-7-10V6z M9 12l2 2 4-4',
			qas: [
				{
					q: 'Is my money safe with Opello?',
					a: 'Your money is held in safeguarded accounts with our regulated partners, kept separate from company funds. It is never lent out or invested.'
				},
				{
					q: 'I think someone else is in my account',
					a: 'Freeze your card in the app right now if you can, then contact us immediately — in-app chat or email. We will secure the account and walk you through what happens next.'
				},
				{
					q: 'How does Opello handle my data?',
					a: 'Only what we need to run your account and meet our legal obligations — never sold, never shared for other companies\u2019 marketing. The website sign-up list is covered by our <a href="/privacy">privacy notice</a>.'
				}
			]
		}
	];

	let query = $state('');
	const needle = $derived(query.trim().toLowerCase());
	const filtered = $derived(
		categories.map((c) => ({
			...c,
			qas: needle ? c.qas.filter((x) => (x.q + ' ' + x.a).toLowerCase().includes(needle)) : c.qas
		}))
	);
	const anyResults = $derived(filtered.some((c) => c.qas.length > 0));
</script>

<svelte:head>
	<title>Help — Opello</title>
	<meta
		name="description"
		content="Answers about the Opello account: getting started, payments and transfers, your card, savings pots and security."
	/>
	<!-- pre-launch: keep out of search and AI indexes until we flip this -->
	<meta name="robots" content="noindex, nofollow, noarchive, nosnippet" />
	<link rel="canonical" href="https://opello.co.uk/help" />
</svelte:head>

<div class="wrap">
	<header>
		<a class="brand" href={resolve('/')} aria-label="Opello, home"><Wordmark /></a>
		<a class="back" href={resolve('/')}>Back to opello.co.uk</a>
	</header>

	<main>
		<h1>How can we help?</h1>
		<p class="lede">
			Opello is coming soon — this is a preview of how things will work. Details may change
			before launch.
		</p>

		<div class="search">
			<svg viewBox="0 0 24 24" aria-hidden="true"
				><circle cx="11" cy="11" r="7" /><path d="M20 20l-3.8-3.8" /></svg
			>
			<input
				type="search"
				bind:value={query}
				placeholder="Search answers"
				aria-label="Search help answers"
			/>
		</div>

		{#if !needle}
			<nav class="cats" aria-label="Help topics">
				{#each categories as c (c.id)}
					<a class="cat" href="#{c.id}">
						<svg viewBox="0 0 24 24" aria-hidden="true"><path d={c.icon} /></svg>
						<strong>{c.label}</strong>
						<span>{c.blurb}</span>
					</a>
				{/each}
			</nav>
		{/if}

		{#each filtered as c (c.id)}
			{#if c.qas.length}
				<section id={c.id}>
					<h2>{c.label}</h2>
					{#each c.qas as qa (qa.q)}
						<details>
							<summary>{qa.q}</summary>
							<p>{@html qa.a}</p>
						</details>
					{/each}
				</section>
			{/if}
		{/each}

		{#if !anyResults}
			<p class="none">Nothing matches “{query}” — try fewer words, or ask us below.</p>
		{/if}

		<aside class="contact">
			<h2>Still need us?</h2>
			<p>
				Email <a href="mailto:help@opello.co.uk">help@opello.co.uk</a> and we will get back to
				you within one working day. In-app chat arrives with the app at launch.
			</p>
		</aside>
	</main>
</div>

<style>
	.wrap {
		min-height: 100svh;
		padding: clamp(20px, 3.2vw, 44px) clamp(20px, 4vw, 56px) 80px;
		background:
			radial-gradient(48% 40% at 100% 0%, rgba(245, 136, 81, 0.16) 0%, transparent 70%),
			linear-gradient(200deg, #0a2d49 0%, #04203a 40%, #021429 100%);
	}
	header {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 24px;
	}
	.brand {
		display: block;
		width: clamp(110px, 10vw, 150px);
	}
	.back {
		font-size: 12px;
		letter-spacing: 0.12em;
		text-transform: uppercase;
		color: var(--muted);
		text-decoration: none;
	}
	.back:hover {
		color: var(--peach);
	}
	main {
		max-width: 46rem;
		margin: clamp(48px, 9vh, 96px) 0 0;
	}
	h1 {
		margin: 0;
		font-size: clamp(2.2rem, 5vw, 3.4rem);
		font-weight: 400;
		letter-spacing: -0.02em;
		line-height: 1;
	}
	.lede {
		margin: 18px 0 0;
		max-width: 34rem;
		font-size: 1.05rem;
		line-height: 1.6;
		color: var(--muted);
	}

	.search {
		display: flex;
		align-items: center;
		gap: 12px;
		margin-top: 34px;
		padding: 0 18px;
		max-width: 30rem;
		height: 52px;
		border: 1px solid var(--rule);
		border-radius: 999px;
		background: rgba(233, 228, 224, 0.05);
	}
	.search:focus-within {
		border-color: rgba(245, 136, 81, 0.55);
	}
	.search svg {
		width: 18px;
		height: 18px;
		flex: none;
		stroke: var(--muted);
		stroke-width: 1.8;
		fill: none;
		stroke-linecap: round;
	}
	.search input {
		flex: 1;
		min-width: 0;
		height: 100%;
		border: 0;
		background: none;
		color: var(--clay);
		font: inherit;
		font-size: 1rem;
		outline: none;
	}
	.search input::placeholder {
		color: var(--muted);
	}
	.search input::-webkit-search-cancel-button {
		filter: invert(0.85);
	}

	.cats {
		display: grid;
		grid-template-columns: repeat(auto-fill, minmax(13rem, 1fr));
		gap: 14px;
		margin-top: 40px;
	}
	.cat {
		display: flex;
		flex-direction: column;
		gap: 8px;
		padding: 20px;
		border: 1px solid var(--rule);
		border-radius: 16px;
		text-decoration: none;
		transition:
			border-color 0.25s var(--ease),
			transform 0.25s var(--ease);
	}
	.cat:hover {
		border-color: rgba(245, 136, 81, 0.5);
		transform: translateY(-2px);
	}
	.cat svg {
		width: 22px;
		height: 22px;
		stroke: var(--peach);
		stroke-width: 1.6;
		fill: none;
		stroke-linecap: round;
		stroke-linejoin: round;
	}
	.cat strong {
		font-weight: 400;
		font-size: 1rem;
		color: var(--clay);
	}
	.cat span {
		font-size: 0.85rem;
		line-height: 1.45;
		color: var(--muted);
	}

	section {
		margin-top: 52px;
		padding-top: 8px;
	}
	h2 {
		margin: 0 0 14px;
		font-size: 1.05rem;
		font-weight: 400;
		color: var(--peach);
	}
	details {
		border-top: 1px solid var(--rule);
	}
	details:last-of-type {
		border-bottom: 1px solid var(--rule);
	}
	summary {
		list-style: none;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 16px;
		padding: 16px 4px;
		cursor: pointer;
		font-size: 1rem;
		color: var(--clay);
	}
	summary::-webkit-details-marker {
		display: none;
	}
	summary::after {
		content: '';
		flex: none;
		width: 9px;
		height: 9px;
		border-right: 1.5px solid var(--muted);
		border-bottom: 1.5px solid var(--muted);
		transform: rotate(45deg) translateY(-2px);
		transition: transform 0.25s var(--ease);
	}
	details[open] summary::after {
		transform: rotate(225deg) translateY(-2px);
		border-color: var(--peach);
	}
	details p {
		margin: 0;
		padding: 0 4px 18px;
		max-width: 38rem;
		font-size: 0.95rem;
		line-height: 1.65;
		color: rgba(233, 228, 224, 0.8);
	}
	.none {
		margin-top: 48px;
		color: var(--muted);
	}
	.contact {
		margin-top: 64px;
		padding: 26px 28px;
		border: 1px solid var(--rule);
		border-radius: 16px;
		background: rgba(233, 228, 224, 0.04);
	}
	.contact h2 {
		margin-bottom: 8px;
	}
	.contact p {
		margin: 0;
		font-size: 0.98rem;
		line-height: 1.6;
		color: rgba(233, 228, 224, 0.82);
	}
	a {
		color: var(--clay);
		text-underline-offset: 3px;
		text-decoration-color: rgba(245, 136, 81, 0.6);
	}
	a:hover {
		color: var(--peach);
	}

	@media (prefers-reduced-motion: reduce) {
		.cat,
		summary::after {
			transition: none;
		}
		.cat:hover {
			transform: none;
		}
	}
</style>
