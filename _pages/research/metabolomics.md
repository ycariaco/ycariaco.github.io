---
layout: page
title: Metabolomics
permalink: /research/metabolomics/
nav: false
---

{% include research_page.liquid %}

<div class="rp">

<p class="rp-lede">Genes say what could happen. RNA says what is planned. Proteins say what has been built. Metabolites — the sugars, fats, amino acids and cofactors that every reaction consumes and produces — are the chemical receipt of what actually happened.</p>

<h2>The closest readout to what the cell is doing</h2>

<p>Metabolomics measures the small molecules in a sample all at once. Because these molecules sit at the very end of the chain of biological regulation, they are sensitive to small changes: subtle alterations in a biological pathway can show up here before anywhere else.<sup><a href="#ref-1">1</a></sup> They also record things the genome cannot — diet, drugs, environmental contaminants and the products of gut microbes.</p>

<figure class="rp-fig">
  <div class="rp-fig-frame">
    <svg viewBox="0 0 860 260" role="img" aria-label="The layers of biological information, with metabolites closest to what actually happened" data-rp-hotgroup="met-readout">
      <g class="rp-plate">
        <rect x="0" y="0" width="860" height="260" rx="14" fill="#ffffff"/>
        <defs>
          <linearGradient id="met-grad" x1="0" y1="0" x2="1" y2="0">
            <stop offset="0%" stop-color="#9cc5ee"/>
            <stop offset="100%" stop-color="#d6336c"/>
          </linearGradient>
        </defs>

        <rect x="40" y="132" width="780" height="10" rx="5" fill="url(#met-grad)" opacity="0.55"/>

        <g class="rp-hot" data-rp-text="&lt;strong&gt;Genome &mdash; what could happen.&lt;/strong&gt; Fixed at conception and almost identical in every cell. It is a list of possibilities.">
          <circle class="rp-hot-shape" cx="105" cy="137" r="48" fill="#e8f3ff" stroke="#9cc5ee" stroke-width="2.5"/>
          <text x="105" y="143" font-size="15" font-weight="700" text-anchor="middle" fill="#1d4ed8">Genome</text>
          <text x="105" y="214" font-size="13" text-anchor="middle" fill="#6b7280">could happen</text>
        </g>

        <g class="rp-hot" data-rp-text="&lt;strong&gt;Transcriptome &mdash; what is planned.&lt;/strong&gt; Which genes are switched on at this moment.">
          <circle class="rp-hot-shape" cx="302" cy="137" r="48" fill="#eef2ff" stroke="#a5b4fc" stroke-width="2.5"/>
          <text x="302" y="143" font-size="14" font-weight="700" text-anchor="middle" fill="#4338ca">Transcripts</text>
          <text x="302" y="214" font-size="13" text-anchor="middle" fill="#6b7280">is planned</text>
        </g>

        <g class="rp-hot" data-rp-text="&lt;strong&gt;Proteome &mdash; what has been built.&lt;/strong&gt; The enzymes, pumps and scaffolds that do the work.">
          <circle class="rp-hot-shape" cx="498" cy="137" r="48" fill="#f3e8ff" stroke="#c4a3ee" stroke-width="2.5"/>
          <text x="498" y="143" font-size="15" font-weight="700" text-anchor="middle" fill="#6d28d9">Proteins</text>
          <text x="498" y="214" font-size="13" text-anchor="middle" fill="#6b7280">has been built</text>
        </g>

        <g class="rp-hot" data-rp-text="&lt;strong&gt;Metabolome &mdash; what actually happened.&lt;/strong&gt; The substrates and products of every reaction, plus everything the environment added: drugs, contaminants, diet. Closest to the observable outcome, and the fastest to change.">
          <circle class="rp-hot-shape" cx="695" cy="137" r="48" fill="#fde7ef" stroke="#f3a7c6" stroke-width="2.5"/>
          <text x="695" y="143" font-size="14" font-weight="700" text-anchor="middle" fill="#b4185c">Metabolites</text>
          <text x="695" y="214" font-size="13" font-weight="700" text-anchor="middle" fill="#b4185c">actually happened</text>
        </g>

        <text x="40" y="44" font-size="13" fill="#6b7280">Hover or tap a layer.</text>
        <text x="40" y="72" font-size="13" fill="#6b7280">Further from the genome &rarr;</text>
        <text x="820" y="72" font-size="13" text-anchor="end" fill="#6b7280">&larr; closer to the outcome</text>
      </g>
    </svg>
  </div>
  <div class="rp-readout" id="met-readout">Hover or tap a layer to see what it tells you.</div>
  <figcaption>Figure 1. Layers of biological information. Each is useful; the later ones are more tightly linked to what the organism is doing now.</figcaption>
