---
layout: page
title: Proteomics
permalink: /research/proteomics/
nav: false
---

{% include research_page.liquid %}

<div class="rp">

<p class="rp-lede">Proteomics identifies and quantifies the proteins in a tissue. Proteins carry out most cellular functions, so measuring them shows which processes are active in a sample.</p>

<h2>What it is for</h2>

<p>Gene expression is regulated after transcription, through the efficiency of translation and the rate of protein degradation. Transcript levels therefore do not reliably predict protein levels.<sup><a href="#ref-1">1</a>,<a href="#ref-2">2</a></sup> In a study of more than 5,000 mammalian genes, protein abundance was controlled predominantly at the level of translation.<sup><a href="#ref-3">3</a></sup> Proteomics measures the functional molecules directly. In placental research it is used to:</p>

<ul>
  <li>compare protein levels between groups of placentas, for example exposed versus unexposed;</li>
  <li>identify which pathways and cell functions differ, as a basis for testing mechanisms;</li>
  <li>detect modifications such as phosphorylation that change protein activity without changing protein amount;</li>
  <li>map where proteins are located within the tissue (spatial proteomics).</li>
</ul>

<figure class="rp-fig">
  <div class="rp-fig-frame">
    <svg viewBox="0 0 860 300" role="img" aria-label="From gene to protein, showing three layers where regulation happens" data-rp-hotgroup="prot-readout">
      <g class="rp-plate">
        <rect x="0" y="0" width="860" height="300" rx="14" fill="#ffffff"/>
        <defs>
          <marker id="pr-ar" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto">
            <path d="M0 0 L10 5 L0 10 Z" fill="#b4185c"/>
          </marker>
        </defs>

        <g class="rp-hot" data-rp-text="&lt;strong&gt;DNA &mdash; the template.&lt;/strong&gt; Almost identical in every cell of the body. It tells you what a cell &lt;em&gt;could&lt;/em&gt; make, not what it is making.">
          <rect class="rp-hot-shape" x="30" y="90" width="150" height="100" rx="14" fill="#e8f3ff" stroke="#9cc5ee" stroke-width="2"/>
          <text x="105" y="128" font-size="16" font-weight="700" text-anchor="middle" fill="#1d4ed8">DNA</text>
          <text x="105" y="152" font-size="13" text-anchor="middle" fill="#4b5563">gene sequence</text>
          <text x="105" y="171" font-size="12" text-anchor="middle" fill="#6b7280">potential</text>
        </g>

        <g class="rp-hot" data-rp-text="&lt;strong&gt;RNA &mdash; the transcript.&lt;/strong&gt; Shows which genes are switched on right now. Useful, but the cell can delay translation or degrade the protein quickly, so transcript abundance does not give protein abundance.">
          <rect class="rp-hot-shape" x="270" y="90" width="150" height="100" rx="14" fill="#fff4d6" stroke="#e8c15a" stroke-width="2"/>
          <text x="345" y="128" font-size="16" font-weight="700" text-anchor="middle" fill="#92400e">RNA</text>
          <text x="345" y="152" font-size="13" text-anchor="middle" fill="#4b5563">transcripts</text>
          <text x="345" y="171" font-size="12" text-anchor="middle" fill="#6b7280">expression</text>
        </g>

        <g class="rp-hot" data-rp-text="&lt;strong&gt;Protein &mdash; the functional product.&lt;/strong&gt; Enzymes, transporters, structural scaffolds and secreted hormones. This is what actually runs the cell, and what a drug or a contaminant usually acts on.">
          <rect class="rp-hot-shape" x="510" y="90" width="150" height="100" rx="14" fill="#fde7ef" stroke="#f3a7c6" stroke-width="2"/>
          <text x="585" y="128" font-size="16" font-weight="700" text-anchor="middle" fill="#b4185c">Protein</text>
          <text x="585" y="152" font-size="13" text-anchor="middle" fill="#4b5563">proteins</text>
          <text x="585" y="171" font-size="12" text-anchor="middle" fill="#6b7280">function</text>
        </g>

        <g class="rp-hot" data-rp-text="&lt;strong&gt;Post-translational modifications (PTMs).&lt;/strong&gt; Chemical tags added after a protein is built can switch its activity on or off. Two samples can contain the same amount of a protein and differ in activity. Only protein-level measurement detects this.">
          <rect class="rp-hot-shape" x="730" y="90" width="110" height="100" rx="14" fill="#f3e8ff" stroke="#c4a3ee" stroke-width="2"/>
          <text x="785" y="128" font-size="15" font-weight="700" text-anchor="middle" fill="#6d28d9">PTMs</text>
          <text x="785" y="152" font-size="13" text-anchor="middle" fill="#4b5563">modifications</text>
          <text x="785" y="171" font-size="12" text-anchor="middle" fill="#6b7280">activity</text>
        </g>

        <g stroke="#b4185c" stroke-width="3" fill="none" marker-end="url(#pr-ar)">
          <line x1="184" y1="140" x2="262" y2="140"/>
          <line x1="424" y1="140" x2="502" y2="140"/>
          <line x1="664" y1="140" x2="722" y2="140"/>
        </g>

        <text x="223" y="76" font-size="12.5" text-anchor="middle" fill="#6b7280">transcription</text>
        <text x="463" y="76" font-size="12.5" text-anchor="middle" fill="#6b7280">translation</text>
        <text x="693" y="76" font-size="12.5" text-anchor="middle" fill="#6b7280">modification</text>

        <path d="M345 214 L 345 238 L 585 238 L 585 214" stroke="#b4185c" stroke-width="2.5" fill="none"/>
        <text x="465" y="264" font-size="14" font-weight="700" text-anchor="middle" fill="#b4185c">Regulation occurs at every step</text>

        <text x="30" y="40" font-size="13" fill="#6b7280">Hover or tap a stage.</text>
      </g>
    </svg>
  </div>
  <div class="rp-readout" id="prot-readout">Hover or tap a stage of the diagram to see what each layer does and does not tell you.</div>
  <figcaption>Figure 1. From gene to functional protein. Each arrow is a regulatory step, so RNA abundance is an incomplete proxy for protein abundance.</figcaption>
