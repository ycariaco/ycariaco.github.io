---
layout: page
title: Infectious diseases
permalink: /research/infectious/
nav: false
published: false
---

{% include research_page.liquid %}

<div class="rp">

<p class="rp-lede">When a pregnant person catches an infection, the parasite or virus is only half the story. Often the greater damage comes from the body's own response to it — inflammation at the place where mother and baby meet. We study how that response reshapes the placenta, and what it costs the developing fetus.</p>

<h2>The placenta is a guarded border, not a wall</h2>

<p>The placenta sits between two circulations that never actually mix. Maternal blood washes around the outside of finger-like branches called villi; fetal blood runs inside them. A single continuous layer of cells, the <span class="rp-term" title="The outer cell layer of the placental villus: a single giant cell with many nuclei and no gaps between cells">syncytiotrophoblast</span>, separates the two. Oxygen, nutrients and antibodies cross it. Most microbes do not.</p>

<p>That barrier is active, not passive — it detects microbes and fights them. But some pathogens have evolved to exploit it, and others damage it simply by provoking a strong immune reaction nearby. Our work focuses on the second route, which is easy to overlook: <strong>the placenta can be badly harmed even when the pathogen barely reaches it.</strong></p>

<figure class="rp-fig">
  <div class="rp-fig-frame">
    <svg viewBox="0 0 860 420" role="img" aria-label="Diagram of the maternal-fetal interface with clickable regions" data-rp-hotgroup="infectious-readout">
      <g class="rp-plate">
        <rect x="0" y="0" width="860" height="420" rx="14" fill="#ffffff"/>

        <!-- maternal blood space -->
        <rect x="30" y="52" width="800" height="318" rx="18" fill="#fde7ef"/>
        <text x="48" y="80" font-size="15" font-weight="700" fill="#b4185c">Maternal blood</text>

        <!-- villus trunk -->
        <path d="M430 372 C 430 300, 420 270, 420 230" stroke="#f7b8d2" stroke-width="54" fill="none" stroke-linecap="round"/>
        <!-- villus branches -->
        <path d="M424 250 C 380 210, 330 190, 300 150" stroke="#f7b8d2" stroke-width="40" fill="none" stroke-linecap="round"/>
        <path d="M426 250 C 470 210, 530 195, 566 152" stroke="#f7b8d2" stroke-width="40" fill="none" stroke-linecap="round"/>
        <circle cx="292" cy="140" r="34" fill="#f7b8d2"/>
        <circle cx="574" cy="142" r="34" fill="#f7b8d2"/>
        <circle cx="432" cy="186" r="26" fill="#f7b8d2"/>

        <!-- fetal capillaries inside -->
        <path d="M430 368 C 430 300, 421 268, 421 232" stroke="#7fb3e8" stroke-width="13" fill="none" stroke-linecap="round"/>
        <path d="M424 244 C 384 208, 334 190, 300 152" stroke="#7fb3e8" stroke-width="11" fill="none" stroke-linecap="round"/>
        <path d="M428 244 C 468 208, 526 196, 562 154" stroke="#7fb3e8" stroke-width="11" fill="none" stroke-linecap="round"/>
        <circle cx="292" cy="140" r="15" fill="#7fb3e8"/>
        <circle cx="574" cy="142" r="15" fill="#7fb3e8"/>

        <text x="620" y="352" font-size="14" fill="#6b7280">to fetus</text>
        <path d="M470 372 L 600 372" stroke="#7fb3e8" stroke-width="4" marker-end="url(#inf-arrow)"/>
        <defs>
          <marker id="inf-arrow" markerWidth="9" markerHeight="9" refX="7" refY="4.5" orient="auto">
            <path d="M0 0 L9 4.5 L0 9 Z" fill="#7fb3e8"/>
          </marker>
        </defs>

        <!-- HOTSPOT 1: barrier -->
        <g class="rp-hot" data-rp-text="&lt;strong&gt;The barrier layer.&lt;/strong&gt; One continuous sheet of cells with no gaps between them. Nutrients and oxygen cross here; most microbes cannot. It also senses microbes and mounts its own defence.">
          <circle class="rp-hot-shape" cx="292" cy="140" r="40" fill="none" stroke="#b4185c" stroke-width="3" opacity="0.35"/>
          <circle cx="292" cy="140" r="40" fill="transparent"/>
          <text x="292" y="86" font-size="14" font-weight="700" text-anchor="middle" fill="#b4185c">Barrier layer</text>
        </g>

        <!-- HOTSPOT 2: sequestration -->
        <g class="rp-hot" data-rp-text="&lt;strong&gt;Sequestration (malaria).&lt;/strong&gt; Infected red blood cells carrying the protein VAR2CSA stick to chondroitin sulfate A on the placental surface. They pile up in the maternal blood space along with immune cells, and the pile-up itself obstructs the exchange surface.">
          <circle class="rp-hot-shape" cx="170" cy="250" r="46" fill="none" stroke="#b4185c" stroke-width="3" opacity="0.35"/>
          <circle cx="152" cy="238" r="9" fill="#d6336c"/>
          <circle cx="178" cy="258" r="9" fill="#d6336c"/>
          <circle cx="160" cy="272" r="9" fill="#d6336c"/>
          <circle cx="190" cy="232" r="9" fill="#d6336c"/>
          <circle cx="170" cy="250" r="46" fill="transparent"/>
          <text x="170" y="320" font-size="14" font-weight="700" text-anchor="middle" fill="#b4185c">Sequestration</text>
        </g>

        <!-- HOTSPOT 3: inflammation -->
        <g class="rp-hot" data-rp-text="&lt;strong&gt;Inflammatory signalling.&lt;/strong&gt; Immune messengers such as TNF and IL-6 rise at the interface, while FOXP3 &mdash; a marker of the regulatory T cells that keep the peace &mdash; falls. In our mouse models this imbalance tracked the damage more closely than the number of parasites did.">
          <circle class="rp-hot-shape" cx="690" cy="238" r="46" fill="none" stroke="#b4185c" stroke-width="3" opacity="0.35"/>
          <path d="M672 226 l12 -12 l12 12 M672 250 l12 12 l12 -12" stroke="#d6336c" stroke-width="4" fill="none" stroke-linecap="round"/>
          <circle cx="690" cy="238" r="46" fill="transparent"/>
          <text x="690" y="310" font-size="14" font-weight="700" text-anchor="middle" fill="#b4185c">Inflammation</text>
        </g>

        <!-- HOTSPOT 4: iron -->
        <g class="rp-hot" data-rp-text="&lt;strong&gt;Iron and cell death.&lt;/strong&gt; Broken red blood cells release heme. The enzyme HO-1 clears it, releasing iron. Normally protective &mdash; but in excess, free iron drives lipid peroxidation and a form of cell death called ferroptosis.">
          <circle class="rp-hot-shape" cx="432" cy="186" r="40" fill="none" stroke="#b4185c" stroke-width="3" opacity="0.35"/>
          <circle cx="432" cy="186" r="40" fill="transparent"/>
          <text x="432" y="132" font-size="14" font-weight="700" text-anchor="middle" fill="#b4185c">Iron stress</text>
        </g>

        <text x="48" y="398" font-size="13" fill="#6b7280">Hover or tap a labelled region.</text>
      </g>
    </svg>
  </div>
  <div class="rp-readout" id="infectious-readout">Hover or tap a region of the diagram to see what happens there during infection.</div>
  <figcaption>Figure 1. The maternal&ndash;fetal interface and the four places infection does its damage. Schematic, not to scale.</figcaption>
