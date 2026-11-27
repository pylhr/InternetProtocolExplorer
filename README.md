# The Internet Explorer

**A visual network exploration and protocol analysis desktop application built with Python and PyQt6.**

The Internet Explorer explores what happens between entering a URL and receiving a webpage. It brings together DNS resolution, HTTP requests and responses, TLS negotiation, resource loading, network routing, packet inspection, TCP handshakes, and browser-related concepts in a single desktop workspace.

Rather than presenting these processes as isolated command-line outputs, the application organizes them into interactive visual modules, making the underlying stages of web communication easier to inspect and understand.

## Overview

The application accepts a URL and coordinates multiple network operations from a single **Explore** action. Results are displayed across dedicated panels, with independent tasks running concurrently.

The project combines real network operations, measurements derived from actual responses, and explicitly labeled educational simulations.

## Features

### 1. URL Exploration Workspace
- Enter a URL to initiate an exploration session.
- Validate and parse the target URL.
- Coordinate multiple network operations from one interface.
- Track the overall exploration status.

### 2. DNS Explorer
- Perform real DNS lookups using `dnspython`.
- Inspect A, AAAA, CNAME, MX, NS, and TXT records.
- Display record values, TTL information, and MX priorities.
- Visualize the DNS resolution process.
- Show query timing and record-specific errors.

### 3. HTTP Request Inspector
- Inspect outgoing HTTP requests.
- View request methods, URLs, headers, and request bodies.
- Display human-readable and raw request representations.

### 4. HTTP Response Inspector
- Inspect actual HTTP responses.
- View status codes, response headers, and HTTP versions.
- Examine response body previews and content types.
- Display response timing and body-size information.
- Distinguish compressed and decompressed response sizes.

### 5. TLS Handshake Explorer
- Establish real TLS connections using Python's `ssl` and `socket` facilities.
- Inspect negotiated TLS versions and cipher suites.
- Examine server certificate information.
- Display certificate subjects, issuers, validity periods, and expiry information.
- Visualize the handshake process.

### 6. Resource Dependency Analyzer
- Parse actual HTML using BeautifulSoup.
- Identify referenced CSS, JavaScript, images, fonts, and other resources.
- Visualize resource dependencies.
- Display resource URLs, types, response statuses, and available size information.

### 7. Network Waterfall Timeline
- Fetch a representative sample of page resources concurrently.
- Measure resource-loading timings.
- Display resource activity on a shared timeline.
- Visualize the loading sequence using a custom-painted, browser DevTools-inspired waterfall.

### 8. Cookie Explorer
- Parse real `Set-Cookie` response headers.
- Inspect cookie names, domains, paths, expiry, and maximum age.
- Identify Secure, HttpOnly, and SameSite attributes.
- Explain the purpose of individual cookie attributes.

### 9. Compression Analyzer
- Compare compressed wire-transfer sizes with decompressed response sizes.
- Identify the compression algorithm where available.
- Calculate bytes saved and compression ratios.
- Present the results visually.

### 10. Security Inspector
- Evaluate actual TLS connection information and HTTP security headers.
- Inspect headers such as HSTS, CSP, and X-Frame-Options.
- Present individual security findings.
- Calculate a 0–100 score based on the checks performed.

The score is an application-defined assessment of the selected checks, not a formal security certification or comprehensive vulnerability assessment.

### 11. Internet Route Explorer
- Perform traceroute operations using raw ICMP sockets when available.
- Inspect individual network hops, IP addresses, hostnames, and round-trip timings.
- Display non-responding hops.
- Provide both Real and Simulation modes.

Real traceroute requires appropriate operating-system privileges.

### 12. Packet Explorer
- Capture network packets using Scapy.
- Use Npcap on Windows for packet capture.
- Inspect packet protocols, endpoints, lengths, and timestamps.
- Filter captured packets by protocol.
- Examine individual packet details.
- Provide Real and Simulation modes.

### 13. TCP Handshake Visualizer
- Capture the actual SYN, SYN-ACK, and ACK exchange using Scapy and a genuine connection.
- Inspect sequence numbers, acknowledgment numbers, window sizes, and timing.
- Visualize the client-server handshake.
- Provide a Simulation mode when real capture is unavailable.

### 14. CDN Explorer
- Detect CDN usage using actual HTTP response headers and resolved IP addresses.
- Check known provider signals and published IP ranges.
- Display detected providers and supporting evidence.

