---
layout: page
title: Environmental contaminants
permalink: /research/environmental/
nav: false
---

{% include research_page.liquid %}

<div class="rp">

<p class="rp-lede">Toxic metals are present in the blood of most pregnant people in Canada, usually at low concentrations. We study whether these exposures alter the hormone-producing function of the placenta, which regulates the environment in which the fetus develops.</p>

<h2>Rationale</h2>

<p>The placenta is both a selective barrier and an endocrine organ. Its outer cell layer, the syncytiotrophoblast, synthesises progesterone, oestrogens and human chorionic gonadotropin (hCG), hormones that regulate implantation, vascular development, maternal immune tolerance and fetal maturation.<sup><a href="#ref-1">1</a></sup></p>

<p>This has a direct implication for toxicology. A contaminant that is retained in the placenta, and never reaches the fetus, can still alter fetal development by changing the hormonal signals the placenta produces. Retention by the barrier therefore does not establish absence of effect.</p>

<h2>Exposure in Canadian pregnancies</h2>

<p>The Maternal-Infant Research on Environmental Chemicals (MIREC) cohort enrolled 2,001 pregnant women in ten Canadian cities between 2008 and 2011 and measured contaminants in blood, urine, hair, breast milk and cord blood.<sup><a href="#ref-2">2</a></sup> First-trimester measurements establish the concentration ranges relevant to experimental work.</p>

<div class="rp-stats">
  <div class="rp-stat"><span class="rp-stat-num">0.60</span><span class="rp-stat-lab">µg/dL, median maternal blood <strong>lead</strong>, first trimester<sup><a href="#ref-3">3</a></sup></span></div>
  <div class="rp-stat"><span class="rp-stat-num">0.20</span><span class="rp-stat-lab">µg/L, median maternal blood <strong>cadmium</strong>, first trimester<sup><a href="#ref-3">3</a></sup></span></div>
  <div class="rp-stat"><span class="rp-stat-num">92.5%</span><span class="rp-stat-lab">of first-trimester samples with detectable <strong>arsenic</strong><sup><a href="#ref-4">4</a></sup></span></div>
  <div class="rp-stat"><span class="rp-stat-num">19%</span><span class="rp-stat-lab">of <strong>cord blood</strong> samples with detectable cadmium<sup><a href="#ref-3">3</a></sup></span></div>
</div>

<p>The last value is informative: cadmium is measurable in maternal blood but rarely in cord blood, consistent with retention in the placenta.<sup><a href="#ref-3">3</a></sup> Retained cadmium is therefore in contact with the tissue that produces placental hormones.</p>

<p>Exposure varies geographically. The Horne Smelter in Rouyn-Noranda, Québec, the only copper smelter operating in Canada, is a major atmospheric source of lead, arsenic and cadmium. In a citizen-science study of 23 homes, distance and wind direction from the smelter explained 58% of the variation in cadmium and lead, and 56% for arsenic, in residential snow.<sup><a href="#ref-5">5</a></sup></p>

<h2>Mechanism: cadmium and placental endocrine function</h2>

<p>Cadmium has the strongest evidence among these metals for effects on placental hormone production, through two separate routes.</p>

<ul class="rp-steps">
  <li>
    <h4>Reduced progesterone synthesis</h4>
    <p>In cultured human trophoblasts, cadmium decreased expression and activity of CYP11A1 (the first enzyme in steroid synthesis) and 3&beta;-HSD, and reduced progesterone secretion, at concentrations that did not cause cell death.<sup><a href="#ref-6">6</a></sup></p>
  </li>
  <li>
    <h4>Impaired glucocorticoid barrier</h4>
    <p>The enzyme 11&beta;-HSD2 converts active cortisol to inactive cortisone, limiting fetal exposure to maternal glucocorticoids. Fetal overexposure to glucocorticoids is associated with growth restriction and altered later-life disease risk.<sup><a href="#ref-10">10</a>,<a href="#ref-11">11</a></sup> In human trophoblast cells, cadmium reduced 11&beta;-HSD2 activity by about 80% within 24 hours at 1 &micro;M.<sup><a href="#ref-7">7</a></sup></p>
  </li>