</figure>

<h3>Two ways of asking</h3>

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
  <div class="rp-card">
    <span class="rp-card-tag">In practice</span>
    <h4>Discover, then validate</h4>
    <p>Good studies find candidates untargeted, then confirm them targeted in a completely separate group of people. The strongest pregnancy studies below all follow this two-step design.</p>
  </div>
</div>

<h2>The instruments</h2>

<p>Three platforms do most of the work, and each pays for its strengths with a weakness.<sup><a href="#ref-2">2</a>,<a href="#ref-3">3</a></sup></p>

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

<h2>What metabolomics has found in pregnancy</h2>

<h3>A chemical fingerprint months before the disease</h3>

<p>The most striking result comes from the SCOPE study. Researchers took blood from women at about <strong>15 weeks</strong> of pregnancy — long before any sign of trouble — and compared 60 women who would later develop preeclampsia with 60 who would not. A model built from just <strong>14 metabolites</strong> distinguished them with an area under the curve (AUC) of 0.94. The crucial next step was replication: in an independent group of 39 cases and 40 controls, in a different country, the same 14 metabolites gave an AUC of 0.92.<sup><a href="#ref-4">4</a></sup></p>

<p>Fetal growth restriction shows a similar story. Across three independent studies — umbilical cord blood, a rat model of placental insufficiency, and early-pregnancy maternal blood — the plasma showed a comprehensive and similar disruption, dominated by <strong>sphingolipids, phospholipids, carnitines and fatty acids</strong> (the membrane lipids and fat-burning machinery of mitochondria). A 19-metabolite model reached an AUC of about 0.9.<sup><a href="#ref-5">5</a></sup></p>

<h3>How good are these tests, honestly?</h3>

<figure class="rp-fig">
  <div class="rp-fig-frame">
    <svg viewBox="0 0 860 430" role="img" aria-label="Bar chart of area under the curve for pregnancy metabolomic prediction studies">
      <g class="rp-plate">
        <rect x="0" y="0" width="860" height="430" rx="14" fill="#ffffff"/>

        <text x="430" y="34" font-size="17" font-weight="700" text-anchor="middle" fill="#1f2937">Predictive performance of early-pregnancy metabolite panels</text>
        <text x="430" y="56" font-size="13" text-anchor="middle" fill="#6b7280">Area under the curve (AUC): 0.5 = coin toss, 1.0 = perfect</text>

        <!-- axis 0.5 -> 1.0 mapped to x 330..800 -->
        <g stroke="#eef0f2" stroke-width="1">
          <line x1="330" y1="80" x2="330" y2="360"/><line x1="447.5" y1="80" x2="447.5" y2="360"/>
          <line x1="565" y1="80" x2="565" y2="360"/><line x1="682.5" y1="80" x2="682.5" y2="360"/>
          <line x1="800" y1="80" x2="800" y2="360"/>
        </g>
        <g font-size="12.5" fill="#6b7280" text-anchor="middle">
          <text x="330" y="380">0.5</text><text x="447.5" y="380">0.625</text><text x="565" y="380">0.75</text>
          <text x="682.5" y="380">0.875</text><text x="800" y="380">1.0</text>
        </g>

        <!-- rows -->
        <g font-size="13.5" fill="#1f2937" text-anchor="end">
          <text x="318" y="106">Preeclampsia &mdash; discovery (n=120)</text>
          <text x="318" y="152">Preeclampsia &mdash; independent validation (n=79)</text>
          <text x="318" y="198">Small-for-gestational-age (19 metabolites)</text>
          <text x="318" y="244">Gestational diabetes &mdash; standard risk factors</text>
          <text x="318" y="290">Gestational diabetes &mdash; + isoleucine &amp; tyrosine</text>
          <text x="318" y="336">GDM, best single NMR lipid marker (small HDL)</text>
        </g>

        <!-- value 0.94 -> x=330+0.44/0.5*470=743.6 ; 0.92 -> 724.8 ; 0.90->706 ; .692->.384*... -->
        <rect x="330" y="88" width="413.6" height="26" rx="6" fill="#d6336c"/>
        <text x="750" y="106" font-size="13.5" font-weight="700" fill="#b4185c">0.94</text>

        <rect x="330" y="134" width="394.8" height="26" rx="6" fill="#d6336c"/>
        <text x="731" y="152" font-size="13.5" font-weight="700" fill="#b4185c">0.92</text>

        <rect x="330" y="180" width="376" height="26" rx="6" fill="#e86a9b"/>
        <text x="712" y="198" font-size="13.5" font-weight="700" fill="#b4185c">~0.90</text>

        <rect x="330" y="226" width="180.5" height="26" rx="6" fill="#f3a7c6"/>
        <text x="516" y="244" font-size="13.5" font-weight="700" fill="#b4185c">0.692</text>

        <rect x="330" y="272" width="223.2" height="26" rx="6" fill="#f3a7c6"/>
        <text x="559" y="290" font-size="13.5" font-weight="700" fill="#b4185c">0.737</text>

        <rect x="330" y="318" width="197.4" height="26" rx="6" fill="#f3a7c6"/>
        <text x="533" y="336" font-size="13.5" font-weight="700" fill="#b4185c">0.71</text>

        <text x="40" y="412" font-size="12.5" fill="#6b7280">Kenny 2010; Horgan 2011; Jiang 2020; Mokkala 2020. Different studies and endpoints.</text>
      </g>
    </svg>
  </div>
  <figcaption>Figure 2. Preeclampsia prediction held up on independent replication (0.94 &rarr; 0.92). Gestational diabetes panels gave real but modest gains: adding two amino acids to conventional risk factors raised the AUC from 0.692 to 0.737 and reclassified 13.7% of women more correctly.<sup><a href="#ref-8">8</a></sup> The best single NMR lipid marker in a separate study, small HDL particles, reached 0.71.<sup><a href="#ref-6">6</a></sup></figcaption>
