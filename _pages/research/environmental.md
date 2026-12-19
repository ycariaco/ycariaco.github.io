---
layout: page
title: Environmental contaminants
permalink: /research/environmental/
nav: false
---

{% include research_page.liquid %}

<div class="rp">

<p class="rp-lede">Every pregnancy in Canada carries a small, measurable load of industrial chemicals — metals, plastics, combustion particles. Most never reach the fetus. We study what they do to the organ that stops them.</p>

<h2>The placenta is also a gland</h2>

<p>The placenta is usually described as a barrier, and it is a good one. But the very cell layer that does the blocking — the <span class="rp-term" title="The fused outer cell layer of the placenta, bathed directly in maternal blood">syncytiotrophoblast</span> — is also the body's busiest temporary endocrine gland. It manufactures progesterone, oestrogens, hCG and placental lactogen, and these hormones shape implantation, blood-vessel growth, immune tolerance and fetal maturation.<sup><a href="#ref-1">1</a></sup></p>

<p>That double role is the heart of our interest, and it leads to a conclusion that surprises people:</p>

<div class="rp-plain">
  <span class="rp-plain-label">The key idea</span>
  <p>A chemical does <strong>not</strong> have to reach the fetus to affect its development. If it stops at the placenta and changes the hormones the placenta sends, the fetus develops in a different hormonal environment — while the chemical itself never crosses. <strong>&ldquo;Blocked by the placenta&rdquo; is not the same as &ldquo;harmless.&rdquo;</strong></p>
</div>

<h2>The cortisol barrier: one enzyme worth knowing</h2>

<p>Here is the clearest example, and the thread that runs through most of our work on this topic.</p>

<p>Cortisol is the body's main stress hormone. Adults need it; a developing fetus exposed to too much of it grows more slowly and may carry a permanently recalibrated stress response into adult life.<sup><a href="#ref-11">11</a></sup> Maternal blood contains far more cortisol than is good for a fetus — so the placenta installs a filter.</p>

<p>That filter is an enzyme called <strong>11&beta;-HSD2</strong>. It sits in the syncytiotrophoblast and converts active cortisol into inert cortisone before it can cross. Its levels rise through gestation and fall near term, and when it is impaired, fetal growth restriction and later-life disease become more likely.<sup><a href="#ref-10">10</a></sup></p>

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
  <figcaption>Figure 1. The placental cortisol barrier, and a metal that interferes with it. Schematic.</figcaption>
</figure>

<p>Cadmium turns that filter down. In human placental trophoblast cells, cadmium reduced 11&beta;-HSD2 activity by roughly <strong>80% within 24 hours</strong>, along with the protein and its gene transcription — and the effect was specific, since zinc, magnesium, manganese and nicotine did not reproduce it.<sup><a href="#ref-7">7</a></sup> The mechanism runs through ERK1/2 signalling: block that pathway and cadmium's effect disappears entirely.<sup><a href="#ref-8">8</a></sup> In rats, cadmium across gestation lowered fetal weight, raised corticosterone on both sides, impaired labyrinth blood-vessel development and reduced 11&beta;-HSD2 — partly rescued by selenium.<sup><a href="#ref-9">9</a></sup></p>

<p>So there is a complete, documented chain: <strong>a metal in maternal blood &rarr; less 11&beta;-HSD2 in the placenta &rarr; more maternal cortisol reaching the fetus &rarr; altered growth.</strong> No speculation required.</p>

<h2>What Canadian pregnancies are actually exposed to</h2>

<p>Rather than guess at doses, we anchor our experiments to measurements from real Canadian pregnancies. The <strong>MIREC</strong> study (Maternal-Infant Research on Environmental Chemicals) recruited <strong>2,001 women</strong> in the first trimester across ten Canadian cities between 2008 and 2011, and measured contaminants in blood, urine, hair, breast milk and cord blood.<sup><a href="#ref-12">12</a></sup></p>

