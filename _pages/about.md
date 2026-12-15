---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am a Postdoctoral Research Scientist in [Westervelt Aerosol Group](https://aerosol.ldeo.columbia.edu) at the Lamont-Doherty Earth Observatory, Columbia University. My research focuses on building machine/deep learning models to estimate air pollutants using satellite-derived features and weather reanalysis parameters, validated with ground-level sensors across sub-Saharan Africa. I further leverage these datasets to investigate health impacts of air pollution to support effective local policymaking.

I earned my Ph.D. in Mechanical Engineering from Carnegie Mellon University, where I worked with [Prof. Albert Presto](https://www.meche.engineering.cmu.edu/directory/bios/presto-albert.html) on developing low-cost techniques to measure atmospheric particulate matter and identifying emission sources from low-cost sensor networks. I also built a deep learning forecast model for PM<sub>2.5</sub> over Pittsburgh using features from NASA's GEOS-CF model and a spatially deployed low-cost sensor network.

I hold an M.Phil. and an M.Sc. from the Hong Kong University of Science and Technology and a B.Tech. in Civil Engineering from the Indian Institute of Technology Delhi.


<span class='anchor' id='research'></span>
# Research Interests

My research interest lies in the application of image processing and machine learning for building geospatial models to derive air pollutant concentrations using satellite remote sensing and reanalysis datasets. I am further interested in leveraging these datasets to assess health impacts and associated socioeconomic disparities in air pollution exposure.

<!-- <img src="images/ResearchInterests.png" alt="Research Interests" style="width:100%; height:auto; margin-top:15px; border-radius:6px;"> -->

<span class='anchor' id='news'></span>
# News 

<style>
  .scrollable {
    max-height: 260px;
    overflow-y: scroll;
  }
</style>

<div class="scrollable">
  <ul>
    <li><strong>2026.12</strong>: The <a href="https://doi.org/10.22541/essoar.15013990/v1">preprint</a> for our recent study on long-term PM<sub>2.5</sub>-attributable mortality and socioeconomic exposure disparities in Ghana is now available! </li>
    <li><strong>2026.11</strong>: Our collaborative work on evaluating low-cost optical PM sensors under dust-influenced conditions in West Africa is <a href="https://doi.org/10.1038/s44407-026-00117-x">published</a> in <strong>npj Clean Air</strong>! </li>
    <li><strong>2026.11</strong>: My work on generating multi-decadal spatiotemporal particulate matter using machine learning is <a href="https://doi.org/10.5194/amt-19-7231-2026">published</a> in <strong>Atmospheric Measurement Techniques</strong>! </li>
    <li><strong>2026.10</strong>: <a href="https://doi.org/10.1021/acs.estlett.6c00610">Co-authored paper</a> on the effects of NYC Congestion pricing on local air quality published in <strong>ES&T Letters</strong>! </li>
    <li><strong>2026.10</strong>: Led a workshop for the Climate Change Workshop at the <strong>2026 PATS MECOR Meeting</strong> in Brackenhurst, Kenya. </li>
    <li><strong>2026.08</strong>: Served as a proposal reviewer for the <strong>NASA Early Career Investigator Program in Earth Science (ECIP-ES) ESDS</strong> panel. </li>
    <li><strong>2026.07</strong>: Gave an invited talk in the <strong>NUIUC-KYUSHU-NTU Trilateral Workshop</strong> at UIUC. </li>
    <li><strong>2026.05</strong>: Attended the 2025-26 Scientist-in-Residence (SiR) student project showcase organized by the <strong>New York Academy of Sciences</strong> as a scientist mentor.</li>
    <li><strong>2026.05</strong>: Gave a talk at the AeroCenter-CPC seminar at <strong>NASA Goddard Space Flight Center</strong>, Greenbelt, MD.</li>
    <li><strong>2026.04</strong>: Presented as a Jane Warren Awardee at the 2026 <strong>HEI</strong> Annual Conference in Chicago. </li>
    <li><strong>2026.04</strong>: Gave an invited talk at the 2026 <strong>Climate & Health Research Webinar Series</strong> organized by the Climate and Health Evaluation for Adaptive Resilience (CLEAR) cohort.</li>
    <li><strong>2026.03</strong>: Invited to serve on the AGU Atmospheric Science Section Early Career Committee.</li>
    <li><strong>2026.02</strong>: Selected for <strong>Jane Warren Award</strong> to present in the 2026 <strong>Health Effects Institute</strong> Annual Conference.</li>
    <li><strong>2026.01</strong>: Visited Ghana to conduct in-person workshops on geospatial datasets and satellite-remote sensing at Ghana EPA and Kintampo Health Research Center.</li>
    <li><strong>2025.12</strong>: Presented research in the NASA Health and Air Quality (HAQ) session at <strong>AGU 2025</strong> in New Orleans, Louisiana.</li>
    <li><strong>2025.09</strong>: Selected to serve as a Scientist-in-Residence (SiR) mentor through the New York Academy of Sciences for 2025-26.</li>
    <li><strong>2025.06</strong>: Presented at the <a href="https://www.spartan-network.org/2025">CAMS-Net and SPARTAN meeting</a> hosted at Washington University in St. Louis.</li>
    <li><strong>2025.05</strong>: Attended the <a href="https://cimes.princeton.edu/princeton-university-geophysical-fluid-dynamics-laboratory-global-km-scale-hackathon-0">WCRP Global km-Scale Hackathon</a> at GFDL, Princeton University.</li>
    <li><strong>2025.01</strong>: Team El Ninos won <strong>1st place</strong> at the LEAP Hackathon "Harnessing Machine Learning to Improve Subseasonal-to-Seasonal Climate Predictions" at Columbia University.</li>
    <li><strong>2024.11</strong>: Joined as a postdoctoral research scientist at Columbia University.</li>
    <li><strong>2024.05</strong>: Joined as a postdoc at CMU.</li>
    <li><strong>2024.04</strong>: Defended his Ph.D. Thesis at CMU.</li>
    <li><strong>2022.08</strong>: Awarded the prestigious <a href="https://engineering.cmu.edu/news-events/news/2023/04/12-dowd-fellows.html">Dowd Fellowship</a> by the School of Engineering at Carnegie Mellon University.</li>
    <li><strong>2022.03</strong>: Milton Shaw Ph.D. Research Award, Department of Mechanical Engineering, CMU.</li>
  </ul>
</div>


<span class='anchor' id='education'></span>
# Education

- **Ph.D.**, Mechanical Engineering, Carnegie Mellon University, Pittsburgh (2024)
- **M.Phil.**, Environmental Science, Policy and Management, Hong Kong University of Science and Technology (2020)
- **M.Sc.**, Environmental Engineering and Management, Hong Kong University of Science and Technology (2017)
- **B.Tech.**, Civil Engineering, Indian Institute of Technology Delhi, New Delhi, India (2015)


<span class='anchor' id='publications'></span>
# Publications

<p style="margin-top:5px; margin-bottom:15px; font-size: 14px; color: #555;"><em>* represents corresponding author</em></p>

## 2026

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Submitted to GeoHealth</div><img src='images/2026_Zenodo_GRASP_mortality.png' alt="PM2.5-attributable mortality and socioeconomic exposure disparities in Ghana" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*Long-Term Spatiotemporal Trends in PM2.5-Attributable Mortality and Socioeconomic Exposure Disparities in Ghana*

**Abhishek Anand\***, Joe Adabouk Amooli, Selina Amoah, Daniel M. Westervelt

[**Preprint available**](https://doi.org/10.22541/essoar.15013990/v1)

Combining high-resolution air pollution estimates with demographic, health, and socioeconomic data, this study estimates approximately 239,000 PM2.5-attributable deaths in Ghana during 2005–2025. It reveals increasing adult mortality despite relatively stable pollution levels, alongside higher exposure and attributable mortality rates among lower-wealth groups.

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Dataset · Zenodo · 2026</div><img src='images/2026_Zenodo_GRASP_mortality.png' alt="Gridded PM2.5 mortality Ghana" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*[Dataset] Gridded PM<sub>2.5</sub>-Attributable Mortality in Ghana, 2005–2025*

**Abhishek Anand\***, Joe Amooli, Daniel Westervelt

[**Dataset v1 (Zenodo)**](https://zenodo.org/records/24330119) \| [**GRASP Project**](https://grasp.ldeo.columbia.edu)

This dataset provides annual gridded estimates of deaths attributable to ambient PM<sub>2.5</sub> concentrations across Ghana at 1 km x 1 km resolution. The dataset contains estimates for five causes of death in adults aged 25 and older and acute lower respiratory infections in children under five for males and females.

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">AMT · 2026</div><img src='images/2026_GRASP_Figure_1.png' alt="GRASP Ghana PM2.5" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*Two decades of kilometer-scale daily PM<sub>2.5</sub> from satellite observations and machine learning reveal geographically diverging exposure in Ghana*

**Abhishek Anand**\*, Joe A. Amooli, ..., Daniel Westervelt

[**Paper**](https://doi.org/10.5194/amt-19-7231-2026) \| [**Dataset (Zenodo)**](https://zenodo.org/records/19636051) \| [**Project Website–Columbia University**](https://grasp.ldeo.columbia.edu/documents)

Using satellite observations, surface monitoring data, and machine learning, we develop a 1 km × 1 km daily PM<sub>2.5</sub> dataset for Ghana spanning 2005–2025. We characterize long-term spatial and temporal trends in air pollution exposure and identify substantial geographic disparities in PM<sub>2.5</sub> burden across the country.

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Under review in Science</div><img src='images/2026_Biomass contribution to OA.png' alt="Biomass contribution to OA" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*Observational constraints uncover the extensive contributions of biomass burning to organic particulate matter*

Mitchell J. Rogers, Taekyu Joo, ..., **Abhishek Anand**, ..., Drew R. Gentner\*

[**Preprint available**](https://chemrxiv.org/doi/abs/10.26434/chemrxiv.15004123/v1)

Combining observational datasets with atmospheric analysis, the study quantifies the substantial contribution of biomass burning emissions to organic particulate matter and demonstrates the importance of biomass combustion as a dominant source of particulate pollution across affected regions.

</div>
</div>


<div class='paper-box'><div class='paper-box-image'><div><div class="badge">npj Clean Air · 2026</div><img src='images/2026_Nephelometer_performance_in_WestAfrica.png' alt="Nephelometer in West Africa" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*Nephelometer-based air sensor networks systematically underestimate PM<sub>2.5</sub> in dust-influenced West Africa*

Daniel M. Westervelt\*, **Abhishek Anand**, ..., Nana Ama Browne Klutse

[**Paper**](https://doi.org/10.1038/s44407-026-00117-x)

We characterize PM<sub>2.5</sub> pollution across four metropolitan areas in Ghana using a multi-year air quality monitoring network and evaluate the performance of optical particle sensors. Our findings highlight geographic and seasonal differences in pollution and show that nephelometer-based sensors can substantially underestimate particulate matter under dusty conditions.

</div>
</div>



<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ES&T Letters · 2026</div><img src='images/2025_CongestionPricinginNYC.png' alt="NYC Congestion Pricing" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*Attributing PM<sub>2.5</sub> and NO<sub>2</sub> Changes One Year After New York City’s Congestion Pricing Policy*

Polina M. Goldberg, **Abhishek Anand**, Daniel Goldberg, Daniel Westervelt\*

[**Paper**](https://doi.org/10.1021/acs.estlett.6c00610)

Using a difference-in-differences analysis, we assess the short-term impact of NYC's Central Business District Tolling Program (CBDTP) on PM<sub>2.5</sub> and NO<sub>2</sub> across all five boroughs using NYCCAS monitors and satellite observations.

</div>
</div>



<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Dataset · Zenodo · 2026</div><img src='images/Gridded_PM25_Ghana_2025.png' alt="Gridded PM2.5 Ghana" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*[Dataset] Gridded Daily PM<sub>2.5</sub> at 1 km x 1 km Resolution from 2005-2025: Ghana*

**Abhishek Anand\***, Joe Amooli, Daniel Westervelt

[**Dataset v2 (Zenodo)**](https://zenodo.org/records/19636051) \| [**GRASP Project**](https://grasp.ldeo.columbia.edu)

This dataset provides daily estimates of surface PM<sub>2.5</sub> concentrations across Ghana at 1 km x 1 km resolution, integrating satellite observations, ground-level monitors, and machine learning over 20 years (2005-2025).

</div>
</div>

## 2025

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ES&T Air · 2025</div><img src='images/2025_GriddedPM_WestAfrica.png' alt="PM2.5 West Africa" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*Twenty Years of High Spatiotemporal Resolution Estimates of Daily PM<sub>2.5</sub> in West Africa Using Satellite Data, Surface Monitors, and Machine Learning*

Daniel Westervelt\*, Joe Adabouk Amooli, **Abhishek Anand**

[**Paper**](https://pubs.acs.org/doi/10.1021/acsestair.4c00366)

We develop machine/deep learning models using satellite-derived and weather reanalysis parameters to estimate daily PM<sub>2.5</sub> for Ghana at 1 km resolution over 2005-2024, validated against an extensive surface monitoring network.

</div>
</div>

## 2024

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Environment International · 2024</div><img src='images/Anand_Combining_google_EnvironmentalInternational_2024.jpg' alt="Google Traffic Deep Learning" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*Combining Google Traffic Map with Deep Learning Model to Predict Street-Level Traffic-Related Air Pollutants in a Complex Urban Environment*

Peng Wei, Song Hao\*, Yuan Shi\*, **Abhishek Anand**, Ya Wang, Mengyuan Chu, Zhi Ning\*

[**Paper**](https://www.sciencedirect.com/science/article/pii/S0160412024005786)

We built a deep learning model to predict fine-scale NO<sub>X</sub> from traffic at street-level, combining data from mobile air quality sensors on buses with crowd-sourced Google real-time traffic status.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ES&T · 2024</div><img src='images/Anand_BCfromBAM_Africa.jpeg' alt="Black Carbon Africa" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*Low-Cost Hourly Ambient Black Carbon Measurements at Multiple Cities in Africa*

**Abhishek Anand**, N'Datchoh Evelyne Toure, Julien Bahino, ..., Albert A. Presto\*

[**Paper**](https://pubs.acs.org/doi/full/10.1021/acs.est.4c02297)

We applied the image processing method from Anand et al. (2023) to used filter tapes from Beta Attenuation Monitors (BAMs) to measure atmospheric black carbon in African cities.

</div>
</div>

## 2023

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ES: Atmospheres · 2023</div><img src='images/Anand_BCfromBAM.jpg' alt="Black Carbon BAM" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*Estimation of Hourly Black Carbon Aerosol Concentrations from Glass Fiber Filter Tapes Using Image Reflectance-Based Method*

**Abhishek Anand**, Suryaprakash Kompalli, Eniola Ajiboyec, Albert A. Presto\*

[**Paper**](https://pubs.rsc.org/en/content/articlelanding/2023/ea/d2ea00166g) \| [**Processing Code**](data/image_bc.zip) \| [**Streamlit App**](data/image_bc_streamlit.zip) \| [**Instructions**](data/Run%20instructions%20for%20CV-based%20BC.pdf) \| [**Video**](https://youtu.be/DcCZJkAa9ew)

We deployed computer vision to build an image processing method to estimate atmospheric black carbon from particulate deposits on BAM filter tapes.

</div>
</div>

## 2021

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Environmental Pollution · 2021</div><img src='images/Peng_Determination_2021.jpg' alt="Traffic Emission" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*Determination of Local Traffic Emission and Non-Local Background Source Contribution to On-Road Air Pollution Using Fixed-Route Mobile Air Sensor Network*

Peng Wei, Peter Brimblecombe, Fenhuan Yang, **Abhishek Anand**, Yang Xing, Li Sun, Yuxi Sun, Mengyuan Chu, Zhi Ning\*

[**Paper**](https://www.sciencedirect.com/science/article/abs/pii/S0269749121016377)

We applied wavelet analysis and lowest percentile methods to quantify contributions of traffic-related emissions to on-road gaseous and particulate levels.

</div>
</div>

## 2020

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Sci. Total Environment · 2020</div><img src='images/Anand_Protocol_2020.jpg' alt="Drone Ship Fuel" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*Protocol Development for Real-Time Ship Fuel Sulfur Content Determination Using Drone-Based Plume Sniffing Microsensor System*

**Abhishek Anand**, Peng Wei, Nirmal Kumar Gali, ..., Zhi Ning\*

[**Paper**](https://www.sciencedirect.com/science/article/abs/pii/S0048969720344144)

We developed an innovative solution for remotely measuring sulfur content in ship fuels from stack emissions using low-cost sensors on a drone, aimed at effective SO2 emissions policy enforcement.

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Atmospheric Environment · 2020</div><img src='images/Peng_Development_2020.jpg' alt="NO2 Sensor Correction" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

*Development and Evaluation of a Robust Temperature Sensitive Algorithm for Long-Term NO<sub>2</sub> Gas Sensor Network Data Correction*

Peng Wei, Li Sun, **Abhishek Anand**, Qing Zhang, Zong Huixin, Zhiqiang Deng, Ying Wang, Zhi Ning\*

[**Paper**](https://www.sciencedirect.com/science/article/abs/pii/S1352231020302466)

We propose a novel Temperature Look-Up (TLU) model for NO<sub>2</sub> gas sensor outputs in long-term applications, showing improved performance over existing ML and MLR correction methods.

</div>
</div>

<span class='anchor' id='honors'></span>
# Honors and Awards

- **Winner**, Hackathon on Applying Machine Learning for Subseasonal-to-Seasonal Climate Predictions, LEAP, Columbia University (2025)
- **Travel Grant**, American Association for Aerosol Research (AAAR) Conference (2023)
- **Philip and Marsha Dowd Fellowship**, Carnegie Mellon University (~$100,000 in tuition and stipend) (2022–2023)
- **Milton Shaw Ph.D. Research Award**, Department of Mechanical Engineering, CMU (2022)
<!-- - **Postgraduate Studentship** for M.Phil. study, HKUST (2018–2020) -->
- **HKUST Awardee**, 8th Global Young Scientists Summit, National Research Foundation, Prime Minister's Office, Singapore (2020)
- **University Grants Committee Research Travel Grant**, HKUST (2019)
- **Division of Environment and Sustainability Research Travel Grant**, HKUST (2019)
- **Hong Kong Government Innovation and Technology Fund Internship Award** (2018)
- **M.Sc. Excellent Student Scholarship**, School of Engineering, HKUST (2017)
- **Champion Award**, BESTo Camp, HKUST Entrepreneurship Center (2017)
- **Entrance Scholarship**, School of Engineering, HKUST (2016)
- **Ministry of Human Resources Development Scholarship**, IIT Delhi (tuition for 4 years of undergraduate studies) (2011–2015)

<span class='anchor' id='talks'></span>
# Invited Talks

- **NASA Goddard Space Flight Center (GSFC)**, Greenbelt, MD (May 2026)
- **Health Effects Institute (HEI) Annual Conference**, Chicago, IL (April 2026)
- **[Climate and Health Evaluation for Adaptive Resilience (CLEAR)](https://www.darbyjack.org/projects/3567-climate-and-health-evaluation-for-adoptive-resilience-clear)**, New York City, USA (April 2026)
- **Kintampo Health Research Center**, Kintampo, Ghana (January 2026)
- **Environmental Protection Authority**, Accra, Ghana (January 2026)
- **GRAPHS Manuscript Series**, Columbia University, NY (December 2025)
- **Solutions for Pollution Seminar, Geochemistry Division**, Columbia University, NY (October 2025)
- **Department of Civil Engineering**, University of Illinois Urbana-Champaign, IL (October 2025)
- **SPARTAN & CAMS-Net Joint Meeting**, Washington University in St. Louis, MO (June 2025)
- **Lamont 75th Mini-Symposium: The Data Driven Discovery**, Columbia University, NY (May 2025)
- **Air Sensors International Conference**, Riverside, CA (May 2024)

<span class='anchor' id='teaching'></span>
# Teaching & Mentorship

- **Guest Lecture — Computing and Research Methods for Climate Data Science**, Columbia University (February 2026)
   - Introduced major climate datasets, tools to work with them, data structures, and research applications.

- **Guest Lecture — Air Pollution & Measuring the Environment**, Columbia University (November 2025)
   - Delivered lecture on remote sensing principles and practical applications of NASA and ESA satellite-derived air pollution datasets.

- **Future Faculty Career Program**, Carnegie Mellon University (2020–2024)
   - Designed to help early career researchers develop their teaching skills for a faculty career.

- **Teaching Assistant**, Carnegie Mellon University & HKUST
   - Renewable Energy Engineering – CMU (Spring 2023)
   - Fluid Mechanics – CMU (Spring 2022)
   - GIS for Environmental Professionals – HKUST (Fall 2019)
   - Carbon Emission Trading – HKUST (Spring 2019)

- **Peer Tutor for Undergraduate Students**, CMU (2022–2023)
   - Physics I & II, Calculus, Differential Equations.

- **Student Mentoring**
  - *Undergraduate Research Mentor*
    - Columbia University: 2 Students (2025 - Present)
    - CMU: 5 Students (2022 - 2024)
  - *Graduate Research Mentor*
    - Columbia University: 1 Student (2025)
    - CMU: 2 Students (2023 - Present)
<!--
#- Polina Goldberg, Data Science, Columbia University Summer 2025–Present
#- Elsevar Zeynalov, Data Science, Columbia University Summer 2025
#- Ria Sharma, Mechanical Engineering, CMU Summer 2023
#- Jordan Petzold, Mechanical Engineering, CMU Summer 2023
#- Jocelyn Kiefel, Mechanical Engineering, CMU Summer 2023
#- Shaborn Leggette, Mechanical Engineering, CMU Summer 2023
#- Max Labovitz, Mechanical Engineering, CMU Summer 2022
-->

<!--
#- Sizhou Su, Master's student, Columbia University Summer 2025–Present
#- Aziz Bhetasiwala, Master's student, Mechanical Engineering, CMU Fall 2023–Summer 2024
#- Ria Sharma, Master's student, Mechanical Engineering, CMU Fall 2023
-->

<span class='anchor' id='service'></span>
# Academic Service

- **Member**, AGU Atmospheric Science Section Early Career Committee (2026-2027)

- **Session Chair**, AAAR: Advancing Aerosol Science Through Data Analysis (October 2025)

- **Panel Discussion**, Spartan and CAMS-Net Meeting: Low-Cost Monitoring of Atmospheric Particulate Matter (June 2025)

- **Coordinator**, Ocean and Climate Physics Department Seminar, Columbia University (2025–2026)

- **Core Representative**, Postdoc/ARS Hardship Support Fund, Columbia University (2025–Present)

- **President**, AAAR Student Chapter, Carnegie Mellon University (2023–2024)

- **Coordinator**, Center for Atmospheric Particle Studies Seminar, Carnegie Mellon University (2022–2023)

- **Core Committee Member**, CAPS Laboratory, Carnegie Mellon University (2021–2022)

- **Journal Peer-Reviewer** (2023–Present)
   - Geoscientific Model Development
   - Environmental Science & Technology Air
   - Environment International
   - Scientific Reports
   - Environmental Science and Pollution Research

<span class='anchor' id='events'></span>



# Events

<p style="margin-top: 10px;">
  <strong>May 2026</strong> — Gave an invited seminar at <strong>NASA Goddard Space Flight Center (GSFC)</strong>, Greenbelt, Maryland, on the development of high-resolution satellite-derived PM<sub>2.5</sub> datasets and their applications for air quality and health research in Africa.<br>
  <img src="images/Event_Images/2026_May_NASA GSFC visit.JPG"
       alt="NASA GSFC talk"
       style="width:50%; height:auto; margin:12px auto 0 auto; display:block; border-radius:6px;">

  <span style="display:block; text-align:center; margin-top:8px;">
    <em>Standing with the Nancy Grace Roman Space Telescope at NASA Goddard Space Flight Center.</em>
  </span>
</p>
<hr style="margin:40px 0; border:none; border-top:1px solid #ddd;">

<p style="margin-top: 10px;">
  <strong>May 2026</strong> — Participated as a Scientist in the <strong>New York Academy of Sciences (NYAS) Scientists in Residence (SiR) Program 2025–2026</strong>, mentoring high school students in scientific research and presenting at the program's annual showcase event.<br>
  <img src="images/Event_Images/2026_May_SiRShowcase.JPG" alt="NYAS SiR showcase" style="width:85%; height:auto; margin-top:12px; border-radius:6px;">
</p>
<hr style="margin:40px 0; border:none; border-top:1px solid #ddd;">

<p style="margin-top:10px;">
  <strong>January 2026</strong> — Ghana workshop at EPA and KHRC. Conducted training sessions on satellite-based air quality applications and environmental health research in Ghana.
</p>
<div style="display:flex; gap:12px; width:85%; margin-top:12px;">
  <img src="images/Event_Images/2026_January_Ghana_EPA.jpeg"
       style="width:50%; border-radius:6px; object-fit:cover;">

  <img src="images/Event_Images/2026_January_Ghana_KHRC.jpg"
       style="width:50%; border-radius:6px; object-fit:cover;">
</div>
<hr style="margin:40px 0; border:none; border-top:1px solid #ddd;">

<p style="margin-top: 10px;">
  <strong>December 2025</strong> — Presented in the NASA Health and Air Quality (HAQ) session at <strong>AGU 2025</strong>, New Orleans, Louisiana.<br>
  <img src="images/Event_Images/AGU25_HAQ_Poster_All.jpg" alt="AGU 2025" style="width:85%; height:auto; margin-top:12px; border-radius:6px;">
</p>
<hr style="margin:40px 0; border:none; border-top:1px solid #ddd;">

<p style="margin-top: 30px;">
  <strong>June 2025</strong> — Presented at the <a href="https://www.spartan-network.org/2025">CAMS-Net and SPARTAN meeting</a> at Washington University in St. Louis.<br>
  <img src="images/Event_Images/2025_Spartan_CAMSNet_WUSTL.jpg" alt="SPARTAN CAMS-Net WUSTL" style="width:85%; height:auto; margin-top:12px; border-radius:6px;">
</p>
<hr style="margin:40px 0; border:none; border-top:1px solid #ddd;">

<p style="margin-top: 30px;">
  <strong>May 2025</strong> — Attended the <a href="https://cimes.princeton.edu/princeton-university-geophysical-fluid-dynamics-laboratory-global-km-scale-hackathon-0">WCRP Global km-Scale Hackathon</a> at GFDL, Princeton University.<br>
  <img src="images/Event_Images/GFDL_WCRP_Hackathon_May2025.jpg" alt="WCRP Hackathon GFDL" style="width:85%; height:auto; margin-top:12px; border-radius:6px;">
</p>
<hr style="margin:40px 0; border:none; border-top:1px solid #ddd;">

<p style="margin-top: 30px;">
  <strong>January 2025</strong> — Team El Ninos won <strong>1st place</strong> at the LEAP Hackathon "Harnessing Machine Learning to Improve Subseasonal-to-Seasonal Climate Predictions" at Columbia University.<br>
  <img src="images/Event_Images/LEAP_Hackathon.png" alt="LEAP Hackathon" style="width:85%; height:auto; margin-top:12px; border-radius:6px;">
</p>
<hr style="margin:40px 0; border:none; border-top:1px solid #ddd;">

<p style="margin-top: 30px;">
  <strong>August 2022</strong> — Awarded the prestigious <a href="https://engineering.cmu.edu/news-events/news/2023/04/12-dowd-fellows.html">Dowd Fellowship</a> by the School of Engineering at Carnegie Mellon University.<br>
  <img src="images/Event_Images/dowd_fellowship_2022.png" alt="Dowd Fellowship" style="width:85%; height:auto; margin-top:12px; border-radius:6px;">
</p>

