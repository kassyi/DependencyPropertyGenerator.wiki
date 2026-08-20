# DependencyPropertyGenerator specification

[🇺🇸 English](EN-intro) | [🇯🇵 日本語](JA-intro)

This documentation provides the official specification, domain models, incremental pipeline architecture, code generation design, and performance optimization guidelines for **DependencyPropertyGenerator (`Kassyi.Generators.DependencyProperty`)**, a Roslyn Incremental Source Generator.

Use this documentation as an architectural reference when you extend features, optimize compilation performance (such as build time, memory footprint, and IDE responsiveness), or refine Roslyn pipeline caching strategies.

## Specification index

The following documents explain the system's internal architecture:

- **[01. Architectural principles and FAQ](EN-01_faq_and_rationale)**
  Explains the zero-allocation design philosophy, flat code synthesis, direct token streaming, and frequently asked questions.
- **[02. Foundation and domain](EN-02_foundation_and_domain)**
  Defines the project's purpose, modular design, and target platforms. It also covers the ubiquitous language and structured DTO models.
- **[03. Pipeline and architecture](EN-03_pipeline_architecture)**
  Details the Incremental Generator pipeline topology, internal class interactions, and data flow execution phases.
- **[04. Framework-specific generation mapping specifications](EN-04_framework_strategies)**
  Details the property registration API mappings across UI frameworks (WPF, WinUI, Uno, Avalonia, MAUI) and framework auto-detection cascade.
- **[05. Code synthesis and performance optimization](EN-05_synthesis_and_performance)**
  Details the zero-allocation code synthesis engine (`SourceWriter` / `ClassScope`), performance optimization guidelines (AST traversal, LINQ elimination), and benchmark metrics.
- **[06. Complexity model of Incremental Generator](EN-06_mathematical_model)**
  Analyzes worst-case time and memory complexities. It explains pipeline cache scaling limits and architectural mitigations.
- **[07. Test specification](EN-07_test_specification)**
  Defines the testing strategy, quality targets, combinatorial matrix parameters (576 cases), test cases, and pass criteria.
- **[08. Diagnostics reference](EN-08_diagnostics_reference)**
  Provides a reference guide detailing the causes and solutions for diagnostic errors (`DPG0000` through `DPG9999`) emitted by the generator.

---

[🇺🇸 English](EN-intro) | [🇯🇵 日本語](JA-intro)
