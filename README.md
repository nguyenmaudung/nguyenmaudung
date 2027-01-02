<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Nguyen Mau Dung: actuarial science and data analytics, applying for Fall 2027"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SOA_Exam_P-passed_Nov_2026_(preliminary)-2ea44f?style=flat-square" alt="SOA Exam P passed, preliminary"/>
  <img src="https://img.shields.io/badge/SOA_Exam_FM-February_2027-0e75b6?style=flat-square" alt="SOA Exam FM in February 2027"/>
  <a href="https://nguyenmaudung.github.io/"><img src="https://img.shields.io/badge/portfolio-nguyenmaudung.github.io-1f4e79?style=flat-square" alt="Portfolio site"/></a>
  <a href="https://www.linkedin.com/in/dung-mau-nguyen"><img src="https://img.shields.io/badge/LinkedIn-dung--mau--nguyen-0A66C2?style=flat-square" alt="LinkedIn"/></a>
  <a href="mailto:nguyenmaudung79@gmail.com"><img src="https://img.shields.io/badge/email-nguyenmaudung79%40gmail.com-EA4335?style=flat-square" alt="Email"/></a>
</p>

I'm **Dung (Daniel)**, a senior at Vinschool Central Park in Ho Chi Minh City, applying to study
**actuarial science and data analytics** in the U.S. from Fall 2027. I like turning uncertain money
questions into models that can be checked.

- Passed **SOA Exam P** on 4 Nov 2026 (preliminary result); **Exam FM** in February 2027; SOA Affiliate Member
- Basketball captain: MVP, National Youth & University Championship; VBA U16 3×3 national champion

## Projects