</figure>

<div class="rp-caveat">
  <p><strong>Beware the single impressive number.</strong> One urine study of 92 women reported that seven metabolites predicted gestational diabetes with <strong>96.7% accuracy</strong>.<sup><a href="#ref-9">9</a></sup> It is a striking figure &mdash; from a single cohort with no independent validation, a point its own authors make. Compare that with the SCOPE result, where a high AUC survived replication in another country. <strong>Accuracy in the group that built the model is not the same as performance in the real world.</strong> Replication is what separates a biomarker from an artefact.</p>
</div>

<p>There is a deeper problem too. For conditions like fetal growth restriction there is no clean definition of who truly has the disease, and every reported AUC is measured against that moving target. A frank review of the field puts it plainly: all studies are limited by the lack of a gold standard for the disease.<sup><a href="#ref-7">7</a></sup></p>

<h2>Mapping metabolism in space</h2>

<p>A blood test averages the whole body. But within the placenta, different zones do different chemistry. <strong>Mass spectrometry imaging</strong> prints a chemical map of a tissue section, showing where each molecule sits.</p>

<p>In one recent study, pregnant mice drank water containing polystyrene micro- or nanoplastics from day 1 to day 18 of gestation. Imaging the maternal organs, placenta and fetus together built a map of lipid changes across the whole unit. The placenta's junctional and labyrinth zones changed in membrane lipids; the maternal kidney and heart showed their own distinct patterns; and the <strong>fetal brain, spinal cord and liver showed changes in ceramides</strong>.<sup><a href="#ref-10">10</a></sup> Maternal and fetal organs responded <em>differently</em> &mdash; something no single blood sample could have revealed.</p>

<div class="rp-plain">
  <span class="rp-plain-label">Why this matters for our questions</span>
  <p>The same logic applies to every stressor we study. If an infection, a drug or a contaminant rewires placental metabolism, the interesting question is <em>where</em> in the organ, and <em>whether the fetal brain sees the consequences</em>. Spatial metabolomics is how you ask that.</p>
</div>

<h2>NAD⁺: where our own work sits</h2>

<p>The metabolite pool that matters most to us is <strong>NAD⁺</strong>, a molecule central to energy production in mitochondria. It is also consumed by stress-response enzymes, so inflammation can drain it.</p>

<p>This is a place where metabolomics and proteomics meet, because the finding needed both. In placentas from the inflammation-driven subclass of preeclampsia, we measured <em>less NAD⁺</em> (a metabolite pool) alongside <em>more activity of the enzymes that spend it</em> and <em>fewer mitochondrial proteins</em> (the machinery that depends on it).<sup><a href="#ref-11">11</a></sup> Restoring the pool with a precursor rescued mitochondrial respiration and invasion in cultured trophoblasts, and prevented hypertension and fetal growth restriction in a rat model. The full story is on our <a href="{{ '/research/metabolic/' | relative_url }}">Metabolic stress</a> page.</p>