</figure>

<h2>Three infections, one recurring lesson</h2>

<div class="rp-tabs">
  <div class="rp-tablist" role="tablist" aria-label="Infections we study">
    <button class="rp-tab" role="tab" type="button">Malaria</button>
    <button class="rp-tab" role="tab" type="button">Toxoplasmosis</button>
    <button class="rp-tab" role="tab" type="button">SARS-CoV-2</button>
  </div>

  <div class="rp-panel" role="tabpanel">
    <h3>Malaria in pregnancy</h3>
    <p>Malaria parasites that infect a pregnant person behave differently from those in anyone else. They display a protein called <strong>VAR2CSA</strong> that grips a sugar, chondroitin sulfate A, found on the placental surface. Infected red blood cells accumulate in the maternal blood space of the placenta together with immune cells &mdash; a process called <em>sequestration</em> &mdash; and the result is maternal anaemia, poor fetal growth, preterm birth and stillbirth.<sup><a href="#ref-8">8</a>,<a href="#ref-9">9</a></sup></p>
    <p>Because this grip depends on one particular parasite protein, immunity to it builds up over one or two pregnancies. That is why <strong>first pregnancies are hit hardest</strong>, and why VAR2CSA is the leading placental-malaria vaccine candidate.<sup><a href="#ref-9">9</a></sup></p>
    <p>In our own mouse work we asked which parts of the host response actually cause the harm. Removing the chemokine receptor <strong>CCR5</strong> protected pregnancies from the extra damage of late-gestation malaria, alongside lower placental TNF.<sup><a href="#ref-2">2</a></sup> Removing <strong>MIF</strong>, another inflammatory mediator, improved embryo survival and spiral-artery remodelling &mdash; even though those mice carried <em>more</em> parasites in late pregnancy.<sup><a href="#ref-4">4</a></sup> More parasite, better pregnancy: a clean demonstration that the inflammation, not the parasite count alone, drives the injury.</p>
  </div>

  <div class="rp-panel" role="tabpanel" hidden>
    <h3>Congenital toxoplasmosis</h3>
    <p><em>Toxoplasma gondii</em> is a parasite most people acquire without noticing. Caught for the first time during pregnancy, it can cross to the fetus and cause miscarriage, stillbirth, hydrocephalus, brain calcifications, or eye disease that may only appear years later.<sup><a href="#ref-14">14</a></sup> A systematic review estimated roughly <strong>190,100 congenital cases worldwide each year</strong> &mdash; an estimate published in 2013, and still the standard figure.<sup><a href="#ref-11">11</a></sup></p>
    <p>Its timing behaves in a way that surprises people, and it is worth understanding properly (Figure 2).</p>
    <p>Our group's contribution has been to show, in mouse models, that the damage does not track the parasite. In a susceptible strain, TNF and IL-6 rose at the maternal&ndash;fetal interface while FOXP3 &mdash; the signature of the regulatory T cells that hold the maternal immune system in check &mdash; fell. Yet <strong>the parasite itself was seldom found in the uterus or placenta.</strong><sup><a href="#ref-5">5</a></sup> A follow-up across two congenic mouse lines found the same pattern: bad outcomes, high IFN-&gamma; and TNF, little detectable parasite, and susceptibility driven by the wider genetic background rather than MHC type alone.<sup><a href="#ref-6">6</a></sup></p>
  </div>

  <div class="rp-panel" role="tabpanel" hidden>
    <h3>SARS-CoV-2</h3>
    <p>COVID-19 in pregnancy raised risks of preeclampsia, preterm birth and severe maternal illness in a large multinational cohort &mdash; and notably, women with <em>asymptomatic</em> infection still carried elevated risk.<sup><a href="#ref-13">13</a></sup> Pathologists also described a distinct lesion, SARS-CoV-2 placentitis, that in severe cases destroys much of the organ; tellingly, this placental destruction can occur without the fetus being infected at all.<sup><a href="#ref-15">15</a></sup></p>
    <p>We examined human placentas from exposed pregnancies and found that the molecular response depends on timing, symptoms and fetal sex. Placentas from <strong>asymptomatic</strong> infections showed increased iron deposition, which correlated with lower birthweight, together with raised NCOA4 &mdash; the adaptor protein that releases iron by breaking down ferritin. Symptomatic cases showed altered iron transport and sex-specific loss of antioxidant defences.<sup><a href="#ref-7">7</a></sup></p>
    <div class="rp-plain">
      <span class="rp-plain-label">What this means</span>
      <p>&ldquo;No symptoms&rdquo; is not the same as &ldquo;no effect on the placenta.&rdquo; A pregnancy can look clinically uneventful while the organ supporting it has been measurably altered.</p>
    </div>
  </div>