</figure>

<h2>How it works</h2>

<p>The standard method is bottom-up liquid chromatography&ndash;tandem mass spectrometry (LC-MS/MS): proteins are cut into peptides, the peptides are separated and weighed, and their sequences are read from fragment masses.</p>

<ol class="rp-steps">
  <li>
    <h4>Extract and unfold</h4>
    <p>Proteins are pulled out of the tissue and unfolded so that the enzyme in the next step can reach them.</p>
  </li>
  <li>
    <h4>Digest into peptides</h4>
    <p>An enzyme — usually trypsin — cuts every protein into short pieces called peptides. Thousands of proteins become hundreds of thousands of peptides.</p>
  </li>
  <li>
    <h4>Separate in time</h4>
    <p>A liquid chromatography column releases the peptides gradually rather than all at once, so the instrument sees a manageable few at any moment.</p>
  </li>
  <li>
    <h4>Weigh the peptides</h4>
    <p>The mass spectrometer measures the mass-to-charge ratio of each intact peptide as it emerges.</p>
  </li>
  <li>
    <h4>Break them and read the fragments</h4>
    <p>Selected peptides are shattered, and the masses of the fragments spell out the peptide's amino-acid sequence.</p>
  </li>
  <li>
    <h4>Match to a database</h4>
    <p>Software matches the spectra to predicted peptides for the species, rebuilds the proteins, and controls the false-discovery rate.</p>
  </li>
</ol>

<h3>Acquisition strategies</h3>

<div class="rp-tabs">
  <div class="rp-tablist" role="tablist" aria-label="Acquisition strategies">
    <button class="rp-tab" role="tab" type="button">DDA &mdash; pick the loudest</button>
    <button class="rp-tab" role="tab" type="button">DIA &mdash; break everything</button>
  </div>

  <div class="rp-panel" role="tabpanel">
    <p><strong>Data-dependent acquisition.</strong> At each moment, the instrument picks the most intense peptides and fragments only those. It is intuitive and fast.</p>
    <p>The catch is that <em>which</em> peptides are picked depends on what else happens to be emerging at the same moment. A peptide chosen in sample A may be overlooked in sample B — producing <strong>stochastic missing values</strong> across a cohort. That is a property of the method, not of the biology.<sup><a href="#ref-6">6</a></sup></p>
  </div>

  <div class="rp-panel" role="tabpanel" hidden>
    <p><strong>Data-independent acquisition</strong> (including SWATH-MS). Instead of choosing, the instrument fragments <em>everything</em> within a mass window, systematically and without bias, and software then searches those crowded spectra for peptides it already expects to find.<sup><a href="#ref-6">6</a></sup></p>
    <p>That makes it well suited to comparing many samples consistently — exactly the situation in placental research, where the question is almost always how one group of placentas differs from another.</p>
  </div>
