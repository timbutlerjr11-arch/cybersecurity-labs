# LAB-001 | Client-Server Basics

| | |
| --- | --- |
| **Category** | Networking and Web Communication |
| **Platform** | TryHackMe |
| **Difficulty** | Beginner |
| **Date** | December 10, 2026 |

## Objective

Develop a practical understanding of client-server architecture, HTTP communication, network ports and web resource retrieval.

## Tools and Environment

- Ubuntu virtual machine
- Firefox Web Browser
- Browser Developer Tools
- Network inspection panel
- HTTP demonstration server

## Practical Activities

- Accessed a web server through a virtualized Linux environment.
- Navigated to `http://httpdemo.local:8080`.
- Used Firefox Developer Tools to inspect HTTP network traffic.
- Examined HTTP GET requests and response headers.
- Accessed individual website resources, including CSS files.
- Identified the scheme, host and path of a URL.
- Observed browser caching behavior.

## Technical Findings

| Resource | Method | Status |
| --- | --- | --- |
| Main webpage (`/`) | GET | 304 |
| `style.css` | GET | 200 |
| `script.js` | GET | 200 |
| `favicon.ico` | GET | Not confirmed |

- The 304 status code indicated that the browser could reuse its cached version of the requested resource.
- The 200 status codes indicated successful responses.
- Loading a single webpage can generate multiple HTTP requests.

## Key Concepts

- Client-server architecture
- HTTP and HTTPS
- IP addressing
- Network ports
- HTTP GET requests
- Request and response headers
- HTTP status codes
- URL structure
- Browser caching

## Cybersecurity Applications

Understanding HTTP communication supports web traffic analysis, network troubleshooting, phishing investigations and web application security assessments.

## Skills Demonstrated

- Browser-based network traffic inspection
- HTTP response interpretation
- Web resource identification
- URL analysis
- Basic Linux environment navigation

## Reflection

This lab helped me understand the communication occurring behind a webpage rather than simply interacting with its visual interface. I gained practical exposure to inspecting network requests and interpreting server responses.

## Evidence

Screenshots of the HTTP GET demonstration, Network panel and HTTP response headers. Upload pending.

---

[Back to lab index](../../README.md)
