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

[Home](Home) > [Development](Development-Setup) > Contributing

# 🤝 Contributing Guidelines

Welcome to the MKS-IPTV-App contributor community! This guide provides technical details for contributing to the project.

---

## 🎯 Contributing Philosophy

MKS-IPTV-App welcomes contributions that:

- **Enhance user experience** across Apple platforms
- **Improve code quality** and maintainability
- **Add new features** that align with the app's vision
- **Fix bugs** and improve stability
- **Optimize performance** for better streaming
- **Expand platform support** within the Apple ecosystem

---

## 🚀 Getting Started

### 1. Fork and Clone

```bash
# Fork the repository on GitHub, then clone your fork
git clone https://github.com/YOUR_USERNAME/MKS-IPTV-App.git
cd MKS-IPTV-App

# Add upstream remote
git remote add upstream https://github.com/MKS2508/MKS-IPTV-App.git

# Create your feature branch
git checkout -b feature/amazing-new-feature
```

### 2. Development Environment

Follow the complete [Development Setup](Development-Setup) guide to configure:
- Xcode 16 Beta with Swift 6.0
- Proper code signing certificates
- Required dependencies and tools

### 3. Understanding the Codebase

Before contributing, familiarize yourself with:
- [Architecture Overview](Architecture-Overview) - System design patterns
- [API Documentation](API-Documentation) - Core interfaces and protocols
- [StreamManager API](StreamManager-API) - Streaming implementation details

---

## 📋 Contribution Types

### 🐛 Bug Fixes

