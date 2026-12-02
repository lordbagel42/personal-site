<script lang="ts">
	import { onMount } from 'svelte';
	import Meta from '$lib/components/site/Meta.svelte';

	let panelsOpen = $state(false);
	let hero: HTMLElement;

	onMount(() => {
		const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');
		let compositionFrame = 0;
		let lastTravel = -1;

		function composeHero() {
			compositionFrame = 0;
			const travel = reducedMotion.matches
				? 0
				: Math.min(Math.max(window.scrollY / hero.offsetHeight, 0), 1);
			if (travel === lastTravel) return;
			lastTravel = travel;
			hero.style.setProperty('--drift', `${travel * -58}px`);
			hero.style.setProperty('--counter', `${travel * -28}px`);
			hero.style.setProperty('--tilt', `${-7 + travel * 4}deg`);
		}

		function requestComposition() {
			if (!compositionFrame) compositionFrame = window.requestAnimationFrame(composeHero);
		}

		window.addEventListener('scroll', requestComposition, { passive: true });
		window.addEventListener('resize', requestComposition);
		reducedMotion.addEventListener('change', requestComposition);
		composeHero();

		return () => {
			window.cancelAnimationFrame(compositionFrame);
			window.removeEventListener('scroll', requestComposition);
			window.removeEventListener('resize', requestComposition);
			reducedMotion.removeEventListener('change', requestComposition);
		};
	});
</script>

<Meta
	title="Raygen Rupe — A hand in the making"
	description="Raygen Rupe makes machines, writes software, and helps other people make things, too. Explore open-source 3D printers, hardware, and a life of making."
/>

<svelte:head>
	<meta name="sitewarden-verification" content="sw-60a4d292cdf7ddee26529e666be7e25e" />
</svelte:head>

