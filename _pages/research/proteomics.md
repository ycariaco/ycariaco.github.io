---
layout: page
title: Proteomics
permalink: /research/proteomics/
nav: false
---

{% include research_page.liquid %}

<div class="rp">

<p class="rp-lede">If the genome is the cookbook and the transcriptome is the set of recipe cards pulled out for tonight, then the proteome is what is actually on the table. Proteins are the enzymes, pumps, scaffolds and hormones that do the work — so we count them directly.</p>

<h2>Why measure proteins when you can measure RNA?</h2>

<p>It is a fair question, and the answer is that RNA is a forecast, not a measurement. Transcript levels on their own are <strong>not sufficient to predict protein levels</strong> in many situations, because cells regulate a great deal after the message is made — in how efficiently it is translated, and how fast the resulting protein is destroyed.<sup><a href="#ref-1">1</a>,<a href="#ref-2">2</a></sup> A landmark study measuring both for more than 5,000 genes found that mRNA and protein half-lives showed no correlation at all, and that protein abundance is controlled predominantly at the level of translation.<sup><a href="#ref-3">3</a></sup></p>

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

        <g class="rp-hot" data-rp-text="&lt;strong&gt;DNA &mdash; the cookbook.&lt;/strong&gt; Almost identical in every cell of the body. It tells you what a cell &lt;em&gt;could&lt;/em&gt; make, not what it is making.">
          <rect class="rp-hot-shape" x="30" y="90" width="150" height="100" rx="14" fill="#e8f3ff" stroke="#9cc5ee" stroke-width="2"/>
          <text x="105" y="128" font-size="16" font-weight="700" text-anchor="middle" fill="#1d4ed8">DNA</text>
          <text x="105" y="152" font-size="13" text-anchor="middle" fill="#4b5563">the cookbook</text>
          <text x="105" y="171" font-size="12" text-anchor="middle" fill="#6b7280">what could happen</text>
        </g>

        <g class="rp-hot" data-rp-text="&lt;strong&gt;RNA &mdash; the recipe cards.&lt;/strong&gt; Shows which genes are switched on right now. Useful, but the cell can ignore, delay, or mass-produce a recipe, so counting cards does not tell you how many dishes were cooked.">
          <rect class="rp-hot-shape" x="270" y="90" width="150" height="100" rx="14" fill="#fff4d6" stroke="#e8c15a" stroke-width="2"/>
          <text x="345" y="128" font-size="16" font-weight="700" text-anchor="middle" fill="#92400e">RNA</text>
          <text x="345" y="152" font-size="13" text-anchor="middle" fill="#4b5563">the recipe cards</text>
          <text x="345" y="171" font-size="12" text-anchor="middle" fill="#6b7280">what is planned</text>
        </g>

        <g class="rp-hot" data-rp-text="&lt;strong&gt;Protein &mdash; the dishes served.&lt;/strong&gt; Enzymes, transporters, structural scaffolds and secreted hormones. This is what actually runs the cell, and what a drug or a contaminant usually acts on.">
          <rect class="rp-hot-shape" x="510" y="90" width="150" height="100" rx="14" fill="#fde7ef" stroke="#f3a7c6" stroke-width="2"/>
          <text x="585" y="128" font-size="16" font-weight="700" text-anchor="middle" fill="#b4185c">Protein</text>
          <text x="585" y="152" font-size="13" text-anchor="middle" fill="#4b5563">the dishes served</text>
          <text x="585" y="171" font-size="12" text-anchor="middle" fill="#6b7280">what is built</text>
        </g>

        <g class="rp-hot" data-rp-text="&lt;strong&gt;Modifications &mdash; the seasoning.&lt;/strong&gt; Chemical tags added after a protein is built can switch it on or off entirely. Two samples can hold identical amounts of a protein and behave completely differently. Only protein-level measurement can see this.">
          <rect class="rp-hot-shape" x="730" y="90" width="110" height="100" rx="14" fill="#f3e8ff" stroke="#c4a3ee" stroke-width="2"/>
          <text x="785" y="128" font-size="15" font-weight="700" text-anchor="middle" fill="#6d28d9">Tags</text>
          <text x="785" y="152" font-size="13" text-anchor="middle" fill="#4b5563">the seasoning</text>
          <text x="785" y="171" font-size="12" text-anchor="middle" fill="#6b7280">on or off</text>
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
        <text x="465" y="264" font-size="14" font-weight="700" text-anchor="middle" fill="#b4185c">Most of the regulation happens in here</text>

        <text x="30" y="40" font-size="13" fill="#6b7280">Hover or tap a stage.</text>
      </g>
    </svg>
  </div>
  <div class="rp-readout" id="prot-readout">Hover or tap a stage of the diagram to see what each layer does and does not tell you.</div>
  <figcaption>Figure 1. From gene to working protein. Each arrow is a point where the cell can amplify, dampen or redirect the signal.</figcaption>