</ul>

<figure class="rp-fig">
  <div class="rp-fig-frame">
    <svg viewBox="0 0 860 330" role="img" aria-label="Diagram of the placental cortisol barrier and how cadmium weakens it" data-rp-hotgroup="env-readout">
      <g class="rp-plate">
        <rect x="0" y="0" width="860" height="330" rx="14" fill="#ffffff"/>

        <rect x="26" y="54" width="250" height="230" rx="16" fill="#fde7ef"/>
        <text x="151" y="82" font-size="15" font-weight="700" text-anchor="middle" fill="#b4185c">Maternal blood</text>

        <rect x="316" y="54" width="228" height="230" rx="16" fill="#fff4d6"/>
        <text x="430" y="82" font-size="15" font-weight="700" text-anchor="middle" fill="#92400e">Placenta</text>
        <text x="430" y="101" font-size="12.5" text-anchor="middle" fill="#92400e">syncytiotrophoblast</text>

        <rect x="584" y="54" width="250" height="230" rx="16" fill="#e8f3ff"/>
        <text x="709" y="82" font-size="15" font-weight="700" text-anchor="middle" fill="#1d4ed8">Fetus</text>

        <defs>
          <marker id="env-ar" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto">
            <path d="M0 0 L10 5 L0 10 Z" fill="#b4185c"/>
          </marker>
          <marker id="env-ar-blue" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto">
            <path d="M0 0 L10 5 L0 10 Z" fill="#1d4ed8"/>
          </marker>
        </defs>

        <!-- cortisol molecules -->
        <g>
          <circle cx="92" cy="150" r="13" fill="#d6336c"/>
          <circle cx="132" cy="186" r="13" fill="#d6336c"/>
          <circle cx="96" cy="222" r="13" fill="#d6336c"/>
          <text x="151" y="258" font-size="13.5" text-anchor="middle" fill="#9d1750">cortisol (active)</text>
        </g>

        <line x1="176" y1="186" x2="306" y2="186" stroke="#b4185c" stroke-width="3" marker-end="url(#env-ar)"/>

        <!-- enzyme -->
        <g class="rp-hot" data-rp-text="&lt;strong&gt;11&beta;-HSD2, working normally.&lt;/strong&gt; The enzyme converts active cortisol into inactive cortisone, so only a small, regulated amount of maternal stress hormone reaches the fetus. Its levels rise through pregnancy and dip near term.">
          <rect class="rp-hot-shape" x="344" y="146" width="172" height="80" rx="14" fill="#fcd34d" stroke="#d99a06" stroke-width="2.5"/>
          <text x="430" y="178" font-size="16" font-weight="700" text-anchor="middle" fill="#7a4a04">11&beta;-HSD2</text>
          <text x="430" y="201" font-size="12.5" text-anchor="middle" fill="#7a4a04">cortisol &rarr; cortisone</text>
        </g>

        <line x1="554" y1="186" x2="574" y2="186" stroke="#1d4ed8" stroke-width="3" marker-end="url(#env-ar-blue)"/>
        <circle cx="660" cy="186" r="11" fill="#9cc5ee"/>
        <text x="709" y="224" font-size="13.5" text-anchor="middle" fill="#1d4ed8">cortisone (inactive)</text>

        <!-- cadmium attack -->
        <g class="rp-hot" data-rp-text="&lt;strong&gt;Cadmium interferes.&lt;/strong&gt; In human trophoblast cells, cadmium cut 11&beta;-HSD2 activity by about 80% within 24 hours at 1 &micro;M, lowering both the protein and its gene transcription. The effect was specific &mdash; zinc, magnesium, manganese and nicotine did not do it &mdash; and ran through the ERK1/2 signalling pathway.">
          <circle class="rp-hot-shape" cx="430" cy="276" r="30" fill="none" stroke="#b4185c" stroke-width="3" opacity="0.4"/>
          <circle cx="430" cy="276" r="22" fill="#6b7280"/>
          <text x="430" y="282" font-size="14" font-weight="700" text-anchor="middle" fill="#ffffff">Cd</text>
          <path d="M430 246 L 430 232" stroke="#b4185c" stroke-width="3" marker-end="url(#env-ar)"/>
        </g>
        <text x="430" y="320" font-size="13" text-anchor="middle" fill="#6b7280">cadmium weakens the filter</text>

        <text x="26" y="36" font-size="13" fill="#6b7280">Hover or tap the enzyme, then the cadmium.</text>
      </g>
    </svg>
  </div>
  <div class="rp-readout" id="env-readout">Hover or tap a labelled part of the diagram.</div>
  <figcaption>Figure 1. The placental glucocorticoid barrier and its disruption by cadmium. Schematic.</figcaption>