<div class="rp-stats">
  <div class="rp-stat"><span class="rp-stat-num">0.60</span><span class="rp-stat-lab">µg/dL — median first-trimester maternal blood <strong>lead</strong></span></div>
  <div class="rp-stat"><span class="rp-stat-num">0.20</span><span class="rp-stat-lab">µg/L — median first-trimester maternal blood <strong>cadmium</strong></span></div>
  <div class="rp-stat"><span class="rp-stat-num">92.5%</span><span class="rp-stat-lab">of first-trimester samples with detectable <strong>arsenic</strong></span></div>
  <div class="rp-stat"><span class="rp-stat-num">19%</span><span class="rp-stat-lab">of <strong>cord blood</strong> samples with detectable cadmium</span></div>
</div>

<p>That last number is the interesting one. Cadmium is readily measurable in maternal blood yet almost absent from cord blood<sup><a href="#ref-13">13</a></sup> — the placenta really does hold it back. And yet cadmium is precisely the metal with the best-documented effects on placental hormone production. <strong>It is trapped in the organ it damages.</strong></p>

<details class="rp-acc">
  <summary>How the metals differ from one another</summary>
  <div class="rp-acc-body">
    <p><strong>Cadmium</strong> accumulates in the placenta and largely stays there. Besides the cortisol barrier, it suppresses the enzymes CYP11A1 and 3&beta;-HSD that make progesterone — at doses that caused no cell death at all, so this is interference, not poisoning.<sup><a href="#ref-6">6</a></sup> In mice, a single dose restricted growth in <em>male</em> fetuses while females, which accumulated about 80% more cadmium, were protected, apparently by better zinc handling.<sup><a href="#ref-14">14</a></sup></p>
    <p><strong>Lead</strong> crosses readily — in MIREC, cord blood lead actually exceeded maternal blood lead.<sup><a href="#ref-13">13</a></sup> Lead stored in the skeleton from past exposure is mobilised during pregnancy, making the mother's own bones a source. The WHO's position is unambiguous: there is no known safe blood lead concentration.<sup><a href="#ref-15">15</a></sup></p>
    <p><strong>Arsenic</strong> also crosses the placenta. Reported placental effects include altered oxidative-stress and transporter gene expression, changes in DNA methylation and microRNA, and inhibited trophoblast migration — though findings on placental morphology remain inconsistent.<sup><a href="#ref-16">16</a></sup> Within MIREC, women in the highest quartile of first-trimester arsenic had <strong>3.7-fold higher odds of gestational diabetes</strong> (95% CI 1.4&ndash;9.6).<sup><a href="#ref-17">17</a></sup></p>
    <p>One encouraging MIREC finding: higher dietary <strong>calcium and vitamin D</strong> were associated with lower maternal lead and cadmium.<sup><a href="#ref-13">13</a></sup></p>
  </div>
</details>

<p>Exposure is not spread evenly across the country. The Horne Smelter in <strong>Rouyn-Noranda, Québec</strong> is the only copper smelter still operating in Canada and a significant atmospheric source of lead, arsenic and cadmium. In a citizen-science study where residents sampled snow and household dust at 23 homes, distance and wind direction from the smelter explained <strong>58% of the variation in cadmium and lead</strong> and 56% for arsenic in snow.<sup><a href="#ref-18">18</a></sup></p>

<h2>Plastics at the maternal&ndash;fetal interface</h2>

<p>In 2021, microplastics were found in human placenta for the first time: twelve fragments, 5&ndash;10 µm across, in four of six placentas, on both the maternal and fetal sides.<sup><a href="#ref-3">3</a></sup> Since then the picture has filled in quickly.</p>