**Before submitting a bug fix:**
1. Check [GitHub Issues](https://github.com/MKS2508/MKS-IPTV-App/issues) for existing reports
2. Reproduce the bug in a clean environment
3. Use the [Troubleshooting](Troubleshooting) guide for common issues

**Bug fix process:**
```bash
# Create bug fix branch
git checkout -b fix/issue-123-stream-loading

# Make your changes with appropriate tests
# ...

# Commit with descriptive message
git commit -m "Fix stream loading timeout issue

- Increase default timeout from 30s to 60s
- Add retry mechanism for network failures
- Improve error handling for malformed URLs

Fixes #123"
```

### ✨ New Features

**Feature development workflow:**
1. **Discuss first**: Open a [GitHub Discussion](https://github.com/MKS2508/MKS-IPTV-App/discussions) or issue
2. **Design review**: Share technical approach for feedback
3. **Implementation**: Follow architecture patterns and coding standards
4. **Testing**: Include comprehensive tests
5. **Documentation**: Update relevant wiki pages

**Feature branch example:**
```bash
git checkout -b feature/background-downloads

# Implement feature following MVVM + Actor patterns
# Add unit tests and UI tests
# Update documentation

git commit -m "Add background download support

- Implement BackgroundDownloadManager actor
- Add download progress persistence
- Support iOS background app refresh
- Add macOS background processing
- Include comprehensive unit tests

Implements #234"
```

### 🎨 UI/UX Improvements

**Design guidelines:**
- Follow [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- Implement Liquid Glass design patterns where applicable
- Ensure cross-platform consistency while respecting platform conventions
- Test on multiple screen sizes and orientations

**Platform-specific considerations:**
```swift
// Example: Platform-adaptive UI implementation
struct AdaptivePlayerView: View {
    var body: some View {
        #if os(iOS)
        iOSPlayerView()
        #elseif os(macOS)
        macOSPlayerView()
            .toolbar {
                TouchBarControls()
            }
        #elseif os(tvOS)
        tvOSPlayerView()
            .focusGuide(.automatic)
        #endif
    }
}
```

### 📚 Documentation

**Documentation contributions:**
- Wiki pages for technical documentation
- Code comments for complex algorithms
- README updates for user-facing changes
- API documentation for new interfaces

---

## 🔧 Technical Standards

### Code Style

#### Swift Conventions
```swift
// ✅ Good: Clear, descriptive naming
class StreamManager: ObservableObject {
    @Published var activeStreams: [UUID: StreamSession] = [:]
    
    func loadStream(_ url: URL, metadata: StreamMetadata?) async throws -> UUID {
        // Implementation
    }
}

// ❌ Bad: Unclear naming
class SM: ObservableObject {
    @Published var streams: [UUID: Any] = [:]
    
    func load(_ u: URL, m: Any?) async throws -> UUID {
        // Implementation
    }
}
```

#### Actor Usage
```swift
// ✅ Good: Proper actor isolation
actor DownloadManager {
    private var downloads: [UUID: Download] = [:]
    
    func addDownload(_ download: Download) {
        downloads[download.id] = download
    }
    
    nonisolated func getDownloadCount() -> Int {
        // Only for immutable data or computed properties
        return downloads.count
    }
}

// ❌ Bad: Mixing actor and non-actor patterns
class DownloadManager { // Should be actor for thread safety
    private var downloads: [UUID: Download] = [:]
    private let queue = DispatchQueue(label: "downloads")
    
    func addDownload(_ download: Download) {
        queue.async {
            self.downloads[download.id] = download
        }
    }
}
```

#### Error Handling
```swift
// ✅ Good: Descriptive, actionable errors
enum StreamError: LocalizedError {
    case invalidURL(URL)
    case networkTimeout(TimeInterval)
    case authenticationFailed(String)
    
    var errorDescription: String? {
        switch self {
        case .invalidURL(let url):
            return "Invalid stream URL: \(url.absoluteString)"
        case .networkTimeout(let timeout):
            return "Network request timed out after \(timeout) seconds"
        case .authenticationFailed(let reason):
            return "Authentication failed: \(reason)"
        }
    }
    
    var recoverySuggestion: String? {
        switch self {
        case .invalidURL:
            return "Please check the stream URL format"
        case .networkTimeout:
            return "Check your internet connection and try again"
        case .authenticationFailed:
            return "Verify your credentials and try again"
        }
    }
}

// ❌ Bad: Generic, unhelpful errors
enum StreamError: Error {
    case error
    case failed
    case unknown
}
```

### Testing Requirements

#### Unit Tests
```swift
@MainActor
final class StreamManagerTests: XCTestCase {
    var streamManager: StreamManager!
    var mockNetworkService: MockNetworkService!
    
    override func setUp() async throws {
        mockNetworkService = MockNetworkService()
        streamManager = StreamManager(networkService: mockNetworkService)
    }
    
    func testStreamLoadingSuccess() async throws {
        // Given
        let testURL = URL(string: "https://test.stream.url")!
        mockNetworkService.mockResponse = .success(testURL)
        
        // When
        let sessionId = try await streamManager.loadStream(testURL)
        
        // Then
        XCTAssertNotNil(sessionId)
        XCTAssertEqual(mockNetworkService.requestedURL, testURL)
        
        let session = await streamManager.getSession(sessionId)
        XCTAssertEqual(session?.originalURL, testURL)
    }
    
    func testStreamLoadingFailure() async {
        // Given
        let invalidURL = URL(string: "invalid://url")!
        
        // When/Then
        do {
            _ = try await streamManager.loadStream(invalidURL)
            XCTFail("Expected error to be thrown")
        } catch let error as StreamError {
            XCTAssertEqual(error, .invalidURL(invalidURL))
        } catch {
            XCTFail("Expected StreamError, got \(error)")
        }
    }
}
```

#### UI Tests
```swift
final class ContentViewUITests: XCTestCase {
    var app: XCUIApplication!
    
    override func setUp() {
        app = XCUIApplication()
        app.launchEnvironment["TESTING"] = "1"
        app.launchEnvironment["MOCK_STREAMS"] = "1"
        app.launch()
    }
    
    func testStreamSelectionAndPlayback() {
        // Navigate to Live TV tab
        app.tabBars.buttons["Live TV"].tap()
        
        // Wait for content to load
        XCTAssertTrue(app.staticTexts["Loading..."].waitForNonExistence(timeout: 5))
        
        // Select first stream
        app.cells.firstMatch.tap()
        
        // Verify player appears
        XCTAssertTrue(app.otherElements["VideoPlayer"].waitForExistence(timeout: 3))
        
        // Test playback controls
        app.buttons["Play"].tap()
        XCTAssertTrue(app.buttons["Pause"].waitForExistence(timeout: 2))
    }
}
```

### Documentation Standards

#### Code Documentation
```swift
/// Manages IPTV stream loading and playback coordination
/// 
/// The StreamManager acts as the central coordinator for all streaming operations,
/// handling URL resolution, proxy setup, and player management across platforms.
///
/// ## Usage
/// ```swift
/// let manager = StreamManager.shared
/// let sessionId = try await manager.loadStream(url)
/// await manager.startPlayback(sessionId)
/// ```
///
/// ## Thread Safety
/// This class is implemented as an Actor to ensure thread-safe access to internal state.
/// All public methods can be safely called from any context.
actor StreamManager {
    /// Loads and prepares a stream for playback
    /// - Parameters:
    ///   - url: The IPTV stream URL to load
    ///   - metadata: Optional metadata about the stream
    /// - Returns: Unique session identifier for the loaded stream
    /// - Throws: `StreamError` if the stream cannot be loaded
    func loadStream(_ url: URL, metadata: StreamMetadata? = nil) async throws -> UUID {
        // Implementation
    }
}
```

---

## 📦 Submission Process

### 1. Pre-submission Checklist

- [ ] **Code compiles** without warnings on all target platforms
- [ ] **Tests pass** - Run the full test suite
- [ ] **Code style** follows project conventions
- [ ] **Documentation** is updated for new features
- [ ] **No sensitive data** is included in commits
- [ ] **Commit messages** are descriptive and follow conventions

### 2. Pull Request Guidelines

#### PR Title Format
```
<type>(<scope>): <description>

Examples:
feat(streaming): add support for DASH format streams
fix(downloads): resolve pause/resume state persistence issue
docs(wiki): update StreamManager API documentation
refactor(ui): extract common navigation components
```

#### PR Description Template
```markdown
## Summary
Brief description of changes and why they're needed.

## Changes Made
- Bullet point list of specific changes
- Include any breaking changes
- Mention new dependencies

## Testing
- [ ] Unit tests added/updated
- [ ] UI tests added/updated
- [ ] Manual testing completed on iOS/macOS/tvOS
- [ ] Performance impact assessed

## Screenshots (if UI changes)
Include before/after screenshots for visual changes.

## Related Issues
Fixes #123
Implements #456
Related to #789

## Additional Notes
Any additional context, trade-offs, or future considerations.
```

### 3. Review Process

**What reviewers look for:**
1. **Correctness**: Does the code solve the problem correctly?
2. **Architecture**: Does it follow the app's patterns and principles?
3. **Performance**: Are there any performance implications?
4. **Security**: Are there any security concerns?
5. **Testability**: Is the code well-tested and testable?
6. **Documentation**: Is it properly documented?

**Review cycle:**
1. Automated checks (CI/CD pipeline)
2. Code review by maintainers
3. Testing on multiple platforms
4. Final approval and merge

---

## 🔄 Development Workflow

### Branch Strategy

```
main                 ← Production-ready code
├── develop         ← Integration branch for features
│   ├── feature/x   ← New features
│   ├── feature/y   ← New features
│   └── hotfix/z    ← Critical bug fixes
└── release/v1.1    ← Release preparation
```

### Commit Message Guidelines

```bash
# Format: <type>(<scope>): <subject>
#
# <type>:
#   feat: New feature
#   fix: Bug fix
#   docs: Documentation changes
#   style: Code style changes (formatting, etc.)
#   refactor: Code refactoring
#   test: Adding or updating tests
#   chore: Maintenance tasks

# Examples:
git commit -m "feat(streaming): implement adaptive bitrate streaming

- Add quality detection based on network conditions
- Implement automatic quality switching
- Add user preference for quality selection
- Include comprehensive unit tests

Implements #234"

git commit -m "fix(downloads): resolve resume data corruption

- Fix URLSession resume data handling
- Add integrity checks for partial downloads
- Improve error handling for corrupted resume data

Fixes #456"
```

### Keeping Your Fork Updated

```bash
# Fetch latest changes from upstream
git fetch upstream

# Switch to main branch
git checkout main

# Merge upstream changes
git merge upstream/main

# Push updates to your fork
git push origin main

# Rebase your feature branch (if needed)
git checkout feature/your-feature
git rebase main
```

---

## 🎯 Specific Contribution Areas

### High-Priority Areas

1. **Testing Infrastructure**
   - Expand unit test coverage
   - Add integration tests for streaming
   - Improve UI test reliability
   - Performance testing tools

2. **Platform Features**
   - Enhanced tvOS focus management
   - macOS menu bar integration
   - iOS shortcuts and widgets
   - iPadOS multitasking improvements

3. **Streaming Enhancements**
   - Support for additional formats (DASH, RTMP)
   - Adaptive bitrate streaming
   - Better error recovery mechanisms
   - Network condition adaptation

4. **Download System**
   - Background download improvements
   - Download queue management
   - Storage optimization
   - Conversion pipeline enhancements

### Code Areas Needing Attention

```swift
// Examples of areas that could benefit from contributions:

// 1. Enhanced error handling
extension StreamManager {
    func loadStreamWithRetry(_ url: URL, maxAttempts: Int = 3) async throws -> UUID {
        // TODO: Implement exponential backoff retry logic
    }
}

// 2. Performance monitoring
actor PerformanceMonitor {
    // TODO: Add detailed performance metrics collection
    func trackStreamingMetrics(_ sessionId: UUID) async {
        // Implementation needed
    }
}

// 3. Advanced caching
actor StreamCache {
    // TODO: Implement intelligent stream caching
    func cacheStream(_ url: URL, duration: TimeInterval) async {
        // Implementation needed
    }
}
```

---

## 🏆 Recognition

### Contribution Acknowledgments

Contributors are recognized in:
- GitHub repository contributors list
- App about section (for significant contributions)
- Release notes for features/fixes
- Community shout-outs in discussions

### Becoming a Maintainer

Active contributors may be invited to become maintainers based on:
- Consistent high-quality contributions
- Deep understanding of the codebase
- Positive community interaction
- Technical expertise in relevant areas

---

## 📞 Getting Help

### Before Contributing

- **Read the documentation**: Start with [Development Setup](Development-Setup)
- **Explore the codebase**: Understand the [Architecture Overview](Architecture-Overview)
- **Check existing issues**: Browse [GitHub Issues](https://github.com/MKS2508/MKS-IPTV-App/issues)

### Communication Channels

- **Technical discussions**: [GitHub Discussions](https://github.com/MKS2508/MKS-IPTV-App/discussions)
- **Bug reports**: [GitHub Issues](https://github.com/MKS2508/MKS-IPTV-App/issues)
- **Feature requests**: [GitHub Issues](https://github.com/MKS2508/MKS-IPTV-App/issues) with enhancement label
- **Architecture questions**: [GitHub Discussions](https://github.com/MKS2508/MKS-IPTV-App/discussions) in the Q&A category

### Code of Conduct

We are committed to providing a welcoming and inclusive environment. Please:

- **Be respectful** in all interactions
- **Be constructive** in code reviews and discussions
- **Be patient** with new contributors
- **Be collaborative** in problem-solving
- **Be professional** in all communications

---

Thank you for contributing to MKS-IPTV-App! Your contributions help make IPTV streaming better for the entire Apple ecosystem community.

---

{{< include _Footer.md >}}