Detection is based on the application's available provider signals and is not an exhaustive identification of every CDN.

### 15. Browser Rendering Pipeline

An educational visualization of six browser rendering stages:

1. DOM Construction
2. CSSOM Construction
3. Render Tree
4. Layout
5. Paint
6. Composite

The visualization uses actual page DOM metrics, including element count and nesting depth, alongside CSS volume and resource complexity to scale its illustrative timings.

**This module is an ILLUSTRATIVE SIMULATION.** It does not instrument Chrome, Firefox, or another browser engine to obtain real rendering-stage timings.

### 16. JavaScript Execution Analyzer

- Identify scripts referenced by the actual page.
- Examine individual script sizes.
- Display estimated download, parsing, and execution times.
- Classify scripts as blocking or asynchronous.
- Present a blocking-time summary.

**This module is an ILLUSTRATIVE SIMULATION.** Its estimates are derived from actual script sizes and page information, not measurements of a browser's JavaScript engine.

### 17. Protocol Comparison Lab

An educational comparison of three HTTP protocol generations:

| Protocol | Transport | Key characteristics |
|---|---|---|
| HTTP/1.1 | TCP + TLS | Request serialization and connection-level limitations |
| HTTP/2 | TCP + TLS 1.3 | Multiplexing, HPACK header compression |
| HTTP/3 | QUIC + TLS 1.3 | UDP-based transport, QPACK, connection migration |

The module presents:
- Protocol feature comparisons.
- Connection and handshake diagrams.
- Multiplexing and head-of-line blocking differences.
- Header compression approaches.
- Estimated time-to-first-byte and page-load timings.
- Protocol strengths and weaknesses.

Where a real page exploration is available, the comparison uses its resource count and total resource size to contextualize the timing estimates.

**Important:** This is a modeled comparison, not three live connections to the target server. The HTTP/1.1, HTTP/2, and HTTP/3 timing results are estimates based on the protocol model and assumed network conditions.

### 18. Failure Simulation Lab

Explore how different network and server failures can affect the webpage loading process.

Available scenarios include:
- High latency
- Packet loss
- DNS failure
- TLS failure
- Slow connection
- Connection timeout
- Server error
- Expired certificate

Each scenario presents:
- A stage-by-stage timeline.
- Successful, degraded, failed, and skipped stages.
- The resulting user-visible outcome.
- A technical explanation of the failure.
- Possible real-world mitigation strategies.

The simulation can use the actual page-load duration as its baseline when an exploration result is available.

**Important:** These scenarios are simulated. The module does not inject packet loss, modify DNS responses, interrupt TLS connections, or alter the target server's behavior.

### 19. Session Recording & Replay

- Save completed exploration sessions as human-readable JSON files.
- Restore previously saved sessions.
- Reconstruct the corresponding module panels.
- Replay results without repeating network requests.

---

## Architecture

The application follows a layered architecture that separates the graphical interface, application services, protocol operations, and shared data models.

```text
The Internet Explorer
│
├── UI Layer
│   ├── Main Window
│   ├── Sidebar & URL Workspace
│   ├── Exploration Panels
│   ├── Visualizations
│   └── Theme & Stylesheet
│
├── Service Layer
│   ├── DNS Service
│   ├── HTTP Service
│   ├── TLS Service
│   ├── Page Load Service
│   ├── Route Service
│   ├── Packet Service
│   ├── TCP Handshake Service
│   ├── Privilege Service
│   └── URL Service
│
├── Protocol Layer
│   ├── DNS & HTTP
│   ├── TLS
│   ├── Routing & Packet Capture
│   ├── TCP Handshake
│   ├── CDN Detection
│   ├── Resource Analysis
│   ├── Browser Simulations
│   ├── Protocol Comparison
│   └── Failure Simulations
│
└── Data Layer
    ├── Exploration Sessions
    ├── DNS Records
    ├── HTTP Exchanges
    ├── TLS Results
    ├── Page Resources
    ├── Network Measurements
    └── Simulation Results
```

### UI Layer

Built with PyQt6, the UI layer contains the main application window, navigation sidebar, URL workspace, individual feature panels, and custom visual components.

The main window coordinates the application and distributes results to the appropriate panels.

### Service Layer

Services coordinate protocol operations and communicate their results to the UI.

The networking operations are initiated independently, allowing DNS, HTTP, TLS, page loading, routing, packet capture, and TCP handshake work to proceed concurrently.

