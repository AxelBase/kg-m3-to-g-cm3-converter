<script>
    import { base } from '$app/paths';
    import { fly, fade } from 'svelte/transition';

    let kgM3 = '';
    let gCm3 = '';

    function updateFromKgM3() {
        if (kgM3 === '' || isNaN(Number(kgM3))) {
            gCm3 = '';
        } else {
            const value = Number(kgM3) / 1000;
            gCm3 = Number(value.toFixed(5)).toString();
        }
    }

    function updateFromGCm3() {
        if (gCm3 === '' || isNaN(Number(gCm3))) {
            kgM3 = '';
        } else {
            const value = Number(gCm3) * 1000;
            kgM3 = Number(value.toFixed(5)).toString();
        }
    }
</script>

<svelte:head>
	<title>Density Converter | kg/m³ to g/cm³</title>
	<meta name="description" content="Free online density converter for instant, accurate conversion between kg/m³ and g/cm³ with 5 decimal places precision. Fully client-side and privacy-friendly." />
	
	<meta property="og:title" content="Density Converter | kg/m³ to g/cm³" />
	<meta property="og:description" content="Free online density converter for instant, accurate conversion between kg/m³ and g/cm³ with 5 decimal places precision. Fully client-side and privacy-friendly." />
	<meta property="og:url" content="{base}/" />
	<meta property="og:type" content="website" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head><section id="home" class="py-5 mt-4" in:fade={{ duration: 800 }}>

    <div class="container">
        <div class="text-center mb-5">
            <h1 class="display-4 fw-bold mb-3 text-brand">Density Converter</h1>
            <p class="lead text-muted mx-auto" style="max-width: 600px;">
                Precise, bidirectional conversion for scientific and industrial applications.
            </p>
        </div>

        <div class="row justify-content-center">
            <div class="col-lg-6">
                <div class="card p-4 p-md-5">
                    <div class="mb-4">
                        <label for="kg-input" class="form-label fw-bold small text-uppercase">Kilograms (kg/m³)</label>
                        <div class="input-group">
                            <input
                                id="kg-input"
                                type="number"
                                class="form-control form-control-lg"
                                placeholder="0.00"
                                bind:value={kgM3}
                                on:input={updateFromKgM3}
                            />
                            <span class="input-group-text bg-transparent border-0 fw-bold">kg/m³</span>
                        </div>
                    </div>

                    <div class="text-center my-2">
                        <div class="swap-icon">⇅</div>
                    </div>

                    <div class="mb-4">
                        <label for="g-input" class="form-label fw-bold small text-uppercase">Grams (g/cm³)</label>
                        <div class="input-group">
                            <input
                                id="g-input"
                                type="number"
                                class="form-control form-control-lg"
                                placeholder="0.00"
                                bind:value={gCm3}
                                on:input={updateFromGCm3}
                            />
                            <span class="input-group-text bg-transparent border-0 fw-bold">g/cm³</span>
                        </div>
                    </div>

                    <div class="info-tag mt-3">
                        1 g/cm³ = 1000 kg/m³
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- About Section -->
<section id="about" class="py-5 bg-white">
    <div class="container py-5">
        <div class="row justify-content-center">
            <div class="col-lg-10">
                <h2 class="fw-bold mb-4 text-center">About This Density Converter</h2>
                
                <p class="lead text-center text-muted mb-5">
                    A precise, fast, and user-friendly online tool for converting between kilograms per cubic meter (kg/m³) and grams per cubic centimeter (g/cm³).
                </p>

                <div class="prose mx-auto" style="max-width: 780px;">
                    <p>The Density Converter is a lightweight, fully client-side web utility designed for engineers, scientists, students, and professionals who need accurate and instant density unit conversions.</p>
                    
                    <p>Built with precision in mind, this tool performs real-time bidirectional conversion with <strong>five decimal places</strong> of accuracy. Whether you work with materials science, fluid mechanics, civil engineering, chemistry, or environmental studies, switching between kg/m³ and g/cm³ is now effortless and reliable.</p>
                    
                    <p>Unlike many online converters, this tool runs entirely in your browser. No data is collected, no calculations are sent to any server, and no account is required. This ensures complete privacy and allows the converter to work even offline after the initial page load.</p>
                    
                    <p>The core conversion is based on the exact physical relationship: <strong>1 g/cm³ = 1000 kg/m³</strong>. All calculations maintain high internal precision before final rounding, helping you avoid common conversion errors and ensuring trustworthy results for technical work.</p>
                    
                    <p>Our goal is simple — to provide a clean, fast, and highly accurate density conversion experience that professionals and students can trust every day.</p>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- How to Use Section -->