<main id="main" tabindex="-1">
	<section
		class="hero"
		class:panels-open={panelsOpen}
		id="top"
		aria-labelledby="name"
		bind:this={hero}
	>
		<div class="hero-intro">
			<p>I make machines, write software,<br />and help other people make things, too.</p>
			<p class="place">Engineer. Student. Maker.<br />Boise, Idaho.</p>
		</div>
		<h1 id="name" class="first-name">RAYGEN<span class="visually-hidden">&nbsp;Rupe</span></h1>
		<div
			class="machine"
			id="machine"
			role="img"
			aria-label={panelsOpen
				? 'SERV0 with the steel panels removed, revealing its turquoise frame and internal assembly.'
				: 'SERV0, my turquoise and steel CoreXY printer, with its panels on.'}
		>
			<img src="/projects/serv0-open.webp" width="2547" height="3296" alt="" fetchpriority="high" />
			<img
				class="panels"
				src="/projects/serv0.webp"
				width="2547"
				height="3296"
				alt=""
				fetchpriority="high"
			/>
		</div>
		<p class="surname" aria-hidden="true">RUPE</p>
		<p class="hero-caption">A hand in the making.</p>
		<button
			class="panel-toggle"
			type="button"
			aria-pressed={panelsOpen}
			aria-controls="machine"
			onclick={() => (panelsOpen = !panelsOpen)}
			><span>{panelsOpen ? 'Replace the panels' : 'Remove the panels'}</span><svg
				viewBox="0 0 20 20"
				fill="none"
				stroke="currentColor"
				stroke-width="1.5"
				aria-hidden="true"><path d="M3 10h14M10 3v14" /></svg
			></button
		>
		<div class="hero-footer">
			<p class="hero-project">
				<strong>SERV0</strong><span>Current build</span><small
					>A compact, servo-driven 3D printer.</small
				>
			</p>
			<a href="#projects"
				>See my projects<svg
					viewBox="0 0 24 30"
					fill="none"
					stroke="currentColor"
					stroke-width="1.3"
					aria-hidden="true"><path d="M12 3v23m-7-7 7 7 7-7" /></svg
				></a
			>
		</div>
	</section>
	<section class="projects" id="projects" aria-labelledby="projects-heading">
		<header class="projects-heading">
			<h2 id="projects-heading">Things I make.</h2>
			<p>Three open-source printers.<br />Different ways of making things move.</p>
		</header>
		<div class="projects-layout">
			<article class="project-feature" id="project-serv0" aria-labelledby="serv0-heading">
				<a
					class="project-art serv0-art"
					href="https://link.raygen.dev/serv0"
					tabindex="-1"
					aria-hidden="true"
					><img
						src="/projects/serv0-open.webp"
						width="2547"
						height="3296"
						alt=""
						loading="lazy"
					/></a
				>
				<div class="project-content">
					<div class="project-title">
						<h3 id="serv0-heading">
							<a href="https://link.raygen.dev/serv0"
								>SERV0<svg
									viewBox="0 0 24 24"
									fill="none"
									stroke="currentColor"
									stroke-width="1.4"
									aria-hidden="true"><path d="M5 19 19 5M5 5h14v14" /></svg
								></a
							>
						</h3>
						<span class="project-state">In progress</span>
					</div>
					<p class="project-description">
						My custom take on the Voron V0.2: a compact 3D printer with servo motors, CPAP cooling,
						and firmware integrated for servo control.
					</p>
					<div class="project-record">
						<p>Designed in Onshape.<br />Shown at Open Sauce 2026.</p>
						<a href="https://link.raygen.dev/serv0"
							>Explore SERV0<svg
								viewBox="0 0 20 20"
								fill="none"
								stroke="currentColor"
								stroke-width="1.3"
								aria-hidden="true"><path d="M4 16 16 4M4 4h12v12" /></svg
							></a
						>
					</div>
				</div>
			</article>
			<div class="project-companions">
				<article class="project-companion" id="project-david" aria-labelledby="david-heading">
					<a
						class="project-art david-art"
						href="https://link.raygen.dev/delteron"
						tabindex="-1"
						aria-hidden="true"
						><img src="/projects/david.webp" width="1194" height="1489" alt="" loading="lazy" /></a
					>
					<div class="project-content">
						<h3 id="david-heading">
							<a href="https://link.raygen.dev/delteron"
								>DAVID<svg
									viewBox="0 0 24 24"
									fill="none"
									stroke="currentColor"
									stroke-width="1.4"
									aria-hidden="true"><path d="M5 19 19 5M5 5h14v14" /></svg
								></a
							>
						</h3>
						<p class="project-description">
							Three vertical rails and articulated arms. A different kind of 3D printer, designed
							and built in under three weeks.
						</p>
						<p class="project-context">Shown at Rocky Mountain<br />RepRap Festival 2026.</p>
						<a class="project-link" href="https://link.raygen.dev/delteron"
							>Explore DAVID<svg
								viewBox="0 0 20 20"
								fill="none"
								stroke="currentColor"
								stroke-width="1.3"
								aria-hidden="true"><path d="M4 16 16 4M4 4h12v12" /></svg
							></a
						>
					</div>
				</article>
				<article
					class="project-companion"
					id="project-monstrosity"
					aria-labelledby="monstrosity-heading"
				>
					<a
						class="project-art monstrosity-art"
						href="https://link.raygen.dev/monstrosity"
						tabindex="-1"
						aria-hidden="true"
						><img
							src="/projects/monstrosity.webp"
							width="2282"
							height="1712"
							alt=""
							loading="lazy"
						/></a
					>
					<div class="project-content">
						<h3 id="monstrosity-heading">
							<a href="https://link.raygen.dev/monstrosity"
								>Monstrosity<svg
									viewBox="0 0 24 24"
									fill="none"
									stroke="currentColor"
									stroke-width="1.4"
									aria-hidden="true"><path d="M5 19 19 5M5 5h14v14" /></svg
								></a
							>
						</h3>
						<p class="project-description">
							An open-source 3D printer with double H-bot motion. Its first iteration came together
							in a 24-hour sprint.
						</p>
						<p class="project-context">
							Built in 2025.<br />Another 12 hours to finalize the design.
						</p>
						<a class="project-link" href="https://link.raygen.dev/monstrosity"
							>Explore Monstrosity<svg
								viewBox="0 0 20 20"
								fill="none"
								stroke="currentColor"
								stroke-width="1.3"
								aria-hidden="true"><path d="M4 16 16 4M4 4h12v12" /></svg
							></a
						>
					</div>
				</article>
			</div>
		</div>
		<a class="software-bridge" href="#software"
			><img
				src="/brand/stardance-logo.webp"
				width="1649"
				height="629"
				alt="Stardance"
				loading="lazy"
			/><span
				><strong>I build software, too.</strong><span
					>My work on Hack Club’s timelapse and hardware tools.</span
				></span
			><span class="bridge-action"
				>See my contributions<svg
					viewBox="0 0 24 24"
					fill="none"
					stroke="currentColor"
					stroke-width="1.4"
					aria-hidden="true"><path d="M12 3v18m-6-6 6 6 6-6" /></svg
				></span
			></a
		>
	</section>
	<section class="letter" id="letter" aria-labelledby="letter-heading">
		<div class="letter-heading">
			<h2 id="letter-heading">There’s a<br />person in<br />here, too.</h2>
			<figure class="portrait">
				<img
					src="/projects/raygen.webp"
					width="70"
					height="70"
					alt="My illustrated purple cat avatar"
					loading="lazy"
				/>
				<figcaption>Usually thinking<br />about making something.</figcaption>
			</figure>
		</div>
		<div class="letter-body">
			<p class="greeting">Hi. I’m Raygen.</p>
			<p>
				Making things is the thread through most of my life. Sometimes that means a model in Onshape
				and a machine full of motors. Sometimes it means Svelte, TypeScript, and a tool that makes
				somebody’s day a little easier.
			</p>
			<p>
				I’m also a student at One Stone, a point of contact for our makerspace, and someone who
				cares about helping other people get their own ideas working.
			</p>
			<p>
				This is a home for all of that. The machines, the software, and the people I get to make
				things with.
			</p>
			<p class="signoff">Glad you’re here,<br />Raygen</p>
		</div>
	</section>
	<section class="software" id="software" aria-labelledby="software-heading">
		<h2 id="software-heading">Good tools<br />make room.</h2>
		<div class="software-body">
			<div class="software-identity">
				<img
					class="stardance"
					src="/brand/stardance-logo.webp"
					width="1649"
					height="629"
					alt="Stardance"
					loading="lazy"
				/>
				<p>Assistant Developer · Remote<br />June–September 2026</p>
			</div>
			<div class="software-copy">
				<p>
					I like the part of software that helps someone do the thing they came to do. At Stardance,
					that meant improving the timelapse and hardware flows that people used around their
					projects.
				</p>
				<p>
					I contributed more than ten pull requests alongside a team of dozens. I also spent two
					weeks interning with the hardware team—another way to connect the software to the things
					people were actually making.
				</p>
				<p>
					Svelte and TypeScript are part of my toolkit. So is working through a problem with other
					people, making a change, and seeing it become part of something shared.
				</p>
				<a href="https://github.com/lordbagel42">Find my code on GitHub</a>
			</div>
		</div>
		<div class="software-body software-project" id="project-interns">
			<div class="software-identity">
				<h3><a href="https://interns.raygen.dev">Disposable Interns</a></h3>
				<p>Side project · Open source<br />November 2026</p>
			</div>
			<div class="software-copy">
				<p>
					Say “hey intern” in Slack and a fresh AI intern gets its own Linux computer, does the one
					job, reports back in the thread, and gets fired. Every change it makes reaches you as a
					pull request, and its last words go on the Wall of Former Interns.
				</p>
				<a href="https://interns.raygen.dev">Meet the interns</a><a
					href="https://github.com/lordbagel42/interns">Run your own</a
				>
			</div>
		</div>
		<div class="software-footer">
			<p>Same curiosity. Different materials.</p>
			<p>
				Parametric models, firmware integration, and software tools all give me ways to turn an idea
				into something that works.
			</p>
		</div>
	</section>
	<section class="people" id="people" aria-labelledby="people-heading">
		<div class="people-heading">
			<h2 id="people-heading">Making is<br />a shared thing.</h2>
			<p>
				A working project feels good. Helping somebody else get there is part of why I keep doing
				this.
			</p>
		</div>
		<article class="people-story">
			<div class="story-title">
				<h3>The makerspace.</h3>
				<p class="place-time">One Stone · Boise<br />2025–2027</p>
			</div>
			<div class="story-copy">
				<p>
					I’m the student point of contact for the makerspace at One Stone. I develop and teach
					student safety protocols, and teach people how to use the tooling.
				</p>
				<p>
					That work sits right alongside my own projects. A workshop is a place to make things, but
					it’s also a place to learn how—and I care about being someone other students can turn to.
				</p>
			</div>
		</article>
		<article class="people-story outpost">
			<div class="story-title">
				<img
					class="outpost-logo"
					src="/brand/outpost-logo.webp"
					width="1775"
					height="595"
					alt="Hack Club Outpost — July 14–20 in San Francisco, California"
					loading="lazy"
				/>
				<h3 class="outpost-title">Getting unstuck, together.</h3>
				<p class="place-time">
					Assistant · Hack Club — Outpost<br />San Francisco · June–September 2026
				</p>
			</div>
			<div class="story-copy">
				<p>
					At Outpost, I helped more than twenty teenagers design, engineer, and debug their hardware
					projects during the hackathon.
				</p>
				<p>
					I also resolved more than half of the submitted help-desk queries. It was another side of
					making: understanding somebody else’s problem, working through it with them, and helping
					their project move forward.
				</p>
			</div>
		</article>
		<article class="people-story">
			<div class="story-title">
				<h3>A shop.<br />A team. A robot.</h3>
				<p class="place-time">Centennial High School · Boise<br />2023–2024</p>
			</div>
			<div class="story-copy">
				<p>
					At Centennial, I was given the autonomy to manage and run the VEX Robotics Competition
					shop. I brought our team to a local competition win.
				</p>
				<p>
					Designing a mechanism is one part of the work. Taking responsibility for a shop and a team
					is another. Both belong in the story of how I make things.
				</p>
			</div>
		</article>
	</section>
	<section class="club-note" id="contact" aria-labelledby="club-heading">
		<div class="club-heading">
			<h2 id="club-heading">A lot of heart.<br />A lot of Hack Club.</h2>
		</div>
		<div class="club-copy">
			<p>
				Hack Club is where I pour my heart and soul every day. I like being around people who care
				this much about making things. I’m happy you found my little piece of it.
			</p>
			<div class="club-links">
				<a href="https://link.raygen.dev">Around the internet</a><a
					href="mailto:raygenrrupe@gmail.com">Say hello</a
				><a href="https://rxresu.me/raygenrrupe/resume">My résumé</a>
			</div>
		</div>
	</section>