</figure>

<p>The human body bears this out. A quantitative map of the proteins in 32 normal human tissues found that many transcripts that look ubiquitous encode proteins that are tissue-specific, and that comparing the two revealed where secreted proteins are made versus where they act.<sup><a href="#ref-4">4</a></sup> Some of the biology that explains genetic disease, the authors concluded, cannot be obtained from transcript information alone.</p>

<div class="rp-plain">
  <span class="rp-plain-label">A placental example</span>
  <p>In human trophoblast cells, an enzyme called CSE becomes chemically tagged with a sugar group on a single serine amino acid. That one tag raises the enzyme's activity, boosts production of hydrogen sulfide, and <strong>suppresses the fusion of trophoblast cells</strong> — and in placentas from preeclampsia, this tagging was markedly increased.<sup><a href="#ref-5">5</a></sup> The amount of the protein was not the story. The tag on one serine was.</p>
</div>

<h2>How you actually count proteins</h2>

<p>The workhorse method is called <strong>bottom-up liquid chromatography&ndash;tandem mass spectrometry</strong> — a mouthful that unpacks into six steps. In essence you shred every protein into short pieces, weigh the pieces with extreme precision, and use the weights to work out which proteins they came from.</p>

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

<h3>Two ways of choosing what to break</h3>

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

<h2>Proteins in space: why the placenta needs more than an average</h2>

<p>A placenta is not one tissue. It has distinct zones — in the mouse, the labyrinth where exchange happens and the junctional zone that makes hormones; in humans, villous trophoblast, the outer syncytiotrophoblast, invading extravillous cells, stroma, fetal vessels and the maternal blood space. Grinding the whole organ into a single sample <strong>averages all of them together</strong>, so a strong change confined to one compartment can be diluted away — and an apparent &ldquo;placental&rdquo; change may belong to just one cell type.</p>

<div class="rp-deck">
  <div class="rp-card">
    <span class="rp-card-tag">Imaging mass cytometry</span>
    <h4>32 proteins at once, per cell</h4>
    <p>Metal-tagged antibodies are read by laser ablation and mass spectrometry, imaging up to 32 proteins and modifications simultaneously at subcellular resolution, and revealing which cell types sit next to which.<sup><a href="#ref-7">7</a></sup></p>
  </div>
  <div class="rp-card">
    <span class="rp-card-tag">Deep Visual Proteomics</span>
    <h4>Look first, then measure</h4>
    <p>AI identifies cells in an image, a laser cuts out selected single cells, and ultra-sensitive mass spectrometry profiles just those cells' proteins.<sup><a href="#ref-8">8</a></sup></p>
  </div>
  <div class="rp-card">
    <span class="rp-card-tag">Mass spectrometry imaging</span>
    <h4>Already used on placenta</h4>
    <p>In rat placentas exposed to flame retardants, imaging mass spectrometry mapped 49 neurotransmitters and related molecules and traced several reductions to a single shared enzyme.<sup><a href="#ref-9">9</a></sup></p>
  </div>
</div>

<div class="rp-caveat">
  <p><strong>A note on what exists.</strong> These methods are established in other tissues, and spatial mass spectrometry has been applied to placenta for small molecules. We are not aware of a published protein-level imaging study of human placenta. Applying them to this uniquely heterogeneous organ is what we are doing, not something already done.</p>
</div>

<h2>The one placental protein test already in clinics</h2>

<p>Proteins are not only a research tool — one placental protein ratio is already used to make decisions about patients. The placenta releases two proteins into the mother's blood: <strong>sFlt-1</strong>, which blocks blood-vessel growth, and <strong>PlGF</strong>, which promotes it. In preeclampsia the balance tips toward sFlt-1, and the ratio between them is a validated biomarker.</p>

<p>What is instructive is <em>how well</em> it works, and in which direction.</p>

