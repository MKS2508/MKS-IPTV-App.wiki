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

[Home](Home) > [Architecture](Architecture-Overview) > StreamManager API

# 🌊 StreamManager API

Deep dive into the StreamManager component - the heart of MKS-IPTV-App's streaming capabilities.

---

## 🎯 Overview

The `StreamManager` is a sophisticated actor that handles all aspects of IPTV stream management, from URL resolution to playback coordination. It acts as the central coordinator between network requests, HTTP proxy services, and AVPlayer instances.

---

## 🏗️ Core Architecture

```swift
actor StreamManager {
    // MARK: - Public Interface
    static let shared = StreamManager()
    
    // MARK: - State Management
    private var activeStreams: [UUID: StreamSession] = [:]
    private var proxyServer: HTTPProxyServer?
    private var urlResolver: URLResolver
    private var playerManager: PlayerManager
    
    // MARK: - Configuration
    private let configuration: StreamConfiguration
    private let logger: StreamLogger
}
```

### StreamSession
Internal representation of an active streaming session.

```swift
private struct StreamSession {
    let id: UUID
    let originalURL: URL
    let resolvedURL: URL
    let player: AVPlayer
    let proxyPort: Int?
    let startTime: Date
    let metadata: StreamMetadata
    
    var isActive: Bool { 
        player.timeControlStatus == .playing 
    }
    
    var duration: TimeInterval {
        Date().timeIntervalSince(startTime)
    }
}
```

---

## 🔧 Core Functionality

### Stream Loading Pipeline

```swift
func loadStream(_ url: URL, metadata: StreamMetadata? = nil) async throws -> UUID {
    // 1. Validate URL
    guard url.isValidStreamURL else {
        throw StreamError.invalidURL(url)
    }
    
    // 2. Resolve redirects and get final URL
    let resolvedURL = try await urlResolver.resolveURL(url)
    
    // 3. Determine if proxy is needed
    let proxyURL: URL
    let proxyPort: Int?
    
    if requiresProxy(resolvedURL) {
        let proxyResult = try await setupProxy(for: resolvedURL)
        proxyURL = proxyResult.url
        proxyPort = proxyResult.port
    } else {
        proxyURL = resolvedURL
        proxyPort = nil
    }
    
    // 4. Create AVPlayer with resolved URL
    let player = AVPlayer(url: proxyURL)
    
    // 5. Configure player for IPTV streaming
    configurePlayer(player, for: resolvedURL)
    
    // 6. Create session
    let sessionId = UUID()
    let session = StreamSession(
        id: sessionId,
        originalURL: url,
        resolvedURL: resolvedURL,
        player: player,
        proxyPort: proxyPort,
        startTime: Date(),
        metadata: metadata ?? StreamMetadata(from: url)
    )
    
    // 7. Store session
    activeStreams[sessionId] = session
    
    // 8. Start monitoring
    await startMonitoring(session)
    
    logger.info("Stream loaded successfully", metadata: [
        "sessionId": sessionId.uuidString,
        "originalURL": url.absoluteString,
        "requiresProxy": proxyPort != nil
    ])
    
    return sessionId
}
```

### URL Resolution System

```swift
private actor URLResolver {
    private let maxRedirects = 10
    private let timeout: TimeInterval = 30
    
    func resolveURL(_ url: URL) async throws -> URL {
        var currentURL = url
        var redirectCount = 0
        
        while redirectCount < maxRedirects {
            let request = URLRequest(url: currentURL, timeoutInterval: timeout)
            request.setValue(configuration.userAgent, forHTTPHeaderField: "User-Agent")
            
            let (_, response) = try await URLSession.shared.data(for: request)
            
            guard let httpResponse = response as? HTTPURLResponse else {
                throw StreamError.invalidResponse
            }
            
            // Check for redirects
            if let locationHeader = httpResponse.value(forHTTPHeaderField: "Location"),
               let redirectURL = URL(string: locationHeader) {
                currentURL = redirectURL
                redirectCount += 1
                continue
            }
            
            // No more redirects, return final URL
            return currentURL
        }
        
        throw StreamError.tooManyRedirects
    }
}
```

### HTTP Proxy Implementation

```swift
private actor HTTPProxyServer {
    private var listeners: [Int: NWListener] = [:]
    private let portRange = 8080...8090
    
    func createProxy(for targetURL: URL) async throws -> ProxyResult {
        let availablePort = try await findAvailablePort()
        let listener = try createListener(on: availablePort)
        
        listeners[availablePort] = listener
        
        listener.newConnectionHandler = { [weak self] connection in
            Task {
                await self?.handleProxyConnection(
                    connection, 
                    targetURL: targetURL
                )
            }
        }
        
        listener.start(queue: .global())
        
        let localURL = URL(string: "http://127.0.0.1:\(availablePort)")!
        return ProxyResult(url: localURL, port: availablePort)
    }
    
    private func handleProxyConnection(
        _ connection: NWConnection, 
        targetURL: URL
    ) async {
        connection.start(queue: .global())
        
        // Receive HTTP request
        let requestData = try await receiveHTTPRequest(connection)
        let request = try parseHTTPRequest(requestData)
        
        // Forward to target with custom headers
        var forwardRequest = URLRequest(url: targetURL)
        forwardRequest.setValue("VLC/3.0.0", forHTTPHeaderField: "User-Agent")
        forwardRequest.setValue("*/*", forHTTPHeaderField: "Accept")
        
        // Stream response back to client
        try await streamResponse(from: forwardRequest, to: connection)
    }
}
```

