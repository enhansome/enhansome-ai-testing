# Awesome AI Testing with stars

> A curated list of AI-powered testing tools, frameworks, and resources for QA engineers.

AI is reshaping software testing. This list collects tools, platforms, and resources that use AI or LLMs to generate tests, heal broken locators, triage failures, write assertions in natural language, and more. Both open source and commercial offerings are included, marked with badges so you can filter by what fits your stack.

## Contents

* [Legend](#legend)
* [Test Generation](#test-generation)
* [MCP-Based Testing](#mcp-based-testing)
* [Self-Healing Test Frameworks](#self-healing-test-frameworks)
* [AI-Powered E2E Platforms](#ai-powered-e2e-platforms)
* [Mobile AI Testing](#mobile-ai-testing)
* [Visual AI Testing](#visual-ai-testing)
* [Natural Language Test Authoring](#natural-language-test-authoring)
* [LLM-as-Judge Evaluation](#llm-as-judge-evaluation)
* [Test Analytics and Triage](#test-analytics-and-triage)
* [Code Coverage with AI](#code-coverage-with-ai)
* [AI Test Data Generation](#ai-test-data-generation)
* [Mock and Service Virtualization](#mock-and-service-virtualization)
* [Performance Testing with AI](#performance-testing-with-ai)
* [AI for Accessibility Testing](#ai-for-accessibility-testing)
* [API Testing with AI](#api-testing-with-ai)
* [LLM and AI System Testing](#llm-and-ai-system-testing)
* [Browser Automation for AI Agents](#browser-automation-for-ai-agents)
* [Articles and Talks](#articles-and-talks)
* [Courses and Tutorials](#courses-and-tutorials)
* [Newsletters and Communities](#newsletters-and-communities)
* [Benchmarks and Datasets](#benchmarks-and-datasets)
* [Related Awesome Lists](#related-awesome-lists)

## Legend

* 🆓 Open source
* 💰 Commercial
* 🆓💰 Open core (free tier or open source with paid features)

## Test Generation

Tools that generate test cases from code, requirements, or user behavior using AI.

* [Qodo-Cover](https://github.com/qodo-ai/qodo-cover) ⭐ 5,692 | 🐛 37 | 🌐 Python | 📅 2026-04-05 🆓 - AI-powered tool for automated test generation and code coverage enhancement.
* [Pynguin](https://github.com/se2p/pynguin) ⭐ 1,395 | 🐛 3 | 🌐 Python | 📅 2026-11-30 🆓 - Automated unit test generation for Python via evolutionary algorithms, from Saarland University.
* [EvoSuite](https://github.com/EvoSuite/evosuite) ⭐ 921 | 🐛 165 | 🌐 Java | 📅 2025-02-14 🆓 - Generates JUnit tests using evolutionary and genetic search-based algorithms for Java.
* [EvoMaster](https://github.com/WebFuzzing/EvoMaster) ⭐ 813 | 🐛 75 | 🌐 Kotlin | 📅 2026-12-01 🆓 - First open source AI tool that automatically generates test cases via evolutionary algorithms for REST, GraphQL, and RPC APIs.
* [Symflower](https://symflower.com/) 💰 - Commercial tool that combines symbolic execution, static analysis, and LLMs to generate unit tests for Java, Go, and Kotlin. Free CLI available with limitations.
* [CodiumAI / Qodo](https://www.qodo.ai/) 💰 - AI assistant generating meaningful tests from code context.
* [Diffblue Cover](https://www.diffblue.com/) 💰 - Autonomous Java unit test writer using reinforcement learning.
* [GitHub Copilot](https://github.com/features/copilot) 💰 - AI pair programmer that generates test code in Playwright, Cypress, Selenium across editors.
* [Cursor](https://cursor.com/) 💰 - AI-first code editor with strong test generation capabilities for major frameworks.
* [Claude Code](https://claude.com/product/claude-code) 💰 - Anthropic's terminal-based agentic coding assistant, useful for test suite generation and refactoring.

## MCP-Based Testing

Tools and servers that use the Model Context Protocol to give AI agents browser control and testing capabilities.

* [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) ⭐ 60,034 | 🐛 111 | 🌐 TypeScript | 📅 2026-12-01 🆓 - Official MCP server from the Chrome DevTools team, with 26 tools for browser automation, debugging, and performance analysis.
* [Playwright MCP](https://github.com/microsoft/playwright-mcp) ⭐ 40,371 | 🐛 5 | 🌐 TypeScript | 📅 2026-11-30 🆓 - Official Playwright MCP server giving AI agents full browser control through structured accessibility snapshots.
* [Playwright CLI](https://github.com/microsoft/playwright-cli) ⭐ 15,581 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-30 🆓 - Token-efficient CLI for coding agents like Claude Code and GitHub Copilot, with installable skills.
* [Browser MCP](https://github.com/browsermcp/mcp) ⭐ 7,431 | 🐛 8 | 🌐 TypeScript | 📅 2026-11-12 🆓 - Popular MCP server that automates the user's own local browser, preserving logged-in sessions and avoiding bot detection. Note: limited maintenance activity since mid-2025 but widely used (6.5k+ stars).
* [BrowserTools MCP](https://github.com/AgentDeskAI/browser-tools-mcp) ⭐ 7,347 | 🐛 9 | 🌐 TypeScript | 📅 2026-10-28 🆓 - Browser monitoring and console log access for AI agents via Chrome extension.
* [ExecuteAutomation Playwright MCP](https://github.com/executeautomation/mcp-playwright) ⭐ 5,681 | 🐛 50 | 🌐 TypeScript | 📅 2025-12-13 🆓 - Community Playwright MCP server with API testing support and 143 device emulation profiles.
* [Podium MCP](https://github.com/hoainho/podium-mcp) ⭐ 6 | 🐛 10 | 🌐 TypeScript | 📅 2026-06-30 🆓 - MCP server purpose-built for mobile app testing on Android/iOS simulators using Maestro, with deep Redux state inspection and CI pipeline integration.
* [qmax-mcp](https://github.com/Quality-Max/qmax-mcp) ⭐ 4 | 🐛 6 | 🌐 TypeScript | 📅 2026-11-23 🆓 - MCP server and CLI that gives coding agents independent QA evidence before declaring a web change done: scans a URL for console errors, broken links, accessibility, Core Web Vitals, SEO, and security headers, then generates and runs a deterministic Playwright repro behind a human-approval gate.
* [prufa-mcp](https://github.com/prufa-dev/prufa-mcp) ⭐ 2 | 🐛 0 | 🌐 Python | 📅 2026-07-01 🆓💰 - Open-source (Apache-2.0) MCP server connected to Prufa's hosted audit backend; an AI agent runs a QA audit of a web app (analytics, broken flows, security headers, accessibility) and gets back machine-verified findings. First audit is free; further audits and features require a paid plan.
* [TestingBot MCP Server](https://github.com/testingbot/mcp-server) ⭐ 2 | 🐛 2 | 🌐 TypeScript | 📅 2026-11-24 🆓💰 - Official MCP server for TestingBot's cloud of real browsers and real iOS/Android devices; agents drive a remote browser or device step by step, run Selenium, Playwright, Appium and Maestro tests, test localhost through a tunnel, and diagnose failed tests and builds.
* [TestChimp](https://testchimp.io/) 💰 - QA platform with an MCP server and CLI (@testchimp/cli) that lets coding agents read and update test scenarios, coverage and API operation data, with plans and Playwright tests kept in your Git repo.
* [Kerno](https://kerno.io) 🆓💰 - The AI Backend Runtime QA Engineer. Runs locally inside your coding agent's loop through MCP and tests each change against your running app and its real databases, queues and services.

## Self-Healing Test Frameworks

Tools that automatically repair broken test locators and adapt to UI changes.

* [CodeceptJS](https://github.com/codeceptjs/CodeceptJS) ⭐ 4,256 | 🐛 177 | 🌐 JavaScript | 📅 2026-11-30 🆓 - End-to-end testing framework with built-in AI heal plugin that uses OpenAI, Anthropic, or local models to repair failing steps and propose locator fixes.
* [optics-framework](https://github.com/mozarkai/optics-framework) ⭐ 170 | 🐛 119 | 🌐 Python | 📅 2026-12-01 🆓 - Open-source test automation for mobile, web and Smart TV with a locator fallback ladder across XPath, text, OCR and image strategies, plus optional LLM-driven self-healing that recovers failed steps through the same keyword API.
* [Healenium](https://github.com/healenium/healenium) ⭐ 169 | 🐛 49 | 🌐 Shell | 📅 2026-11-24 🆓 - Self-healing library for Selenium, Appium, and Playwright. Replaces broken selectors at runtime.
* [mendwright](https://github.com/saadbuilt/mendwright) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2026-11-03 🆓 - Self-healing selectors for Playwright and Selenium in Python, and Playwright Test in TypeScript, that try a saved element fingerprint first, then an LLM (your provider or its own 1 GB local model through Ollama), and check every repair on the live page before saving it.
* [Testim](https://www.testim.io/) 💰 - Pioneer of self-healing tests with AI-driven smart locators.
* [Functionize](https://www.functionize.com/) 💰 - AI-powered tests that adapt without selectors.
* [TestSigma](https://testsigma.com/) 💰 - AI-driven low-code platform with self-healing across web, mobile, and API.
* [Tricentis Tosca](https://www.tricentis.com/products/automate-continuous-testing-tosca) 💰 - Enterprise platform with Vision AI for resilient automation.
* [Perfecto](https://www.perforce.com/products/perfecto) 💰 - Cloud testing platform with self-healing locators.

## AI-Powered E2E Platforms

End-to-end testing platforms with AI at the core.

* [e2e](https://github.com/tester-army/e2e) ⭐ 14,533 | 🐛 154 | 🌐 TypeScript | 📅 2026-12-01 🆓 - End-to-end testing framework for web and mobile apps that combines natural-language agent steps with locator assertions and replays verified actions without model calls.
* [TestZeus Hercules](https://github.com/test-zeus-ai/testzeus-hercules) ⭐ 1,264 | 🐛 7 | 🌐 Python | 📅 2026-11-30 🆓 - World's first open-source testing agent for UI, API, security, accessibility, and visual validations, no code required.
* [agent-qa](https://github.com/vostride/agent-qa) ⭐ 829 | 🐛 8 | 🌐 TypeScript | 📅 2026-11-24 🆓 - Self-improving QA agent for natural-language web and mobile tests with run memory, UI-change adaptation, and regression detection.
* [Kane CLI](https://github.com/LambdaTest/kane-cli) ⭐ 270 | 🐛 100 | 🌐 JavaScript | 📅 2026-11-30 🆓💰 - Testing agent and assurance layer for coding agents that turns a PRD, ticket or spec into acceptance criteria and tests, runs them on the real web or mobile app, and reports which requirements a run has proven, with step-by-step evidence.
* [Agentic Test Explorer](https://github.com/srbarrios/agentic-test-explorer) ⭐ 38 | 🐛 0 | 🌐 Python | 📅 2026-11-26 🆓 - LangGraph multi-agent framework for exploratory testing of any web app, where persona agents drive Playwright through a deterministic engine that records every action and turns each bug into a reproducible Playwright spec.
* [Endtest](https://endtest.io) 💰 - Agentic AI test automation platform for web and mobile apps, featuring autonomous test generation, natural language authoring, self-healing, and cloud execution.
* [Mabl](https://www.mabl.com/) 💰 - Low-code platform with auto-healing and ML-based test maintenance.
* [Meticulous](https://www.meticulous.ai/) 💰 - Records real user sessions and generates regression tests automatically.
* [QA.tech](https://qa.tech/) 💰 - AI testing agent that verifies every pull request with exploratory and end-to-end tests across web, mobile, and APIs, before or after merge.
* [Momentic](https://momentic.ai/) 💰 - AI-native end-to-end testing platform that writes, runs, and maintains web and mobile tests automatically using natural language.
* [Agentiqa](https://agentiqa.com/) 🆓💰 - AI Quality System for production AI agents: AI Quality Manager runs critical user flows in a real browser and checks the results in the systems the agent wrote to, with a free Community Edition (20 runs/month) for web apps.
* [Autify](https://autify.com/) 💰 - No-code end-to-end testing platform with AI-driven maintenance.
* [Reflect](https://smartbear.com/product/reflect/) 💰 - No-code regression testing with AI-assisted authoring.
* [QA Wolf](https://www.qawolf.com/) 💰 - AI-powered QA-as-a-service generating Playwright tests at scale.
* [QualityMax](https://qualitymax.io/) 💰 - Independent AI QA platform that generates, executes, and gates tests across web, mobile, API, performance, and security, with self-healing automation.
* [Bug0](https://bug0.com/) 💰 - Agentic testing platform built on the Planner, Generator, Healer pattern with MCP integration.
* [Checksum](https://checksum.ai/) 💰 - Generates Playwright and Cypress tests from real user sessions.
* [Rainforest QA](https://www.rainforestqa.com/) 💰 - No-code testing platform with AI-driven test generation.
* [BrowserStack Low Code Automation](https://www.browserstack.com/low-code-automation) 💰 - AI-powered low-code platform with self-healing agents, NL test authoring, and real device cloud execution.
* [KaneAI](https://www.testmuai.com/kane-ai/) 💰 - GenAI-native test agent for authoring, executing, and maintaining tests using natural language.
* [Virtuoso QA](https://www.virtuosoqa.com/) 💰 - NLP-based codeless E2E platform with self-healing and visual testing.
* [Katalon Studio](https://katalon.com/) 🆓💰 - Test automation platform with AI features including TrueTest and Visual Testing.
* [Testorim](https://testorim.com/) 💰 - Describe a web test in plain English and an AI agent plans the steps, runs them in a real Chromium browser, and reports what happened with video, a Playwright trace, and an accessibility scan.
* [Thunders](https://www.thunders.ai/) 💰 - AI test agents that build, run, and maintain end-to-end tests from plain-language descriptions across web, mobile, API, and desktop, with self-healing at runtime and SaaS, hybrid, or self-hosted deployment.

## Mobile AI Testing

AI-powered tools specifically for mobile app testing.

* [Maestro](https://github.com/mobile-dev-inc/maestro) ⭐ 16,573 | 🐛 461 | 🌐 Kotlin | 📅 2026-12-01 🆓💰 - YAML-based mobile UI automation that reads accessibility tree, no XPath needed.
* [Smart-AI-Bot](https://github.com/rejigtian/Smart-AI-Bot) ⭐ 9 | 🐛 0 | 🌐 Python | 📅 2026-10-21 🆓 - AI-agent platform that runs plain-language UI test cases on real Android devices with visual step-replay reports and self-learning guardrails.
* [Appium](https://appium.io/) 🆓 - Industry standard mobile automation, with AI plugins for self-healing.
* [Sofy](https://sofy.ai/) 💰 - No-code AI mobile testing platform.
* [Kobiton](https://kobiton.com/) 💰 - Mobile device cloud with AI-driven scriptless automation.
* [HeadSpin](https://www.headspin.io/) 💰 - Mobile testing platform with AI-driven performance insights.
* [testRigor](https://testrigor.com/) 💰 - Plain English test authoring across web, mobile, and API with AI-driven element identification.

## Visual AI Testing

Visual regression and UI verification powered by AI.

* [BackstopJS](https://github.com/garris/BackstopJS) ⭐ 7,205 | 🐛 578 | 🌐 JavaScript | 📅 2026-10-10 🆓 - Visual regression testing for responsive web UIs.
* [Pixelmatch](https://github.com/mapbox/pixelmatch) ⭐ 7,040 | 🐛 6 | 🌐 JavaScript | 📅 2026-11-24 🆓 - Pixel-level image comparison library.
* [Loki](https://github.com/oblador/loki) ⭐ 1,914 | 🐛 155 | 🌐 JavaScript | 📅 2026-10-29 🆓 - Visual regression testing for Storybook.
* [Reg-Suit](https://github.com/reg-viz/reg-suit) ⭐ 1,310 | 🐛 73 | 🌐 TypeScript | 📅 2026-11-30 🆓 - Visual regression testing workflow with publish/notify integrations for CI.
* [Argos](https://github.com/argos-ci/argos) ⭐ 670 | 🐛 9 | 🌐 TypeScript | 📅 2026-11-30 🆓💰 - Open source visual testing for engineering teams.
* [Applitools Eyes](https://applitools.com/) 💰 - Visual AI platform with cross-browser and cross-device verification.
* [Percy](https://percy.io/) 💰 - Visual review and regression testing, part of BrowserStack.
* [Chromatic](https://www.chromatic.com/) 💰 - Visual and interaction tests for Storybook.
* [Happo](https://happo.io/) 💰 - Cross-browser screenshot testing with Playwright, Cypress, and Storybook integrations.

## Natural Language Test Authoring

Write tests using plain English (or other natural languages).

* [Midscene.js](https://github.com/web-infra-dev/midscene) ⭐ 15,822 | 🐛 48 | 🌐 TypeScript | 📅 2026-12-01 🆓 - AI-driven UI automation with natural language commands.
* [Magnitude](https://github.com/magnitudedev/magnitude) ⭐ 9,331 | 🐛 55 | 🌐 Rust | 📅 2026-12-01 🆓 - AI-native, vision-first testing framework that lets you write E2E tests in plain language.
* [Shortest](https://github.com/antiwork/shortest) ⭐ 5,708 | 🐛 2 | 🌐 TypeScript | 📅 2026-11-29 🆓 - QA via natural language AI tests, built on Playwright.
* [Passmark](https://github.com/bug0inc/passmark) ⭐ 1,341 | 🐛 39 | 🌐 TypeScript | 📅 2026-09-25 🆓 - Open-source AI regression testing framework on Playwright with intelligent caching, auto-healing, and multi-model verification.
* [Auto Playwright](https://github.com/lucgagan/auto-playwright) ⭐ 845 | 🐛 23 | 🌐 TypeScript | 📅 2025-07-08 🆓 - Run Playwright tests with AI through plain text prompts.
* [Tusk](https://www.usetusk.ai/) 💰 - AI agent that auto-generates and runs tests for pull requests.

## LLM-as-Judge Evaluation

Use LLMs to evaluate test outputs, assertions, and quality.

* [Langfuse](https://github.com/langfuse/langfuse) ⭐ 38,038 | 🐛 1,269 | 🌐 TypeScript | 📅 2026-12-01 🆓💰 - Open source LLM observability, tracing, and evaluation platform.
* [Promptfoo](https://github.com/promptfoo/promptfoo) ⭐ 27,886 | 🐛 1,129 | 🌐 TypeScript | 📅 2026-12-01 🆓💰 - Test framework with LLM-as-judge for prompts, models, and RAG pipelines.
* [Opik](https://github.com/comet-ml/opik) ⭐ 23,532 | 🐛 236 | 🌐 Java | 📅 2026-12-01 🆓💰 - Open-source LLM evaluation and observability platform with automated tracing, LLM-as-judge metrics, and pytest integration for CI pipelines.
* [OpenAI Evals](https://github.com/openai/evals) ⭐ 19,822 | 🐛 357 | 🌐 Python | 📅 2026-04-14 🆓 - Framework for evaluating LLMs and an open-source registry of benchmarks from OpenAI. No longer actively maintained for new evals, but still widely used as a reference.
* [DeepEval](https://github.com/confident-ai/deepeval) ⭐ 19,785 | 🐛 954 | 🌐 Python | 📅 2026-12-01 🆓💰 - Pytest-like LLM evaluation framework with built-in judge metrics.
* [Ragas](https://github.com/vibrantlabsai/ragas) ⭐ 16,488 | 🐛 621 | 🌐 Python | 📅 2026-11-14 🆓 - Evaluation framework for RAG pipelines using LLM judges.
* [lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) ⭐ 14,563 | 🐛 1,438 | 🌐 Python | 📅 2026-11-04 🆓 - EleutherAI's framework for few-shot evaluation of language models, backing the Hugging Face Open LLM Leaderboard.
* [Arize Phoenix](https://github.com/Arize-ai/phoenix) ⭐ 12,504 | 🐛 1,312 | 🌐 Python | 📅 2026-12-01 🆓 - Open-source LLM observability and evaluation.
* [Evidently](https://github.com/evidentlyai/evidently) ⭐ 8,093 | 🐛 381 | 🌐 Jupyter Notebook | 📅 2026-09-29 🆓💰 - Open-source Python library for evaluating, testing, and monitoring ML and LLM systems with 100+ built-in metrics for data quality, drift detection, and LLM output quality.
* [Helicone](https://github.com/Helicone/helicone) ⭐ 6,296 | 🐛 200 | 🌐 TypeScript | 📅 2026-11-26 🆓💰 - Open source LLM observability and prompt evaluation platform.
* [LangWatch](https://github.com/langwatch/langwatch) ⭐ 5,061 | 🐛 515 | 🌐 TypeScript | 📅 2026-12-01 🆓💰 - Open-source LLM evaluation and AI agent testing platform combining end-to-end scenario simulation, observability, and prompt management in a single unified loop.
* [TruLens](https://github.com/truera/trulens) ⭐ 3,708 | 🐛 178 | 🌐 Python | 📅 2026-11-30 🆓 - Evaluation framework for LLM apps with feedback functions and tracing.
* [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) ⭐ 3,384 | 🐛 548 | 🌐 Python | 📅 2026-12-01 🆓 - LLM evaluation framework from the UK AI Safety Institute.
* [Weights & Biases Weave](https://github.com/wandb/weave) ⭐ 1,153 | 🐛 174 | 🌐 Python | 📅 2026-11-30 🆓💰 - Weights & Biases toolkit for tracing, debugging, and evaluating generative AI applications with built-in LLM-as-judge metrics and dataset management.
* [Coder Eval](https://github.com/UiPath/coder_eval) ⭐ 162 | 🐛 31 | 🌐 Python | 📅 2026-12-01 🆓 - Framework for testing AI coding agents (Claude Code, Codex, Gemini) and their skills by running them in a sandbox against declarative YAML tasks. Grades the resulting files and commands with weighted criteria, LLM- and agent-judged rubrics, and skill-activation precision/recall gates, then fails CI on regressions.
* [EvalShift](https://github.com/evalshift/evalshift-cli) ⭐ 17 | 🐛 0 | 🌐 Python | 📅 2026-11-25 🆓💰 - Regression testing for LLM model changes that replays the same test cases on two models and scores the outputs with LLM-as-judge, semantic and tool-call evaluators.
* [LangSmith](https://www.langchain.com/langsmith) 💰 - LangChain's platform for testing and monitoring LLM apps.
* [Braintrust](https://www.braintrust.dev/) 💰 - LLM eval platform with experiments, datasets, and observability.
* [Patronus AI](https://www.patronus.ai/) 💰 - Automated evaluation and security testing for LLMs.
* [Respan](https://www.respan.ai/ai-gateway) 🆓💰 - LLM observability, evaluation, and prompt management platform with a multi-provider gateway.

## Test Analytics and Triage

AI for failure analysis, flaky test detection, and reporting.

* [ReportPortal](https://github.com/reportportal/reportportal) ⭐ 2,041 | 🐛 443 | 🌐 Makefile | 📅 2026-11-26 🆓💰 - Open source results management with ML-based failure clustering.
* [agenttrace](https://github.com/luoyuctl/agenttrace) ⭐ 159 | 🐛 5 | 🌐 Rust | 📅 2026-11-30 🆓 - Local-first TUI and CLI for evaluating AI coding agent sessions with cost, token, latency, and failure regression gates.
* [flaky-test-detector](https://github.com/sametcelikbicak/flaky-test-detector) ⭐ 4 | 🐛 0 | 📅 2026-09-11 🆓 - AI agent skill that detects, analyzes, and eliminates flaky tests across any test runner. Compatible with opencode, Claude Code, Cursor, Windsurf, and GitHub Copilot.
* [Allure TestOps](https://qameta.io/) 💰 - Test management with AI-driven analytics and flaky detection.
* [Sealights](https://www.tricentis.com/products/quality-intelligence-sealights) 💰 - Quality intelligence platform using ML for test gap analysis.
* [Trunk Flaky Tests](https://trunk.io/flaky-tests) 💰 - ML-based flaky test detection and quarantine.
* [Datadog CI Visibility](https://www.datadoghq.com/product/ci-cd-monitoring/) 💰 - Test analytics with flaky test detection across CI pipelines.
* [CloudBees Smart Tests](https://www.cloudbees.com/capabilities/cloudbees-smart-tests) 💰 - Formerly Launchable. ML-driven predictive test selection and flaky test detection.
* [BuildPulse](https://buildpulse.io/) 💰 - Flaky test detection and analytics platform.

## Code Coverage with AI

Tools that use AI to fill coverage gaps and prioritize testing efforts.

* [Stryker Mutator](https://github.com/stryker-mutator/stryker-js) ⭐ 3,458 | 🐛 166 | 🌐 TypeScript | 📅 2026-11-30 🆓 - Mutation testing framework that pairs well with AI test generators.
* [Mutahunter](https://github.com/codeintegrity-ai/mutahunter) ⭐ 305 | 🐛 2 | 🌐 Python | 📅 2026-10-20 🆓 - LLM-based mutation testing for stronger test suites.
* [coverage-guard](https://github.com/sametcelikbicak/coverage-guard) ⭐ 4 | 🐛 0 | 📅 2026-09-11 🆓 - AI agent skill that enforces 100% test coverage for any JavaScript/TypeScript project. Works with Vitest, Jest, react-scripts, and more. Compatible with opencode, Claude Code, Cursor, Windsurf, and GitHub Copilot.

## AI Test Data Generation

Tools that use AI to generate realistic test data, fixtures, and edge cases.

* [Faker.js](https://github.com/faker-js/faker) ⭐ 15,568 | 🐛 100 | 🌐 TypeScript | 📅 2026-12-01 🆓 - Standard fake data library, often paired with AI for context-aware data.
* [Datafaker](https://github.com/datafaker-net/datafaker) ⭐ 1,820 | 🐛 19 | 🌐 Java | 📅 2026-11-30 🆓 - Java/Kotlin port of Faker for realistic fake data generation in JVM-based test suites.
* [Mockaroo](https://www.mockaroo.com/) 🆓💰 - Realistic test data generation with AI-suggested schemas.
* [Synthesized](https://www.synthesized.io/) 💰 - AI-driven synthetic data platform for testing.
* [Tonic.ai](https://www.tonic.ai/) 💰 - Generate realistic safe test data from production using AI.

## Mock and Service Virtualization

Tools for mocking external services, LLM APIs, and dependencies in AI testing pipelines.

* [MSW (Mock Service Worker)](https://github.com/mswjs/msw) ⭐ 18,372 | 🐛 16 | 🌐 TypeScript | 📅 2026-11-26 🆓 - API mocking library for browser and Node.js, ideal for frontend AI testing.
* [Mockoon](https://github.com/mockoon/mockoon) ⭐ 8,508 | 🐛 32 | 🌐 TypeScript | 📅 2026-12-01 🆓 - GUI-based open source API mocking tool, easy to set up.
* [WireMock](https://github.com/wiremock/wiremock) ⭐ 7,445 | 🐛 516 | 🌐 Java | 📅 2026-12-01 🆓💰 - Industry standard HTTP mocking with 7.1k stars and a native MCP server in the cloud version for AI coding assistants.
* [Hoverfly](https://github.com/SpectoLabs/hoverfly) ⭐ 2,533 | 🐛 35 | 🌐 Go | 📅 2026-11-30 🆓 - Lightweight service virtualization with proxy-based recording and replay.
* [Mountebank](https://github.com/mountebank-testing/mountebank) ⭐ 2,113 | 🐛 89 | 🌐 JavaScript | 📅 2026-11-30 🆓 - Mature open source service virtualization for HTTP, HTTPS, TCP, and SMTP protocols. Supports stubbing, mock verification, and record-playback.
* [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) ⭐ 1,258 | 🐛 3 | 🌐 TypeScript | 📅 2026-10-01 🆓 - Proxy-based record and replay aimed at coding agents: captures the model API traffic together with the shell exit codes, per-turn file changes and MCP calls, then serves the recorded responses back with the network off so a whole agent session reruns deterministically.
* [Pact](https://docs.pact.io/) 🆓 - Contract testing framework for microservices and API consumers.
* [Twinbay](https://twinbay.ai) 🆓💰 - Stateful copies of third-party APIs (Shopify, Slack, Zendesk and ten more) for testing AI agents. A model compiles outcomes you write in plain language into checks, and Twinbay grades the agent's captured API calls against them.

## Performance Testing with AI

AI-enhanced performance, load, and chaos testing.

* [k6](https://github.com/grafana/k6) ⭐ 32,449 | 🐛 773 | 🌐 Go | 📅 2026-12-01 🆓💰 - Open-source load testing tool, increasingly paired with AI for scenario generation.
* [WebPageTest](https://www.webpagetest.org/) 🆓💰 - Performance testing with AI-suggested optimizations.
* [LoadView](https://www.loadview-testing.com/) 💰 - Cloud-based load testing with AI-powered insights.
* [Akamas](https://akamas.io/) 💰 - AI-driven performance optimization and tuning.

## AI for Accessibility Testing

AI-powered accessibility scanners and remediation tools.

* [Pa11y](https://github.com/pa11y/pa11y) ⭐ 4,608 | 🐛 65 | 🌐 JavaScript | 📅 2026-11-16 🆓 - Open-source automated accessibility testing tool.
* [Axe DevTools](https://www.deque.com/axe/devtools/) 💰 - AI-powered accessibility scanner from Deque.
* [Evinced](https://www.evinced.com/) 💰 - AI-driven accessibility testing platform.
* [UserWay](https://userway.org/) 🆓💰 - AI-powered WCAG compliance scanner.

## API Testing with AI

AI features for API testing, schema generation, and contract validation.

* [Keploy](https://github.com/keploy/keploy) ⭐ 20,048 | 🐛 803 | 🌐 Go | 📅 2026-12-01 🆓 - Generates API tests and mocks from real traffic, with AI assertion generation.
* [Stepci](https://github.com/stepci/stepci) ⭐ 1,876 | 🐛 73 | 🌐 TypeScript | 📅 2024-08-03 🆓💰 - API testing framework with AI-suggested assertions.
* [Postman](https://www.postman.com/) 🆓💰 - AI-assisted API test generation and contract validation with Postbot assistant.

## LLM and AI System Testing

Tools to test LLM applications themselves (security, robustness, hallucination).

* [Garak](https://github.com/NVIDIA/garak) ⭐ 10,267 | 🐛 650 | 🌐 Python | 📅 2026-11-30 🆓 - LLM vulnerability scanner from NVIDIA.
* [Guardrails AI](https://github.com/guardrails-ai/guardrails) ⭐ 7,657 | 🐛 61 | 🌐 Python | 📅 2026-12-01 🆓💰 - Python framework for validating and structuring LLM outputs using composable validators covering toxicity, PII leakage, and hallucination detection.
* [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) ⭐ 7,617 | 🐛 303 | 🌐 Python | 📅 2026-11-27 🆓 - Open-source toolkit from NVIDIA for adding programmable guardrails to LLM-based conversational systems, preventing jailbreaks, topic drift, and unsafe outputs.
* [Giskard](https://github.com/Giskard-AI/giskard-oss) ⭐ 5,976 | 🐛 103 | 🌐 Python | 📅 2026-11-30 🆓💰 - Testing framework for LLMs and ML models.
* [PyRIT](https://github.com/microsoft/PyRIT) ⭐ 5,223 | 🐛 266 | 🌐 Python | 📅 2026-12-01 🆓 - Microsoft's Python Risk Identification Tool for generative AI.
* [DeepTeam](https://github.com/confident-ai/deepteam) ⭐ 3,132 | 🐛 78 | 🌐 Python | 📅 2026-11-25 🆓 - LLM red teaming for prompt injection, jailbreaks, and data leaks.
* [AgentProbe](https://github.com/chhayankjain/agentprobe-toolkit) ⭐ 8 | 🐛 42 | 🌐 Python | 📅 2026-11-30 🆓 - Python fault-injection testing for tool-using LLM agents that wraps tools with deterministic failures (timeouts, rate limits, API errors) or substituted responses, records call evidence, and fails tests when required scenarios are unexercised or user-defined assertions fail.
* [drift-ci](https://github.com/Drift-CI/drift-ci) ⭐ 3 | 🐛 12 | 🌐 TypeScript | 📅 2026-11-30 🆓💰 - CI gate for LLM apps that scores test cases on every pull request against baselines committed to git and blocks the merge when behaviour regresses.
* [InferDoctor](https://github.com/anguoyang/inferdoctor) ⭐ 3 | 🐛 1 | 🌐 Python | 📅 2026-11-26 🆓 - Evidence-driven diagnosis and CI regression gating for LLM applications (RAG, agents, inference): identifies the first broken layer from collected evidence, with PASS / BLOCKED / INCONCLUSIVE gate verdicts.
* [llm-security-scanner](https://github.com/tugkanboz/llm-security-scanner) ⭐ 2 | 🐛 0 | 🌐 Python | 📅 2026-05-02 🆓 - Red-team toolkit with OWASP LLM Top 10 alignment and Turkish payload library.
* [Lakera Guard](https://www.lakera.ai/) 💰 - Real-time prompt injection and jailbreak detection.
* [Prompt Security](https://prompt.security/) 💰 - Runtime prompt injection and data leak protection platform.
* [Confident AI](https://www.confident-ai.com/) 💰 - LLM testing platform built around DeepEval.
* [TestMu AI Agent Testing](https://www.testmuai.com/agent-testing/) 💰 - Testing platform for chat, voice, phone, video, and image AI agents that uses simulated users, hallucination checks, and quality scoring.

## Browser Automation for AI Agents

Browser automation libraries designed for or commonly used by AI agents.

* [Browser Use](https://github.com/browser-use/browser-use) ⭐ 122,451 | 🐛 598 | 🌐 Python | 📅 2026-11-30 🆓 - Make websites accessible to AI agents.
* [Lightpanda](https://github.com/lightpanda-io/browser) ⭐ 42,797 | 🐛 99 | 🌐 Zig | 📅 2026-12-01 🆓 - Headless browser written in Zig, optimized for AI agents and scraping workloads.
* [Stagehand](https://github.com/browserbase/stagehand) ⭐ 26,201 | 🐛 482 | 🌐 TypeScript | 📅 2026-12-01 🆓 - AI browser automation with predictable yet flexible APIs.
* [Skyvern](https://github.com/Skyvern-AI/skyvern) ⭐ 23,577 | 🐛 321 | 🌐 Python | 📅 2026-12-01 🆓💰 - Automate browser-based workflows using LLMs and computer vision.
* [Steel Browser](https://github.com/steel-dev/steel-browser) ⭐ 8,040 | 🐛 87 | 🌐 TypeScript | 📅 2026-11-30 🆓 - Open-source browser API for AI agents.
* [Patchright](https://github.com/Kaliiiiiiiiii-Vinyzu/patchright) ⭐ 5,315 | 🐛 12 | 🌐 TypeScript | 📅 2026-11-13 🆓 - Patched Playwright for stealth automation.
* [Notte](https://github.com/nottelabs/notte) ⭐ 2,082 | 🐛 14 | 🌐 Python | 📅 2026-12-01 🆓 - Web agent framework for building fast, cost-efficient AI agents that automate web interactions using natural language instructions, with browser session management, structured data extraction, and anti-detection support.
* [AgentQL](https://github.com/tinyfish-io/agentql) ⭐ 1,516 | 🐛 16 | 🌐 Python | 📅 2026-11-23 🆓💰 - Natural language query language for AI agents to interact with and extract structured data from web pages, with self-healing selectors that integrate with Playwright.
* [stealthy-auto-browse](https://github.com/psyb0t/docker-stealthy-auto-browse) ⭐ 99 | 🐛 0 | 🌐 Python | 📅 2026-11-27 🆓 - Stealth browser automation for AI agents: Camoufox (Firefox) in Docker with no CDP exposure and real OS-level input, driven over an HTTP API and MCP; passes Cloudflare, CreepJS and other bot detectors.
* [Browserbase](https://www.browserbase.com/) 💰 - Cloud browser infrastructure with natural language automation.

## Articles and Talks

Essential reading on AI in software testing.

* [Best AI Test Generation Tools for Playwright in 2026](https://testdino.com/blog/ai-test-generation-tools/) - Practical guide to choosing AI test generators.
* [Playwright Test Agents: AI Testing Explained](https://bug0.com/blog/playwright-test-agents) - Deep dive into the Planner, Generator, Healer pattern.
* [Modern Test Automation with LLM and Playwright MCP](https://kailash-pathak.medium.com/modern-test-automation-with-ai-llm-and-playwright-mcp-model-context-protocol-0c311292c7fb) - Setting up MCP for test automation.
* [20 Open-Source Projects Redefining AI + Playwright Testing](https://bug0.com/blog/20-underdog-open-source-projects-pushing-limits-ai-playwright) - Roundup of emerging AI Playwright projects.
* [Best 12 Generative AI Testing Tools 2026](https://hashnode.com/blog/best-generative-ai-testing-tools-2026) - Ranked review of top GenAI testing platforms.
* [Give your AI eyes: Introducing Chrome DevTools MCP](https://addyosmani.com/blog/devtools-mcp/) - Deep dive on Chrome DevTools MCP by Addy Osmani.

## Courses and Tutorials

Learning resources for AI-powered testing.

* [Generative AI in Software Testing](https://www.udemy.com/course/generative-ai-in-software-testing/) - Comprehensive course on Copilot, Claude Code, MCP, and AI agents for QA.
* [Test Automation University](https://testautomationu.applitools.com/) - Free courses including AI testing modules from Applitools.
* [Chrome DevTools MCP Tutorial](https://www.datacamp.com/tutorial/chrome-devtools-mcp) - DataCamp's hands-on guide to Chrome DevTools MCP with AI assistants.

## Newsletters and Communities

* [Software Testing Weekly](https://softwaretestingweekly.com/) - Weekly testing newsletter with strong AI coverage.
* [Test Guild](https://testguild.com/) - Podcast and community for automation testing.
* [Ministry of Testing](https://www.ministryoftesting.com/) - Global testing community with AI-focused tracks.

## Benchmarks and Datasets

* [SWE-bench](https://github.com/SWE-bench/SWE-bench) ⭐ 6,275 | 🐛 80 | 🌐 Python | 📅 2026-09-18 - Benchmark for evaluating LLMs on real software engineering tasks, including test fixes.
* [AgentBench](https://github.com/THUDM/AgentBench) ⭐ 3,837 | 🐛 81 | 🌐 Python | 📅 2026-02-08 🆓 - ICLR 2024 benchmark for evaluating LLMs as autonomous agents across eight environments including OS, database, web browsing, and game tasks.
* [HumanEval](https://github.com/openai/human-eval) ⭐ 3,434 | 🐛 48 | 🌐 Python | 📅 2026-10-16 - Evaluating large language models trained on code.
* [OSWorld](https://github.com/xlang-ai/OSWorld) ⭐ 3,281 | 🐛 180 | 🌐 Python | 📅 2026-11-29 🆓 - NeurIPS 2024 benchmark for evaluating multimodal AI agents on open-ended tasks in real computer environments, supporting VMware, Docker, and AWS virtualization.
* [HELM](https://github.com/stanford-crfm/helm) ⭐ 2,980 | 🐛 133 | 🌐 Python | 📅 2026-09-01 🆓 - Stanford CRFM's open-source Python framework for holistic, reproducible, and transparent evaluation of LLMs and multimodal models across dozens of scenarios covering accuracy, robustness, efficiency, bias, and safety.
* [WebArena](https://github.com/web-arena-x/webarena) ⭐ 1,651 | 🐛 107 | 🌐 Python | 📅 2025-11-26 - Self-hostable web environment for building and evaluating autonomous agents on realistic, multi-site tasks.
* [tau-bench](https://github.com/sierra-research/tau-bench) ⭐ 1,518 | 🐛 57 | 🌐 Python | 📅 2026-03-18 - Benchmark for evaluating tool-using language agents through dynamic conversations with simulated users and domain-specific APIs.
* [ClawBench](https://github.com/TIGER-AI-Lab/ClawBench) ⭐ 1,388 | 🐛 136 | 🌐 Python | 📅 2026-11-05 🆓 - Open benchmark for evaluating AI web agents on 283 real-world tasks across live websites, with Docker-isolated runs and request interception before irreversible actions.
* [LiveCodeBench](https://github.com/LiveCodeBench/LiveCodeBench) ⭐ 979 | 🐛 59 | 🌐 Python | 📅 2025-07-16 🆓 - Contamination-free holistic benchmark for evaluating LLM coding abilities that continuously collects problems from LeetCode, AtCoder, and CodeForces, covering code generation, execution, and test output prediction.
* [StructEval](https://github.com/TIGER-AI-Lab/StructEval) ⭐ 24 | 🐛 6 | 🌐 Python | 📅 2026-10-22 🆓 - Benchmark for structured-output generation and cross-format conversion across text and renderable formats, with syntax, structural, and visual-fidelity checks.

## Related Awesome Lists

* [awesome-test-automation](https://github.com/atinfo/awesome-test-automation) ⭐ 7,236 | 🐛 191 | 📅 2025-11-28 - General test automation across languages.
* [awesome-llm-security](https://github.com/corca-ai/awesome-llm-security) ⭐ 1,725 | 🐛 325 | 📅 2025-08-20 - LLM security tools and resources.
* [awesome-mutation-testing](https://github.com/theofidry/awesome-mutation-testing) ⭐ 484 | 🐛 5 | 📅 2026-11-30 - Mutation testing resources.
* [awesome-testing-tools](https://github.com/ZoranPandovski/awesome-testing-tools) ⭐ 388 | 🐛 105 | 🌐 CSS | 📅 2026-10-21 - General testing tools.
* [awesome-ai-pentest](https://github.com/insidetrust/awesome-ai-pentest) ⭐ 65 | 🐛 5 | 📅 2026-11-27 - AI-assisted penetration testing.
* [awesome-ai-agent-testing](https://github.com/chaosync-org/awesome-ai-agent-testing) ⭐ 54 | 🐛 24 | 📅 2025-05-28 - Testing AI agents themselves.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](contributing.md) before opening a pull request.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2026-12-01._
