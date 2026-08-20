# DependencyPropertyGenerator Specifications

Welcome to the architectural specifications and domain documentation for **DependencyPropertyGenerator (`Kassyi.Generators.DependencyProperty`)**.

Please select your preferred language:

- 🇺🇸 **[English Documentation (`/en/intro.md`)](EN-intro)**
  Comprehensive guides covering technical architecture, incremental pipeline design, the `SourceWriter` code generation engine, and zero-allocation optimization strategies.
- 🇯🇵 **[日本語ドキュメント (`/ja/intro.md`)](JA-intro)**
  全体アーキテクチャ、インクリメンタル・パイプライン構造、`SourceWriter` によるコード生成仕様、およびゼロアロケーション最適化戦略を解説した日本語版ドキュメントです。

---

## Document Index / ドキュメント構成

| Chapter | English | 日本語 | Description |
|---|---|---|---|
| **Intro** | [Introduction](EN-intro) | [概要](JA-intro) | Overview and high-level structure |
| **01** | [FAQ & Design Rationale](EN-01_faq_and_rationale) | [建築設計思想と FAQ](JA-01_faq_and_rationale) | Architectural philosophy, zero-allocation strategies, and common questions |
| **02** | [Foundation & Domain](EN-02_foundation_and_domain) | [基盤とドメイン](JA-02_foundation_and_domain) | Modular structure, ubiquitous language & DTO models |
| **03** | [Pipeline & Architecture](EN-03_pipeline_architecture) | [パイプライン構造](JA-03_pipeline_architecture) | Incremental generator pipeline & caching strategy |
| **04** | [Framework Strategies](EN-04_framework_strategies) | [フレームワーク別生成マッピング仕様](JA-04_framework_strategies) | Platform API mapping & generator extension guidelines |
| **05** | [Code Synthesis & Performance](EN-05_synthesis_and_performance) | [コード生成とパフォーマンス最適化](JA-05_synthesis_and_performance) | `SourceWriter` (`ClassScope`), zero-allocation synthesis, token streaming, & profiling metrics |
| **06** | [Complexity Model](EN-06_mathematical_model) | [計算量モデル](JA-06_mathematical_model) | Worst-case complexity analysis & pipeline scaling limits |
| **07** | [Test Specification](EN-07_test_specification) | [テスト仕様書](JA-07_test_specification) | Test architecture, combinatorial matrix, language features & diagnostics |
| **08** | [Diagnostics Reference](EN-08_diagnostics_reference) | [診断機能リファレンス](JA-08_diagnostics_reference) | Analyzer rules, diagnostic codes & troubleshooting |