</main>

<style>
	.visually-hidden {
		position: absolute;
		width: 1px;
		height: 1px;
		padding: 0;
		margin: -1px;
		overflow: hidden;
		clip: rect(0, 0, 0, 0);
		white-space: nowrap;
		border: 0;
	}
	.hero {
		height: 1000px;
		min-height: 900px;
		position: relative;
		isolation: isolate;
		overflow: hidden;
		padding: 27px var(--pad);
		--drift: 0px;
		--counter: 0px;
		--tilt: -7deg;
	}
	.hero-intro {
		position: absolute;
		top: 99px;
		left: var(--pad);
		right: var(--pad);
		z-index: 5;
		display: flex;
		justify-content: space-between;
		align-items: start;
	}
	.hero-intro p {
		font-size: 21px;
		line-height: 1.48;
		letter-spacing: -0.025em;
		max-width: 575px;
	}
	.hero-intro .place {
		font-size: 12px;
		line-height: 1.6;
		color: var(--soft);
		text-align: right;
		max-width: 180px;
		margin-top: 4px;
	}
	.first-name {
		position: absolute;
		top: 210px;
		left: 29px;
		right: 24px;
		font:
			850 clamp(140px, 19.5vw, 380px) / 0.78 Archivo,
			sans-serif;
		letter-spacing: -0.04em;
		z-index: 0;
		white-space: nowrap;
		transform: translateX(var(--counter));
		will-change: transform;
	}
	.machine {
		position: absolute;
		z-index: 1;
		width: 72%;
		top: 279px;
		left: 22%;
		transform: translateY(var(--drift)) rotate(var(--tilt));
		pointer-events: none;
		will-change: transform;
	}
	.machine img {
		display: block;
		width: 100%;
		height: auto;
	}
	.machine > img:not(.panels) {
		transition: clip-path 900ms cubic-bezier(0.16, 1, 0.3, 1);
		clip-path: inset(100% 0 0 0);
	}
	.hero.panels-open .machine > img:not(.panels) {
		clip-path: inset(0 0 0 0);
	}
	.machine .panels {
		position: absolute;
		inset: 0;
		transition: clip-path 900ms cubic-bezier(0.16, 1, 0.3, 1);
		clip-path: inset(0 0 0 0);
	}
	.hero.panels-open .panels {
		clip-path: inset(0 0 100% 0);
	}
	.surname {
		position: absolute;
		top: 573px;
		left: 30px;
		z-index: 3;
		color: var(--lilac);
		font:
			850 clamp(180px, 23.8vw, 440px) / 0.79 Archivo,
			sans-serif;
		letter-spacing: -0.04em;
		pointer-events: none;
		transform: translateX(var(--counter));
	}
	.hero-caption {
		position: absolute;
		left: var(--pad);
		top: 875px;
		z-index: 4;
		font-size: 12px;
		line-height: 1.4;
	}
	.panel-toggle {
		position: absolute;
		z-index: 5;
		right: var(--pad);
		bottom: 133px;
		display: flex;
		align-items: center;
		gap: 30px;
		border: 1px solid #8d789e;
		background: var(--ink);
		color: var(--cream);
		padding: 15px 20px;
		font-size: 12px;
		line-height: 1.4;
		min-height: 48px;
	}
	.panel-toggle svg {
		width: 17px;
		height: 17px;
		transition: transform 600ms cubic-bezier(0.16, 1, 0.3, 1);
	}
	.panel-toggle:hover {
		background: var(--lilac);
		color: var(--ink);
	}
	.panel-toggle[aria-pressed='true'] svg {
		transform: rotate(45deg);
	}
	.hero-footer {
		position: absolute;
		z-index: 4;
		bottom: 0;
		left: var(--pad);
		right: var(--pad);
		background: var(--ink);
		border-top: 1px solid var(--line);
		padding: 20px 0 25px;
		display: flex;
		justify-content: space-between;
		gap: 35px;
		font-size: 12px;
		line-height: 1.6;
	}
	.hero-footer p {
		color: var(--soft);
		max-width: 520px;
	}
	.hero-footer p strong {
		font-weight: 600;
		color: var(--cream);
	}
	.hero-footer a {
		align-self: center;
		display: flex;
		gap: 20px;
		align-items: center;
		text-decoration: none;
	}
	.hero-footer a:hover {
		color: var(--lilac);
	}
	.hero-footer svg {
		width: 19px;
		height: 26px;
	}
	.letter {
		background: #27202f;
		color: var(--paper-ink);
		padding: 112px var(--pad) 88px;
		display: grid;
		grid-template-columns: 43% 57%;
		gap: 0;
	}
	.letter-heading {
		padding-right: 65px;
	}
	.letter h2 {
		font-size: clamp(58px, 6.1vw, 92px);
		font-weight: 600;
		line-height: 1.02;
		max-width: 510px;
	}
	.portrait {
		display: flex;
		align-items: center;
		gap: 18px;
		margin-top: 46px;
	}
	.portrait img {
		width: 70px;
		height: 70px;
	}
	.portrait figcaption {
		font-size: 12px;
		line-height: 1.6;
		max-width: 140px;
	}
	.letter-body {
		padding: 4px 35px 0 0;
	}
	.letter-body p {
		font-size: 20px;
		line-height: 1.8;
		letter-spacing: -0.018em;
		margin-bottom: 25px;
	}
	.letter-body .greeting {
		font-size: 27px;
		letter-spacing: -0.025em;
		margin-bottom: 23px;
	}
	.letter-body .signoff {
		font-family: Archivo, sans-serif;
		font-size: 29px;
		font-weight: 650;
		margin: 33px 0 0;
	}
	.software {
		padding: 112px var(--pad) 95px;
		position: relative;
	}
	.software h2 {
		font-size: clamp(64px, 7.9vw, 118px);
		font-weight: 550;
		line-height: 0.97;
		max-width: 930px;
		color: var(--lilac);
	}
	.software-body {
		display: grid;
		grid-template-columns: 43% 57%;
		margin-top: 74px;
	}
	.software-identity {
		padding-right: 70px;
	}
	.stardance {
		width: 270px;
		max-width: 100%;
		height: auto;
		display: block;
		margin: 2px 0 21px;
	}
	.software-identity p {
		font-size: 13px;
		line-height: 1.7;
		color: var(--soft);
	}
	.software-copy {
		padding-right: 35px;
	}
	.software-copy p {
		font-size: 19px;
		line-height: 1.8;
		letter-spacing: -0.015em;
		margin-bottom: 23px;
	}
	.software-copy a {
		display: inline-block;
		font-size: 13px;
		margin-top: 6px;
	}
	.software-project {
		margin-top: 55px;
		padding-top: 40px;
		border-top: 1px solid var(--line);
	}
	.software-project h3 {
		font-size: 43px;
		font-weight: 550;
		line-height: 1.05;
		letter-spacing: -0.035em;
		margin-bottom: 14px;
	}
	.software-project h3 a {
		text-decoration: none;
	}
	.software-project .software-copy a + a {
		margin-left: 22px;
	}
	.software-footer {
		display: grid;
		grid-template-columns: 43% 57%;
		margin-top: 55px;
		padding-top: 22px;
		border-top: 1px solid var(--line);
		font-size: 13px;
		color: var(--soft);
	}
	.software-footer p:last-child {
		max-width: 520px;
	}
	.people {
		background: #372740;
		color: #f0ecdf;
		padding: 110px var(--pad) 95px;
	}
	.people-heading {
		display: flex;
		justify-content: space-between;
		align-items: end;
		gap: 55px;
		padding-bottom: 64px;
		border-bottom: 1px solid #746080;
	}
	.people h2 {
		font-size: clamp(60px, 7.1vw, 105px);
		line-height: 0.98;
		font-weight: 550;
		max-width: 900px;
	}
	.people-heading p {
		max-width: 275px;
		font-size: 16px;
		line-height: 1.7;
		padding-bottom: 5px;
	}
	.people-story {
		display: grid;
		grid-template-columns: 43% 57%;
		padding: 58px 0;
		border-bottom: 1px solid #746080;
	}
	.story-title {
		padding-right: 50px;
	}
	.story-title h3 {
		font-size: 43px;
		line-height: 1.05;
		font-weight: 550;
		margin-bottom: 16px;
	}
	.story-title .place-time {
		font-size: 12px;
		line-height: 1.75;
		color: #cdbbd5;
		max-width: 255px;
	}
	.story-copy {
		padding-right: 35px;
	}
	.story-copy p {
		font-size: 19px;
		line-height: 1.8;
		letter-spacing: -0.014em;
		margin-bottom: 18px;
	}
	.story-copy p:last-child {
		margin-bottom: 0;
	}
	.outpost-logo {
		display: block;
		width: 300px;
		max-width: 100%;
		height: auto;
		margin: 0 0 23px;
	}
	.people-story.outpost {
		padding-top: 52px;
		padding-bottom: 57px;
	}
	.story-title .outpost-title {
		font-size: 26px;
		margin-bottom: 9px;
	}
	.people-story:last-child {
		padding-bottom: 3px;
		border-bottom: 0;
	}
	.club-note {
		padding: 75px var(--pad) 42px;
		display: grid;
		grid-template-columns: 43% 57%;
		align-items: start;
	}
	.club-heading {
		padding-right: 50px;
	}
	.club-heading h2 {
		font-size: 54px;
		line-height: 1.02;
		font-weight: 550;
		color: var(--lilac);
	}
	.club-copy {
		padding-right: 35px;
	}
	.club-copy > p {
		font-size: 20px;
		line-height: 1.7;
	}
	.club-links {
		display: flex;
		flex-wrap: wrap;
		gap: 15px 30px;
		margin-top: 25px;
		font-size: 13px;
	}
	@media (min-width: 1700px) {
		.hero {
			height: 1100px;
		}
		.first-name {
			top: 225px;
			font-size: 19.3vw;
		}
		.machine {
			top: 305px;
			width: 62%;
			left: 29%;
		}
		.surname {
			top: 630px;
			font-size: 23vw;
		}
		.hero-caption {
			top: 960px;
		}
		.panel-toggle {
			bottom: 148px;
		}
	}
	@media (max-width: 1100px) {
		.hero {
			height: 930px;
			min-height: 0;
		}
		.hero-intro p {
			max-width: 520px;
			font-size: 20px;
		}
		.first-name {
			left: 22px;
			top: 226px;
		}
		.machine {
			width: 88%;
			left: 13%;
			top: 285px;
		}
		.surname {
			top: 584px;
			left: 22px;
			font-size: 26vw;
		}
		.hero-caption {
			top: 815px;
		}
		.panel-toggle {
			bottom: 140px;
		}
		.letter,
		.software,
		.people {
			padding-top: 82px;
		}
		.letter {
			grid-template-columns: 40% 60%;
		}
		.letter-heading {
			padding-right: 40px;
		}
		.letter-body,
		.software-copy,
		.story-copy,
		.club-copy {
			padding-right: 0;
		}
		.software-body,
		.software-footer,
		.people-story,
		.club-note {
			grid-template-columns: 40% 60%;
		}
		.letter-body p,
		.software-copy p,
		.story-copy p {
			font-size: 18px;
		}
		.software-body {
			margin-top: 54px;
		}
		.people-heading {
			gap: 35px;
		}
		.people-heading p {
			max-width: 225px;
		}
		.story-title h3 {
			font-size: 36px;
		}
		.club-heading h2 {
			font-size: 43px;
		}
	}
	@media (max-width: 720px) {
		.hero {
			height: 870px;
		}
		.hero-intro {
			top: 98px;
			display: block;
		}
		.hero-intro p {
			font-size: 20px;
			line-height: 1.5;
			max-width: 400px;
		}
		.hero-intro .place {
			display: none;
		}
		.first-name {
			top: 232px;
			left: 16px;
			font-size: 19.6vw;
		}
		.machine {
			top: 323px;
			width: 117%;
			left: -3%;
		}
		.surname {
			top: 603px;
			left: 17px;
			font-size: 30.5vw;
		}
		.hero-caption {
			display: none;
		}
		.panel-toggle {
			bottom: 84px;
			padding: 12px 15px;
			gap: 18px;
			font-size: 12px;
		}
		.hero-footer {
			padding: 17px 0 20px;
			gap: 20px;
			font-size: 12px;
		}
		.hero-footer p {
			max-width: 255px;
		}
		.hero-footer a {
			gap: 9px;
			flex-shrink: 0;
		}
		.hero-footer svg {
			width: 15px;
			height: 22px;
		}
		.letter {
			display: block;
			padding-top: 65px;
			padding-bottom: 55px;
		}
		.letter-heading {
			padding-right: 0;
			display: flex;
			justify-content: space-between;
			gap: 25px;
			align-items: end;
			margin-bottom: 41px;
		}
		.letter h2 {
			font-size: 54px;
			max-width: 360px;
		}
		.portrait {
			margin: 0;
			display: block;
			flex-shrink: 0;
		}
		.portrait img {
			width: 56px;
			height: 56px;
		}
		.portrait figcaption {
			display: none;
		}
		.letter-body {
			padding: 0;
		}
		.letter-body .greeting {
			font-size: 23px;
		}
		.letter-body p {
			font-size: 18px;
			line-height: 1.8;
		}
		.letter-body .signoff {
			font-size: 26px;
		}
		.software {
			padding-top: 67px;
			padding-bottom: 54px;
		}
		.software h2 {
			font-size: 67px;
		}
		.software-body {
			display: block;
			margin-top: 40px;
		}
		.software-identity {
			padding: 0 0 29px;
		}
		.stardance {
			width: 220px;
			margin-bottom: 17px;
		}
		.software-copy p {
			font-size: 18px;
		}
		.software-footer {
			display: block;
			margin-top: 38px;
		}
		.software-footer p:first-child {
			margin-bottom: 13px;
			color: var(--cream);
		}
		.people {
			padding-top: 64px;
			padding-bottom: 56px;
		}
		.people h2 {
			font-size: 62px;
		}
		.people-heading {
			display: block;
			padding-bottom: 36px;
		}
		.people-heading p {
			max-width: 380px;
			margin-top: 29px;
			font-size: 16px;
		}
		.people-story {
			display: block;
			padding: 37px 0;
		}
		.story-title {
			padding-right: 0;
			margin-bottom: 23px;
		}
		.story-title h3 {
			font-size: 37px;
			margin-bottom: 12px;
		}
		.story-title .place-time {
			max-width: none;
		}
		.story-copy p {
			font-size: 18px;
		}
		.people-story.outpost {
			padding-top: 36px;
			padding-bottom: 39px;
		}
		.outpost-logo {
			width: 265px;
			margin-bottom: 20px;
		}
		.story-title .outpost-title {
			font-size: 27px;
		}
		.club-note {
			display: block;
			padding-top: 56px;
			padding-bottom: 20px;
		}
		.club-heading {
			padding: 0;
		}
		.club-heading h2 {
			font-size: 48px;
			max-width: 340px;
			margin-bottom: 26px;
		}
		.club-copy > p {
			font-size: 18px;
		}
	}
	@media (max-width: 440px) {
		.hero {
			height: 844px;
		}
		.hero-intro {
			top: 94px;
		}
		.hero-intro p {
			max-width: 325px;
			font-size: 19px;
		}
		.first-name {
			top: 222px;
			font-size: 19.6vw;
			left: 15px;
		}
		.machine {
			width: 153%;
			left: -24%;
			top: 296px;
		}
		.surname {
			top: 573px;
			font-size: 32vw;
			left: 14px;
		}
		.hero-caption {
			top: 712px;
			max-width: 120px;
			font-size: 12px;
			line-height: 1.6;
		}
		.panel-toggle {
			bottom: 92px;
			right: 22px;
			font-size: 12px;
			gap: 15px;
		}
		.hero-footer {
			font-size: 12px;
			align-items: start;
			padding-top: 15px;
			padding-bottom: 19px;
		}
		.hero-footer p {
			max-width: 202px;
		}
		.hero-footer a {
			max-width: 102px;
			line-height: 1.55;
		}
		.hero-footer svg {
			flex-shrink: 0;
		}
		.letter-heading {
			align-items: start;
			gap: 12px;
		}
		.letter h2 {
			font-size: 49px;
		}
		.portrait {
			padding-top: 4px;
		}
		.portrait img {
			width: 45px;
			height: 45px;
		}
		.software h2 {
			font-size: 59px;
		}
		.people h2 {
			font-size: 55px;
		}
		.club-heading h2 {
			font-size: 44px;
		}
		.club-links {
			gap: 15px 25px;
		}
	}
	.projects {
		padding: 92px var(--pad) 70px;
		background: #1b1422;
		border-top: 1px solid var(--line);
	}
	.projects-heading {
		display: flex;
		justify-content: space-between;
		align-items: end;
		gap: 40px;
		margin-bottom: 55px;
	}
	.projects-heading h2 {
		font-size: clamp(58px, 6.8vw, 104px);
		line-height: 1;
		font-weight: 600;
		color: var(--lilac);
	}
	.projects-heading > p {
		font-size: 16px;
		line-height: 1.7;
		max-width: 300px;
		color: var(--soft);
		padding-bottom: 5px;
	}
	.projects-layout {
		display: grid;
		grid-template-columns: minmax(0, 1fr) minmax(0, 1.1fr);
		gap: 64px;
	}
	.project-feature,
	.project-companion {
		min-width: 0;
	}
	.project-art {
		display: block;
		overflow: hidden;
		text-decoration: none;
	}
	.project-art img {
		display: block;
		width: 100%;
		height: 100%;
		object-fit: contain;
		transition: transform 650ms cubic-bezier(0.16, 1, 0.3, 1);
	}
	.project-art:hover img {
		transform: translateY(-6px);
	}
	.serv0-art {
		height: 445px;
		margin-bottom: 28px;
		background: #231a2b;
	}
	.serv0-art img {
		padding: 20px 0;
		transform: rotate(-5deg);
	}
	.serv0-art:hover img {
		transform: translateY(-6px) rotate(-5deg);
	}
	.project-title {
		display: flex;
		justify-content: space-between;
		gap: 20px;
		align-items: center;
	}
	.project-content h3 {
		font-size: clamp(34px, 3.1vw, 48px);
		line-height: 1.1;
		font-weight: 600;
	}
	.project-content h3 a {
		display: flex;
		align-items: baseline;
		gap: 18px;
		width: fit-content;
		max-width: 100%;
		text-decoration: none;
	}
	.project-content h3 a svg {
		width: 22px;
		height: 22px;
		flex: none;
		align-self: center;
		color: var(--lilac);
		transition: transform 250ms cubic-bezier(0.16, 1, 0.3, 1);
	}
	.project-content h3 a:hover {
		color: var(--lilac);
	}
	.project-content h3 a:hover svg {
		transform: translate(3px, -3px);
	}
	.project-feature h3 {
		font-size: 72px;
	}
	.project-state {
		font-size: 13px;
		color: var(--lilac);
		white-space: nowrap;
	}
	.project-description {
		font-size: 16px;
		line-height: 1.75;
		color: var(--soft);
		margin-top: 22px;
		max-width: 53ch;
	}
	.project-record {
		display: flex;
		align-items: end;
		justify-content: space-between;
		gap: 24px;
		margin-top: 26px;
		padding-top: 23px;
		border-top: 1px solid var(--line);
		font-size: 13px;
		line-height: 1.7;
	}
	.project-record p {
		color: var(--soft);
	}
	.project-record a,
	.project-link {
		display: inline-flex;
		align-items: center;
		gap: 14px;
		font-size: 13px;
		white-space: nowrap;
	}
	.project-record svg,
	.project-link svg {
		width: 17px;
		height: 17px;
		flex: none;
	}
	.project-companions {
		border-top: 1px solid var(--line);
	}
	.project-companion {
		display: grid;
		grid-template-columns: minmax(0, 0.8fr) minmax(0, 1fr);
		gap: 28px;
		align-items: center;
		padding: 32px 0 36px;
	}
	.project-companion + .project-companion {
		border-top: 1px solid var(--line);
		padding-top: 36px;
		padding-bottom: 0;
	}
	.project-companion .project-art {
		height: 280px;
	}
	.project-companion h3 {
		font-size: clamp(28px, 2.5vw, 39px);
	}
	.project-companion h3 a {
		gap: 12px;
	}
	.project-companion h3 svg {
		width: 18px;
		height: 18px;
	}
	.project-companion .project-description {
		font-size: 15px;
		line-height: 1.75;
		margin-top: 19px;
	}
	.project-context {
		font-size: 12px;
		line-height: 1.7;
		color: var(--soft);
		margin-top: 18px;
	}
	.project-link {
		margin-top: 20px;
	}
	.david-art {
		background: #353535;
	}
	.david-art img {
		padding: 12px;
	}
	.monstrosity-art {
		background: #251b30;
	}
	.monstrosity-art img {
		width: 124%;
		max-width: none;
		margin-left: -12%;
	}
	.software-bridge {
		display: grid;
		grid-template-columns: 145px minmax(0, 1fr) auto;
		gap: 35px;
		align-items: center;
		margin-top: 65px;
		padding-top: 27px;
		border-top: 1px solid var(--line);
		text-decoration: none;
	}
	.software-bridge > img {
		width: 145px;
		height: auto;
	}
	.software-bridge > span > strong {
		font-size: 18px;
		font-weight: 600;
	}
	.software-bridge > span > span {
		display: block;
		font-size: 14px;
		color: var(--soft);
		margin-top: 4px;
	}
	.software-bridge .bridge-action {
		display: flex;
		align-items: center;
		gap: 18px;
		font-size: 13px;
	}
	.software-bridge svg {
		height: 22px;
		width: 22px;
		flex: none;
	}
	.software-bridge:hover .bridge-action {
		text-decoration: underline;
		text-underline-offset: 5px;
	}
	.hero-footer .hero-project {
		max-width: 620px;
	}
	.hero-project strong {
		display: inline-block;
		font-family: Archivo, sans-serif;
		font-size: 24px;
		letter-spacing: -0.025em;
		margin-right: 14px;
		line-height: 1.2;
	}
	.hero-project span {
		display: inline-block;
		color: var(--lilac);
		font-size: 12px;
	}
	.hero-project small {
		display: block;
		font:
			13px/1.6 Manrope,
			sans-serif;
		margin-top: 5px;
	}
	@media (max-width: 1100px) {
		.projects {
			padding-top: 74px;
		}
		.projects-layout {
			gap: 38px;
			grid-template-columns: minmax(0, 1fr) minmax(0, 1.1fr);
		}
		.serv0-art {
			height: 400px;
		}
		.project-companion {
			grid-template-columns: minmax(0, 0.7fr) minmax(0, 1fr);
			gap: 19px;
		}
		.project-companion .project-art {
			height: 250px;
		}
		.project-companion h3 {
			font-size: 30px;
		}
		.project-content h3 svg {
			display: none;
		}
		.project-feature h3 {
			font-size: 62px;
		}
		.project-record {
			align-items: start;
			flex-direction: column;
			gap: 17px;
		}
		.software-bridge {
			gap: 25px;
		}
		.software-bridge .bridge-action {
			max-width: 150px;
		}
		.project-title {
			gap: 12px;
		}
	}
	@media (max-width: 850px) {
		.projects-layout {
			display: block;
		}
		.project-feature {
			display: grid;
			grid-template-columns: 1fr 1fr;
			gap: 32px;
			align-items: center;
		}
		.serv0-art {
			height: 420px;
			margin: 0;
		}
		.project-title {
			display: block;
		}
		.project-state {
			display: block;
			margin-top: 12px;
		}
		.project-companions {
			display: grid;
			grid-template-columns: 1fr 1fr;
			gap: 32px;
			margin-top: 42px;
			border: 0;
		}
		.project-companion,
		.project-companion + .project-companion {
			display: flex;
			flex-direction: column;
			gap: 24px;
			align-items: stretch;
			padding: 0;
			border: 0;
		}
		.project-companion .project-art {
			height: 290px;
		}
		.project-companion h3 {
			font-size: 36px;
		}
		.project-companion .project-description {
			font-size: 16px;
		}
		.project-context {
			font-size: 13px;
		}
		.software-bridge {
			grid-template-columns: 125px 1fr;
			gap: 22px;
		}
		.software-bridge > img {
			width: 125px;
		}
		.software-bridge .bridge-action {
			grid-column: 2;
			max-width: none;
			margin-top: -9px;
		}
		.projects-heading > p {
			font-size: 14px;
		}
	}
	@media (max-width: 600px) {
		.projects {
			padding-top: 54px;
			padding-bottom: 43px;
		}
		.projects-heading {
			display: block;
			margin-bottom: 32px;
		}
		.projects-heading h2 {
			font-size: 54px;
		}
		.projects-heading > p {
			font-size: 15px;
			margin-top: 21px;
			max-width: 310px;
		}
		.project-feature {
			display: block;
		}
		.serv0-art {
			height: 375px;
			margin-bottom: 26px;
		}
		.project-feature h3 {
			font-size: 58px;
		}
		.project-title {
			display: flex;
			align-items: center;
		}
		.project-state {
			margin: 0;
			font-size: 12px;
		}
		.project-description {
			margin-top: 20px;
			font-size: 16px;
		}
		.project-record {
			flex-direction: row;
			align-items: end;
			gap: 18px;
			font-size: 12px;
			margin-top: 24px;
			padding-top: 20px;
		}
		.project-record a {
			font-size: 12px;
			gap: 8px;
		}
		.project-companions {
			display: block;
			margin-top: 41px;
		}
		.project-companion,
		.project-companion + .project-companion {
			display: flex;
			gap: 24px;
			padding-top: 30px;
			border-top: 1px solid var(--line);
		}
		.project-companion + .project-companion {
			margin-top: 32px;
		}
		.project-companion .project-art {
			height: 305px;
		}
		.project-companion h3 {
			font-size: 39px;
		}
		.project-content h3 svg {
			display: block;
			width: 20px;
			height: 20px;
		}
		.project-companion .project-description {
			margin-top: 17px;
		}
		.project-context {
			margin-top: 17px;
		}
		.project-link {
			margin-top: 17px;
		}
		.monstrosity-art img {
			width: 115%;
			margin-left: -7.5%;
		}
		.software-bridge {
			margin-top: 39px;
			padding-top: 28px;
			grid-template-columns: 1fr;
			gap: 23px;
		}
		.software-bridge > img {
			width: 158px;
		}
		.software-bridge .bridge-action {
			grid-column: 1;
			margin: 0;
			font-size: 13px;
		}
		.software-bridge > span > span {
			font-size: 14px;
			max-width: 32ch;
		}
		.hero-footer {
			align-items: center;
			padding-top: 17px;
		}
		.hero-project strong {
			font-size: 22px;
			margin-right: 8px;
		}
		.hero-project small {
			font-size: 12px;
			max-width: 205px;
		}
		.hero-footer a {
			max-width: 106px;
			font-size: 12px;
		}
		.panel-toggle {
			bottom: 126px;
		}
		.hero-footer .hero-project {
			max-width: 213px;
		}
	}

	@media (max-width: 360px) {
		.project-title {
			align-items: start;
			flex-direction: column;
			gap: 12px;
		}
	}
	@media (prefers-reduced-motion: reduce) {
		.first-name,
		.surname,
		.machine {
			will-change: auto;
		}
	}
</style>
