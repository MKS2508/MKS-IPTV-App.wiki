# 🏠 MKS-IPTV-App Developer Wiki

Welcome to the **MKS-IPTV-App Developer Wiki** – your comprehensive technical resource for understanding, developing, and contributing to this native Apple ecosystem IPTV client.

<div align="center">
  <img alt="Version" src="https://img.shields.io/badge/version-v1.0--alpha-blueviolet?style=for-the-badge">
  <img alt="Swift" src="https://img.shields.io/badge/Swift-6.0-F05138?style=for-the-badge&logo=swift">
  <img alt="Architecture" src="https://img.shields.io/badge/Architecture-MVVM%20%2B%20Actor-4BC51D?style=for-the-badge">
</div>

---

## 🎯 What's Different Here?

This Wiki contains **deep technical documentation** that goes beyond the basic README and user-facing GitHub Pages. Here you'll find:

- **Internal API documentation** for developers
- **Architecture deep-dives** and implementation details  
- **Advanced troubleshooting** for complex issues
- **Contributing guidelines** with technical specifics
- **Platform-specific implementation** details

---

## 📚 Quick Navigation

### 🏗️ **Architecture & Design**
| Page | Description |
|------|-------------|
| [**Architecture Overview**](Architecture-Overview) | MVVM patterns, Actor concurrency, and system design |
| [**API Documentation**](API-Documentation) | Complete reference for all public APIs |
| [**StreamManager API**](StreamManager-API) | Deep dive into streaming architecture |
| [**Download System**](Download-System) | HTTP server implementation and download management |

### 🛠️ **Development**
| Page | Description |
|------|-------------|
| [**Development Setup**](Development-Setup) | Complete environment configuration for contributors |
| [**Platform Integration**](Platform-Integration) | iOS, macOS, and tvOS specific implementations |
| [**TouchBar Development**](TouchBar-Development) | macOS TouchBar integration guide |
| [**Contributing Guidelines**](Contributing) | Technical contribution workflow and standards |

### 🔧 **Advanced Topics**
| Page | Description |
|------|-------------|
| [**Troubleshooting**](Troubleshooting) | Advanced debugging and problem resolution |
| [**FAQ**](FAQ) | Technical questions and implementation details |
| [**Release Notes**](Release-Notes) | Detailed technical changelogs |

---

## 🚀 Project Overview

**MKS-IPTV-App** is a native multiplatform IPTV client that showcases modern Swift development:

### Technical Highlights
- **Swift 6.0** with structured concurrency and Actor-based architecture
- **SwiftUI** with platform-adaptive UI patterns
- **iOS 26 Beta** Liquid Glass design implementation
- **Cross-platform** codebase supporting iOS, macOS, and tvOS
- **Advanced networking** with HTTP proxy and stream management
- **Local HTTP server** for download management and offline playback

### Key Components
- `StreamManager`: Live stream handling and URL resolution
- `DownloadManager`: Reactive download system with progress tracking  
- `HTTPStreamServer`: Local server for downloaded content streaming
- `PlatformNavigationView`: Adaptive cross-platform navigation
- `TouchBarManager`: Native macOS TouchBar integration

---

## 🎨 Architecture Philosophy

This project follows several key architectural principles:

### **MVVM + Actor Concurrency**
- **ViewModels** handle business logic and state management
- **Actors** ensure thread-safe data access
- **ObservableObject** for reactive UI updates

### **Platform-Specific Adaptations**
- **iOS**: Tab bar navigation, Liquid Glass design patterns
- **macOS**: Sidebar navigation, TouchBar integration
- **tvOS**: Focus-based navigation optimized for remote control

### **Networking Strategy**
- **HTTP Proxy** servers for AVPlayer compatibility with IPTV streams
- **Automatic redirect resolution** for reliable streaming
- **Optimized headers** for different IPTV service providers

---

## 🤝 Contributing

We welcome contributions! Before you start:

1. **Read** the [Contributing Guidelines](Contributing)
2. **Set up** your development environment using [Development Setup](Development-Setup)
3. **Understand** the [Architecture Overview](Architecture-Overview)
4. **Follow** our coding standards and Swift 6 patterns

---

## 📞 Support Channels

### For Developers
- **GitHub Issues**: [Technical bugs and feature requests](https://github.com/MKS2508/MKS-IPTV-App/issues)
- **GitHub Discussions**: [Architecture discussions and questions](https://github.com/MKS2508/MKS-IPTV-App/discussions)

### For Users
- **GitHub Pages**: [User documentation and downloads](https://MKS2508.github.io/MKS-IPTV-App/)
- **README**: [Quick start and basic information](https://github.com/MKS2508/MKS-IPTV-App#readme)

---

## 📖 External Resources

- [**Swift 6 Concurrency Guide**](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)
- [**SwiftUI Documentation**](https://developer.apple.com/documentation/swiftui)
- [**Apple Human Interface Guidelines**](https://developer.apple.com/design/human-interface-guidelines/)
- [**MVVM Pattern in Swift**](https://www.raywenderlich.com/34-design-patterns-by-tutorials-mvvm)

---

<div align="center">
  <p><em>Built with ❤️ using Swift 6, SwiftUI, and modern concurrency patterns</em></p>
  <p><strong>Last Updated:</strong> December 2024 | <strong>Version:</strong> v1.0-alpha</p>
</div>