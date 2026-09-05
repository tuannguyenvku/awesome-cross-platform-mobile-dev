# Awesome Cross-Platform Mobile Development

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome)

> Building mobile apps that run on iOS and Android from a single codebase, across the Progressive Web App, Capacitor, React Native, and Flutter stacks, plus the on-device AI layer increasingly built into modern mobile apps.

Each stack already has its own excellent, focused awesome-list (linked below, in full, under each section). This list exists one level up: for the moment you're choosing between PWA, Capacitor, React Native, and Flutter for a specific product, and for the growing overlap between mobile development and on-device/cloud AI, which none of the individual lists cover well yet.

## Contents

- [Choosing a Stack](#choosing-a-stack)
- [Progressive Web Apps (PWA)](#progressive-web-apps-pwa)
- [Capacitor](#capacitor)
- [React Native](#react-native)
- [Flutter](#flutter)
- [Testing](#testing)
- [On-Device & Mobile AI](#on-device--mobile-ai)
- [Real-World Case Studies](#real-world-case-studies)
- [Learning Resources](#learning-resources)
- [Community](#community)

## Choosing a Stack

- [web.dev: Progressive Web Apps](https://web.dev/explore/progressive-web-apps) - Google's case for when a PWA is enough, versus needing an app-store presence.
- [Capacitor vs. Cordova: What is the Difference Between Them?](https://ionic.io/resources/articles/capacitor-vs-cordova-modern-hybrid-app-development) - Ionic's own comparison of hybrid approaches, useful background before picking Capacitor.
- [Flutter: Why Flutter?](https://docs.flutter.dev/resources/faq) - Official FAQ covering Flutter's tradeoffs versus native and other cross-platform options.
- [React Native: Out-of-Tree Platforms](https://reactnative.dev/docs/out-of-tree-platforms) - Official docs showing how far React Native's "learn once, write anywhere" model extends (desktop, TV, web).

## Progressive Web Apps (PWA)

Official:

- [web.dev: Progressive Web Apps](https://web.dev/explore/progressive-web-apps) - Google's official hub for PWA guides, patterns, and case studies.
- [MDN: Progressive web apps (PWAs)](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps) - Mozilla's PWA documentation and API references.
- [web.dev: Learn PWA](https://web.dev/learn/pwa) - Structured course covering installability, offline support, and app-like patterns.

Deep dive:

- [myshov/awesome-mobile-web-development](https://github.com/myshov/awesome-mobile-web-development#readme) - Curated list of resources for building a great mobile web experience.

Tools:

- [Workbox](https://developer.chrome.com/docs/workbox) - Google's library for production-ready service worker code (caching, offline, background sync).
- [Lighthouse](https://developer.chrome.com/docs/lighthouse) - Automated auditing tool for PWA, performance, and accessibility checks.
- [PWA Builder](https://www.pwabuilder.com/) - Microsoft's tool for packaging a PWA for app stores.

## Capacitor

Official:

- [Capacitor Documentation](https://capacitorjs.com/docs) - Official docs for the cross-platform native runtime.
- [Capacitor Plugins](https://capacitorjs.com/docs/plugins) - Official plugin directory for native device APIs.

Deep dive:

- [riderx/awesome-capacitor](https://github.com/riderx/awesome-capacitor#readme) - Curated list of Capacitor plugins, tools, and learning resources.

Ecosystem:

- [Capgo](https://capgo.app/) - Live update service for Capacitor apps.
- [Ionic Framework](https://ionicframework.com/) - UI component library commonly paired with Capacitor.

## React Native

Official:

- [React Native Documentation](https://reactnative.dev/docs/getting-started) - Official docs and guides.
- [Expo Documentation](https://docs.expo.dev/) - Official docs for the most common React Native toolchain.

Deep dive:

- [jondot/awesome-react-native](https://github.com/jondot/awesome-react-native#readme) - Curated list of React Native components, libraries, tutorials, and tools.

Tools:

- [React Native Directory](https://reactnative.directory/) - Searchable, health-scored directory of React Native libraries.
- [Flipper](https://fbflipper.com/) - Meta's debugging platform for React Native and native apps.

## Flutter

Official:

- [Flutter Documentation](https://docs.flutter.dev/) - Official docs and guides.
- [Dart Documentation](https://dart.dev/guides) - Official docs for the Dart language.

Deep dive:

- [Solido/awesome-flutter](https://github.com/Solido/awesome-flutter#readme) - Curated list of Flutter libraries, tools, tutorials, and articles.

Tools:

- [pub.dev](https://pub.dev/) - Official package repository for Dart and Flutter.
- [DevTools](https://docs.flutter.dev/tools/devtools) - Official suite of performance and debugging tools for Flutter and Dart apps.

## Testing

- [Agent QA](https://github.com/vostride/agent-qa) - Runs natural-language Android and iOS application tests with execution memory, UI recovery, and CLI/MCP access, under the source-available FSL-1.1-ALv2 license.

## On-Device & Mobile AI

On-device inference:

- [LiteRT (formerly TensorFlow Lite)](https://ai.google.dev/edge/litert) - Google's runtime for on-device ML inference across Android, iOS, and embedded.
- [ML Kit](https://developers.google.com/ml-kit) - Google's mobile SDK for common on-device ML tasks (text recognition, face detection, barcode scanning, and more).
- [Core ML](https://developer.apple.com/documentation/coreml) - Apple's framework for running trained ML models on-device.
- [MediaPipe](https://ai.google.dev/edge/mediapipe/solutions/guide) - Google's framework for on-device perception pipelines (pose, hand, face, gesture).
- [ONNX Runtime Mobile](https://onnxruntime.ai/docs/tutorials/mobile/) - Cross-platform inference runtime for ONNX models, with Android and iOS builds.

On-device LLMs:

- [MLC-LLM](https://github.com/mlc-ai/mlc-llm) - Universal deployment engine for LLMs, with native iOS and Android app support.
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - C/C++ LLM inference library that most mobile llama-family apps are built on.
- [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery) - Google's app and samples for running small LLMs entirely on-device.
- [Apple Foundation Models framework](https://developer.apple.com/documentation/foundationmodels) - Apple's framework for calling the on-device foundation model from an app.

Cloud AI SDKs commonly wired into mobile apps:

- [Firebase AI Logic](https://firebase.google.com/docs/ai-logic) - Google's SDK for calling Gemini models directly from mobile and web client apps.
- [Vercel AI SDK](https://sdk.vercel.ai/docs) - Framework-agnostic SDK for streaming AI responses and tool calls, usable from React Native.

AI coding agents used for mobile development:

- [Claude Code](https://docs.claude.com/en/docs/claude-code) - Anthropic's agentic coding CLI, usable inside Flutter, React Native, and Capacitor projects.
- [FlutterFlow](https://flutterflow.io/) - AI-assisted visual builder that generates real, exportable Flutter code.

## Real-World Case Studies

- [Alibaba Group on Flutter](https://flutter.dev/showcase/alibaba-group) - Official Flutter showcase covering Xianyu, Alibaba's second-hand marketplace app, and its move to Flutter.
- [How Discord Achieves Native iOS Performance with React Native](https://discord.com/blog/how-discord-achieves-native-ios-performance-with-react-native) - Discord engineering's own account of running React Native at scale.
- [Burger King's Mobile Design System and Brand Consistency](https://ionic.io/resources/articles/burger-king-design-system) - Ionic's case study on Burger King bringing its existing design system to mobile with Capacitor.
- [web.dev Case Studies](https://web.dev/case-studies) - Google's ongoing collection of real production PWA case studies across many companies.

## Learning Resources

- [Learn Cross-Platform Mobile Development](https://learncrossplatform.dev/) - A project-based book covering PWA, Capacitor, React Native, and Flutter through three real, non-toy apps (a form engine with offline sync, a booking app with transactional concurrency, and a receipt OCR parser). Disclosure: built by the maintainer of this list.
- [Solido/awesome-flutter](https://github.com/Solido/awesome-flutter#readme) - See also the deep-dive links above; each stack's own list has a dedicated learning-resources section.

## Community

- [Flutter Community](https://flutter.dev/community) - Official hub linking Flutter's Discord, forums, and regional communities.
- [React Native Community Overview](https://reactnative.dev/community/overview) - Official hub linking React Native's Discord (Reactiflux), GitHub, and forums.
- [Capacitor Discussions](https://github.com/ionic-team/capacitor/discussions) - Official Q&A and discussion board on the Capacitor repo.
- [Ionic Forum](https://forum.ionicframework.com/) - Long-running community forum covering Capacitor and Ionic Framework.

## Footnotes

This list was assembled with AI assistance (Claude) and cross-checked against the official docs, GitHub metadata, and the other awesome-lists it links to; every URL in it was verified to resolve before being added. See [contributing.md](contributing.md) for the full disclosure and the contribution bar this list holds new entries to.