### Protocol Layer

The protocol layer contains the implementations responsible for network communication, data analysis, and educational simulations.

Real networking operations are kept separate from their simulation counterparts where applicable.

### Data Layer

Shared domain objects are implemented as Python dataclasses.

These models provide structured representations of DNS records, HTTP exchanges, certificates, page resources, network packets, route hops, handshake results, and exploration sessions.

The models are designed to remain independent of the UI and networking implementations.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.12+ | Core application language |
| PyQt6 | Desktop graphical interface |
| dnspython | DNS resolution and record inspection |
| httpx | HTTP requests and resource fetching |
| BeautifulSoup4 | HTML parsing and resource extraction |
| Scapy | Packet capture and TCP handshake inspection |
| ssl / socket | TLS inspection and raw network operations |
| dataclasses | Structured application data models |
| JSON | Session recording and replay |

### Dependencies

The project uses the following Python packages:

```text
PyQt6>=6.6.0
dnspython>=2.6.0
httpx>=0.27.0
beautifulsoup4>=4.12.0
scapy>=2.6.0
```

---

## Installation

### Requirements

- Python 3.12 or later
- Windows recommended
- Internet connectivity for live network exploration
- Administrator privileges for certain real networking operations
- Npcap for real packet capture on Windows

### 1. Download the repository

```bash
git clone https://github.com/pylhr/InternetProtocolExplorer.git
cd InternetProtocolExplorer
```

If the project files are located inside the `phase9` directory of the downloaded archive, enter that directory before proceeding:

```bash
cd phase9
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Launch the application

```bash
python main.py
```

The application window should open.

Enter a URL, such as:

```text
https://github.com
```

Click **Explore** to begin inspecting the website's network activity.

---

## Enabling Real Network Operations

Some modules support both real operations and simulation modes.

### Traceroute

Real traceroute uses raw ICMP sockets and requires suitable operating-system privileges.

On Windows:

1. Open PowerShell or Command Prompt as Administrator.
2. Activate the project's virtual environment.
3. Launch the application from the elevated terminal.

### Packet Capture

Real packet capture uses Scapy and requires Npcap on Windows.

1. Install [Npcap](https://npcap.com/).
2. Run the application with appropriate privileges.
3. Open the Packet Explorer.
4. Select Real mode when available.

### TCP Handshake Capture

The TCP Handshake Visualizer also depends on packet capture capabilities and appropriate permissions.

If the necessary privileges or capture facilities are unavailable, use the Simulation mode.

The application checks available privileges at startup and uses the results to determine sensible defaults for the relevant modules.

Simulation mode remains available without elevated permissions.

---

## Understanding Real Measurements and Simulations

An important design principle of The Internet Explorer is distinguishing observed network information from educational models.

| Module | Data source |
|---|---|
| DNS Explorer | Real DNS queries |
| HTTP Inspectors | Real HTTP requests and responses |
| TLS Explorer | Real TLS connections |
| Resource Dependency Analyzer | Actual HTML and discovered resources |
| Waterfall Timeline | Measured fetch timings for a representative resource sample |
| Cookie Explorer | Actual response cookie headers |
| Compression Analyzer | Actual response size information |
| Security Inspector | Actual TLS and HTTP header information |
| Internet Route Explorer | Real traceroute or simulated route |
| Packet Explorer | Real packet capture or simulated packets |
| TCP Handshake Visualizer | Real handshake capture or simulated handshake |
| CDN Explorer | Detection using actual response and IP information |
| Browser Rendering Pipeline | Illustrative simulation based on actual page metrics |
| JavaScript Execution Analyzer | Illustrative simulation based on actual script information |
| Protocol Comparison Lab | Educational protocol and timing model |
| Failure Simulation Lab | Simulated network and server failure scenarios |
| Session Recording & Replay | Previously recorded application results |

This distinction is intentional: a visualization should not imply that an underlying browser or network event was measured when it was actually modeled.

---

## Project Structure

```text
InternetProtocolExplorer/
│
└── phase9/
    │
    ├── main.py
    ├── requirements.txt
    ├── README.md
    ├── ROADMAP.md
    │
    ├── data/
    │   ├── __init__.py
    │   └── models.py
    │
    ├── protocols/
    │   ├── dns_protocol.py
    │   ├── http_protocol.py
    │   ├── tls_protocol.py
    │   ├── page_load_protocol.py
    │   ├── route_protocol.py
    │   ├── route_simulation_protocol.py
    │   ├── packet_protocol.py
    │   ├── packet_simulation_protocol.py
    │   ├── tcp_handshake_protocol.py
    │   ├── tcp_handshake_simulation_protocol.py
    │   ├── cdn_protocol.py
    │   ├── cookie_protocol.py
    │   ├── compression_protocol.py
    │   ├── security_protocol.py
    │   ├── rendering_pipeline_protocol.py
    │   ├── js_execution_protocol.py
    │   ├── protocol_comparison_protocol.py
    │   ├── failure_simulation_protocol.py
    │   ├── privilege_protocol.py
    │   └── storage_protocol.py
    │
    ├── services/
    │   ├── dns_service.py
    │   ├── http_service.py
    │   ├── tls_service.py
    │   ├── page_load_service.py
    │   ├── route_service.py
    │   ├── packet_service.py
    │   ├── tcp_handshake_service.py
    │   ├── privilege_service.py
    │   └── url_service.py
    │
    ├── ui/
    │   ├── main_window.py
    │   ├── sidebar.py
    │   ├── url_bar.py
    │   ├── theme.py
    │   ├── stylesheet.py
    │   ├── widgets.py
    │   ├── dns_panel.py
    │   ├── tls_panel.py
    │   ├── http_request_panel.py
    │   ├── http_response_panel.py
    │   ├── resource_dependency_panel.py
    │   ├── waterfall_panel.py
    │   ├── cookie_panel.py
    │   ├── compression_panel.py
    │   ├── security_panel.py
    │   ├── route_panel.py
    │   ├── packet_panel.py
    │   ├── tcp_handshake_panel.py
    │   ├── cdn_panel.py
    │   ├── rendering_pipeline_panel.py
    │   ├── js_execution_panel.py
    │   ├── protocol_comparison_panel.py
    │   ├── failure_simulation_panel.py
    │   └── session_panel.py
    │
    └── resources/
