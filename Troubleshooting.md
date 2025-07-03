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

[Home](Home) > [Support](FAQ) > Troubleshooting

# 🐛 Troubleshooting

Comprehensive troubleshooting guide for developers and advanced users working with MKS-IPTV-App.

---

## 🎯 Quick Debug Checklist

Before diving deep, check these common issues:

- [ ] **Network connectivity** - Can you access the stream URLs directly?
- [ ] **Permissions** - Does the app have necessary network permissions?
- [ ] **System version** - Are you running the minimum required OS version?
- [ ] **Certificate trust** - Are developer certificates trusted?
- [ ] **Proxy status** - Is the internal HTTP proxy running?

---

## 🌐 Network & Streaming Issues

### Stream Loading Failures

#### Symptom: Streams fail to load with network errors
```swift
// Common error patterns:
StreamError.networkError(URLError(.networkConnectionLost))
StreamError.invalidURL(url)
StreamError.authenticationRequired
```

**Diagnosis Steps:**
1. **Test URL directly in browser/VLC**
2. **Check network reachability**
3. **Verify HTTP proxy functionality**
4. **Inspect request headers**

**Debug Code:**
```swift
#if DEBUG
extension StreamManager {
    func debugStreamLoad(_ url: URL) async {
        print("🔍 Testing stream URL: \(url)")
        
        // Test direct access
        do {
            let (_, response) = try await URLSession.shared.data(from: url)
            if let httpResponse = response as? HTTPURLResponse {
                print("✅ HTTP Status: \(httpResponse.statusCode)")
                print("📋 Headers: \(httpResponse.allHeaderFields)")
            }
        } catch {
            print("❌ Direct access failed: \(error)")
        }
        
        // Test with custom headers
        var request = URLRequest(url: url)
        request.setValue("VLC/3.0.0", forHTTPHeaderField: "User-Agent")
        request.setValue("*/*", forHTTPHeaderField: "Accept")
        
        do {
            let (_, response) = try await URLSession.shared.data(for: request)
            print("✅ Custom headers work")
        } catch {
            print("❌ Custom headers failed: \(error)")
        }
    }
}
#endif
```

**Common Solutions:**
- **User-Agent header**: Some streams require specific User-Agent strings
- **Referrer header**: Check if stream requires referrer validation
- **SSL/TLS issues**: Try HTTP instead of HTTPS for testing
- **Geographical restrictions**: Use VPN if content is geo-blocked

### HTTP Proxy Issues

#### Symptom: Local proxy server fails to start
```swift
ServerError.portUnavailable
ServerError.permissionDenied
```

**Diagnosis:**
```bash
# Check if port is in use
lsof -i :8080

# Test port accessibility
nc -zv 127.0.0.1 8080

# Check system firewall
sudo pfctl -sr | grep 8080
```

**Solutions:**
- **Port conflicts**: Change default port in configuration
- **Firewall blocking**: Add firewall exception for the app
- **Permissions**: Check sandbox entitlements for network access

**Debug Proxy Server:**
```swift
#if DEBUG
extension HTTPStreamServer {
    func debugServer() async {
        let testPorts = [8080, 8081, 8082, 8083, 8084]
        
        for port in testPorts {
            do {
                let listener = try NWListener(using: .tcp, on: NWEndpoint.Port(integerLiteral: UInt16(port)))
                listener.start(queue: .global())
                print("✅ Port \(port) available")
                listener.cancel()
            } catch {
                print("❌ Port \(port) unavailable: \(error)")
            }
        }
    }
}
#endif
```

---

## 🎥 Video Playback Issues

### AVPlayer Not Playing

#### Symptom: Player loads but doesn't start playback
```swift
// Player status remains .unknown or goes to .failed
player.status == .failed
player.currentItem?.status == .failed
```

**Diagnosis Code:**
```swift
#if DEBUG
extension AVPlayer {
    func debugPlayback() {
        print("🎥 Player Status: \(self.status.rawValue)")
        print("📄 Item Status: \(self.currentItem?.status.rawValue ?? -1)")
        
        if let error = self.currentItem?.error {
            print("❌ Player Error: \(error)")
        }
        
        if let asset = self.currentItem?.asset {
            Task {
                do {
                    let isPlayable = try await asset.load(.isPlayable)
                    let duration = try await asset.load(.duration)
                    print("✅ Asset playable: \(isPlayable)")
                    print("⏱️ Duration: \(duration.seconds)")
                } catch {
                    print("❌ Asset load error: \(error)")
                }
            }
        }
        
        // Check audio session
        let audioSession = AVAudioSession.sharedInstance()
        print("🔊 Audio Category: \(audioSession.category)")
        print("🔊 Audio Mode: \(audioSession.mode)")
    }
}
#endif
```