<figure class="rp-fig">
  <div class="rp-fig-frame">
    <svg viewBox="0 0 860 340" role="img" aria-label="sFlt-1 to PlGF ratio performance: strong rule-out, weaker rule-in">
      <g class="rp-plate">
        <rect x="0" y="0" width="860" height="340" rx="14" fill="#ffffff"/>

        <text x="430" y="36" font-size="17" font-weight="700" text-anchor="middle" fill="#1f2937">sFlt-1:PlGF ratio in women with suspected preeclampsia</text>
        <text x="430" y="58" font-size="13" text-anchor="middle" fill="#6b7280">PROGNOSIS validation cohort, 550 women, cut-off 38</text>

        <!-- left panel -->
        <text x="215" y="108" font-size="15" font-weight="700" text-anchor="middle" fill="#15803d">Ratio &le; 38: &ldquo;rule out&rdquo;</text>
        <rect x="70" y="124" width="290" height="46" rx="9" fill="#f1f3f5"/>
        <rect x="70" y="124" width="288" height="46" rx="9" fill="#22a05a"/>
        <text x="214" y="153" font-size="17" font-weight="700" text-anchor="middle" fill="#ffffff">99.3%</text>
        <text x="215" y="194" font-size="13" text-anchor="middle" fill="#4b5563">negative predictive value</text>
        <text x="215" y="212" font-size="12" text-anchor="middle" fill="#6b7280">no preeclampsia in the next week</text>

        <!-- right panel -->
        <text x="645" y="108" font-size="15" font-weight="700" text-anchor="middle" fill="#b4185c">Ratio &gt; 38: &ldquo;rule in&rdquo;</text>
        <rect x="500" y="124" width="290" height="46" rx="9" fill="#f1f3f5"/>
        <rect x="500" y="124" width="106" height="46" rx="9" fill="#d6336c"/>
        <text x="553" y="153" font-size="17" font-weight="700" text-anchor="middle" fill="#ffffff">36.7%</text>
        <text x="645" y="194" font-size="13" text-anchor="middle" fill="#4b5563">positive predictive value</text>
        <text x="645" y="212" font-size="12" text-anchor="middle" fill="#6b7280">preeclampsia within four weeks</text>

        <rect x="40" y="240" width="780" height="70" rx="12" fill="#fde7ef"/>
        <text x="430" y="268" font-size="14.5" font-weight="700" text-anchor="middle" fill="#9d1750">A strong way to rule preeclampsia out, and a much weaker way to rule it in.</text>
        <text x="430" y="292" font-size="13" text-anchor="middle" fill="#7d1239">A negative result is very reassuring. A positive one is a reason for closer watching, not a diagnosis.</text>
      </g>
    </svg>
  </div>
  <figcaption>Figure 2. Performance of the sFlt-1:PlGF ratio in the PROGNOSIS study.<sup><a href="#ref-10">10</a></sup> In a sicker, already-hospitalised population (PRAECIS, 1,014 women), the same kind of test reached a positive predictive value of 65% and a negative predictive value of 96%.<sup><a href="#ref-11">11</a></sup> The difference reflects who was being tested, not the biology.</figcaption>
</figure>

<h3>What proteomics has found in the placenta itself</h3>

<ul>
  <li>Placentas from preeclampsia contain abnormally aggregated proteins. Profiling the detergent-insoluble fraction identified <strong>2,066 proteins</strong>, of which 110 were increased and 108 decreased in preeclampsia, with the up-regulated ones enriched for lipid metabolism.<sup><a href="#ref-12">12</a></sup></li>
  <li>In early-onset preeclampsia, a two-stage design found <strong>59 differentially expressed proteins</strong> in discovery, then confirmed six by targeted measurement and implicated oestrogen signalling.<sup><a href="#ref-13">13</a></sup> Discovery followed by independent confirmation is the pattern that separates a finding from a hunch.</li>
  <li>Despite two decades of effort across blood, urine, amniotic fluid and tissue, a review concluded that questions of clinical utility and of explaining the disease's origin &ldquo;remain to be answered.&rdquo;<sup><a href="#ref-14">14</a></sup></li>
</ul>

<h2>What we do with it</h2>

<p>Our proteomics work asks how prenatal stressors change the protein landscape of the placenta and, where relevant, the fetal brain. In our prenatal opioid and cannabis project, global proteomics gives a broad overview of thousands of proteins while spatial proteomics maps changes within specific brain regions and cell types — an ongoing effort to connect placental dysfunction to altered fetal brain development along the <a href="{{ '/research/psychoactive/' | relative_url }}">placenta&ndash;brain axis</a>.</p>

<p>It also connects directly to our published findings. In inflammation-driven preeclampsia we found that placental iron accumulated while the iron-storage protein ferritin fell — a protein-level signature that, together with ferroptosis-related gene sets, localised to trophoblasts and stromal cells.<sup><a href="#ref-15">15</a></sup> And in the NAD⁺ work, the same placentas that had lost NAD⁺ also showed fewer mitochondrial proteins.<sup><a href="#ref-16">16</a></sup></p>