---

## 🎛️ Player Management

### Player Configuration

```swift
private func configurePlayer(_ player: AVPlayer, for url: URL) {
    // Configure for IPTV streaming
    player.automaticallyWaitsToMinimizeStalling = false
    player.actionAtItemEnd = .none
    
    // Set preferred buffer duration for live streams
    if url.isLiveStream {
        player.currentItem?.preferredForwardBufferDuration = 5.0
    }
    
    // Configure audio session for background playback
    configureAudioSession()
    
    // Add observers for playback events
    addPlayerObservers(player)
}

private func addPlayerObservers(_ player: AVPlayer) {
    // Observe playback status
    player.currentItem?.publisher(for: \.status)
        .sink { status in
            Task { await self.handleStatusChange(status, for: player) }
        }
        .store(in: &playerObservers)
    
    // Observe buffering events
    player.currentItem?.publisher(for: \.isPlaybackBufferEmpty)
        .sink { isEmpty in
            if isEmpty {
                Task { await self.handleBuffering(for: player) }
            }
        }
        .store(in: &playerObservers)
}
```

### Playback State Management

```swift
enum PlaybackState: Sendable {
    case idle
    case loading
    case buffering
    case playing
    case paused
    case stalled
    case error(StreamError)
    case ended
}

private func handleStatusChange(
    _ status: AVPlayerItem.Status, 
    for player: AVPlayer
) async {
    guard let session = findSession(for: player) else { return }
    
    switch status {
    case .readyToPlay:
        await notifyStateChange(.playing, for: session.id)
        
    case .failed:
        if let error = player.currentItem?.error {
            await notifyStateChange(.error(.playerError(error)), for: session.id)
        }
        
    case .unknown:
        await notifyStateChange(.loading, for: session.id)
        
    @unknown default:
        break
    }
}
```

---

## 📊 Stream Monitoring

### Health Monitoring

```swift
private func startMonitoring(_ session: StreamSession) async {
    Task.detached { [weak self] in
        while await self?.isSessionActive(session.id) == true {
            await self?.performHealthCheck(session.id)
            try await Task.sleep(nanoseconds: 5_000_000_000) // 5 seconds
        }
    }
}

private func performHealthCheck(_ sessionId: UUID) async {
    guard let session = activeStreams[sessionId] else { return }
    
    let player = session.player
    let currentTime = player.currentTime()
    
    // Check if stream is stalled
    if let lastTime = lastKnownTimes[sessionId],
       CMTimeCompare(currentTime, lastTime) == 0,
       player.timeControlStatus == .playing {
        
        stalledCount[sessionId, default: 0] += 1
        
        if stalledCount[sessionId]! > 3 {
            // Stream appears stalled, attempt recovery
            await attemptStreamRecovery(sessionId)
        }
    } else {
        stalledCount[sessionId] = 0
    }
    
    lastKnownTimes[sessionId] = currentTime
    
    // Log stream metrics
    logger.debug("Stream health check", metadata: [
        "sessionId": sessionId.uuidString,
        "currentTime": currentTime.seconds,
        "bufferDuration": player.currentItem?.loadedTimeRanges.first?.timeRangeValue.duration.seconds ?? 0
    ])
}
```

### Recovery Mechanisms

```swift
private func attemptStreamRecovery(_ sessionId: UUID) async {
    guard let session = activeStreams[sessionId] else { return }
    
    logger.warning("Attempting stream recovery", metadata: [
        "sessionId": sessionId.uuidString
    ])
    
    // Strategy 1: Seek to live edge
    if session.resolvedURL.isLiveStream {
        session.player.seek(to: .positiveInfinity)
        try? await Task.sleep(nanoseconds: 2_000_000_000)
        
        if await isStreamHealthy(sessionId) {
            logger.info("Stream recovered via seek to live")
            return
        }
    }
    
    // Strategy 2: Reload player item
    let currentItem = session.player.currentItem
    let newItem = AVPlayerItem(url: session.resolvedURL)
    session.player.replaceCurrentItem(with: newItem)
    
    try? await Task.sleep(nanoseconds: 3_000_000_000)
    
    if await isStreamHealthy(sessionId) {
        logger.info("Stream recovered via item reload")
        return
    }
    
    // Strategy 3: Complete stream reload
    do {
        await stopStream(sessionId)
        let newSessionId = try await loadStream(
            session.originalURL, 
            metadata: session.metadata
        )
        
        // Notify of session change
        await notifySessionReplaced(oldId: sessionId, newId: newSessionId)
        
    } catch {
        logger.error("Stream recovery failed", metadata: [
            "sessionId": sessionId.uuidString,
            "error": error.localizedDescription
        ])
        
        await notifyStateChange(.error(.recoveryFailed), for: sessionId)
    }
}
```