</figure>
<p>The effect on 11&beta;-HSD2 was specific: zinc, magnesium, manganese and nicotine did not reproduce it.<sup><a href="#ref-7">7</a></sup> It operates through ERK1/2 signalling, since blocking this pathway abolished the effect.<sup><a href="#ref-8">8</a></sup> In rats, gestational cadmium exposure lowered fetal weight, raised corticosterone and reduced placental 11&beta;-HSD2, effects that were partly prevented by selenium.<sup><a href="#ref-9">9</a></sup> Together these findings support a causal chain from maternal metal exposure to reduced placental cortisol inactivation and altered fetal growth.</p>

<details class="rp-acc">
  <summary>Lead and arsenic</summary>
  <div class="rp-acc-body">
    <p><strong>Lead</strong> crosses the placenta readily; in MIREC, cord blood lead exceeded maternal blood lead.<sup><a href="#ref-3">3</a></sup> Skeletal lead stores are mobilised during pregnancy, and the World Health Organization states that no blood lead concentration is known to be safe.<sup><a href="#ref-13">13</a></sup></p>
    <p><strong>Arsenic</strong> also crosses the placenta. Reported placental effects include altered oxidative-stress and transporter gene expression, changes in DNA methylation and microRNA, and reduced trophoblast migration, although findings on placental morphology are inconsistent.<sup><a href="#ref-14">14</a></sup> In MIREC, the highest quartile of first-trimester arsenic was associated with 3.7-fold higher odds of gestational diabetes (95% CI 1.4&ndash;9.6).<sup><a href="#ref-15">15</a></sup></p>
    <p>Cadmium accumulation in the placenta also differs by fetal sex in mice, with male fetuses showing growth restriction after a single exposure.<sup><a href="#ref-12">12</a></sup></p>
  </div>
</details>

<h2>Why combinations matter</h2>

<p>Exposure to metals occurs as mixtures, each component usually at a low concentration. Agents that individually have little effect can contribute to a combined effect when several are present.<sup><a href="#ref-16">16</a></sup> A combined effect may be additive, greater than additive (synergistic) or smaller than additive (antagonistic).</p>

