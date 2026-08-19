# DependencyPropertyGenerator Specifications

Welcome to the architectural specifications and domain documentation for **DependencyPropertyGenerator (`Kassyi.Generators.DependencyProperty`)**.

Please select your preferred language:

- 🇺🇸 **[English Documentation (`/en/intro.md`)](EN-Intro)**
  Comprehensive guides covering technical architecture, incremental pipeline design, the `SourceWriter` code generation engine, and zero-allocation optimization strategies.
- 🇯🇵 **[日本語ドキュメント (`/ja/intro.md`)](JA-Intro)**
  全体アーキテクチャ、インクリメンタル・パイプライン構造、`SourceWriter` によるコード生成仕様、およびゼロアロケーション最適化戦略を解説した日本語版ドキュメントです。

---

## Document Index / ドキュメント構成

| Chapter | English | 日本語 | Description |
|---|---|---|---|
| **Intro** | [Introduction](EN-Intro) | [概要](JA-Intro) | Overview and high-level structure |
| **01** | [Foundation & Domain](EN-01-Foundation-and-Domain) | [基盤とドメイン](JA-01-Foundation-and-Domain) | Modular structure, ubiquitous language & DTO models |
| **02** | [Pipeline & Architecture](EN-02-Pipeline-Architecture) | [パイプライン構造](JA-02-Pipeline-Architecture) | Incremental generator pipeline & caching strategy |
| **03** | [Code Synthesis & Performance](EN-03-Synthesis-and-Performance) | [コード生成とパフォーマンス最適化](JA-03-Synthesis-and-Performance) | `SourceWriter` (`ClassScope`), zero-allocation synthesis & profiling |
| **04** | [Complexity Model](EN-04-Mathematical-Complexity) | [計算量モデル](JA-04-Mathematical-Complexity) | Worst-case complexity analysis & pipeline scaling limits |
| **05** | [Test Specification](EN-05-Test-Specification) | [テスト仕様書](JA-05-Test-Specification) | Test architecture, combinatorial matrix, language features & diagnostics |
| **06** | [Framework Strategies](EN-06-Framework-Strategies) | [フレームワーク別生成マッピング仕様](JA-06-Framework-Strategies) | Platform API mapping & generator extension guidelines |
| **07** | [Diagnostics Reference](EN-07-Diagnostics-Reference) | [診断機能リファレンス](JA-07-Diagnostics-Reference) | Analyzer rules, diagnostic codes & troubleshooting |