---

## 🔍 Error Handling

### Error Types

```swift
enum StreamError: LocalizedError, Sendable {
    case invalidURL(URL)
    case networkError(Error)
    case proxyError(String)
    case playerError(Error)
    case tooManyRedirects
    case unsupportedFormat
    case authenticationRequired
    case serverUnavailable
    case recoveryFailed
    
    var errorDescription: String? {
        switch self {
        case .invalidURL(let url):
            return "Invalid stream URL: \(url.absoluteString)"
        case .networkError(let error):
            return "Network error: \(error.localizedDescription)"
        case .proxyError(let message):
            return "Proxy error: \(message)"
        case .playerError(let error):
            return "Player error: \(error.localizedDescription)"
        case .tooManyRedirects:
            return "Too many redirects encountered"
        case .unsupportedFormat:
            return "Unsupported stream format"
        case .authenticationRequired:
            return "Authentication required for this stream"
        case .serverUnavailable:
            return "Stream server is unavailable"
        case .recoveryFailed:
            return "Unable to recover from stream error"
        }
    }
}
```

---

## 📈 Performance Optimization

### Connection Pooling

```swift
private actor ConnectionPool {
    private var connections: [String: URLSession] = [:]
    private let maxConnections = 5
    
    func getSession(for host: String) -> URLSession {
        if let existing = connections[host] {
            return existing
        }
        
        let config = URLSessionConfiguration.default
        config.httpMaximumConnectionsPerHost = 2
        config.timeoutIntervalForRequest = 30
        config.urlCache = URLCache(
            memoryCapacity: 50 * 1024 * 1024,
            diskCapacity: 100 * 1024 * 1024
        )
        
        let session = URLSession(configuration: config)
        connections[host] = session
        
        return session
    }
}
```

### Resource Management

```swift
private func cleanupSession(_ sessionId: UUID) async {
    guard let session = activeStreams.removeValue(forKey: sessionId) else {
        return
    }
    
    // Stop player
    session.player.pause()
    session.player.replaceCurrentItem(with: nil)
    
    // Close proxy if used
    if let port = session.proxyPort {
        await proxyServer?.closeProxy(on: port)
    }
    
    // Remove observers
    removePlayerObservers(session.player)
    
    // Clean up monitoring
    lastKnownTimes.removeValue(forKey: sessionId)
    stalledCount.removeValue(forKey: sessionId)
    
    logger.info("Session cleaned up", metadata: [
        "sessionId": sessionId.uuidString,
        "duration": session.duration
    ])
}
```

---

## 🧪 Testing Support

### Mock Implementation

```swift
#if DEBUG
actor MockStreamManager: StreamManagerProtocol {
    var mockStreams: [UUID: StreamSession] = [:]
    var shouldFailLoad = false
    var loadDelay: TimeInterval = 0
    
    func loadStream(_ url: URL, metadata: StreamMetadata?) async throws -> UUID {
        if shouldFailLoad {
            throw StreamError.networkError(URLError(.badURL))
        }
        
        if loadDelay > 0 {
            try await Task.sleep(nanoseconds: UInt64(loadDelay * 1_000_000_000))
        }
        
        let sessionId = UUID()
        // Create mock session
        return sessionId
    }
}
#endif
```

---

## 📊 Usage Examples

### Basic Stream Loading

```swift
let streamManager = StreamManager.shared
let streamURL = URL(string: "http://example.com/stream.m3u8")!

do {
    let sessionId = try await streamManager.loadStream(streamURL)
    print("Stream loaded with ID: \(sessionId)")
    
    // Get player for UI
    let player = await streamManager.getPlayer(for: sessionId)
    
    // Start playback
    await streamManager.startPlayback(sessionId)
    
} catch {
    print("Failed to load stream: \(error)")
}
```

### Advanced Configuration

```swift
// Configure stream with metadata
let metadata = StreamMetadata(
    title: "Live News",
    category: "News",
    quality: .hd1080,
    isLive: true
)

let sessionId = try await streamManager.loadStream(
    streamURL, 
    metadata: metadata
)

// Monitor stream health
for await event in streamManager.streamEvents(for: sessionId) {
    switch event {
    case .stateChanged(let state):
        print("Stream state: \(state)")
    case .qualityChanged(let quality):
        print("Quality changed to: \(quality)")
    case .error(let error):
        print("Stream error: \(error)")
    }
}
```

---

The StreamManager provides a robust, fault-tolerant foundation for IPTV streaming with automatic recovery, performance optimization, and comprehensive monitoring capabilities.

---

{{< include _Footer.md >}}