<h2>Where it can mislead</h2>

<details class="rp-acc">
  <summary>The dynamic-range problem</summary>
  <div class="rp-acc-body">
    <p>In human plasma, more than <strong>ten orders of magnitude</strong> in concentration separate the most abundant protein, albumin, from the rarest proteins measured clinically.<sup><a href="#ref-17">17</a></sup> No instrument spans that in a single run, so abundant proteins crowd out the interesting scarce ones. The placenta is soaked in maternal and fetal blood, so the same problem arrives through the tissue; careful washing and sample preparation are part of the method, not an afterthought.</p>
  </div>
</details>

<details class="rp-acc">
  <summary>Missing values</summary>
  <div class="rp-acc-body">
    <p>As described above, a peptide seen in one sample may simply not be selected in another. That is a feature of how the data were acquired, not of the biology. Filling the gaps with statistical guesses can invent differences that are not there, so how a study handles missing values is worth checking before trusting its headline result.<sup><a href="#ref-6">6</a></sup></p>
  </div>
</details>

<details class="rp-acc">
  <summary>Imaging methods only find what you look for</summary>
  <div class="rp-acc-body">
    <p>Antibody-based imaging measures only the proteins you chose antibodies for. It is hypothesis-led by design, in contrast to mass-spectrometry discovery, which can surprise you. The two approaches complement each other, and we use both for exactly that reason.</p>
  </div>
</details>

<details class="rp-acc">
  <summary>Biomarker enthusiasm needs a reality check</summary>
  <div class="rp-acc-body">
    <p>A well-known review of plasma proteomics noted that new protein diagnostics were being approved at a rate of fewer than one a year, despite enormous effort — a sober reminder that discovering a protein that differs between groups is far easier than building a test a clinic can rely on.<sup><a href="#ref-17">17</a></sup></p>
  </div>
</details>

<div class="rp-plain">
  <span class="rp-plain-label">The takeaway</span>
  <p>RNA tells us what a placenta intends. Proteins tell us what it has done. When the two disagree, that disagreement is usually where the biology is.</p>
</div>

<a class="rp-back" href="{{ '/projects/' | relative_url }}">&larr; Back to research streams</a>