<p>A companion study found the same subclass was marked by iron accumulation and reduced ferritin, with ferroptosis-related genes enriched in trophoblasts and stromal cells.<sup><a href="#ref-12">12</a></sup> The subclass framework behind both findings came from unsupervised analysis of placental gene expression in 330 samples, which separated preeclampsia into distinct underlying causes.<sup><a href="#ref-13">13</a></sup> That separation is why the NAD⁺ result was visible at all: averaged over every preeclampsia case together, it would have been diluted into nothing.</p>

<h2>How metabolomics goes wrong</h2>

<p>Metabolites are the fastest-moving layer of biology, and that cuts both ways. A few honest cautions.</p>

<details class="rp-acc">
  <summary>The sample starts spoiling the moment it leaves the body</summary>
  <div class="rp-acc-body">
    <p>Metabolite pools turn over in seconds to minutes &mdash; much faster than RNA or protein. Time to freezing, freeze&ndash;thaw cycles, even the chemistry of the collection tube can change the answer. In metabolomics, the protocol is part of the result, which is why formal reporting standards cover sample preparation, quality control and identification.<sup><a href="#ref-2">2</a>,<a href="#ref-3">3</a></sup></p>
  </div>
</details>

<details class="rp-acc">
  <summary>An identified molecule is often only a best guess</summary>
  <div class="rp-acc-body">
    <p>In untargeted work, a &ldquo;hit&rdquo; is usually a mass and a retention time, which can match several chemically different molecules. Only comparing against an authentic standard run on the same instrument gives real confidence. Papers that say a metabolite was <em>putatively</em> identified are being honest, not weak.<sup><a href="#ref-2">2</a></sup></p>
  </div>
</details>

<details class="rp-acc">
  <summary>Instrument drift can masquerade as biology</summary>
  <div class="rp-acc-body">
    <p>Large studies run over many batches, sometimes across months. Without pooled quality-control samples injected throughout and statistical correction for drift, instrument changes can look like biological differences &mdash; and if cases and controls were run in different batches, they will.<sup><a href="#ref-3">3</a></sup></p>
  </div>
</details>

<details class="rp-acc">
  <summary>Association is not mechanism</summary>
  <div class="rp-acc-body">
    <p>A metabolite that predicts a disease may be a cause, a consequence, or a bystander. That is why our NAD⁺ work did not stop at measuring the deficit &mdash; it tested whether restoring it reverses the damage. The field itself has been moving the same way, from finding biomarkers toward explaining mechanisms.<sup><a href="#ref-1">1</a></sup></p>
  </div>
</details>

<div class="rp-plain">
  <span class="rp-plain-label">The takeaway</span>
  <p>Metabolomics can spot a pregnancy heading for trouble months in advance, and map where in an organ the chemistry has gone wrong. Its limits are just as important: predictions must be replicated, samples must be handled carefully, and a pattern is only the start of an explanation.</p>
</div>

<a class="rp-back" href="{{ '/projects/' | relative_url }}">&larr; Back to research streams</a>

