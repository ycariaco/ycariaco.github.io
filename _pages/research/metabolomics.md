---
layout: page
title: Metabolomics
permalink: /research/metabolomics/
nav: false
---

{% include research_page.liquid %}

<div class="rp">

<p class="rp-lede">Metabolomics measures the small molecules in a sample, such as sugars, amino acids, lipids and their breakdown products. These are the products of cellular metabolism, so they describe the biochemical state of the tissue.</p>

<h2>What it is for</h2>

<p>Metabolites sit at the end of the chain of regulation, so small changes in a pathway can be detectable here.<sup><a href="#ref-1">1</a></sup> They also include compounds that do not come from the genome at all, such as dietary components, drugs, environmental contaminants and products of gut microbes. In placental research it is used to:</p>

<ul>
  <li>compare metabolite profiles between groups of placentas or maternal samples;</li>
  <li>identify which metabolic pathways are altered, as a basis for testing mechanisms;</li>
  <li>measure exposure to external chemicals and the metabolic response to them;</li>
  <li>map where metabolites are located within the tissue (mass spectrometry imaging).<sup><a href="#ref-4">4</a></sup></li>
</ul>

<figure class="rp-fig">
  <div class="rp-fig-frame">
    <svg viewBox="0 0 860 260" role="img" aria-label="The layers of biological information, with metabolites closest to what biochemical state" data-rp-hotgroup="met-readout">
      <g class="rp-plate">
        <rect x="0" y="0" width="860" height="260" rx="14" fill="#ffffff"/>
        <defs>
          <linearGradient id="met-grad" x1="0" y1="0" x2="1" y2="0">
            <stop offset="0%" stop-color="#9cc5ee"/>
            <stop offset="100%" stop-color="#d6336c"/>
          </linearGradient>
        </defs>

        <rect x="40" y="132" width="780" height="10" rx="5" fill="url(#met-grad)" opacity="0.55"/>

        <g class="rp-hot" data-rp-text="&lt;strong&gt;Genome &mdash; potential.&lt;/strong&gt; Fixed at conception and almost identical in every cell. It is a list of possibilities.">
          <circle class="rp-hot-shape" cx="105" cy="137" r="48" fill="#e8f3ff" stroke="#9cc5ee" stroke-width="2.5"/>
          <text x="105" y="143" font-size="15" font-weight="700" text-anchor="middle" fill="#1d4ed8">Genome</text>
          <text x="105" y="214" font-size="13" text-anchor="middle" fill="#6b7280">potential</text>
        </g>

        <g class="rp-hot" data-rp-text="&lt;strong&gt;Transcriptome &mdash; gene expression.&lt;/strong&gt; Which genes are switched on at this moment.">
          <circle class="rp-hot-shape" cx="302" cy="137" r="48" fill="#eef2ff" stroke="#a5b4fc" stroke-width="2.5"/>
          <text x="302" y="143" font-size="14" font-weight="700" text-anchor="middle" fill="#4338ca">Transcripts</text>
          <text x="302" y="214" font-size="13" text-anchor="middle" fill="#6b7280">expression</text>
        </g>

        <g class="rp-hot" data-rp-text="&lt;strong&gt;Proteome &mdash; functional molecules.&lt;/strong&gt; The enzymes, pumps and scaffolds that do the work.">
          <circle class="rp-hot-shape" cx="498" cy="137" r="48" fill="#f3e8ff" stroke="#c4a3ee" stroke-width="2.5"/>
          <text x="498" y="143" font-size="15" font-weight="700" text-anchor="middle" fill="#6d28d9">Proteins</text>
          <text x="498" y="214" font-size="13" text-anchor="middle" fill="#6b7280">function</text>
        </g>

        <g class="rp-hot" data-rp-text="&lt;strong&gt;Metabolome &mdash; biochemical state.&lt;/strong&gt; The substrates and products of every reaction, plus everything the environment added: drugs, contaminants, diet. Closest to the observable outcome, and the fastest to change.">
          <circle class="rp-hot-shape" cx="695" cy="137" r="48" fill="#fde7ef" stroke="#f3a7c6" stroke-width="2.5"/>
          <text x="695" y="143" font-size="14" font-weight="700" text-anchor="middle" fill="#b4185c">Metabolites</text>
          <text x="695" y="214" font-size="13" font-weight="700" text-anchor="middle" fill="#b4185c">biochemical state</text>
        </g>

        <text x="40" y="44" font-size="13" fill="#6b7280">Hover or tap a layer.</text>
        <text x="40" y="72" font-size="13" fill="#6b7280">Further from the genome &rarr;</text>
        <text x="820" y="72" font-size="13" text-anchor="end" fill="#6b7280">&larr; closer to the outcome</text>
      </g>
    </svg>
  </div>
  <div class="rp-readout" id="met-readout">Hover or tap a layer to see what it tells you.</div>
  <figcaption>Figure 1. Levels of biological information. Metabolites lie closest to the functional state of the cell and also reflect external exposures.</figcaption>
</figure>

<h2>How it works</h2>

<ol class="rp-steps">
  <li><h4>Extract</h4><p>Metabolites are extracted from tissue or fluid with solvents, and the proteins are removed.</p></li>
  <li><h4>Separate</h4><p>Chromatography spreads the molecules over time so that the instrument sees only a few at once.</p></li>
  <li><h4>Detect</h4><p>A mass spectrometer measures the mass-to-charge ratio of each molecule, or an NMR spectrometer records its magnetic signature.</p></li>
  <li><h4>Identify</h4><p>Measured masses and fragmentation patterns are matched to reference libraries and, where possible, to authentic chemical standards.</p></li>
  <li><h4>Quantify and compare</h4><p>Signal intensities are normalised, and statistics identify metabolites that differ between groups.</p></li>
