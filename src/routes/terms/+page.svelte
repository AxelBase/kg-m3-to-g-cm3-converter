<script lang="ts">
	import { base } from '$app/paths';
</script>

<svelte:head>
	<title>Terms and Conditions | Density Converter</title>
	<meta name="description" content="Read the Terms and Conditions for using the Density Converter tool." />
	<meta property="og:title" content="Terms and Conditions | Density Converter" />
	<meta property="og:description" content="Read the Terms and Conditions for using the Density Converter tool." />
	<meta property="og:url" content="{base}/terms" />
	<meta property="og:type" content="article" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
	<div class="breadcrumbs">
		<a href="{base}/">Home</a>
		<span>/</span>
		<p>Terms and Conditions</p>
	</div>

	<article class="prose">
		<h1>Terms and Conditions</h1>

		<p class="post-meta">Effective Date: April 29, 2026</p>

		<h2>1. Introduction</h2>
		<p>Welcome to the <strong>Density Converter</strong>. By accessing or using this website, you agree to be bound by these Terms and Conditions. Please read them carefully before using the tool.</p>

		<h2>2. Description of Service</h2>
		<p>The Density Converter is a free, static web-based utility that provides real-time bidirectional conversion between <strong>kg/m³</strong> and <strong>g/cm³</strong> with five decimal places of precision. The tool operates entirely client-side and requires no registration or account creation.</p>

		<h2>3. Acceptable Use</h2>
		<p>You agree to use the Density Converter only for lawful purposes and in accordance with these terms. You must not:</p>
		<ul>
			<li>Use the tool in any way that violates applicable laws or regulations.</li>
			<li>Attempt to interfere with the proper working of the website.</li>
			<li>Remove or alter any copyright or attribution notices.</li>
		</ul>

		<h2>4. Accuracy of Results</h2>
		<p>While we strive to provide accurate conversions using the exact mathematical relationship (<strong>1 g/cm³ = 1000 kg/m³</strong>), the tool is provided on an <strong>“as is”</strong> basis. We do not guarantee that the results will meet your specific requirements or that they are free from minor rounding differences. Users are responsible for verifying critical calculations independently.</p>

		<h2>5. No Warranties</h2>
		<p>The Density Converter is provided without any warranties, express or implied. We do not warrant that the service will be uninterrupted, error-free, or free of viruses or other harmful components.</p>

		<h2>6. Limitation of Liability</h2>
		<p>To the fullest extent permitted by law, we shall not be liable for any indirect, incidental, special, consequential, or punitive damages arising from your use of the tool.</p>

		<h2>7. Intellectual Property</h2>
		<p>All content, design, and code related to the Density Converter are protected by copyright. You may use the tool freely for personal and professional purposes, but you may not copy, modify, or redistribute the underlying source code without permission.</p>

		<h2>8. Links to Other Websites</h2>
		<p>Our website may contain links to external sites. We are not responsible for the content or privacy practices of any third-party websites.</p>

		<h2>9. Changes to Terms</h2>
		<p>We reserve the right to modify these Terms and Conditions at any time. Continued use of the tool after changes are posted constitutes your acceptance of the updated terms.</p>

		<h2>10. Governing Law</h2>
		<p>These terms shall be governed by and interpreted in accordance with applicable laws. Any disputes shall be resolved in the appropriate courts.</p>

		<h2>11. Contact Us</h2>
		<p>If you have any questions about these Terms and Conditions, please reach out via our GitHub repository.</p>

		<p class="italic-note">By using the Density Converter, you acknowledge that you have read, understood, and agreed to these <strong>Terms and Conditions</strong>.</p>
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