<div class="rp-refs">
  <div class="rp-refs-title">References</div>
  <ol>
    <li id="ref-1" value="1">Johnson CH, Ivanisevic J, Siuzdak G. Metabolomics: beyond biomarkers and towards mechanisms. <em>Nature Reviews Molecular Cell Biology</em>. 2016;17(7):451&ndash;459. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC5729912/" target="_blank" rel="noopener">PMC5729912</a></li>
    <li id="ref-2" value="2">Sumner LW, Amberg A, Barrett D, et al. Proposed minimum reporting standards for chemical analysis: Chemical Analysis Working Group (CAWG), Metabolomics Standards Initiative. <em>Metabolomics</em>. 2007;3(3):211&ndash;221. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC3772505/" target="_blank" rel="noopener">PMC3772505</a></li>
    <li id="ref-3" value="3">Dunn WB, Broadhurst D, Begley P, et al. Procedures for large-scale metabolic profiling of serum and plasma using gas chromatography and liquid chromatography coupled to mass spectrometry. <em>Nature Protocols</em>. 2011;6(7):1060&ndash;1083. <a href="https://pubmed.ncbi.nlm.nih.gov/21720319/" target="_blank" rel="noopener">PubMed 21720319</a></li>
    <li id="ref-4" value="4">Kenny LC, Broadhurst DI, Dunn W, et al. Robust early pregnancy prediction of later preeclampsia using metabolomic biomarkers. <em>Hypertension</em>. 2010;56(4):741&ndash;749. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC7614124/" target="_blank" rel="noopener">PMC7614124</a></li>
    <li id="ref-5" value="5">Horgan RP, Broadhurst DI, Walsh SK, et al. Metabolic profiling uncovers a phenotypic signature of small for gestational age in early pregnancy. <em>Journal of Proteome Research</em>. 2011;10(8):3660&ndash;3673. <a href="https://pubmed.ncbi.nlm.nih.gov/21671558/" target="_blank" rel="noopener">PubMed 21671558</a></li>
    <li id="ref-6" value="6">Mokkala K, Vahlberg T, Pellonperä O, Houttu N, Koivuniemi E, Laitinen K. Distinct metabolic profile in early pregnancy of overweight and obese women developing gestational diabetes. <em>Journal of Nutrition</em>. 2020;150(1):31&ndash;37. <a href="https://pubmed.ncbi.nlm.nih.gov/31529056/" target="_blank" rel="noopener">PubMed 31529056</a></li>
    <li id="ref-7" value="7">Smith GCS. Developing novel tests to screen for fetal growth restriction. <em>Trends in Molecular Medicine</em>. 2021;27(8):743&ndash;752. <a href="https://pubmed.ncbi.nlm.nih.gov/34147360/" target="_blank" rel="noopener">PubMed 34147360</a></li>
    <li id="ref-8" value="8">Jiang R, Wu S, Fang C, et al. Amino acids levels in early pregnancy predict subsequent gestational diabetes. <em>Journal of Diabetes</em>. 2020;12(7):503&ndash;511. <a href="https://pubmed.ncbi.nlm.nih.gov/31883199/" target="_blank" rel="noopener">PubMed 31883199</a></li>
    <li id="ref-9" value="9">Koos BJ, Gornbein JA. Early pregnancy metabolites predict gestational diabetes mellitus: implications for fetal programming. <em>American Journal of Obstetrics and Gynecology</em>. 2021;224(2):215.e1&ndash;215.e7. <a href="https://pubmed.ncbi.nlm.nih.gov/32739399/" target="_blank" rel="noopener">PubMed 32739399</a></li>
    <li id="ref-10" value="10">Chen G, Sun Q, Xiong S, et al. Spatial lipid metabolic remodeling from placenta to multiple suborgans during the gestational micro- or nanoplastics exposure. <em>ACS Nano</em>. 2025;19(48):41062&ndash;41075. <a href="https://pubmed.ncbi.nlm.nih.gov/41263540/" target="_blank" rel="noopener">PubMed 41263540</a></li>
    <li id="ref-11" value="11"><span class="rp-ourwork">Our work</span>Jahan F, Vasam G, Cariaco Y, Nik-Akhtar A, Green A, Menzies KJ, Bainbridge SA. NAD+ depletion is central to placental dysfunction in an inflammatory subclass of preeclampsia. <em>Life Science Alliance</em>. 2024;7(12):e202302505. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC11467044/" target="_blank" rel="noopener">PMC11467044</a></li>
    <li id="ref-12" value="12"><span class="rp-ourwork">Our work</span>Cariaco Y, Beck M, Jahan F, Gamelin Kao J, Nik-Akhtar A, Menzies K, Bainbridge S. Ferroptosis as a mechanism of placenta dysfunction in inflammation-driven preeclampsia. <em>Placenta</em>. 2025;169:94&ndash;106. <a href="https://doi.org/10.1016/j.placenta.2025.07.085" target="_blank" rel="noopener">doi:10.1016/j.placenta.2025.07.085</a></li>
    <li id="ref-13" value="13">Leavey K, Benton SJ, Grynspan D, Kingdom JC, Bainbridge SA, Cox BJ. Unsupervised placental gene expression profiling identifies clinically relevant subclasses of human preeclampsia. <em>Hypertension</em>. 2016;68(1):137&ndash;147. <a href="https://pubmed.ncbi.nlm.nih.gov/27160201/" target="_blank" rel="noopener">PubMed 27160201</a></li>
  </ol>
</div>

</div>
