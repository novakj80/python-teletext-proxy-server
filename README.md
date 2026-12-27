# HTTP Proxy Server for Czech TV Teletext (Legacy Devices)

[Česká verze: README.cs.md](README.cs.md)

## Goal

TThe goal of this project is to make Czech TV Teletext accessible on legacy mobile
devices and other limited environments over plain HTTP. It is an HTTP proxy server
implemented in Python without any third-party dependencies. The server fetches
teletext data from Czech TV's HbbTV and web APIs and renders pages in simple textual formats.

## Supported formats

The server detects and selects a format suitable for the client device
based on the `Accept` header. You can override detection
and choose file format by appending its suffix to the URL path.

|   Format   | URL suffix |
|------------|------------|
|    HTML    |   `.html`  |
|    WML     |   `.wml`   |
| Plain text |   `.txt`   |

## Running the server

**Python 3.9+** is required to run the server.

1. Clone this repository or download and unpack the ZIP archive.
2. Run `python server.py [port_number]`

On Windows, you can also double-click `server.py`, enter a port number, and press Enter.

The server will be accessible at `http://[computer_address]:[port_number]`.
To stop the server, press `Ctrl+C` or close the console window.

## Architecture & implementation overview

* Standalone HTTP proxy server built on top of Python's `http.server` (no frameworks)
* Combines data from two independent upstream JSON APIs with graceful failover logic
* In-memory API response caching (300s TTL) with error caching and conditional
  revalidation (`ETag` / `If-None-Match`, `If-Modified-Since`, `304 Not Modified`)
* Content-negotiated renderer plugins ranked by specificity
* Bandwidth optimization via `gzip` compression (`Vary: Accept-Encoding`) and minimal markup