<figure class="rp-fig">
  <div class="rp-fig-frame">
    <svg viewBox="0 0 860 300" role="img" aria-label="Three bar charts showing additive, synergistic and antagonistic mixture effects">
      <g class="rp-plate">
        <rect x="0" y="0" width="860" height="300" rx="14" fill="#ffffff"/>

        <!-- ADDITIVE -->
        <text x="143" y="40" font-size="16" font-weight="700" text-anchor="middle" fill="#1f2937">Additive</text>
        <text x="143" y="60" font-size="12.5" text-anchor="middle" fill="#6b7280">the usual case</text>
        <line x1="40" y1="240" x2="246" y2="240" stroke="#9ca3af" stroke-width="2"/>
        <rect x="62" y="195" width="42" height="45" rx="5" fill="#f3a7c6"/>
        <rect x="120" y="180" width="42" height="60" rx="5" fill="#f3a7c6"/>
        <rect x="178" y="135" width="42" height="105" rx="5" fill="#d6336c"/>
        <line x1="178" y1="135" x2="226" y2="135" stroke="#6b7280" stroke-width="2" stroke-dasharray="5 4"/>
        <g font-size="12.5" text-anchor="middle" fill="#6b7280">
          <text x="83" y="258">A</text><text x="141" y="258">B</text><text x="199" y="258">A+B</text>
        </g>
        <text x="143" y="282" font-size="12.5" text-anchor="middle" fill="#6b7280">sum of the parts</text>

        <!-- SYNERGY -->
        <text x="430" y="40" font-size="16" font-weight="700" text-anchor="middle" fill="#1f2937">Synergy</text>
        <text x="430" y="60" font-size="12.5" text-anchor="middle" fill="#6b7280">rarer than claimed</text>
        <line x1="327" y1="240" x2="533" y2="240" stroke="#9ca3af" stroke-width="2"/>
        <rect x="349" y="195" width="42" height="45" rx="5" fill="#f3a7c6"/>
        <rect x="407" y="180" width="42" height="60" rx="5" fill="#f3a7c6"/>
        <rect x="465" y="92" width="42" height="148" rx="5" fill="#d6336c"/>
        <line x1="461" y1="135" x2="513" y2="135" stroke="#6b7280" stroke-width="2" stroke-dasharray="5 4"/>
        <g font-size="12.5" text-anchor="middle" fill="#6b7280">
          <text x="370" y="258">A</text><text x="428" y="258">B</text><text x="486" y="258">A+B</text>
        </g>
        <text x="430" y="282" font-size="12.5" text-anchor="middle" fill="#6b7280">more than expected</text>

        <!-- ANTAGONISM -->
        <text x="717" y="40" font-size="16" font-weight="700" text-anchor="middle" fill="#1f2937">Antagonism</text>
        <text x="717" y="60" font-size="12.5" text-anchor="middle" fill="#6b7280">one blunts the other</text>
        <line x1="614" y1="240" x2="820" y2="240" stroke="#9ca3af" stroke-width="2"/>
        <rect x="636" y="195" width="42" height="45" rx="5" fill="#f3a7c6"/>
        <rect x="694" y="180" width="42" height="60" rx="5" fill="#f3a7c6"/>
        <rect x="752" y="178" width="42" height="62" rx="5" fill="#d6336c"/>
        <line x1="748" y1="135" x2="800" y2="135" stroke="#6b7280" stroke-width="2" stroke-dasharray="5 4"/>
        <g font-size="12.5" text-anchor="middle" fill="#6b7280">
          <text x="657" y="258">A</text><text x="715" y="258">B</text><text x="773" y="258">A+B</text>
        </g>
        <text x="717" y="282" font-size="12.5" text-anchor="middle" fill="#6b7280">less than expected</text>

        <text x="430" y="20" font-size="12.5" text-anchor="middle" fill="#6b7280">Dashed line = what you would predict by adding the two chemicals' separate effects</text>
      </g>
    </svg>
  </div>
  <figcaption>Figure 2. Possible outcomes of combined exposure relative to the additive expectation (dashed line). Testing agents singly cannot distinguish these cases.</figcaption>
</figure>
<p>A systematic reappraisal of 1,220 mixture experiments found that additivity is the usual outcome and that most reported synergies did not hold up quantitatively; about 20% remained synergistic after reappraisal. Confirmed synergies include cadmium combined with nickel or chromium. Two-thirds of the studies tested only two components, and reproductive endpoints were rarely examined.<sup><a href="#ref-17">17</a></sup></p>

