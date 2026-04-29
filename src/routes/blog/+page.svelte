<script lang="ts">
    import { base } from '$app/paths';

    const posts = [
        { 
            href: '/blog/posts/post1', 
            title: 'Understanding the kg/m³ to g/cm³ Conversion', 
            description: 'Learn the fundamental relationship between these two common density units and why the conversion factor is exactly 1000.' 
        },
        { 
            href: '/blog/posts/post2', 
            title: 'Why 1 g/cm³ Equals 1000 kg/m³', 
            description: 'A detailed breakdown of the unit conversion math, including how mass and volume scales interact in the metric system.' 
        },
        { 
            href: '/blog/posts/post3', 
            title: 'Using the Live Converter Effectively', 
            description: 'Tips for getting the most accurate results with real-time bidirectional conversion and 5-decimal precision.' 
        },
        { 
            href: '/blog/posts/post4', 
            title: 'Practical Applications of Density Conversion', 
            description: 'Real-world examples from materials science, fluid mechanics, and engineering where switching between units is essential.' 
        },
        { 
            href: '/blog/posts/post5', 
            title: 'Precision Matters: Rounding & Figures', 
            description: 'How this tool handles rounding to 5 decimal places and why high precision is important in scientific calculations.' 
        },
        { 
            href: '/blog/posts/post6', 
            title: 'Common Mistakes in Density Conversion', 
            description: 'Avoid errors when converting between SI and CGS density units and how this converter prevents typical pitfalls.' 
        },
        { 
            href: '/blog/posts/post7', 
            title: 'Input Handling and Validation', 
            description: 'Exploring how proper numeric validation and instant updates improve usability and accuracy in density tools.' 
        }
    ];
</script>

<svelte:head>
    <title>Blog | Density Converter Insights</title>
    <meta name="description" content="Articles explaining density unit conversion, practical usage tips, and technical details." />
</svelte:head>

<div class="container py-5 blog-index">
    <header class="blog-header text-center mb-5">
        <div class="badge-pill mb-3">AxelBase Insights</div>
        <h1 class="display-4 fw-bold mb-3">Density Converter <span class="text-gradient">Blog</span></h1>
        <p class="subtitle">
            In-depth articles on density units, conversion principles, and practical applications for science and engineering.
        </p>
    </header>

    <div class="posts-grid">
        {#each posts as post}
            <a href="{base}{post.href}" class="post-card text-decoration-none">
                <div class="card-content">
                    <div class="icon-box mb-3">
                        <i class="bi bi-file-earmark-text"></i>
                    </div>
                    <h2 class="post-title">{post.title}</h2>
                    <p class="post-description">{post.description}</p>
                    <div class="read-more-wrapper">
                        <span class="read-more">Read Article</span>
                        <span class="arrow">&rarr;</span>
                    </div>
                </div>
            </a>
        {/each}
    </div>
</div>

<style>
    :global(:root) {
        --card-bg: rgba(255, 255, 255, 0.7);
        --card-border: rgba(0, 143, 57, 0.1);
    }

    .blog-index {
        font-family: 'Quicksand', sans-serif;
    }

    .text-gradient {
        background: linear-gradient(90deg, var(--brand-green), #6ab04c);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
    }

    .badge-pill {
        display: inline-block;
        padding: 0.5rem 1.2rem;
        background: var(--brand-green-light);
        color: var(--brand-green-dark);
        border-radius: 50px;
        font-weight: 700;
        font-size: 0.85rem;
        letter-spacing: 1px;
        text-transform: uppercase;
    }

    .subtitle {
        font-size: 1.15rem;
        color: #555;
        max-width: 650px;
        margin: 0 auto;
        line-height: 1.6;
    }

    .posts-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
        gap: 2rem;
    }

    .post-card {
        background: var(--card-bg);
        backdrop-filter: blur(12px);
        border: 1px solid var(--card-border);
        border-radius: 24px;
        padding: 2rem;
        display: flex;
        flex-direction: column;
        transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.05);
        position: relative;
        overflow: hidden;
    }

    .post-card::before {
        content: '';
        position: absolute;
        top: 0; left: 0; right: 0; height: 4px;
        background: linear-gradient(90deg, var(--brand-green), transparent);
        opacity: 0;
        transition: opacity 0.3s;
    }

    .post-card:hover {
        transform: translateY(-8px) scale(1.02);
        box-shadow: 0 20px 40px rgba(190, 189, 127, 0.2);
        background: white;
    }

    .post-card:hover::before {
        opacity: 1;
    }

    .icon-box {
        width: 45px;
        height: 45px;
        background: var(--brand-green-light);
        color: var(--brand-green);
        border-radius: 12px;
        display: flex;
        align-items: center;
        justify-content: center;
        font-size: 1.2rem;
    }

    .post-title {
        font-size: 1.4rem;
        font-weight: 700;
        margin-bottom: 1rem;
        color: #2d3436;
        line-height: 1.3;
        transition: color 0.3s;
    }

    .post-card:hover .post-title {
        color: var(--brand-green);
    }

    .post-description {
        color: #636e72;
        font-size: 0.98rem;
        line-height: 1.6;
        margin-bottom: 1.5rem;
        flex-grow: 1;
    }

    .read-more-wrapper {
        display: flex;
        align-items: center;
        gap: 8px;
        font-weight: 700;
        color: var(--brand-green);
        font-size: 0.95rem;
    }

    .arrow {
        transition: transform 0.3s ease;
    }

    .post-card:hover .arrow {
        transform: translateX(6px);
    }

    @media (max-width: 768px) {
        .blog-header h1 {
            font-size: 2.2rem;
        }
        .posts-grid {
            grid-template-columns: 1fr;
        }
    }
</style>