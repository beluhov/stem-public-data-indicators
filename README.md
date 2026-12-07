[English](#english) | [Български](#bulgarian)

<a id="english"></a>

# Public Data Indicators for Ex-Ante Financial Control: Procedure BG-RRP-1.015 "School STEM Environment"

## 1. Installation

Python is not needed to read the publication — the PDF and the no-code notebook in Section 2 open directly. The installation below is needed only to re-run the computations.

The executable notebook runs offline in **Python 3.13** using the dependency version ranges in `requirements.txt` (`pandas`, `numpy`, `scipy`, `matplotlib`, `statsmodels`, `networkx`, `scikit-learn`, `jupyter`, `nbconvert`, `nbformat`, `ipykernel`, `openpyxl`).

```bash
# Windows:
py -3.13 -m venv .venv
# Linux / macOS:
python3.13 -m venv .venv
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# Linux / macOS:
source .venv/bin/activate

pip install -r requirements.txt
jupyter lab STEM_Public_Data_Indicators_print_EN.ipynb
```

## 2. Files

- **`STEM_Public_Data_Indicators_print_EN.ipynb`** — Full executable analysis notebook with Python code, normalization checks, statistical models, and figure generation reading strictly from the local `data/` directory.
- **`STEM_Public_Data_Indicators_print_EN_nocode.ipynb`** — Clean Markdown publication notebook without code cells, prepared for direct reading in GitHub or JupyterLab.
- **`STEM_Public_Data_Indicators_EN.pdf`** — Print-ready PDF version of the publication.

## 3. Data and Methodology

This study measures ex-ante control indicators verifiable prior to commitment in open public procurement data from ISUN 2020 for procedure `BG-RRP-1.015` ("School STEM Environment", National Recovery and Resilience Plan) across all 2,228 projects (2,222 schools with 11,128 contracts totaling EUR 288,593,366.12 incl. VAT / EUR 240,494,471.77 excl. VAT).

**Input data (`data/`).** All computations read strictly from the local CSV tables in `data/`:
- ISUN 2020 open data tables (extraction date `2026-09-10`): `data/isun_projects.csv`, `data/isun_contracts.csv`, `data/isun_entities.csv`, and `data/schools_register.csv`;
- Classified ADFI inspection tables for cross-validation: `data/adfi_reports_meta.csv`, `data/adfi_classification.csv`, `data/adfi_classification_verbatim.csv`, and `data/classifier_classes.csv`;
- Derived verification tables in `data/derived/` and file integrity register `data/MANIFEST.csv`.

**Methodological approach.** Because ISUN 2020 mixes legacy BGN entries with post-euro entries, with or without 20% VAT, the project is used as the unit of normalization: the sum of its contracts is divided by the project's budget ceiling in the `BG-RRP-1.015` register (BGN incl. VAT) and matched within a 3% tolerance to one of four canonical ratios (`1.0`, `1/1.2`, `1/1.95583`, `1/(1.95583*1.2)`), producing both the amount in EUR incl. VAT (`amount_eur_incl_vat`, for internal budget ceiling checks) and the amount in BGN / EUR excl. VAT (`amount_bgn_excl_vat` / `amount_eur_excl_vat`, for statutory procurement thresholds: 30,000 BGN excl. VAT up to 31.12.2023 and 50,000 BGN excl. VAT from 01.01.2024). Statistical evaluation uses 95% Wilson confidence intervals, Poisson QML bunching models (they compare the number of contracts just below the threshold with the number expected without a threshold; 14 pre-specified specifications with Benjamini–Hochberg FDR adjustment for multiple comparisons), chi-square and permutation tests (10,000 draws), Herfindahl–Hirschman concentration index, and bipartite network projections (`BiCM` and `Louvain`: a school–supplier network in which groups of suppliers working with the same schools are identified and compared with 10,000 random networks). Legal entity and school names and EIK/Bulstat identifiers are preserved in accordance with public registry rules, while sole-trader (`ЕТ`) and natural-person names are redacted.

## 4. Economic Findings for Financial Control

**An indicator is not a proven violation.** A statistical indicator in public procurement records identifies measurable patterns before commitment that require documentary verification against internal financial control files; it is not a proven legal violation.

**Economic significance of the hypothesis.** If public data show systematic deviations at more than one school in twenty, the risk is not a single error but a weakness of the control system. There are three deviations: signing a contract before the project starts, splitting the purchase, and awarding directly above the threshold. If the hypothesis is confirmed, the managing authority and the financial controller can direct their limited control resources to the contracts and schools with a signal. This happens before the commitment is made, without waiting for the subsequent inspection, when the funds have already been paid.

**What is measured.** Across 2,222 schools with 11,128 contracts, the study checks whether at least one contract of a school carries any of three markers verifiable before signature:
- `predated` — the contract was signed before the start date of the project (commitment taken before the period in which the expenditure is eligible);
- `split_30d` — purchases from one supplier were split within 30 days into contracts below the threshold while their total value reaches the threshold;
- `regime_mismatch` — the contract was awarded directly although its value requires a public call or a procedure.

A school with at least one such contract is referred to as a school "with an act". Hypothesis `H2` holds that a marker is a systemic problem if its cautious estimate—the lower bound of the 95% Wilson confidence interval—exceeds 5% of the 2,222 schools.

**Level 1** combines the three markers: a contract counts once, whichever and however many of the acts it carries.

**Result: `H2` is confirmed for two of the three markers.**
- 380 of 2,222 schools (17.1% of the 2,222 schools; cautious lower-bound estimate 15.6%, above 5%) signed at least one contract before the start of the project;
- 300 of 2,222 schools (13.5% of the 2,222 schools; cautious lower-bound estimate 12.1%, above 5%) split purchases from one supplier within 30 days;
- only 17 of 2,222 schools (0.8% of the 2,222 schools) show direct award above the threshold, which represents an isolated error corrected case by case.

![Share of STEM schools with each Level 1 indicator](fig_pdf/F2_H2_systemic_failures_en.png)

*Figure: Share of STEM schools with each Level 1 indicator against the 5% H2 rule (95% Wilson CI) alongside ADFI findings. Source: ISUN 2020 open data (2026-09-10), MoES school register, and classified ADFI reports.*

**Public resource at stake.** 638 of 2,222 schools (28.7% of the 2,222 schools) carry at least one marker. The affected contracts are 1,403 of 11,128 and are worth EUR 23.69 million incl. VAT, or 8.2% of the total value of the programme; of these, EUR 22.19 million has already been paid. Because the marker is visible at signature, failing to act before commitment leaves control able only to record a violation after funds are disbursed.

**Price below the threshold (`bunching_50k`).** From 2024 onward, 295 contracts fall between 47,000 and 49,999.91 BGN excl. VAT, compared to about 184 expected from the surrounding value distribution—an excess of 111 contracts (+60%). Because the excess is not statistically proven across all 14 specifications combined, it serves as a trigger for the financial controller to verify the market research rather than proof of a violation.

![Distribution of contract values around direct-award thresholds](fig_pdf/F2_1_values_around_thresholds_en.png)

*Figure: Distribution of contract values around the direct-award thresholds (2024+ vs. up to 2023; BGN excl. VAT). Source: ISUN 2020 open data (2026-09-10), MoES school register, and classified ADFI reports.*

**Territorial, institutional, and market profile.** The share of schools with a marker ranges across the 28 regions from 11.4% (Yambol) to 56.1% (Pernik) and is higher at municipal schools (29.6%) than at state schools (22.8%). The supplier market is moderately concentrated (Herfindahl–Hirschman index 359). The two largest suppliers hold 21.2% of programme value, yet overlap at only 46 schools against 74.7 expected by chance, meaning each serves mainly its own schools. Risk builds up locally within a municipality or region and is not visible in the file of a single school.

![Regional share of STEM schools with Level 1 contract indicators](fig_pdf/F2_2_indicator_share_by_region_en.png)

*Figure: Regional share of STEM schools with Level 1 contract indicators (Panel A) and separate indicators (Panel B) across 28 regions. Source: ISUN 2020 open data (2026-09-10), MoES school register, and classified ADFI reports.*

**Why later inspection is not enough.** ADFI inspected 180 of the 638 schools with a marker and recorded the corresponding violation at only 11; the other 458 flagged schools were not inspected. Inspection reviews procedure documentation after contract signature, whereas the markers concern the moment the commitment is entered into. Directing limited ex-ante control resources to flagged contracts before signature is therefore the only mechanism that can prevent irregular expenditure before payment.

**Levels of the comparison with ADFI.**
- **Level A** — by class: splits flagged schools into unaudited and audited, and audited schools by what ADFI recorded (violation, no violation only, no finding);
- **Level B** — by school: compares the rate of violation acts and the odds of a school being selected for inspection by ADFI;
- **Level C** — by school–supplier pair: checks 102 pairs in 37 inspected schools with suppliers named in the reports.

![Cross-validation of public-data indicators against ADFI inspection reports](fig_pdf/F2_4_adfi_validation_en.png)

*Figure: Cross-validation of public-data indicators against ADFI inspection reports (Levels A, B, and C) and top flagged suppliers. Source: ISUN 2020 open data (2026-09-10), MoES school register, and classified ADFI reports.*

---

<a id="bulgarian"></a>

# Индикатори за предварителен финансов контрол в публичните данни: процедура BG-RRP-1.015 „Училищна STEM среда“

## 1. Инсталация

Python не е нужен, ако искате само да прочетете публикацията — PDF файлът и публикацията без код от раздел 2 се отварят директно. Инсталацията по-долу е нужна само за повторно изпълнение на изчисленията.

Изпълнимата тетрадка работи офлайн в **Python 3.13** с диапазоните от версии на библиотеките в `requirements.txt` (`pandas`, `numpy`, `scipy`, `matplotlib`, `statsmodels`, `networkx`, `scikit-learn`, `jupyter`, `nbconvert`, `nbformat`, `ipykernel`, `openpyxl`).

```bash
# Windows:
py -3.13 -m venv .venv
# Linux / macOS:
python3.13 -m venv .venv
# Windows (PowerShell):
.venv\Scripts\Activate.ps1
# Linux / macOS:
source .venv/bin/activate

pip install -r requirements.txt
jupyter lab STEM_Public_Data_Indicators_print_BG.ipynb
```

## 2. Файлове на разработката

- **`STEM_Public_Data_Indicators_print_BG.ipynb`** — Пълна изпълнима разработка с Python код, нормализация на сумите, статистически модели и генериране на графиките, работеща единствено върху локалната папка `data/`.
- **`STEM_Public_Data_Indicators_print_BG_nocode.ipynb`** — Чиста Markdown публикация без кодови клетки, подготвена за директно четене в GitHub или JupyterLab.
- **`STEM_Public_Data_Indicators_BG.pdf`** — Готов за печат PDF файл на публикацията.

## 3. Изходни данни и методически подход

Настоящото изследване измерва индикаторите за предварителен финансов контрол, проверими преди поемане на задължение в отворените данни от ИСУН 2020 за процедура `BG-RRP-1.015` „Училищна STEM среда“ (Национален план за възстановяване и устойчивост) върху пълната съвкупност от 2 228 проекта (2 222 училища с 11 128 договора на обща стойност 288 593 366,12 € с ДДС / 240 494 471,77 € без ДДС).

**Изходни данни (`data/`).** Всички изчисления четат единствено от локалните CSV таблици в `data/`:
- таблици от отворените данни на ИСУН 2020 (извлечени на `10.09.2026 г.`): `data/isun_projects.csv`, `data/isun_contracts.csv`, `data/isun_entities.csv` и `data/schools_register.csv`;
- класифицирани таблици от доклади на АДФИ за съпоставка: `data/adfi_reports_meta.csv`, `data/adfi_classification.csv`, `data/adfi_classification_verbatim.csv` и `data/classifier_classes.csv`;
- производни таблици в `data/derived/` и регистър за целостта на файловете `data/MANIFEST.csv`.

**Методически подход.** Тъй като ИСУН 2020 смесва записи в лева и записи след въвеждането на еврото, със или без 20% ДДС, единица на нормализацията е проектът: сумата от договорите му се разделя на бюджетния таван в регистъра по `BG-RRP-1.015` (в лв. с ДДС) и се съпоставя при толеранс от 3% към четири канонични стойности (`1,0`, `1/1,2`, `1/1,95583`, `1/(1,95583*1,2)`). Така се получават двете основи за контрол — сума в евро с ДДС (`amount_eur_incl_vat`, за вътрешния бюджетен таван) и сума в лева / евро без ДДС (`amount_bgn_excl_vat` / `amount_eur_excl_vat`, за законовите прагове по чл. 20 ЗОП: 30 000 лв. без ДДС до 31.12.2023 г. и 50 000 лв. без ДДС от 01.01.2024 г.). Анализът прилага 95% доверителни интервали на Wilson, Poisson QML модели за ценово натрупване (сравняват броя на договорите точно под прага с очаквания брой без праг; 14 предварително зададени спецификации с корекция Benjamini–Hochberg за многото сравнения), хи-квадрат и пермутационни тестове (10 000 симулации), индекс на Херфиндал–Хиршман и двустранни мрежови проекции (`BiCM` и `Louvain`: мрежа „училище–доставчик“, в която се търсят групи доставчици, работещи с едни и същи училища, и се сравняват с 10 000 случайни мрежи). Съгласно правилата за публичните регистри наименованията и ЕИК/БУЛСТАТ на юридическите лица и училищата се запазват, а имената на еднолични търговци (`ЕТ`) и физически лица се заличават.

## 4. Икономически изводи за финансовия контрол

**Индикаторът не е доказано нарушение.** Статистическият индикатор в публичните данни очертава измерим модел преди поемане на задължение, изискващ документална проверка по досиетата за предварителен контрол; той не е доказано правно нарушение.

**Икономическо значение на хипотезата.** Ако публичните данни показват систематични отклонения при повече от едно на двадесет училища, рискът не е единична грешка, а слабост на контролната система. Отклоненията са три: сключване на договор преди старта на проекта, разделяне на покупката и директно възлагане над прага. Ако хипотезата се потвърди, управляващият орган и финансовият контрольор могат да насочат ограничения си контролен ресурс към договорите и училищата със сигнал. Това става преди поемането на задължението, без да се чака последващата инспекция, когато средствата вече са изплатени.

**Какво се измерва.** За всяко от 2 222-те училища с общо 11 128 договора се проверява дали поне един негов договор носи някой от три белега, проверими преди подписването:
- `predated` — договорът е сключен преди началната дата на проекта (задължението е поето преди периода на допустимост на разхода);
- `split_30d` — покупки от един доставчик са разделени в рамките на 30 дни на договори под прага, чиято обща стойност достига прага;
- `regime_mismatch` — договорът е възложен директно, макар стойността му да изисква публична обява или процедура.

Училище с поне един такъв договор е наречено училище „с действие“. Хипотеза `H2` приема белега за системен проблем, ако по-предпазливата оценка — долната граница на 95% доверителен интервал на Wilson — надхвърля 5% от 2 222-те училища.

**Ниво 1** обединява трите белега: всеки договор се брои веднъж независимо колко от трите сигнала носи.

**Резултат: хипотеза `H2` се потвърждава за два от трите белега.**
- 380 от 2 222 училища (17,1% от 2 222-те училища; предпазлива долна граница 15,6%, над прага от 5%) са сключили поне един договор преди началото на проекта;
- 300 от 2 222 училища (13,5% от 2 222-те училища; предпазлива долна граница 12,1%, над прага от 5%) са разделили покупки от един доставчик в рамките на 30 дни;
- само 17 от 2 222 училища (0,8% от 2 222-те училища) имат директно възлагане над прага — единична грешка, която контролът поправя случай по случай.

![Дял на STEM училищата по индикаторите от Ниво 1](fig_pdf/F2_H2_systemic_failures_bg.png)

*Фигура: Дял на STEM училищата по отделните индикатори от Ниво 1 спрямо прага от 5% по хипотеза H2 (95% ДИ на Wilson) в съпоставка с АДФИ. Източник: ИСУН 2020 (10.09.2026 г.), регистър на МОН и класифицирани доклади на АДФИ.*

**Изложен публичен ресурс.** Поне един белег имат 638 от 2 222 училища (28,7% от 2 222-те училища). Засегнатите договори са 1 403 от 11 128 и струват 23,69 млн. € с ДДС, или 8,2% от стойността на програмата, като 22,19 млн. € от тях вече са изплатени. Тъй като белегът се вижда в данните още при подписването, неизползването му преди поемане на задължението оставя на контрола единствено възможността да установи нарушение след изплащането.

**Цена под прага (`bunching_50k`).** От 2024 г. 295 договора са на стойност между 47 000 и 49 999,91 лв. без ДДС при около 184 очаквани по разпределението около прага — превишение от 111 договора (+60%). Тъй като превишението не е статистически доказано за всички 14 спецификации заедно, то е повод контрольорът да провери пазарното проучване, а не доказателство за нарушение.

![Разпределение на стойностите на договорите около праговете](fig_pdf/F2_1_values_around_thresholds_bg.png)

*Фигура: Разпределение на стойностите на договорите около праговете за директно възлагане (от 2024 г. и до 2023 г.; лв. без ДДС). Източник: ИСУН 2020 (10.09.2026 г.), регистър на МОН и класифицирани доклади на АДФИ.*

**Териториален, институционален и пазарен профил.** Делът на училищата с белег варира в 28-те области от 11,4% (Ямбол) до 56,1% (Перник) и е по-висок при общинските училища (29,6%), отколкото при държавните (22,8%). Пазарът на доставчици е умерено концентриран (индекс на Херфиндал–Хиршман 359). Двамата най-големи доставчици държат 21,2% от стойността, но работят заедно в 46 училища при 74,7 очаквани случайно, така че всеки обслужва главно свои училища. Рискът се натрупва на местно ниво (в една община или област) и не се вижда в досието на едно отделно училище.

![Териториален дял на STEM училищата с индикатори от Ниво 1](fig_pdf/F2_2_indicator_share_by_region_bg.png)

*Фигура: Териториален дял на STEM училищата с индикатори от Ниво 1 (Панел А) и по отделни сигнали (Панел Б) в 28-те области. Източник: ИСУН 2020 (10.09.2026 г.), регистър на МОН и класифицирани доклади на АДФИ.*

**Защо последващата инспекция не стига.** АДФИ е проверила 180 от 638-те училища с белег и е отчела съответното нарушение само в 11, а другите 458 не е проверявала. Инспекцията преглежда документацията след сключването на договора, докато белезите засягат момента на поемане на задължението. Затова проверката на финансовия контрольор преди подписването остава единственият механизъм, който може да предотврати нередовен разход преди изплащането му.

**Нива на съпоставката с АДФИ.**
- **Ниво A** — по клас: дели сигналните училища на непроверени и проверени, а проверените — според констатацията на АДФИ (нарушение, само без нарушение, без констатация);
- **Ниво B** — по училище: сравнява дела на актовете и шанса училището да бъде избрано за проверка от АДФИ;
- **Ниво C** — по двойка „училище–доставчик“: проверява 102 двойки в 37 училища с поименно цитирани доставчици.

![Съпоставка на индикаторите от публичните данни с докладите на АДФИ](fig_pdf/F2_4_adfi_validation_bg.png)

*Фигура: Съпоставка на индикаторите от публичните данни с докладите на АДФИ (Нива A, B и C) и водещи сигнални доставчици. Източник: ИСУН 2020 (10.09.2026 г.), регистър на МОН и класифицирани доклади на АДФИ.*
