<style>
    body {
        font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
        line-height: 1.6;
        color: #333;
        max-width: 960px;
        margin: 0 auto;
        padding: 20px;
    }
    h1, h2, h3, h4, h5, h6 {
        font-weight: 600;
        color: #111;
    }
    a {
        color: #0366d6;
        text-decoration: none;
    }
    a:hover {
        text-decoration: underline;
    }
    code {
        font-family: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, Courier, monospace;
        background-color: #f6f8fa;
        padding: .2em .4em;
        margin: 0;
        font-size: 85%;
        border-radius: 3px;
    }
    pre {
        background-color: #f6f8fa;
        padding: 16px;
        overflow: auto;
        line-height: 1.45;
        border-radius: 3px;
    }
    pre code {
        padding: 0;
        margin: 0;
        font-size: 100%;
        background-color: transparent;
        border: 0;
    }
    footer {
        margin-top: 40px;
        padding-top: 20px;
        border-top: 1px solid #eee;
        font-size: 12px;
        color: #586069;
    }
</style>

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

-   🏗️ **Arquitectura y Diseño**
    -   [**Visión General de la Arquitectura**](Architecture-Overview): Patrones MVVM, concurrencia de Actores y diseño del sistema.
    -   [**Documentación de la API**](API-Documentation): Referencia completa de todas las APIs públicas.
    -   [**API de StreamManager**](StreamManager-API): Inmersión profunda en la arquitectura de streaming.
    -   [**Sistema de Descarga**](Download-System): Implementación del servidor HTTP y gestión de descargas.

-   🛠️ **Desarrollo**
    -   [**Configuración del Entorno de Desarrollo**](Development-Setup): Guía completa para colaboradores.
    -   [**Guía de Contribución**](Contributing): Flujo de trabajo y estándares técnicos.

-   🔧 **Temas Avanzados**
    -   [**Resolución de Problemas**](Troubleshooting): Depuración avanzada y resolución de problemas.
    -   [**Preguntas Frecuentes (FAQ)**](FAQ): Preguntas técnicas y detalles de implementación.
    -   [**Notas de la Versión**](Release-Notes): Registros de cambios técnicos detallados.

-   🗺️ **Mapa del Sitio**
    -   [**Mapa del Sitio**](Sitemap): Lista jerárquica de todas las páginas de la wiki.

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
  <p><strong>Last Updated:</strong> July 2025 | <strong>Version:</strong> v1.0-alpha</p>
</div>

---

{{< include _Footer.md >}}