</div>


<h2>Spatial proteomics</h2>

<p>Bulk analysis averages across all cell types in a tissue. Spatial methods preserve location. Imaging mass cytometry detects dozens of protein markers in a tissue section at subcellular resolution.<sup><a href="#ref-6">6</a></sup> Deep Visual Proteomics combines imaging with laser microdissection, so that selected single cells can be analysed by mass spectrometry.<sup><a href="#ref-7">7</a></sup> Mass spectrometry imaging has also been applied to placental tissue.<sup><a href="#ref-8">8</a></sup></p>

<h2>Limitations</h2>

<ul>
  <li><strong>Dynamic range.</strong> Protein concentrations in plasma span about ten orders of magnitude, so abundant proteins can mask rare ones.<sup><a href="#ref-5">5</a></sup></li>
  <li><strong>Missing values.</strong> In data-dependent acquisition, a peptide detected in one sample may not be selected in another, which leaves gaps that must be handled statistically.<sup><a href="#ref-4">4</a></sup></li>
  <li><strong>Association, not mechanism.</strong> A protein that differs between groups is a candidate. Establishing its role requires functional experiments.</li>
</ul>

<a class="rp-back" href="{{ '/projects/' | relative_url }}">&larr; Back to research streams</a>

<div class="rp-refs">
  <div class="rp-refs-title">References</div>
  <ol>
    <li id="ref-1" value="1">Liu Y, Beyer A, Aebersold R. On the dependency of cellular protein levels on mRNA abundance. <em>Cell</em>. 2016;165(3):535&ndash;550. <a href="https://doi.org/10.1016/j.cell.2016.03.014" target="_blank" rel="noopener">doi:10.1016/j.cell.2016.03.014</a></li>
    <li id="ref-2" value="2">Vogel C, Marcotte EM. Insights into the regulation of protein abundance from proteomic and transcriptomic analyses. <em>Nature Reviews Genetics</em>. 2012;13(4):227&ndash;232. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC3654667/" target="_blank" rel="noopener">PMC3654667</a></li>
    <li id="ref-3" value="3">Schwanhäusser B, Busse D, Li N, et al. Global quantification of mammalian gene expression control. <em>Nature</em>. 2011;473(7347):337&ndash;342. <a href="https://doi.org/10.1038/nature10098" target="_blank" rel="noopener">doi:10.1038/nature10098</a></li>
    <li id="ref-4" value="4">Ludwig C, Gillet L, Rosenberger G, Amon S, Collins BC, Aebersold R. Data-independent acquisition-based SWATH-MS for quantitative proteomics: a tutorial. <em>Molecular Systems Biology</em>. 2018;14(8):e8126. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC6088389/" target="_blank" rel="noopener">PMC6088389</a></li>
    <li id="ref-5" value="5">Anderson NL, Anderson NG. The human plasma proteome: history, character, and diagnostic prospects. <em>Molecular &amp; Cellular Proteomics</em>. 2002;1(11):845&ndash;867. <a href="https://pubmed.ncbi.nlm.nih.gov/12488461/" target="_blank" rel="noopener">PubMed 12488461</a></li>
    <li id="ref-6" value="6">Giesen C, Wang HAO, Schapiro D, et al. Highly multiplexed imaging of tumor tissues with subcellular resolution by mass cytometry. <em>Nature Methods</em>. 2014;11(4):417&ndash;422. <a href="https://doi.org/10.1038/nmeth.2869" target="_blank" rel="noopener">doi:10.1038/nmeth.2869</a></li>
    <li id="ref-7" value="7">Mund A, Coscia F, Kriston A, et al. Deep Visual Proteomics defines single-cell identity and heterogeneity. <em>Nature Biotechnology</em>. 2022;40(8):1231&ndash;1240. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC9371970/" target="_blank" rel="noopener">PMC9371970</a></li>
    <li id="ref-8" value="8">Pace CL, Horman B, Patisaul H, et al. Analysis of neurotransmitters in rat placenta exposed to flame retardants using IR-MALDESI mass spectrometry imaging. <em>Analytical and Bioanalytical Chemistry</em>. 2020;412(15):3745&ndash;3752. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC7228838/" target="_blank" rel="noopener">PMC7228838</a></li>
  </ol>
</div>

</div>
