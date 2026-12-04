# TraceScope

### Tracing Failures from Evidence to Decision in Upper-GI Endoscopy

[**Project Page**](https://scatteredrain.github.io/TraceScope/) · [**Interactive Results**](https://scatteredrain.github.io/TraceScope/#results) · [**Diagnostic Axes**](https://scatteredrain.github.io/TraceScope/#axes)

TraceScope is a workflow-grounded benchmark for evaluating multimodal large language models (MLLMs) in upper gastrointestinal endoscopy. It follows six clinical stages, from anatomical recognition and finding assessment to report generation, diagnostic impressions, and guideline-grounded reasoning. Two complementary diagnostic axes probe how visual presentation and supplied clinical information affect downstream decisions.

![TraceScope overview: clinical tasks, visual evidence, and diagnostic axes](public/assets/overview.webp)

## Benchmark at a glance

| Examinations | Benchmark items | Clinical tasks | Evaluated MLLMs | Diagnostic axes |
| :---: | :---: | :---: | :---: | :---: |
| 4,893 | 9,106 | 6 | 22 | 2 |

The main board evaluates each clinical stage with task-specific evidence and metrics. The diagnostic axes use separate controlled comparisons that hold the target fixed while changing the information presented to a model.

## Six clinical tasks

| Task | Clinical capability | Items |
| --- | --- | ---: |
| T1 · Anatomy | Anatomical site recognition | 1,572 |
| T2 · Findings | Abnormal finding assessment | 3,767 |
| T3 · Attributes | Finding attribute specification | 895 |
| T4 · Report | Findings report generation | 600 |
| T5 · Impression | Diagnostic impression prediction | 1,637 |
| T6 · Guidelines | Guideline-grounded clinical reasoning | 635 |

## Traceable benchmark construction

TraceScope connects source reports to supported evaluation targets through clinical-state extraction, anatomy routing, visual evidence verification, task compilation, and rule-constrained guideline reasoning, with physician expertise and review.

![TraceScope construction pipeline](public/assets/construction.webp)

## Two diagnostic axes

- **Axis 1 · Evidence presentation.** Compare selected images, retained images, and video presentations for the same diagnostic targets to examine how the form of visual evidence affects performance.
- **Axis 2 · Diagnostic cascade.** Vary the clinical information supplied for the same pathology-verified H. pylori targets to probe where errors arise along the path from visual evidence to a clinical decision.

Explore the [project page](https://scatteredrain.github.io/TraceScope/) for task examples, the interactive main board, and animated diagnostic-axis visualizations.

## Availability

This repository currently hosts the TraceScope project page and aggregate results. Research code and benchmark data have not yet been released. The manuscript PDF is not publicly available. Release updates will be announced here.