</div>

<h2>The timing paradox of congenital toxoplasmosis</h2>

<p>Ask when in pregnancy an infection is most dangerous and most people assume: early. For <em>Toxoplasma</em>, two opposing things happen at once.</p>

<figure class="rp-fig">
  <div class="rp-fig-frame">
    <svg viewBox="0 0 860 420" role="img" aria-label="Chart: transmission risk rises across gestation while severity falls">
      <g class="rp-plate">
        <rect x="0" y="0" width="860" height="420" rx="14" fill="#ffffff"/>

        <!-- axes -->
        <line x1="90" y1="330" x2="790" y2="330" stroke="#9ca3af" stroke-width="2"/>
        <line x1="90" y1="60" x2="90" y2="330" stroke="#9ca3af" stroke-width="2"/>

        <!-- y ticks -->
        <g font-size="13" fill="#6b7280">
          <text x="80" y="335" text-anchor="end">0%</text>
          <text x="80" y="267" text-anchor="end">25%</text>
          <text x="80" y="200" text-anchor="end">50%</text>
          <text x="80" y="133" text-anchor="end">75%</text>
          <text x="80" y="66" text-anchor="end">100%</text>
        </g>
        <g stroke="#eef0f2" stroke-width="1">
          <line x1="90" y1="267" x2="790" y2="267"/>
          <line x1="90" y1="200" x2="790" y2="200"/>
          <line x1="90" y1="133" x2="790" y2="133"/>
          <line x1="90" y1="66" x2="790" y2="66"/>
        </g>

        <!-- x ticks: 13 to 36 weeks -->
        <g font-size="13" fill="#6b7280" text-anchor="middle">
          <text x="150" y="355">13 wk</text>
          <text x="323.5" y="355">20 wk</text>
          <text x="497.0" y="355">27 wk</text>
          <text x="720" y="355">36 wk</text>
          <text x="440" y="382" font-size="14" fill="#374151">Gestational age when the mother is first infected</text>
        </g>

        <!-- severity band (qualitative, no numbers) -->
        <path d="M150 90 C 320 150, 520 250, 720 300 L 720 330 L 150 330 Z" fill="#dbeafe" opacity="0.75"/>
        <text x="196" y="124" font-size="14" font-weight="700" fill="#1d4ed8">Severity if infected</text>
        <text x="196" y="144" font-size="12.5" fill="#3b6fd4">falls across pregnancy</text>

        <!-- transmission curve: 6% at 13wk -> 72% at 36wk -->
        <path d="M150 314 C 330 300, 500 230, 720 137" stroke="#d6336c" stroke-width="4" fill="none" stroke-linecap="round"/>

        <!-- anchor points -->
        <circle cx="150" cy="314" r="7" fill="#d6336c"/>
        <text x="150" y="298" font-size="15" font-weight="700" text-anchor="middle" fill="#b4185c">6%</text>
        <circle cx="720" cy="137" r="7" fill="#d6336c"/>
        <text x="720" y="121" font-size="15" font-weight="700" text-anchor="middle" fill="#b4185c">72%</text>
        <text x="780" y="214" font-size="14" font-weight="700" text-anchor="end" fill="#b4185c">Chance of passing</text>
        <text x="780" y="232" font-size="14" font-weight="700" text-anchor="end" fill="#b4185c">it to the fetus</text>

        <!-- worst-window marker -->
        <rect x="422.6" y="60" width="148.7" height="270" fill="#fcd34d" opacity="0.28"/>
        <text x="496.9" y="50" font-size="13.5" font-weight="700" text-anchor="middle" fill="#92400e">24&ndash;30 wk</text>

        <text x="90" y="404" font-size="12.5" fill="#6b7280">Anchor points (6%, 72%) from Dunn et al. 1999, 603 maternal infections. Curve between them and severity are illustrative.</text>
      </g>
    </svg>
  </div>
  <figcaption>Figure 2. Two curves moving in opposite directions. Infection late in pregnancy is far more likely to reach the fetus, but far less likely to cause severe disease; infection early is rarely transmitted but devastating when it is. The two effects combine so that seroconversion around <strong>24&ndash;30 weeks</strong> carried the highest risk of an infected child showing early clinical signs.<sup><a href="#ref-10">10</a></sup></figcaption>