<h2>Research question</h2>

<p>The effect of environmentally relevant concentrations of metals, alone and in combination, on placental steroidogenesis and glucocorticoid metabolism is incompletely characterised. This project addresses that gap using exposure ranges anchored to Canadian biomonitoring data, and examines metals as combinations as well as individually.</p>

<a class="rp-back" href="{{ '/projects/' | relative_url }}">&larr; Back to research streams</a>

<div class="rp-refs">
  <div class="rp-refs-title">References</div>
  <ol>
    <li id="ref-1" value="1">Costa MA. The endocrine function of human placenta: an overview. <em>Reproductive BioMedicine Online</em>. 2016;32(1):14&ndash;43. <a href="https://doi.org/10.1016/j.rbmo.2015.10.005" target="_blank" rel="noopener">doi:10.1016/j.rbmo.2015.10.005</a></li>
    <li id="ref-2" value="2">Arbuckle TE, Fraser WD, Fisher M, et al. Cohort profile: the Maternal-Infant Research on Environmental Chemicals research platform. <em>Paediatric and Perinatal Epidemiology</em>. 2013;27(4):415&ndash;425. <a href="https://pubmed.ncbi.nlm.nih.gov/23772943/" target="_blank" rel="noopener">PubMed 23772943</a></li>
    <li id="ref-3" value="3">Arbuckle TE, Liang CL, Morisset AS, et al. Maternal and fetal exposure to cadmium, lead, manganese and mercury: the MIREC study. <em>Chemosphere</em>. 2016;163:270&ndash;282. <a href="https://doi.org/10.1016/j.chemosphere.2016.08.023" target="_blank" rel="noopener">doi:10.1016/j.chemosphere.2016.08.023</a></li>
    <li id="ref-4" value="4">Ettinger AS, Arbuckle TE, Fisher M, et al. Arsenic levels among pregnant women and newborns in Canada: results from the MIREC cohort. <em>Environmental Research</em>. 2017;153:8&ndash;16. <a href="https://doi.org/10.1016/j.envres.2016.11.008" target="_blank" rel="noopener">doi:10.1016/j.envres.2016.11.008</a></li>
    <li id="ref-5" value="5">Tewfik EL, Robert É, Bouchard MF. Metal contamination in residential snow and indoor dust near the Horne Smelter: a citizen-science study in Rouyn-Noranda, Quebec. <em>Environmental Monitoring and Assessment</em>. 2026;198(10). <a href="https://doi.org/10.1007/s10661-026-15900-2" target="_blank" rel="noopener">doi:10.1007/s10661-026-15900-2</a></li>
    <li id="ref-6" value="6">Kawai M, Swan KF, Green AE, Edwards DE, Anderson MB, Henson MC. Placental endocrine disruption induced by cadmium: effects on P450 cholesterol side-chain cleavage and 3&beta;-hydroxysteroid dehydrogenase enzymes in cultured human trophoblasts. <em>Biology of Reproduction</em>. 2002;67(1):178&ndash;183. <a href="https://pubmed.ncbi.nlm.nih.gov/12080015/" target="_blank" rel="noopener">PubMed 12080015</a></li>
    <li id="ref-7" value="7">Yang K, Julan L, Rubio F, Sharma A, Guan H. Cadmium reduces 11&beta;-hydroxysteroid dehydrogenase type 2 activity and expression in human placental trophoblast cells. <em>American Journal of Physiology-Endocrinology and Metabolism</em>. 2006;290(1):E135&ndash;E142. <a href="https://pubmed.ncbi.nlm.nih.gov/16144812/" target="_blank" rel="noopener">PubMed 16144812</a></li>
    <li id="ref-8" value="8">Guan H, Sun K, Yang K. The ERK1/2 signaling pathway regulates 11&beta;-hydroxysteroid dehydrogenase type 2 expression in human trophoblast cells through a transcriptional mechanism. <em>Biology of Reproduction</em>. 2013;89(4):92. <a href="https://doi.org/10.1095/biolreprod.113.110924" target="_blank" rel="noopener">doi:10.1095/biolreprod.113.110924</a></li>
    <li id="ref-9" value="9">Wu S, Wang X, Liu Z, et al. Selenium attenuates the cadmium-induced placenta glucocorticoid barrier damage by up-regulating specificity protein 1. <em>Journal of Biochemical and Molecular Toxicology</em>. 2022;36(7):e23056. <a href="https://doi.org/10.1002/jbt.23056" target="_blank" rel="noopener">doi:10.1002/jbt.23056</a></li>
    <li id="ref-10" value="10">Zhu P, Wang W, Zuo R, Sun K. Mechanisms for establishment of the placental glucocorticoid barrier, a guard for life. <em>Cellular and Molecular Life Sciences</em>. 2019;76(1):13&ndash;26. <a href="https://doi.org/10.1007/s00018-018-2918-5" target="_blank" rel="noopener">doi:10.1007/s00018-018-2918-5</a></li>
    <li id="ref-11" value="11">Reynolds RM. Glucocorticoid excess and the developmental origins of disease: two decades of testing the hypothesis. <em>Psychoneuroendocrinology</em>. 2013;38(1):1&ndash;11. <a href="https://doi.org/10.1016/j.psyneuen.2012.08.012" target="_blank" rel="noopener">doi:10.1016/j.psyneuen.2012.08.012</a></li>
    <li id="ref-12" value="12">Kozlosky D, Barrett E, Aleksunes LM. Cadmium reduces growth of male fetuses by impairing development of the placental vasculature and reducing expression of nutrient transporters. <em>Toxicology and Applied Pharmacology</em>. 2023;475:116636. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC10528997/" target="_blank" rel="noopener">PMC10528997</a></li>
    <li id="ref-13" value="13">World Health Organization. Lead poisoning and health. Fact sheet. <a href="https://www.who.int/news-room/fact-sheets/detail/lead-poisoning-and-health" target="_blank" rel="noopener">who.int</a></li>
    <li id="ref-14" value="14">Rychlik KA, Illingworth EJ, Sillé FCM. Arsenic and the placenta: a review with emphasis on the immune system. <em>Placenta</em>. 2025;160:73&ndash;81. <a href="https://doi.org/10.1016/j.placenta.2024.12.019" target="_blank" rel="noopener">doi:10.1016/j.placenta.2024.12.019</a></li>
    <li id="ref-15" value="15">Shapiro GD, Dodds L, Arbuckle TE, et al. Exposure to phthalates, bisphenol A and metals in pregnancy and the association with impaired glucose tolerance and gestational diabetes mellitus: the MIREC study. <em>Environment International</em>. 2015;83:63&ndash;71. <a href="https://doi.org/10.1016/j.envint.2015.05.016" target="_blank" rel="noopener">doi:10.1016/j.envint.2015.05.016</a></li>
    <li id="ref-16" value="16">Kortenkamp A. Low dose mixture effects of endocrine disrupters: implications for risk assessment and epidemiology. <em>International Journal of Andrology</em>. 2008;31(2):233&ndash;240. <a href="https://doi.org/10.1111/j.1365-2605.2007.00862.x" target="_blank" rel="noopener">doi:10.1111/j.1365-2605.2007.00862.x</a></li>
    <li id="ref-17" value="17">Martin O, Scholze M, Ermler S, et al. Ten years of research on synergisms and antagonisms in chemical mixtures: a systematic review and quantitative reappraisal of mixture studies. <em>Environment International</em>. 2021;146:106206. <a href="https://doi.org/10.1016/j.envint.2020.106206" target="_blank" rel="noopener">doi:10.1016/j.envint.2020.106206</a></li>
  </ol>
</div>

</div>
