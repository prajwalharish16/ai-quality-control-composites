![AI quality control for carbon-fibre composites. Literature review, Industry 4.0, 2026.](docs/figures/hero.svg)

# AI Quality Control for Composites: how machine vision and sensor analytics can inspect carbon-fibre parts

![Type](https://img.shields.io/badge/type-Literature%20review-0E7490) ![Topic](https://img.shields.io/badge/topic-CFRP%20inspection%20%C2%B7%20Quality%204.0-5F6B76) ![Year](https://img.shields.io/badge/year-2026-B02A6B)

Carbon-fibre parts are light and strong, and hard to inspect. This review looks at which AI methods can find their defects, how such inspection fits into an Industry 4.0 factory, and what still blocks it. Project paper, Applied Project I (M.Sc. Industry 4.0 & Management, FOM, 2026).

## Problem
Carbon-fibre reinforced polymer (CFRP) is used in cars, aircraft and wind energy to save weight. Layup, curing and handling easily create defects such as voids, delamination, fiber misalignment and resin-rich areas. These defects are small and varied. Manual inspection is slow and subjective, and ultrasound, X-ray or thermography need experts and costly equipment and usually run offline, not in real time.

## Approach
```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0E7490','primaryTextColor':'#FFFFFF','primaryBorderColor':'#0E7490','lineColor':'#7D8590','fontFamily':'Helvetica Neue, Arial, sans-serif'}}}%%
flowchart LR
    A(["4 research<br/>questions"]) --> B(["Literature search<br/>4 databases"])
    B --> C(["Screening<br/>peer-reviewed,<br/>empirical results"])
    C --> D(["Themes<br/>methods, sensors,<br/>defects, outcomes"])
    D --> E(["Case evidence<br/>automotive CFRP"])
    E --> F(["Gaps and<br/>outlook"])
    style A fill:#0E7490,color:#FFFFFF,stroke:#0E7490
    style B fill:#0E7490,color:#FFFFFF,stroke:#0E7490
    style C fill:#5F6B76,color:#FFFFFF,stroke:#5F6B76
    style D fill:#5F6B76,color:#FFFFFF,stroke:#5F6B76
    style E fill:#B02A6B,color:#FFFFFF,stroke:#B02A6B
    style F fill:#B02A6B,color:#FFFFFF,stroke:#B02A6B
```
Systematic literature review: Google Scholar, ScienceDirect, MDPI and IEEE Xplore, publications from 2018 to 2025, peer-reviewed studies with empirical results only.

## Key findings
![Illustrative AI inspection pipeline: capture images and sensor data, analyse them with neural networks and machine learning, mark defects such as voids, delamination, fiber misalignment, resin-rich areas and surface irregularities, then sort each part as defect-free, recoverable or non-recoverable and feed the result back to MES and ERP.](docs/figures/inspection-pipeline.svg)

- **Two AI routes, two kinds of defect.** Machine vision with convolutional neural networks and transfer learning is the main route for surface defects. Machine learning on process sensor data (temperature, pressure, vibration, acoustic emission) targets subsurface flaws and process drift during layup and curing.
- **The reported benefits are practical.** The reviewed studies report less manual inspection, fewer human errors, less scrap and rework and shorter inspection times. In an automotive case (HP Composites, Silenzi et al. 2023), a transfer-learning model sorted parts into defect-free, recoverable and non-recoverable.
- **Integration decides the value.** Inspection pays off when results flow into MES and ERP, close the loop to machine parameters, and run on the edge near the line with cloud training behind it.

![Open challenges (few labelled defect images, defect variety, integration, scaling, no standards, explainability) and the research directions that answer them (few-shot learning, synthetic data, hybrid NDE plus AI, explainable AI, edge deployment).](docs/figures/gaps-to-directions.svg)

## What this is / is not
- **Is:** a structured literature review of AI-based quality control for CFRP and composite manufacturing, with an Industry 4.0 view on integration, benefits and open research gaps.
- **Is not:** a built or trained inspection system. I did not collect images, train a model or measure any cost saving. Benefits above are what the reviewed studies report, not my own results. The inspection view is an illustration, not real data.
- No demo yet: I did not find a small public CFRP defect dataset with a clear licence for this repo. A possible later practice project would be labelled as one.
- The full paper is not published here. This repo holds a summary and redrawn figures only.

## Tools and methods
- Systematic literature review: Google Scholar, ScienceDirect, MDPI, IEEE Xplore
- Inclusion: AI-driven quality control in composite or CFRP manufacturing, with quantitative or experimental results; peer-reviewed only
- Thematic extraction: AI and ML techniques, sensor technologies, defect types, Industry 4.0 integration, operational and economic outcomes
- Diagrams: Mermaid and hand-written SVG

## My role
Sole author: research questions, literature search and selection, analysis and the written paper. The figures in this repo are redrawn for this summary, not copied from the paper or its sources.

## Repo map
```
.
├── README.md
├── LICENSE
├── .gitignore
└── docs/
    └── figures/
        ├── hero.svg
        ├── inspection-pipeline.svg
        └── gaps-to-directions.svg
```

## Sources
Key papers cited in the project paper:
1. Silenzi, A., et al. (2023). Quality control of carbon look components via surface defect classification with deep neural networks. *Sensors*, 23(17), 7607. https://doi.org/10.3390/s23177607
2. Fu, Y., & Yao, X. (2022). A review on manufacturing defects and their detection of fiber reinforced resin matrix composites. *Composites Part C: Open Access*, 8, 100276. https://doi.org/10.1016/j.jcomc.2022.100276
3. Daghigh, V., Daghigh, H., Lacy, T. E., Jr., & Naraghi, M. (2024). Review of machine learning applications for defect detection in composite materials. *Machine Learning with Applications*, 18, 100600. https://doi.org/10.1016/j.mlwa.2024.100600
4. Seckin, M., et al. (2025). Artificial intelligence for non-destructive imaging in composite materials. *Engineering*, 6(3), 46. https://doi.org/10.3390/eng6030046
5. Fan, W., et al. (2026). Composite material surface microscopic defect detection and classification combining diffusion models and zero-shot learning. *Scientific Reports*, 16, 388. https://doi.org/10.1038/s41598-025-29871-w

Project paper: *AI-Driven Quality Control for Carbon Fiber & Composite Manufacturing: An Industry 4.0 Approach to Cost Reduction and Operational Excellence*. Applied Project I, FOM Hochschule, Essen, 2026.

## Licence
Code: MIT. Documents and figures: CC BY 4.0. See [LICENSE](LICENSE).