```

---

## Roadmap

The project has been developed through a phased implementation process.

| Phase | Status | Focus |
|---|---|---|
| Phase 1 | Completed | Application shell, URL workspace, DNS Explorer |
| Phase 2 | Completed | HTTP Request Inspector, HTTP Response Inspector, TLS Explorer |
| Phase 3 | Completed | Network Waterfall Timeline, Resource Dependency Analyzer |
| Phase 4 | Completed | Cookie Explorer, Compression Analyzer, Security Inspector |
| Phase 5 | Completed | Packet Explorer, Internet Route Explorer |
| Phase 6 | Completed | TCP Handshake Visualizer, CDN Explorer |
| Phase 7 | Completed | Browser Rendering Pipeline, JavaScript Execution Analyzer |
| Phase 8 | Completed | Session Recording & Replay |
| Phase 9 | Implemented | Protocol Comparison Lab, Failure Simulation Lab |
| Phase 10 | Planned | Further polish and advanced improvements |

See [ROADMAP.md](ROADMAP.md) for the phase-level development plan.

---

## Limitations and Considerations

- The application is an exploration and educational analysis tool, not a full web browser.
- Browser rendering and JavaScript execution timings are illustrative simulations, not measurements from a browser engine.
- HTTP protocol comparison uses a modeled network scenario rather than live HTTP/1.1, HTTP/2, and HTTP/3 connections.
- Failure scenarios are simulated and do not modify real network conditions.
- Real traceroute and packet capture depend on operating-system privileges and network configuration.
- Some networks block ICMP traffic or restrict DNS queries, which can affect results.
- Resource fetching is bounded to a representative sample to avoid excessive requests to target servers.
- CDN identification is limited to the detection signals and published IP ranges available to the application.
- Packet capture is subject to timing and operating-system capture limitations.

Use the application responsibly and only inspect systems and network traffic you are authorized to access.

---

## Author

**Priyanshu Lohar**

Software Engineer · AI/ML Engineer · AI Researcher

- GitHub: [@pylhr](https://github.com/pylhr)
- Website: [pylhr.com](https://pylhr.com)
- LinkedIn: [linkedin.com/in/pylhr](https://linkedin.com/in/pylhr)

Developed under **Aquilonis AI**.

---

## License

No license file was present in the supplied project archive. Unless a license is added to the repository, the project's reuse and redistribution permissions should be treated as unspecified.