</ol>

<h3>Untargeted and targeted analysis</h3>

<div class="rp-deck">
  <div class="rp-card">
    <span class="rp-card-tag">Untargeted</span>
    <h4>Cast a wide net</h4>
    <p>Measure everything the instrument can detect, with no list decided in advance. Excellent for discovering something unexpected. Results are relative, and working out what an unknown signal <em>is</em> is the bottleneck.</p>
  </div>
  <div class="rp-card">
    <span class="rp-card-tag">Targeted</span>
    <h4>Measure a chosen list precisely</h4>
    <p>Quantify a predefined panel using authentic chemical standards. Gives true concentrations with far better precision &mdash; but is blind to everything not on the list.</p>
  </div>
</div>

<h2>Analytical platforms</h2>

<p>Three platforms are in common use, and each has strengths and weaknesses.<sup><a href="#ref-2">2</a>,<a href="#ref-3">3</a></sup></p>

<div class="rp-tabs">
  <div class="rp-tablist" role="tablist" aria-label="Metabolomics platforms">
    <button class="rp-tab" role="tab" type="button">LC&ndash;MS</button>
    <button class="rp-tab" role="tab" type="button">GC&ndash;MS</button>
    <button class="rp-tab" role="tab" type="button">NMR</button>
  </div>

  <div class="rp-panel" role="tabpanel">
    <p><strong>Liquid chromatography&ndash;mass spectrometry.</strong> The workhorse of discovery work.</p>
    <p><strong>Strength:</strong> highest sensitivity and broadest coverage. It handles fats, nucleotides and cofactors without chemical modification.</p>
    <p><strong>Weakness:</strong> other molecules in the sample can suppress the signal; the instrument drifts over long runs; and identification is inferential unless matched to a standard.</p>
  </div>

  <div class="rp-panel" role="tabpanel" hidden>
    <p><strong>Gas chromatography&ndash;mass spectrometry.</strong> The most reliable for small, polar molecules.</p>
    <p><strong>Strength:</strong> highly reproducible spectra mean universal libraries exist, so identification is the most trustworthy of the three for sugars, organic acids and amino acids.</p>
    <p><strong>Weakness:</strong> it only works on molecules that can be vaporised, which requires chemically modifying the sample first &mdash; adding variability and excluding many lipids.</p>
  </div>

  <div class="rp-panel" role="tabpanel" hidden>
    <p><strong>Nuclear magnetic resonance.</strong> The quantitative, reproducible one.</p>
    <p><strong>Strength:</strong> it does not destroy the sample, signal is directly proportional to concentration, it is reproducible between labs and over years, and it needs minimal preparation.</p>
    <p><strong>Weakness:</strong> orders of magnitude less sensitive than mass spectrometry, so it sees only the most abundant molecules, and crowded spectra overlap heavily.</p>
  </div>
</div>


<h2>Limitations</h2>

<ul>
  <li><strong>Identification confidence.</strong> A measured mass can match several compounds. Only a match to an authentic standard gives a confirmed identity.<sup><a href="#ref-2">2</a></sup></li>
  <li><strong>Sample handling.</strong> Metabolite levels change quickly after collection, so collection and storage must be standardised.</li>
  <li><strong>Instrument drift.</strong> Signal changes over long runs, which is corrected with pooled quality-control samples.<sup><a href="#ref-3">3</a></sup></li>
  <li><strong>Association, not mechanism.</strong> A metabolite that differs between groups is a candidate. Establishing its role requires functional experiments.</li>
</ul>

<a class="rp-back" href="{{ '/projects/' | relative_url }}">&larr; Back to research streams</a>

<div class="rp-refs">
  <div class="rp-refs-title">References</div>
  <ol>
    <li id="ref-1" value="1">Johnson CH, Ivanisevic J, Siuzdak G. Metabolomics: beyond biomarkers and towards mechanisms. <em>Nature Reviews Molecular Cell Biology</em>. 2016;17(7):451&ndash;459. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC5729912/" target="_blank" rel="noopener">PMC5729912</a></li>
    <li id="ref-2" value="2">Sumner LW, Amberg A, Barrett D, et al. Proposed minimum reporting standards for chemical analysis: Chemical Analysis Working Group (CAWG), Metabolomics Standards Initiative. <em>Metabolomics</em>. 2007;3(3):211&ndash;221. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC3772505/" target="_blank" rel="noopener">PMC3772505</a></li>
    <li id="ref-3" value="3">Dunn WB, Broadhurst D, Begley P, et al. Procedures for large-scale metabolic profiling of serum and plasma using gas chromatography and liquid chromatography coupled to mass spectrometry. <em>Nature Protocols</em>. 2011;6(7):1060&ndash;1083. <a href="https://pubmed.ncbi.nlm.nih.gov/21720319/" target="_blank" rel="noopener">PubMed 21720319</a></li>
    <li id="ref-4" value="4">Pace CL, Horman B, Patisaul H, et al. Analysis of neurotransmitters in rat placenta exposed to flame retardants using IR-MALDESI mass spectrometry imaging. <em>Analytical and Bioanalytical Chemistry</em>. 2020;412(15):3745&ndash;3752. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC7228838/" target="_blank" rel="noopener">PMC7228838</a></li>
  </ol>
</div>

</div>