<ul class="rp-steps">
  <li>
    <h4>They are inside the cells</h4>
    <p>Electron microscopy localised microplastics within placental cells — free in the cytoplasm and inside lysosomes — alongside changes to mitochondria and endoplasmic reticulum not previously described in healthy term pregnancy.<sup><a href="#ref-4">4</a></sup></p>
  </li>
  <li>
    <h4>They are in essentially every placenta</h4>
    <p>A quantitative study of 62 placentas detected microplastics in <strong>100% of them</strong>, ranging from 6.5 to 685 µg per gram of tissue. Polyethylene accounted for 54% of the total.<sup><a href="#ref-5">5</a></sup></p>
  </li>
  <li>
    <h4>They are not the only particles getting through</h4>
    <p>Combustion-derived black carbon from air pollution has been detected on the <em>fetal side</em> of every placenta screened, in proportion to the mother's residential exposure.<sup><a href="#ref-19">19</a></sup></p>
  </li>
  <li>
    <h4>Harm is shown in models, not yet in people</h4>
    <p>In mice, gestational micro- and nanoplastic exposure increased embryo resorption and disrupted placental progesterone and oestradiol synthesis.<sup><a href="#ref-20">20</a></sup> But these studies use doses far above measured human tissue burdens.</p>
  </li>
</ul>

<div class="rp-caveat">
  <p><strong>Where the evidence actually stands.</strong> Microplastics are reliably <em>detected</em> at the maternal&ndash;fetal interface. Functional harm is demonstrated in cells and animals at high doses, and only suggested in humans. One 2025 study found higher microplastic concentrations in chorionic villi from spontaneous miscarriages than controls<sup><a href="#ref-21">21</a></sup> — but that is an association in 31 people, and the authors say so themselves. We think the honest summary is that the exposure is real, universal, and of unknown consequence. That is a reason to study it, not a reason to alarm anyone.</p>
</div>

<p>Our lab contributed a review of what microplastic exposure may mean for fertility, pregnancy and child health, with Yusmaris Cariaco as co-author.<sup><a href="#ref-2">2</a></sup></p>

<h2>Why we test mixtures, not single chemicals</h2>

<p>No one is exposed to cadmium alone. MIREC measured eleven phthalate metabolites, bisphenol A and four metals in the same women.<sup><a href="#ref-17">17</a></sup> Real pregnancies carry many contaminants at once, each usually at a low dose — and chemicals that each do almost nothing individually can produce a combined effect when enough of them are present.<sup><a href="#ref-22">22</a></sup></p>

<p>When two chemicals meet, three things can happen. A systematic reappraisal of 1,220 mixture experiments found that <strong>additivity is the usual case</strong>, and that most claimed synergies did not survive quantitative scrutiny — only about 20% held up.<sup><a href="#ref-23">23</a></sup></p>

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
  <figcaption>Figure 2. Three possible outcomes when two contaminants are present together. Testing chemicals one at a time cannot tell you which case you are in &mdash; which is why we test them in combination.</figcaption>
</figure>

<p>Where synergy has been confirmed, it clusters in particular combinations — and notably, <strong>cadmium combined with nickel or chromium</strong> is among them.<sup><a href="#ref-23">23</a></sup> The same review found that two-thirds of mixture studies tested only two components, and that reproductive toxicity was rarely among the endpoints examined. That gap is where our work sits.</p>

<h2>Other exposures we track</h2>

<div class="rp-deck">
  <div class="rp-card">
    <span class="rp-card-tag">Phthalates</span>
    <h4>Plasticisers and preterm birth</h4>
    <p>Pooled data from 16 US cohorts and 6,045 pregnancies found that an interquartile-range rise in several phthalate metabolites raised the odds of preterm birth by 12&ndash;16%.<sup><a href="#ref-24">24</a></sup></p>
  </div>
  <div class="rp-card">
    <span class="rp-card-tag">Air pollution</span>
    <h4>Fine particles and birth outcomes</h4>
    <p>Across 68 studies and 32.8 million US births, PM2.5 or ozone exposure was linked to preterm birth in 79% of studies and low birth weight in 86%, with the highest risks among Black mothers.<sup><a href="#ref-25">25</a></sup></p>
  </div>
  <div class="rp-card">
    <span class="rp-card-tag">Bisphenols</span>
    <h4>Mixed evidence, honestly reported</h4>
    <p>Bisphenol A is a well-characterised endocrine disruptor,<sup><a href="#ref-27">27</a></sup> yet in MIREC specifically it showed no significant association with gestational diabetes.<sup><a href="#ref-17">17</a></sup> Both findings are real.</p>
  </div>