</figure>

<div class="rp-caveat">
  <p><strong>An honest caveat.</strong> It would be tidy to end that section by saying screening and treatment solve the problem. The evidence does not support it. A meta-analysis pooling 26 cohorts and 1,438 treated mothers found only weak evidence that prenatal treatment reduces transmission, and <strong>no evidence that it reduced clinical disease in the child</strong>.<sup><a href="#ref-16">16</a></sup> This is exactly the kind of gap that mechanistic work in the placenta exists to close.</p>
</div>

<h2>Iron: a protective system that can turn</h2>

<p>Infections that destroy red blood cells &mdash; malaria above all &mdash; release <strong>heme</strong>, the iron-carrying core of haemoglobin. Free heme is toxic, so the body deploys an enzyme, <strong>heme oxygenase-1 (HO-1)</strong>, to break it down. HO-1 is generally a friend of pregnancy.</p>

<p>But breaking down heme releases iron, and loose iron catalyses the oxidation of the fats in cell membranes. Past a threshold this triggers <strong>ferroptosis</strong>: a distinct form of cell death driven by iron-dependent lipid peroxidation.<sup><a href="#ref-12">12</a></sup></p>

<figure class="rp-fig">
  <div class="rp-fig-frame">
    <svg viewBox="0 0 860 250" role="img" aria-label="Chain from red blood cell destruction to placental cell death">
      <g class="rp-plate">
        <rect x="0" y="0" width="860" height="250" rx="14" fill="#ffffff"/>
        <defs>
          <marker id="fer-ar" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto">
            <path d="M0 0 L10 5 L0 10 Z" fill="#b4185c"/>
          </marker>
        </defs>

        <g font-size="14.5" text-anchor="middle">
          <rect x="24" y="86" width="140" height="74" rx="13" fill="#fde7ef" stroke="#f3a7c6"/>
          <text x="94" y="115" font-weight="700" fill="#1f2937">Red cells</text>
          <text x="94" y="137" fill="#4b5563">destroyed</text>

          <rect x="204" y="86" width="140" height="74" rx="13" fill="#fde7ef" stroke="#f3a7c6"/>
          <text x="274" y="115" font-weight="700" fill="#1f2937">Heme</text>
          <text x="274" y="137" fill="#4b5563">released</text>

          <rect x="384" y="86" width="140" height="74" rx="13" fill="#e8f3ff" stroke="#9cc5ee"/>
          <text x="454" y="109" font-weight="700" fill="#1f2937">HO-1</text>
          <text x="454" y="130" fill="#4b5563">clears it</text>
          <text x="454" y="149" font-size="12.5" fill="#1d4ed8">protective</text>

          <rect x="564" y="86" width="140" height="74" rx="13" fill="#fde7ef" stroke="#f3a7c6"/>
          <text x="634" y="115" font-weight="700" fill="#1f2937">Free iron</text>
          <text x="634" y="137" fill="#4b5563">accumulates</text>

          <rect x="716" y="86" width="124" height="74" rx="13" fill="#fbd5e3" stroke="#e487ad"/>
          <text x="778" y="112" font-weight="700" fill="#9d1750">Ferroptosis</text>
          <text x="778" y="133" font-size="12.5" fill="#9d1750">cell death</text>
        </g>

        <g stroke="#b4185c" stroke-width="3" fill="none" marker-end="url(#fer-ar)">
          <line x1="168" y1="123" x2="196" y2="123"/>
          <line x1="348" y1="123" x2="376" y2="123"/>
          <line x1="528" y1="123" x2="556" y2="123"/>
          <line x1="708" y1="123" x2="712" y2="123"/>
        </g>

        <text x="454" y="52" font-size="14" font-weight="700" text-anchor="middle" fill="#b4185c">Too little HO-1: heme poisons the tissue</text>
        <text x="454" y="209" font-size="14" font-weight="700" text-anchor="middle" fill="#b4185c">Too much HO-1: iron overload tips cells into ferroptosis</text>
        <path d="M454 60 C 454 72, 454 76, 454 82" stroke="#b4185c" stroke-width="2.5" fill="none" marker-end="url(#fer-ar)"/>
        <path d="M454 196 C 454 184, 454 180, 454 166" stroke="#b4185c" stroke-width="2.5" fill="none" marker-end="url(#fer-ar)"/>
      </g>
    </svg>
  </div>
  <figcaption>Figure 3. Why the dose of a protective enzyme matters. HO-1 sits at a narrow optimum: the placenta needs it to clear heme, but over-activity floods the tissue with iron.</figcaption>
