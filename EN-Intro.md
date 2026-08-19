# DependencyPropertyGenerator Specification

[English](EN-Intro) | [日本語](JA-Intro)

This documentation provides the official specification, domain models, incremental pipeline architecture, code generation design, and performance optimization guidelines for **DependencyPropertyGenerator (`Kassyi.Generators.DependencyProperty`)**, a Roslyn Incremental Source Generator.

Use this documentation as an architectural reference when extending features, optimizing compilation performance (such as build time, memory footprint, and IDE responsiveness), or refining Roslyn pipeline caching strategies.

## Specification Index

The following documents explain the system's internal architecture:

- **[01. Foundation and Domain](EN-01-Foundation-and-Domain)**
  Defines the project's purpose, modular design, and target platforms. It also covers the ubiquitous language and structured DTO models used throughout the codebase.
- **[02. Pipeline and Architecture](EN-02-Pipeline-Architecture)**
  Explains the Incremental Generator pipeline and dataflow. It details the extraction optimization techniques and model equality strategies required for efficient caching.
- **[03. Code Synthesis and Performance Optimization](EN-03-Synthesis-and-Performance)**
  Details the zero-allocation code synthesis engine (`SourceWriter` / `ClassScope`), aggressive performance optimization guidelines (such as direct AST traversal and LINQ elimination), and profiling methodologies.
- **[04. Complexity Model of Incremental Generator](EN-04-Mathematical-Complexity)**
  Analyzes worst-case time and memory complexities. It explains pipeline cache scaling limits and the architectural mitigations required to overcome them.
- **[05. Test Specification](EN-05-Test-Specification)**
  Defines the testing strategy, quality targets, combinatorial matrix parameters, test cases, and pass criteria.
- **[06. Framework-Specific Generation Mapping Specifications](EN-06-Framework-Strategies)**
  Details the differences in property registration APIs across UI frameworks and establishes the ground truth for autonomous agent extensions and bug fixes.
- **[07. Diagnostics Reference](EN-07-Diagnostics-Reference)**
  Provides a reference guide detailing the causes and solutions for diagnostic errors (`DPG0000` - `DPG9999`) emitted by the generator.