<div class="rp-refs">
  <div class="rp-refs-title">References</div>
  <ol>
    <li id="ref-1" value="1">Liu Y, Beyer A, Aebersold R. On the dependency of cellular protein levels on mRNA abundance. <em>Cell</em>. 2016;165(3):535&ndash;550. <a href="https://doi.org/10.1016/j.cell.2016.03.014" target="_blank" rel="noopener">doi:10.1016/j.cell.2016.03.014</a></li>
    <li id="ref-2" value="2">Vogel C, Marcotte EM. Insights into the regulation of protein abundance from proteomic and transcriptomic analyses. <em>Nature Reviews Genetics</em>. 2012;13(4):227&ndash;232. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC3654667/" target="_blank" rel="noopener">PMC3654667</a></li>
    <li id="ref-3" value="3">Schwanhäusser B, Busse D, Li N, et al. Global quantification of mammalian gene expression control. <em>Nature</em>. 2011;473(7347):337&ndash;342. <a href="https://doi.org/10.1038/nature10098" target="_blank" rel="noopener">doi:10.1038/nature10098</a></li>
    <li id="ref-4" value="4">Jiang L, Wang M, Lin S, et al. A quantitative proteome map of the human body. <em>Cell</em>. 2020;183(1):269&ndash;283. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC7575058/" target="_blank" rel="noopener">PMC7575058</a></li>
    <li id="ref-5" value="5">Liu J, Shao X, Qin W, et al. Quantitative chemoproteomics reveals O-GlcNAcylation of cystathionine &gamma;-lyase (CSE) represses trophoblast syncytialization. <em>Cell Chemical Biology</em>. 2021;28(6):788&ndash;801. <a href="https://doi.org/10.1016/j.chembiol.2021.01.024" target="_blank" rel="noopener">doi:10.1016/j.chembiol.2021.01.024</a></li>
    <li id="ref-6" value="6">Ludwig C, Gillet L, Rosenberger G, Amon S, Collins BC, Aebersold R. Data-independent acquisition-based SWATH-MS for quantitative proteomics: a tutorial. <em>Molecular Systems Biology</em>. 2018;14(8):e8126. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC6088389/" target="_blank" rel="noopener">PMC6088389</a></li>
    <li id="ref-7" value="7">Giesen C, Wang HAO, Schapiro D, et al. Highly multiplexed imaging of tumor tissues with subcellular resolution by mass cytometry. <em>Nature Methods</em>. 2014;11(4):417&ndash;422. <a href="https://doi.org/10.1038/nmeth.2869" target="_blank" rel="noopener">doi:10.1038/nmeth.2869</a></li>
    <li id="ref-8" value="8">Mund A, Coscia F, Kriston A, et al. Deep Visual Proteomics defines single-cell identity and heterogeneity. <em>Nature Biotechnology</em>. 2022;40(8):1231&ndash;1240. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC9371970/" target="_blank" rel="noopener">PMC9371970</a></li>
    <li id="ref-9" value="9">Pace CL, Horman B, Patisaul H, et al. Analysis of neurotransmitters in rat placenta exposed to flame retardants using IR-MALDESI mass spectrometry imaging. <em>Analytical and Bioanalytical Chemistry</em>. 2020;412(15):3745&ndash;3752. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC7228838/" target="_blank" rel="noopener">PMC7228838</a></li>
    <li id="ref-10" value="10">Zeisler H, Llurba E, Chantraine F, et al. Predictive value of the sFlt-1:PlGF ratio in women with suspected preeclampsia. <em>New England Journal of Medicine</em>. 2016;374(1):13&ndash;22. <a href="https://pubmed.ncbi.nlm.nih.gov/26735990/" target="_blank" rel="noopener">PubMed 26735990</a></li>
    <li id="ref-11" value="11">Thadhani R, Lemoine E, Rana S, et al. Circulating angiogenic factor levels in hypertensive disorders of pregnancy (PRAECIS). <em>NEJM Evidence</em>. 2022;1(12):EVIDoa2200161. <a href="https://pubmed.ncbi.nlm.nih.gov/38319832/" target="_blank" rel="noopener">PubMed 38319832</a></li>
    <li id="ref-12" value="12">Zhang W, Chen X, Yan Z, et al. Detergent-insoluble proteome analysis revealed aberrantly aggregated proteins in human preeclampsia placentas. <em>Journal of Proteome Research</em>. 2017;16(12):4468&ndash;4480. <a href="https://pubmed.ncbi.nlm.nih.gov/28965414/" target="_blank" rel="noopener">PubMed 28965414</a></li>
    <li id="ref-13" value="13">Zhou J, Hu X, Zhang N, et al. Proteomic analysis reveals differential protein expression in placental tissues of early-onset preeclampsia patients. <em>Journal of Proteome Research</em>. 2024;23(10):4433&ndash;4442. <a href="https://pubmed.ncbi.nlm.nih.gov/39287518/" target="_blank" rel="noopener">PubMed 39287518</a></li>
    <li id="ref-14" value="14">Law KP, Han TL, Tong C, Baker PN. Mass spectrometry-based proteomics for pre-eclampsia and preterm birth. <em>International Journal of Molecular Sciences</em>. 2015;16(5):10952&ndash;10985. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC4463685/" target="_blank" rel="noopener">PMC4463685</a></li>
    <li id="ref-15" value="15"><span class="rp-ourwork">Our work</span>Cariaco Y, Beck M, Jahan F, Gamelin Kao J, Nik-Akhtar A, Menzies K, Bainbridge S. Ferroptosis as a mechanism of placenta dysfunction in inflammation-driven preeclampsia. <em>Placenta</em>. 2025;169:94&ndash;106. <a href="https://doi.org/10.1016/j.placenta.2025.07.085" target="_blank" rel="noopener">doi:10.1016/j.placenta.2025.07.085</a></li>
    <li id="ref-16" value="16"><span class="rp-ourwork">Our work</span>Jahan F, Vasam G, Cariaco Y, Nik-Akhtar A, Green A, Menzies KJ, Bainbridge SA. NAD+ depletion is central to placental dysfunction in an inflammatory subclass of preeclampsia. <em>Life Science Alliance</em>. 2024;7(12):e202302505. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC11467044/" target="_blank" rel="noopener">PMC11467044</a></li>
    <li id="ref-17" value="17">Anderson NL, Anderson NG. The human plasma proteome: history, character, and diagnostic prospects. <em>Molecular &amp; Cellular Proteomics</em>. 2002;1(11):845&ndash;867. <a href="https://pubmed.ncbi.nlm.nih.gov/12488461/" target="_blank" rel="noopener">PubMed 12488461</a></li>
  </ol>
</div>

</div>