**Common Solutions:**
- **Audio Session**: Configure properly for background playback
- **App Transport Security**: Add ATS exceptions for HTTP streams
- **Format Support**: Verify stream format is supported by AVPlayer
- **DRM Content**: Check if content requires FairPlay DRM

### Buffer Underruns

#### Symptom: Frequent buffering/stalling during playback
```swift
// Player events indicating buffering issues
player.currentItem?.isPlaybackBufferEmpty == true
player.currentItem?.isPlaybackLikelyToKeepUp == false
```

**Buffer Monitoring:**
```swift
#if DEBUG
class BufferMonitor {
    private var observations: [NSKeyValueObservation] = []
    
    func monitor(_ player: AVPlayer) {
        guard let item = player.currentItem else { return }
        
        // Monitor buffer status
        let bufferEmptyObservation = item.observe(\.isPlaybackBufferEmpty) { item, _ in
            print("📊 Buffer empty: \(item.isPlaybackBufferEmpty)")
        }
        
        let bufferKeepUpObservation = item.observe(\.isPlaybackLikelyToKeepUp) { item, _ in
            print("📊 Likely to keep up: \(item.isPlaybackLikelyToKeepUp)")
        }
        
        let loadedTimeRangesObservation = item.observe(\.loadedTimeRanges) { item, _ in
            let loadedDuration = item.loadedTimeRanges.first?.timeRangeValue.duration.seconds ?? 0
            print("📊 Loaded duration: \(loadedDuration)s")
        }
        
        observations = [bufferEmptyObservation, bufferKeepUpObservation, loadedTimeRangesObservation]
    }
}
#endif
```

**Optimization Strategies:**
- **Buffer Size**: Increase `preferredForwardBufferDuration`
- **Network Quality**: Implement adaptive bitrate switching
- **Preloading**: Start buffering before user requests playback
- **Background Downloads**: Use background sessions for large files

---

## 💾 Download System Issues

### Download Failures

#### Symptom: Downloads start but fail to complete
```swift
DownloadError.networkError(_)
DownloadError.insufficientStorage
DownloadError.fileSystemError
```

**Download Debugging:**
```swift
#if DEBUG
extension DownloadManager {
    func debugDownload(_ downloadId: UUID) async {
        guard let task = activeDownloads[downloadId] else {
            print("❌ Download task not found: \(downloadId)")
            return
        }
        
        print("📥 Download Debug for: \(task.title)")
        print("🌐 URL: \(task.originalURL)")
        print("📍 Local Path: \(task.localPath)")
        print("📊 Progress: \(task.progress * 100)%")
        print("🚀 Speed: \(task.formattedSpeed)")
        print("⭐ Status: \(task.status)")
        
        // Check available storage
        do {
            let attributes = try FileManager.default.attributesOfFileSystem(
                forPath: task.localPath.path
            )
            if let freeSize = attributes[.systemFreeSize] as? Int64 {
                print("💾 Free space: \(ByteCountFormatter().string(fromByteCount: freeSize))")
            }
        } catch {
            print("❌ Storage check failed: \(error)")
        }
        
        // Check network reachability
        let reachability = NetworkReachability()
        print("🌐 Network reachable: \(await reachability.isReachable)")
    }
}
#endif
```

**Common Solutions:**
- **Storage Space**: Check available disk space before starting downloads
- **Network Interruption**: Implement resume capability for interrupted downloads
- **File Permissions**: Verify write permissions to download directory
- **URL Session Configuration**: Use background session for reliability

### MOV Conversion Failures

#### Symptom: Downloads complete but MOV conversion fails
```swift
ConversionError.exportSessionCreationFailed
ConversionError.exportFailed(_)
ConversionError.unsupportedFormat
```