</figure>

<p>We tested this directly. In mice infected with malaria in <em>early</em> gestation, harm was accompanied by HO-1 upregulation, iron overload, lipid peroxidation and death of the decidual tissue &mdash; and <strong>blocking HO-1 with zinc protoporphyrin IX prevented all of it</strong>.<sup><a href="#ref-3">3</a></sup> The same iron-driven mechanism has since turned up in two very different human settings we have studied: inflammation-driven preeclampsia<sup><a href="#ref-17">17</a></sup> and SARS-CoV-2 infection.<sup><a href="#ref-7">7</a></sup></p>

<h2>Does prenatal infection leave a lasting mark?</h2>

<details class="rp-acc">
  <summary>What the evidence actually supports</summary>
  <div class="rp-acc-body">
    <p>The largest human study on this followed <strong>1.79 million Swedish children</strong> for up to 41 years. Children whose mothers were hospitalised with an infection during pregnancy had a higher later rate of autism diagnosis (hazard ratio 1.79) and depression (1.24), with no increase in bipolar disorder or psychosis.<sup><a href="#ref-18">18</a></sup></p>
    <p>Three things are worth holding onto before that number travels further than it should:</p>
    <ul>
      <li>The exposure was infection serious enough to require <strong>hospital admission</strong> &mdash; not a cold, and not a mild illness managed at home.</li>
      <li>A hazard ratio of 1.79 on an uncommon outcome still leaves the <strong>absolute risk low</strong> for any individual pregnancy.</li>
      <li>These are associations. The mechanisms linking them are inferred largely from animal models, and reviews of maternal immune activation are careful to call it a hypothesis with supporting epidemiology rather than an established causal pathway.<sup><a href="#ref-19">19</a></sup></li>
    </ul>
    <p>There is also a second, better-established route that needs no immune programming at all: placental malaria lowers birthweight, and low birthweight itself predicts poorer growth and cognitive outcomes.<sup><a href="#ref-1">1</a></sup></p>
  </div>