Built with AI coding assistants; [how I check the work](#how-i-build-with-ai) is below.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://nguyenmaudung-loss-reserving.streamlit.app"><img src="https://nguyenmaudung.github.io/assets/covers/reserving.jpg" width="100%" alt="Loss reserving backtest: chart"/></a>
<h3>Loss reserving backtest</h3>
<p>U.S. Schedule P filings in a DuckDB warehouse: chain ladder, Mack, Bornhuetter–Ferguson and bootstrap using only what was known at the end of 2007, scored against later payments (commercial auto -12.0%, private passenger -0.4%).</p>
<p><a href="https://nguyenmaudung-loss-reserving.streamlit.app">live app</a> · <a href="https://github.com/nguyenmaudung/schedule-p-loss-reserving-warehouse">code</a></p>
</td>
<td width="50%" valign="top">
<a href="https://nguyenmaudung-motor-pricing.streamlit.app"><img src="https://nguyenmaudung.github.io/assets/covers/pricing.jpg" width="100%" alt="Motor insurance pricing: chart"/></a>
<h3>Motor insurance pricing</h3>
<p>Frequency × severity GLM, Tweedie GLM and gradient boosting on 678,013 French motor policies, compared on held-out policies. Reports that large claims leave them short: even with its large-claim loading, the GLM predicts only 0.75 of the test sample's total claim cost.</p>
<p><a href="https://nguyenmaudung-motor-pricing.streamlit.app">live app</a> · <a href="https://github.com/nguyenmaudung/auto-claims-pure-premium-glm-tweedie">code</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://nguyenmaudung.github.io/vietnam-typhoon-cover/"><img src="https://nguyenmaudung.github.io/assets/covers/typhoon.jpg" width="100%" alt="Vietnam typhoon cover: average payout, 90% interval and premium by coastal city on JMA and JTWC winds"/></a>
<h3>Vietnam typhoon cover</h3>
<p>A policy that pays on wind speed instead of damage, priced for ten coastal cities from 331 real storms since 1977. Đà Nẵng costs 13.6% of the limit a year on Japanese wind records and 22.0% on American ones. 5 cities have too few storms, so they get no price. A teaching price only.</p>
<p><a href="https://nguyenmaudung.github.io/vietnam-typhoon-cover/">live page</a> · <a href="https://github.com/nguyenmaudung/vietnam-typhoon-cover">code</a> · <a href="https://github.com/nguyenmaudung/vietnam-typhoon-cover/blob/main/reports/typhoon_cover_da_nang.xlsx">Excel workbook</a></p>
</td>
<td width="50%" valign="top">
<a href="https://nguyenmaudung.github.io/ifrs17-term-life/"><img src="https://nguyenmaudung.github.io/assets/covers/ifrs17.jpg" width="100%" alt="One term policy through IFRS 17: running profit by policy year, pricing against IFRS 17"/></a>
<h3>One term policy through IFRS 17</h3>
<p>The 20-year term policy from the mortality project, reported under IFRS 17. Year 1 earns $159 where pricing shows a $1,512 loss on the same cash, and both reach $4,253 in the end. Checked against 6 of 6 IASB examples and a live-formula Excel workbook.</p>
<p><a href="https://nguyenmaudung.github.io/ifrs17-term-life/">live page</a> · <a href="https://github.com/nguyenmaudung/ifrs17-term-life">code</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://nguyenmaudung.github.io/claims-ledger-postgres/"><img src="https://nguyenmaudung.github.io/assets/covers/ledger.jpg" width="100%" alt="Claims ledger: where each euro of ultimate stands at 31 December 2026 across paid claims, case reserves and IBNR"/></a>
<h3>Claims ledger</h3>
<p>Follow a motor claim from the first phone call to the reserving triangle, in a PostgreSQL 19 database that runs in your browser. Entries are added, never edited, and the triangle matches the ledger to the cent. €93,698 is still unpaid, but only €49,885 of it is IBNR. Policies and amounts are real French data; people, dates and payment timing are simulated.</p>
<p><a href="https://nguyenmaudung.github.io/claims-ledger-postgres/">live page</a> · <a href="https://github.com/nguyenmaudung/claims-ledger-postgres">code</a></p>
</td>
<td width="50%" valign="top">
<a href="https://nguyenmaudung-life-mortality.streamlit.app"><img src="https://nguyenmaudung.github.io/assets/covers/life.jpg" width="100%" alt="Life mortality & profit test: chart"/></a>
<h3>Life mortality & profit test</h3>
<p>Lee–Carter projection on U.S. life tables 1997–2023: premiums, reserves, a term-insurance profit test (also as a live-formula Excel workbook) and annuity longevity risk. Reports the backtest the model failed.</p>
<p><a href="https://nguyenmaudung-life-mortality.streamlit.app">live app</a> · <a href="https://nguyenmaudung.github.io/life-mortality-profit-testing/">browser version</a> · <a href="https://github.com/nguyenmaudung/life-mortality-profit-testing">code</a> · <a href="https://github.com/nguyenmaudung/life-mortality-profit-testing/blob/main/reports/profit_test.xlsx">Excel workbook</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://nguyenmaudung-risk-ruin.streamlit.app"><img src="https://nguyenmaudung.github.io/assets/covers/risk.jpg" width="100%" alt="Risk & ruin lab: chart"/></a>
<h3>Risk & ruin lab</h3>
<p>Annual loss of a motor book from 26,444 real claim amounts: heavy Pareto tail, reinsurance (excess of loss, quota share, stop-loss), capital and ruin probability. Shows how much of the capital figure is assumption.</p>
<p><a href="https://nguyenmaudung-risk-ruin.streamlit.app">live app</a> · <a href="https://nguyenmaudung.github.io/collective-risk-ruin-lab/">browser version</a> · <a href="https://github.com/nguyenmaudung/collective-risk-ruin-lab">code</a></p>
</td>
<td width="50%" valign="top">
<a href="https://nguyenmaudung-treasury-alm.streamlit.app"><img src="https://nguyenmaudung.github.io/assets/covers/alm.jpg" width="100%" alt="Yield curve ALM: chart"/></a>
<h3>Yield curve ALM</h3>
<p>Bootstraps U.S. Treasury curves (2022–2026), immunizes a liability, compares that with cash-flow matching and stress-tests it; a retrieval helper answers from computed numbers and cited sources.</p>
<p><a href="https://nguyenmaudung-treasury-alm.streamlit.app">live app</a> · <a href="https://nguyenmaudung.github.io/actuarial-alm-yield-curve-copilot/">browser version</a> · <a href="https://github.com/nguyenmaudung/actuarial-alm-yield-curve-copilot">code</a></p>
</td>
</tr>
</table>

### Also built

<table>
<tr>
<td width="33%" valign="top">
<a href="https://nguyenmaudung-brailleguard.streamlit.app"><img src="https://nguyenmaudung.github.io/assets/covers/brailleguard.jpg" width="100%" alt="BrailleGuard AI: a small model reads a real braille page, with rings around dots it found and a dashed box around a word it declined"/></a>
<h3>BrailleGuard AI</h3>
<p>AI-JAM US 2026: <b>9th of 840 entries</b> from 41 countries, <b>Silver Award (Healthcare)</b>. My idea; I led a team of three. It now reads real photos of book braille with a small trained model: 93.9% of 4,971 cells right on 28 unseen pages, and 0 of 754 one-dot changes missed in clear photos. Tested on book pages, not on medicine boxes.</p>
<p><a href="https://nguyenmaudung-brailleguard.streamlit.app">live app</a> · <a href="https://github.com/nguyenmaudung/braille-ai-jam-2026">code</a></p>
</td>
<td width="33%" valign="top">
<a href="https://nguyenmaudung.github.io/finhub-tracker/"><img src="https://nguyenmaudung.github.io/assets/covers/finhub.jpg" width="100%" alt="FinHub Tracker: chart"/></a>
<h3>FinHub Tracker</h3>
<p>Plans U.S. college costs from abroad: an application-year budget, then a four-year funding model stress-tested on simulated markets to size the extra margin needed for 90% confidence.</p>
<p><a href="https://nguyenmaudung.github.io/finhub-tracker/">live</a> · <a href="https://github.com/nguyenmaudung/finhub-tracker">code</a> · <a href="https://github.com/nguyenmaudung/finhub-tracker/blob/main/DERIVATION.md">the math</a></p>
</td>
<td width="33%" valign="top">
<a href="https://mathforge-blush.vercel.app"><img src="https://nguyenmaudung.github.io/assets/covers/mathforge.jpg" width="100%" alt="MathForge: a curve and its tangent on graph paper"/></a>
<h3>MathForge</h3>
<p>SAT/AP math practice around a diagnose → practice → review loop, with worked solutions and a Digital-SAT-style mock test. Mastery estimates borrow from actuarial credibility theory.</p>
<p><a href="https://mathforge-blush.vercel.app">live</a> · <a href="https://github.com/nguyenmaudung/mathforge">code</a> · <a href="https://mathforge-blush.vercel.app/method">method</a></p>
</td>
</tr>
</table>

## How I build with AI

On FinHub, MathForge and the August 2026 BrailleGuard entry: real question → decide what "right"
means → AI writes it → I run it and send it back → check against hand-worked answers → write down
what went wrong (AI assistants also helped add BrailleGuard's photo reader in January 2027). The
eight actuarial projects were written by AI assistants and checked by automated tests and AI audits;
each repository says so, and no accountant or credentialed actuary has reviewed them.

> I use AI the way an actuary uses a model: as a tool whose output is checked, not trusted.

<details>
<summary><b>Two mistakes these checks caught</b></summary>

- FinHub's README once said 90% confidence costs **12%** more; the app said about 40%. The 12% came
  from old inputs that were never recomputed. A test now guards it.
  ([details](https://github.com/nguyenmaudung/finhub-tracker/blob/main/POSTMORTEM.md#mrm-001--published-risk-margin-understated-by-a-factor-of-three))
- A test expected an IRR of 0.1289 for cash flows −1000, +500, +700; the code gave 0.1232. Solving
  700v² + 500v − 1000 = 0 gives i ≈ 0.1232, so the test was wrong, not the code.
  ([details](https://github.com/nguyenmaudung/finhub-tracker/blob/main/POSTMORTEM.md#mrm-004--validation-oracle-was-itself-incorrect))

</details>

## Toolkit

**Math:** probability (Exam P) · calculus · statistics · AP Calculus BC, Statistics, Micro and Macro
(exams May 2027)

**Used in projects:**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