<section id="how-to-use" class="py-5">
    <div class="container py-5">
        <h2 class="fw-bold mb-5 text-center">How to Use the Density Converter</h2>
        
        <div class="row g-4 justify-content-center">
            <div class="col-md-4">
                <div class="card h-100 p-4 border-0 shadow-sm">
                    <div class="text-primary mb-3">
                        <h1 class="display-4 fw-bold mb-0">1</h1>
                    </div>
                    <h5 class="fw-bold">Enter Your Value</h5>
                    <p class="text-muted">Type the density value into either the <strong>kg/m³</strong> field or the <strong>g/cm³</strong> field. You can start in whichever unit is more convenient for your current task.</p>
                </div>
            </div>
            
            <div class="col-md-4">
                <div class="card h-100 p-4 border-0 shadow-sm">
                    <div class="text-primary mb-3">
                        <h1 class="display-4 fw-bold mb-0">2</h1>
                    </div>
                    <h5 class="fw-bold">Watch Live Conversion</h5>
                    <p class="text-muted">As you type, the opposite field updates <strong>instantly</strong> with the converted value shown to <strong>five decimal places</strong>. The conversion is fully bidirectional.</p>
                </div>
            </div>
            
            <div class="col-md-4">
                <div class="card h-100 p-4 border-0 shadow-sm">
                    <div class="text-primary mb-3">
                        <h1 class="display-4 fw-bold mb-0">3</h1>
                    </div>
                    <h5 class="fw-bold">Copy and Apply</h5>
                    <p class="text-muted">Use the precise result directly in your reports, spreadsheets, research papers, or engineering calculations. The large, clear interface makes reading and copying results easy.</p>
                </div>
            </div>
        </div>

        <div class="text-center mt-5">
            <p class="text-muted">
                <strong>Tip:</strong> The tool automatically clears the opposite field if you delete your input or enter an invalid value, keeping the interface clean and error-free.
            </p>
        </div>
    </div>
</section>

<!-- FAQ Section -->
<section id="faq" class="py-5 bg-white">
    <div class="container py-5">
        <h2 class="fw-bold mb-5 text-center">Frequently Asked Questions</h2>
        
        <div class="accordion accordion-flush mx-auto" style="max-width: 820px;">
            
            <div class="accordion-item border-0 mb-3 shadow-sm">
                <h2 class="accordion-header">
                    <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq1">
                        Is the conversion between kg/m³ and g/cm³ exact?
                    </button>
                </h2>
                <div id="faq1" class="accordion-collapse collapse">
                    <div class="accordion-body">
                        Yes. We use the exact mathematical relationship where <strong>1 g/cm³ = 1000 kg/m³</strong>. All calculations are performed with high precision before rounding to five decimal places.
                    </div>
                </div>
            </div>

            <div class="accordion-item border-0 mb-3 shadow-sm">
                <h2 class="accordion-header">
                    <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">
                        Can I use negative values?
                    </button>
                </h2>
                <div id="faq2" class="accordion-collapse collapse">
                    <div class="accordion-body">
                        The tool accepts negative values where physically meaningful (for example, in certain theoretical or relative density calculations). However, most real-world density values are positive.
                    </div>
                </div>
            </div>

            <div class="accordion-item border-0 mb-3 shadow-sm">
                <h2 class="accordion-header">
                    <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq3">
                        Does this tool work offline?
                    </button>
                </h2>
                <div id="faq3" class="accordion-collapse collapse">
                    <div class="accordion-body">
                        Yes. Once the page is fully loaded, the converter works completely offline because all processing happens in your browser.
                    </div>
                </div>
            </div>

            <div class="accordion-item border-0 mb-3 shadow-sm">
                <h2 class="accordion-header">
                    <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq4">
                        Is my data private when using this converter?
                    </button>
                </h2>
                <div id="faq4" class="accordion-collapse collapse">
                    <div class="accordion-body">
                        Absolutely. This is a fully static, client-side application. No data is sent to any server, and we do not collect or store any input values.
                    </div>
                </div>
            </div>

            <div class="accordion-item border-0 shadow-sm">
                <h2 class="accordion-header">
                    <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq5">
                        Why show five decimal places?
                    </button>
                </h2>
                <div id="faq5" class="accordion-collapse collapse">
                    <div class="accordion-body">
                        Five decimal places provide sufficient precision for most scientific, engineering, and laboratory applications while keeping the results clean and readable.
                    </div>
                </div>
            </div>
        </div>
    </div>
</section>
<style>
    .swap-icon {
        background: var(--brand-green-light);
        color: var(--brand-green-dark);
        width: 50px;
        height: 50px;
        line-height: 46px;
        border-radius: 50%;
        display: inline-block;
        font-size: 1.5rem;
        border: 2px solid white;
        box-shadow: 0 4px 10px rgba(0,0,0,0.05);
    }

    .info-tag {
        background: var(--brand-green-light);
        color: var(--brand-green-dark);
        padding: 8px 20px;
        border-radius: 15px;
        display: inline-block;
        font-weight: 700;
        font-size: 0.85rem;
        text-align: center;
        width: 100%;
    }

    .accordion-button:not(.collapsed) {
        background-color: var(--brand-green-light);
        color: var(--brand-green-dark);
    }
</style>