</details>

<h2>Why we work this way</h2>

<div class="rp-deck">
  <div class="rp-card">
    <span class="rp-card-tag">Approach</span>
    <h4>Remove one molecule at a time</h4>
    <p>Knockout models let us ask whether a specific mediator &mdash; CCR5, MIF, HO-1 &mdash; is actually causing the damage, rather than simply appearing alongside it.</p>
  </div>
  <div class="rp-card">
    <span class="rp-card-tag">Approach</span>
    <h4>Measure the host, not just the pathogen</h4>
    <p>Across our models, parasite burden repeatedly failed to predict outcome while inflammatory signalling did. We design experiments that can tell those two apart.</p>
  </div>
  <div class="rp-card">
    <span class="rp-card-tag">Approach</span>
    <h4>Carry findings into human tissue</h4>
    <p>Mechanisms found in mice are tested in human placentas from real pregnancies, where timing, symptom severity and fetal sex all turn out to matter.</p>
  </div>
</div>

<div class="rp-plain">
  <span class="rp-plain-label">The through-line</span>
  <p>Across malaria, toxoplasmosis and SARS-CoV-2, the same result keeps appearing: <strong>the placenta is injured by the response to infection as much as by infection itself.</strong> That is encouraging, because an immune response can be modulated. A parasite that has already crossed cannot be called back.</p>
</div>

<a class="rp-back" href="{{ '/projects/' | relative_url }}">&larr; Back to research streams</a>

