<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Privacy Policy | Density Converter</title>
	<meta name="description" content="Learn how the Density Converter protects your privacy with a complete no-data-collection, client-side approach." />
	<meta property="og:title" content="Privacy Policy | Density Converter" />
	<meta property="og:description" content="Learn how the Density Converter protects your privacy with a complete no-data-collection, client-side approach." />
	<meta property="og:url" content="{base}/privacy" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
	<div class="breadcrumbs">
		<a href="{base}/">Home</a>
		<span>/</span>
		<p>Privacy Policy</p>
	</div>

	<article class="prose">
		<h1>Privacy Policy</h1>

		<p class="post-meta">Effective Date: April 29, 2026</p>

		<h2>1. Introduction</h2>
		<p>Welcome to the <strong>Density Converter</strong>, a simple and accurate web utility for converting between kg/m³ and g/cm³. We are strongly committed to protecting your privacy. This tool is built as a fully static, client-side application that runs entirely in your browser.</p>

		<p>Because of this design, <strong>we do not collect, store, or process any personal data</strong>. This Privacy Policy explains our practices in clear terms and demonstrates our commitment to data minimization and user privacy.</p>

		<h2>2. Information We Do Not Collect</h2>
		<p>When you use the Density Converter, we do not collect any of the following:</p>
		<ul>
			<li><strong>Personal Information</strong> — such as your name, email address, or any other identifiable data.</li>
			<li><strong>Usage Analytics</strong> — including IP addresses, browser details, device information, or location data.</li>
			<li><strong>Input Data</strong> — all density values you enter are processed locally in your browser and are never sent to any server.</li>
			<li><strong>Cookies or Tracking</strong> — we do not use cookies, tracking pixels, or any analytics tools.</li>
		</ul>
		<p>All calculations happen instantly on your device. <strong>No data ever leaves your browser.</strong></p>

		<h2>3. How the Tool Works</h2>
		<p>The Density Converter is a stateless static web application. When you type values into the kg/m³ or g/cm³ fields, the conversion is performed using JavaScript running locally in your browser. The tool requires no account, no login, and no internet connection after the initial page load.</p>

		<p>Your entered values remain only in your browser’s memory during the session and are discarded when you close or refresh the page. We have no access to your inputs at any time.</p>

		<h2>4. Third-Party Services</h2>
		<p>This website uses Bootstrap via a public CDN for styling. The CDN provider may log standard server access information (such as IP address and request time) for security and performance reasons. However, this data is not linked to your use of the converter and we do not receive any such information.</p>

		<p>No other third-party services, advertising networks, or tracking scripts are used.</p>

		<h2>5. Data Security</h2>
		<p>Since we do not collect or store any user data, there is no risk of data breaches from our side. We recommend that you follow standard security practices such as using updated browsers and avoiding public computers when working with sensitive calculations.</p>

		<h2>6. Children’s Privacy</h2>
		<p>Our tool is suitable for general audiences and does not target children. We do not knowingly collect any information from children under the age of 13.</p>

		<h2>7. International Users</h2>
		<p>The Density Converter complies with global privacy standards including GDPR and CCPA by default, as <strong>no personal data is collected or processed</strong>.</p>

		<h2>8. Changes to This Policy</h2>
		<p>We may update this Privacy Policy occasionally. Any changes will be posted on this page with an updated effective date. Continued use of the tool after changes constitutes acceptance of the new policy.</p>

		<h2>9. Contact Us</h2>
		<p>If you have any questions about this Privacy Policy, please feel free to contact us through our GitHub repository.</p>

		<p class="italic-note">Your privacy is important to us. The Density Converter was designed from the ground up with a strict <strong>no-data-collection</strong> approach so you can use it with complete confidence.</p>
	</article>
</div>

<style>
    .post-layout {
        max-width: 850px;
        margin: 0 auto;
        padding: 3rem 1.5rem 5rem;
        font-family: 'Quicksand', sans-serif;
    }

    /* Simplified Breadcrumbs from Sample */
    .breadcrumbs {
        display: flex;
        align-items: center;
        gap: 0.5rem;
        margin-bottom: 1.5rem;
        font-size: 0.9rem;
        color: #6c757d; /* Equivalent to var(--text-secondary) */
    }

    .breadcrumbs a { 
        color: var(--brand-green); /* Using brand green for the accent */
        text-decoration: none;
    }

    .breadcrumbs a:hover { 
        text-decoration: underline; 
    }

    .breadcrumbs p {
        margin: 0;
    }

    /* Article Styling */
    .prose { 
        line-height: 1.8; 
        color: #333;
    }

    .prose .post-meta {
        display: flex;
        align-items: center;
        gap: 1rem;
        color: #6c757d;
        font-size: 0.9rem;
        margin-bottom: 2rem;
        padding-bottom: 1rem;
        border-bottom: 1px solid var(--brand-green-light);
    }

    .prose h1 { 
        font-size: clamp(2rem, 5vw, 2.5rem); 
        font-weight: 800;
        color: var(--brand-green);
        margin-bottom: 0.5rem;
        line-height: 1.2;
    }

    .prose h2 { 
        margin-top: 3rem; 
        font-weight: 700;
        color: var(--brand-green-dark);
        display: flex;
        align-items: center;
        gap: 10px;
        border-bottom: 1px solid var(--brand-green-light);
        padding-bottom: 0.5rem;
    }

    /* Subtle bubbly accent for H2 */
    .prose h2::before {
        content: '';
        display: inline-block;
        width: 4px;
        height: 1.5rem;
        background: var(--brand-green);
        border-radius: 10px;
    }

    .prose p { 
        margin-bottom: 1.25rem;
        font-size: 1.1rem;
        color: #212529; /* Matches Sample text-primary */
    }

    /* Callout/Note Box */
    .prose .italic-note {
        font-style: italic;
        color: #6c757d;
        text-align: center;
        margin-top: 3rem;
        padding: 2rem;
        border-top: 1px dashed var(--brand-green-light);
    }

    /* Highlighted Math/Units */
    :global(.prose code) {
        background: var(--brand-green-light);
        color: var(--brand-green-dark);
        padding: 0.2rem 0.4rem;
        border-radius: 6px;
        font-family: 'Fira Code', monospace;
        font-size: 0.95em;
    }

    @media (max-width: 768px) {
        .post-layout {
            padding-top: 1.5rem;
        }
    }
</style>