**Conversion Debugging:**
```swift
#if DEBUG
extension ConversionEngine {
    func debugConversion(inputPath: URL) async {
        print("🔄 Debugging conversion for: \(inputPath.lastPathComponent)")
        
        let asset = AVAsset(url: inputPath)
        
        do {
            // Check asset properties
            let isReadable = try await asset.load(.isReadable)
            let isExportable = try await asset.load(.isExportable)
            let tracks = try await asset.load(.tracks)
            
            print("📖 Readable: \(isReadable)")
            print("📤 Exportable: \(isExportable)")
            print("🎬 Tracks: \(tracks.count)")
            
            for track in tracks {
                let mediaType = try await track.load(.mediaType)
                let timeRange = try await track.load(.timeRange)
                print("   - \(mediaType): \(timeRange.duration.seconds)s")
            }
            
            // Check export presets
            let presets = await AVAssetExportSession.exportPresets(compatibleWith: asset)
            print("📋 Compatible presets: \(presets)")
            
        } catch {
            print("❌ Asset analysis failed: \(error)")
        }
    }
}
#endif
```

---

## 📱 Platform-Specific Issues

### iOS Issues

#### Background App Refresh
```swift
// Check if background refresh is enabled
if UIApplication.shared.backgroundRefreshStatus == .denied {
    print("⚠️ Background App Refresh disabled")
}
```

#### App Transport Security
```xml
<!-- Add to Info.plist for HTTP streams -->
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
    <!-- Or for specific domains -->
    <key>NSExceptionDomains</key>
    <dict>
        <key>example.com</key>
        <dict>
            <key>NSExceptionAllowsInsecureHTTPLoads</key>
            <true/>
        </dict>
    </dict>
</dict>
```

### macOS Issues

#### TouchBar Not Responding
```swift
#if os(macOS)
extension TouchBarManager {
    func debugTouchBar() {
        guard let touchBar = NSApplication.shared.mainWindow?.touchBar else {
            print("❌ No TouchBar found")
            return
        }
        
        print("📟 TouchBar items: \(touchBar.itemIdentifiers)")
        print("📟 Default items: \(touchBar.defaultItemIdentifiers)")
        
        // Check if TouchBar service is running
        let workspace = NSWorkspace.shared
        let apps = workspace.runningApplications
        let touchBarAgent = apps.first { $0.bundleIdentifier == "com.apple.controlstrip" }
        
        if touchBarAgent != nil {
            print("✅ TouchBar agent running")
        } else {
            print("❌ TouchBar agent not found")
        }
    }
}
#endif
```

#### Sandbox Restrictions
```swift
// Check sandbox status
func checkSandboxStatus() {
    let environment = ProcessInfo.processInfo.environment
    if environment["APP_SANDBOX_CONTAINER_ID"] != nil {
        print("📦 App is sandboxed")
        // Verify entitlements for network access
    } else {
        print("🔓 App is not sandboxed")
    }
}
```

### tvOS Issues

#### Focus Engine Problems
```swift
#if os(tvOS)
extension FocusDebugger {
    func debugFocusState() {
        guard let focusedView = UIScreen.main.focusedView else {
            print("❌ No focused view")
            return
        }
        
        print("🎯 Focused view: \(type(of: focusedView))")
        print("🎯 Focus frame: \(focusedView.frame)")
        
        // Check focus guide setup
        if let focusGuides = focusedView.superview?.focusGuides {
            print("🧭 Focus guides: \(focusGuides.count)")
        }
    }
}
#endif
```

---

## 🔬 Advanced Debugging

### Memory Issues

#### Memory Leaks Detection
```swift
#if DEBUG
import Foundation

class MemoryLeakDetector {
    private static var allocatedObjects: [String: Int] = [:]
    private static let queue = DispatchQueue(label: "memory.tracker")
    
    static func track<T>(_ object: T, type: String = String(describing: T.self)) {
        queue.async {
            allocatedObjects[type, default: 0] += 1
            print("➕ \(type): \(allocatedObjects[type]!) total")
        }
    }
    
    static func untrack<T>(_ object: T, type: String = String(describing: T.self)) {
        queue.async {
            allocatedObjects[type, default: 0] -= 1
            print("➖ \(type): \(allocatedObjects[type]!) total")
        }
    }
    
    static func printSummary() {
        queue.async {
            print("📊 Memory Summary:")
            for (type, count) in allocatedObjects where count > 0 {
                print("   \(type): \(count)")
            }
        }
    }
}

// Usage in classes
class StreamManager {
    init() {
        MemoryLeakDetector.track(self)
    }
    
    deinit {
        MemoryLeakDetector.untrack(self)
    }
}
#endif
```