<div class="rp-refs">
  <div class="rp-refs-title">References</div>
  <ol>
    <li id="ref-1" value="1">World Health Organization. <em>World malaria report 2025</em>. Geneva: WHO; 2025. <a href="https://www.who.int/teams/global-malaria-programme/reports/world-malaria-report-2025" target="_blank" rel="noopener">who.int</a></li>
    <li id="ref-2" value="2"><span class="rp-ourwork">Our work</span>Cariaco Y, Durán-Rodriguez AT, Almeida MPO, Silva NM. CCR5 contributes to adverse outcomes during malaria in pregnancy. <em>Cytokine</em>. 2023;162:156110. <a href="https://doi.org/10.1016/j.cyto.2022.156110" target="_blank" rel="noopener">doi:10.1016/j.cyto.2022.156110</a></li>
    <li id="ref-3" value="3"><span class="rp-ourwork">Our work</span>Cariaco Y, Almeida MPO, Araujo ECB, et al. Inhibition of heme oxygenase-1 by zinc protoporphyrin IX improves adverse pregnancy outcomes in malaria during early gestation. <em>Frontiers in Immunology</em>. 2022;13:879158. <a href="https://doi.org/10.3389/fimmu.2022.879158" target="_blank" rel="noopener">doi:10.3389/fimmu.2022.879158</a></li>
    <li id="ref-4" value="4"><span class="rp-ourwork">Our work</span>Durán-Rodriguez AT, Almeida MPO, Ferreira FB, Lozano-Trujillo LA, Gomes AO, Cariaco Y, Silva NM. Macrophage migration inhibitory factor contributes to adverse outcomes of experimental gestational malaria across pregnancy stages. <em>The American Journal of Pathology</em>. 2025;195(7):1223&ndash;1241. <a href="https://doi.org/10.1016/j.ajpath.2025.03.004" target="_blank" rel="noopener">doi:10.1016/j.ajpath.2025.03.004</a></li>
    <li id="ref-5" value="5"><span class="rp-ourwork">Our work</span>Sousa RO, Cariaco Y, Almeida MPO, et al. The imbalance of TNF and IL-6 levels and FOXP3 expression at the maternal-fetal interface is involved in adverse pregnancy outcomes in a susceptible murine model of congenital toxoplasmosis. <em>Cytokine</em>. 2021;143:155517. <a href="https://doi.org/10.1016/j.cyto.2021.155517" target="_blank" rel="noopener">doi:10.1016/j.cyto.2021.155517</a></li>
    <li id="ref-6" value="6"><span class="rp-ourwork">Our work</span>Coutinho LB, de Oliveira MC, Araujo ECB, França FBF, Almeida MPO, Cariaco Y, Czarnewski P, Silva NM. Both C57BL/KsJ and CB10-H2 mice are highly susceptible to congenital toxoplasmosis. <em>Acta Tropica</em>. 2023;248:107022. <a href="https://doi.org/10.1016/j.actatropica.2023.107022" target="_blank" rel="noopener">doi:10.1016/j.actatropica.2023.107022</a></li>
    <li id="ref-7" value="7"><span class="rp-ourwork">Our work</span>Cariaco Y, Nik-Akhtar A, Brien ME, Menzies K, Girard S, Bainbridge S. Placental ferroptosis and impaired fetal growth in symptomatic and asymptomatic SARS-CoV-2 infections. <em>Clinical Science</em>. 2026;140(5):681&ndash;697. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC13142940/" target="_blank" rel="noopener">PMC13142940</a></li>
    <li id="ref-8" value="8">Fried M, Duffy PE. Adherence of <em>Plasmodium falciparum</em> to chondroitin sulfate A in the human placenta. <em>Science</em>. 1996;272(5267):1502&ndash;1504. <a href="https://pubmed.ncbi.nlm.nih.gov/8633247/" target="_blank" rel="noopener">PubMed 8633247</a></li>
    <li id="ref-9" value="9">Gamain B, Chêne A, Viebig NK, Tuikue Ndam N, Nielsen MA. Progress and insights toward an effective placental malaria vaccine. <em>Frontiers in Immunology</em>. 2021;12:634508. <a href="https://doi.org/10.3389/fimmu.2021.634508" target="_blank" rel="noopener">doi:10.3389/fimmu.2021.634508</a></li>
    <li id="ref-10" value="10">Dunn D, Wallon M, Peyron F, Petersen E, Peckham C, Gilbert R. Mother-to-child transmission of toxoplasmosis: risk estimates for clinical counselling. <em>The Lancet</em>. 1999;353(9167):1829&ndash;1833. <a href="https://doi.org/10.1016/S0140-6736(98)08220-8" target="_blank" rel="noopener">doi:10.1016/S0140-6736(98)08220-8</a></li>
    <li id="ref-11" value="11">Torgerson PR, Mastroiacovo P. The global burden of congenital toxoplasmosis: a systematic review. <em>Bulletin of the World Health Organization</em>. 2013;91(7):501&ndash;508. <a href="https://doi.org/10.2471/BLT.12.111732" target="_blank" rel="noopener">doi:10.2471/BLT.12.111732</a></li>
    <li id="ref-12" value="12">Stockwell BR. Ferroptosis turns 10: emerging mechanisms, physiological functions, and therapeutic applications. <em>Cell</em>. 2022;185(14):2401&ndash;2421. <a href="https://doi.org/10.1016/j.cell.2022.06.003" target="_blank" rel="noopener">doi:10.1016/j.cell.2022.06.003</a></li>
    <li id="ref-13" value="13">Villar J, Ariff S, Gunier RB, et al. Maternal and neonatal morbidity and mortality among pregnant women with and without COVID-19 infection: the INTERCOVID multinational cohort study. <em>JAMA Pediatrics</em>. 2021;175(8):817&ndash;826. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC8063132/" target="_blank" rel="noopener">PMC8063132</a></li>
    <li id="ref-14" value="14">Faral-Tello P, Pagotto R, Bollati-Fogolín M, Francia ME. Modeling the human placental barrier to understand <em>Toxoplasma gondii</em>'s vertical transmission. <em>Frontiers in Cellular and Infection Microbiology</em>. 2023;13:1130901. <a href="https://doi.org/10.3389/fcimb.2023.1130901" target="_blank" rel="noopener">doi:10.3389/fcimb.2023.1130901</a></li>
    <li id="ref-15" value="15">Schwartz DA, Mulkey SB, Roberts DJ. SARS-CoV-2 placentitis, stillbirth, and maternal COVID-19 vaccination: clinical-pathologic correlations. <em>American Journal of Obstetrics and Gynecology</em>. 2023;228(3):261&ndash;269. <a href="https://doi.org/10.1016/j.ajog.2022.10.001" target="_blank" rel="noopener">doi:10.1016/j.ajog.2022.10.001</a></li>
    <li id="ref-16" value="16">SYROCOT Study Group; Thiébaut R, Leproust S, Chêne G, Gilbert R. Effectiveness of prenatal treatment for congenital toxoplasmosis: a meta-analysis of individual patients' data. <em>The Lancet</em>. 2007;369(9556):115&ndash;122. <a href="https://doi.org/10.1016/S0140-6736(07)60072-5" target="_blank" rel="noopener">doi:10.1016/S0140-6736(07)60072-5</a></li>
    <li id="ref-17" value="17"><span class="rp-ourwork">Our work</span>Cariaco Y, Beck M, Jahan F, Kao JG, Nik-Akhtar A, Menzies K, Bainbridge S. Ferroptosis as a mechanism of placenta dysfunction in inflammation-driven preeclampsia. <em>Placenta</em>. 2025;169:94&ndash;106. <a href="https://doi.org/10.1016/j.placenta.2025.07.085" target="_blank" rel="noopener">doi:10.1016/j.placenta.2025.07.085</a></li>
    <li id="ref-18" value="18">Al-Haddad BJS, Jacobsson B, Chabra S, et al. Long-term risk of neuropsychiatric disease after exposure to infection in utero. <em>JAMA Psychiatry</em>. 2019;76(6):594&ndash;602. <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC6551852/" target="_blank" rel="noopener">PMC6551852</a></li>
    <li id="ref-19" value="19">Han VX, Patel S, Jones HF, Dale RC. Maternal immune activation and neuroinflammation in human neurodevelopmental disorders. <em>Nature Reviews Neurology</em>. 2021;17(9):564&ndash;579. <a href="https://doi.org/10.1038/s41582-021-00530-8" target="_blank" rel="noopener">doi:10.1038/s41582-021-00530-8</a></li>
  </ol>
</div>

</div>