</div>

<h2>Why low doses are hard to study</h2>

<p>An endocrine disruptor is a chemical that interferes with how hormones are made, carried, detected or broken down. Testing them breaks a rule most people learned in school — <em>the dose makes the poison</em>.</p>

<p>Hormone systems behave like a thermostat rather than a dial. Their dose&ndash;response curves can be <strong>non-monotonic</strong>: the slope changes direction within the range tested, so a low dose can do something a high dose does not.<sup><a href="#ref-26">26</a></sup> When that happens, you cannot extrapolate down from high-dose safety testing — which is how most chemical regulation is built. The Endocrine Society's second scientific statement rests its case on exactly these three pillars: non-monotonic responses, low-dose effects, and the special vulnerability of development.<sup><a href="#ref-27">27</a></sup></p>

<div class="rp-plain">
  <span class="rp-plain-label">How we work</span>
  <p>Our research in this area starts from real exposure data rather than convenience. We anchor experimental concentrations to Canadian biomonitoring measurements, and because people meet metals together rather than one at a time, we study combinations as well as single metals.</p>
</div>

<a class="rp-back" href="{{ '/projects/' | relative_url }}">&larr; Back to research streams</a>

<div class="rp-refs">
  <div class="rp-refs-title">References</div>
  <ol>
    <li id="ref-1" value="1">Costa MA. The endocrine function of human placenta: an overview. <em>Reproductive BioMedicine Online</em>. 2016;32(1):14&ndash;43. <a href="https://doi.org/10.1016/j.rbmo.2015.10.005" target="_blank" rel="noopener">doi:10.1016/j.rbmo.2015.10.005</a></li>
    <li id="ref-2" value="2"><span class="rp-ourwork">Our work</span>Zurub RE, Cariaco Y, Wade MG, Bainbridge SA. Microplastics exposure: implications for human fertility, pregnancy and child health. <em>Frontiers in Endocrinology</em>. 2023;14:1330396. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC10794604/" target="_blank" rel="noopener">PMC10794604</a></li>
    <li id="ref-3" value="3">Ragusa A, Svelato A, Santacroce C, et al. Plasticenta: first evidence of microplastics in human placenta. <em>Environment International</em>. 2021;146:106274. <a href="https://doi.org/10.1016/j.envint.2020.106274" target="_blank" rel="noopener">doi:10.1016/j.envint.2020.106274</a></li>
    <li id="ref-4" value="4">Ragusa A, Matta M, Cristiano L, et al. Deeply in plasticenta: presence of microplastics in the intracellular compartment of human placentas. <em>International Journal of Environmental Research and Public Health</em>. 2022;19(18):11593. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC9517680/" target="_blank" rel="noopener">PMC9517680</a></li>
    <li id="ref-5" value="5">Garcia MA, Liu R, Nihart A, et al. Quantitation and identification of microplastics accumulation in human placental specimens using pyrolysis gas chromatography mass spectrometry. <em>Toxicological Sciences</em>. 2024;199(1):81&ndash;88. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC11057519/" target="_blank" rel="noopener">PMC11057519</a></li>
    <li id="ref-6" value="6">Kawai M, Swan KF, Green AE, Edwards DE, Anderson MB, Henson MC. Placental endocrine disruption induced by cadmium: effects on P450 cholesterol side-chain cleavage and 3&beta;-hydroxysteroid dehydrogenase enzymes in cultured human trophoblasts. <em>Biology of Reproduction</em>. 2002;67(1):178&ndash;183. <a href="https://pubmed.ncbi.nlm.nih.gov/12080015/" target="_blank" rel="noopener">PubMed 12080015</a></li>
    <li id="ref-7" value="7">Yang K, Julan L, Rubio F, Sharma A, Guan H. Cadmium reduces 11&beta;-hydroxysteroid dehydrogenase type 2 activity and expression in human placental trophoblast cells. <em>American Journal of Physiology-Endocrinology and Metabolism</em>. 2006;290(1):E135&ndash;E142. <a href="https://pubmed.ncbi.nlm.nih.gov/16144812/" target="_blank" rel="noopener">PubMed 16144812</a></li>
    <li id="ref-8" value="8">Guan H, Sun K, Yang K. The ERK1/2 signaling pathway regulates 11&beta;-hydroxysteroid dehydrogenase type 2 expression in human trophoblast cells through a transcriptional mechanism. <em>Biology of Reproduction</em>. 2013;89(4):92. <a href="https://doi.org/10.1095/biolreprod.113.110924" target="_blank" rel="noopener">doi:10.1095/biolreprod.113.110924</a></li>
    <li id="ref-9" value="9">Wu S, Wang X, Liu Z, et al. Selenium attenuates the cadmium-induced placenta glucocorticoid barrier damage by up-regulating specificity protein 1. <em>Journal of Biochemical and Molecular Toxicology</em>. 2022;36(7):e23056. <a href="https://doi.org/10.1002/jbt.23056" target="_blank" rel="noopener">doi:10.1002/jbt.23056</a></li>
    <li id="ref-10" value="10">Zhu P, Wang W, Zuo R, Sun K. Mechanisms for establishment of the placental glucocorticoid barrier, a guard for life. <em>Cellular and Molecular Life Sciences</em>. 2019;76(1):13&ndash;26. <a href="https://doi.org/10.1007/s00018-018-2918-5" target="_blank" rel="noopener">doi:10.1007/s00018-018-2918-5</a></li>
    <li id="ref-11" value="11">Reynolds RM. Glucocorticoid excess and the developmental origins of disease: two decades of testing the hypothesis. <em>Psychoneuroendocrinology</em>. 2013;38(1):1&ndash;11. <a href="https://doi.org/10.1016/j.psyneuen.2012.08.012" target="_blank" rel="noopener">doi:10.1016/j.psyneuen.2012.08.012</a></li>
    <li id="ref-12" value="12">Arbuckle TE, Fraser WD, Fisher M, et al. Cohort profile: the Maternal-Infant Research on Environmental Chemicals research platform. <em>Paediatric and Perinatal Epidemiology</em>. 2013;27(4):415&ndash;425. <a href="https://pubmed.ncbi.nlm.nih.gov/23772943/" target="_blank" rel="noopener">PubMed 23772943</a></li>
    <li id="ref-13" value="13">Arbuckle TE, Liang CL, Morisset AS, et al. Maternal and fetal exposure to cadmium, lead, manganese and mercury: the MIREC study. <em>Chemosphere</em>. 2016;163:270&ndash;282. <a href="https://doi.org/10.1016/j.chemosphere.2016.08.023" target="_blank" rel="noopener">doi:10.1016/j.chemosphere.2016.08.023</a></li>
    <li id="ref-14" value="14">Kozlosky D, Barrett E, Aleksunes LM. Cadmium reduces growth of male fetuses by impairing development of the placental vasculature and reducing expression of nutrient transporters. <em>Toxicology and Applied Pharmacology</em>. 2023;475:116636. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC10528997/" target="_blank" rel="noopener">PMC10528997</a></li>
    <li id="ref-15" value="15">World Health Organization. Lead poisoning and health. Fact sheet, updated 2026. <a href="https://www.who.int/news-room/fact-sheets/detail/lead-poisoning-and-health" target="_blank" rel="noopener">who.int</a></li>
    <li id="ref-16" value="16">Rychlik KA, Illingworth EJ, Sillé FCM. Arsenic and the placenta: a review with emphasis on the immune system. <em>Placenta</em>. 2025;160:73&ndash;81. <a href="https://doi.org/10.1016/j.placenta.2024.12.019" target="_blank" rel="noopener">doi:10.1016/j.placenta.2024.12.019</a></li>
    <li id="ref-17" value="17">Shapiro GD, Dodds L, Arbuckle TE, et al. Exposure to phthalates, bisphenol A and metals in pregnancy and the association with impaired glucose tolerance and gestational diabetes mellitus: the MIREC study. <em>Environment International</em>. 2015;83:63&ndash;71. <a href="https://doi.org/10.1016/j.envint.2015.05.016" target="_blank" rel="noopener">doi:10.1016/j.envint.2015.05.016</a></li>
    <li id="ref-18" value="18">Tewfik EL, Robert É, Bouchard MF. Metal contamination in residential snow and indoor dust near the Horne Smelter: a citizen-science study in Rouyn-Noranda, Quebec. <em>Environmental Monitoring and Assessment</em>. 2026;198(10). <a href="https://doi.org/10.1007/s10661-026-15900-2" target="_blank" rel="noopener">doi:10.1007/s10661-026-15900-2</a></li>
    <li id="ref-19" value="19">Bové H, Bongaerts E, Slenders E, et al. Ambient black carbon particles reach the fetal side of human placenta. <em>Nature Communications</em>. 2019;10:3866. <a href="https://doi.org/10.1038/s41467-019-11654-3" target="_blank" rel="noopener">doi:10.1038/s41467-019-11654-3</a></li>
    <li id="ref-20" value="20">Cheng Y, et al. Gestational exposure to micro- and nanoplastics leads to poor pregnancy outcomes by impairing placental trophoblast syncytialization. <em>Environmental Pollution</em>. 2025;381:126520. <a href="https://doi.org/10.1016/j.envpol.2025.126520" target="_blank" rel="noopener">doi:10.1016/j.envpol.2025.126520</a></li>
    <li id="ref-21" value="21">Wang P, et al. Microplastic abundance in placental chorionic villi in cases of spontaneous miscarriage during early pregnancy. <em>eBioMedicine</em>. 2025;120:105918. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC12478273/" target="_blank" rel="noopener">PMC12478273</a></li>
    <li id="ref-22" value="22">Kortenkamp A. Low dose mixture effects of endocrine disrupters: implications for risk assessment and epidemiology. <em>International Journal of Andrology</em>. 2008;31(2):233&ndash;240. <a href="https://doi.org/10.1111/j.1365-2605.2007.00862.x" target="_blank" rel="noopener">doi:10.1111/j.1365-2605.2007.00862.x</a></li>
    <li id="ref-23" value="23">Martin O, Scholze M, Ermler S, et al. Ten years of research on synergisms and antagonisms in chemical mixtures: a systematic review and quantitative reappraisal of mixture studies. <em>Environment International</em>. 2021;146:106206. <a href="https://doi.org/10.1016/j.envint.2020.106206" target="_blank" rel="noopener">doi:10.1016/j.envint.2020.106206</a></li>
    <li id="ref-24" value="24">Welch BM, Keil AP, Buckley JP, et al. Associations between prenatal urinary biomarkers of phthalate exposure and preterm birth: a pooled study of 16 US cohorts. <em>JAMA Pediatrics</em>. 2022;176(9):895&ndash;905. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC9274448/" target="_blank" rel="noopener">PMC9274448</a></li>
    <li id="ref-25" value="25">Bekkar B, Pacheco S, Basu R, DeNicola N. Association of air pollution and heat exposure with preterm birth, low birth weight, and stillbirth in the US: a systematic review. <em>JAMA Network Open</em>. 2020;3(6):e208243. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC7303808/" target="_blank" rel="noopener">PMC7303808</a></li>
    <li id="ref-26" value="26">Vandenberg LN, Colborn T, Hayes TB, et al. Hormones and endocrine-disrupting chemicals: low-dose effects and nonmonotonic dose responses. <em>Endocrine Reviews</em>. 2012;33(3):378&ndash;455. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC3365860/" target="_blank" rel="noopener">PMC3365860</a></li>
    <li id="ref-27" value="27">Gore AC, Chappell VA, Fenton SE, et al. EDC-2: the Endocrine Society's second scientific statement on endocrine-disrupting chemicals. <em>Endocrine Reviews</em>. 2015;36(6):E1&ndash;E150. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC4702494/" target="_blank" rel="noopener">PMC4702494</a></li>
  </ol>
</div>

</div>