#### Retain Cycle Detection
```swift
#if DEBUG
protocol WeaklyReferenceable: AnyObject {}

extension WeaklyReferenceable {
    func checkRetainCycle() {
        let mirror = Mirror(reflecting: self)
        for child in mirror.children {
            if let value = child.value as? AnyObject {
                print("🔗 Strong reference to: \(type(of: value))")
            }
        }
    }
}
#endif
```

### Performance Profiling

#### Custom Performance Metrics
```swift
#if DEBUG
import os

class PerformanceProfiler {
    private static let logger = Logger(subsystem: "com.mks.iptv", category: "performance")
    private static var startTimes: [String: CFTimeInterval] = [:]
    
    static func startMeasuring(_ operation: String) {
        startTimes[operation] = CACurrentMediaTime()
        logger.debug("⏱️ Started: \(operation)")
    }
    
    static func endMeasuring(_ operation: String) {
        guard let startTime = startTimes.removeValue(forKey: operation) else {
            logger.warning("⚠️ No start time found for: \(operation)")
            return
        }
        
        let duration = CACurrentMediaTime() - startTime
        logger.info("✅ \(operation): \(duration * 1000, format: .fixed(precision: 2))ms")
        
        // Alert for slow operations
        if duration > 1.0 {
            logger.warning("🐌 Slow operation detected: \(operation) (\(duration)s)")
        }
    }
}

// Usage
PerformanceProfiler.startMeasuring("stream_load")
// ... perform operation
PerformanceProfiler.endMeasuring("stream_load")
#endif
```

---

## 📋 Common Error Codes

### StreamManager Errors
| Code | Error | Likely Cause | Solution |
|------|-------|--------------|----------|
| -1001 | NSURLErrorTimedOut | Network timeout | Increase timeout, check connection |
| -1009 | NSURLErrorNotConnectedToInternet | No internet | Check network connectivity |
| -3840 | NSCocoaErrorDomain | JSON parsing error | Verify API response format |
| -11819 | AVErrorUnknown | Generic AVPlayer error | Check stream format/codec |

### Download Errors
| Code | Error | Likely Cause | Solution |
|------|-------|--------------|----------|
| -1103 | NSURLErrorFileDoesNotExist | 404 Not Found | Verify download URL |
| -1001 | NSURLErrorTimedOut | Download timeout | Resume download, check network |
| 640 | NSFileWriteFileExistsError | File already exists | Handle file conflicts |
| 513 | NSFileWriteNoPermissionError | Permission denied | Check write permissions |

---

## 🆘 Getting Help

### Debug Information Collection

When reporting issues, include this debug information:

```swift
#if DEBUG
func collectDebugInfo() -> String {
    var info = [
        "App Version: \(Bundle.main.appVersion)",
        "Build: \(Bundle.main.buildNumber)",
        "iOS Version: \(UIDevice.current.systemVersion)",
        "Device: \(UIDevice.current.model)",
        "Memory: \(ProcessInfo.processInfo.physicalMemory / 1024 / 1024) MB",
        "Storage: \(getAvailableStorage()) bytes"
    ]
    
    #if os(iOS)
    info.append("Background Refresh: \(UIApplication.shared.backgroundRefreshStatus.rawValue)")
    #endif
    
    return info.joined(separator: "\n")
}
#endif
```

### Logging Best Practices

```swift
import os

struct AppLogger {
    private let logger: Logger
    
    init(category: String) {
        self.logger = Logger(subsystem: "com.mks.iptv", category: category)
    }
    
    func debug(_ message: String, file: String = #file, function: String = #function, line: Int = #line) {
        #if DEBUG
        let fileName = URL(fileURLWithPath: file).lastPathComponent
        logger.debug("[\(fileName):\(line)] \(function) - \(message)")
        #endif
    }
    
    func error(_ message: String, error: Error? = nil) {
        logger.error("\(message) \(error?.localizedDescription ?? "")")
    }
}
```

### Contact Channels

- **GitHub Issues**: [Report bugs with debug info](https://github.com/MKS2508/MKS-IPTV-App/issues)
- **GitHub Discussions**: [Technical questions and architecture discussions](https://github.com/MKS2508/MKS-IPTV-App/discussions)
- **Developer Documentation**: [Wiki pages for technical details](https://github.com/MKS2508/MKS-IPTV-App/wiki)

Remember to include relevant debug information, steps to reproduce, and expected vs. actual behavior when reporting issues.

---

{{< include _Footer.md >}}