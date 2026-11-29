# NSLSolver

**NSLSolver is a captcha and bot-protection solving API for developers and AI agents. It solves Cloudflare Turnstile, Cloudflare Challenge, reCAPTCHA v3, Kasada and Akamai from $0.80 per 1,000 solves.**

[Website](https://nslsolver.com) · [Docs](https://docs.nslsolver.com) · [Pricing](https://nslsolver.com/pricing) · [Status](https://nslsolver.com/status) · [Discord](https://discord.gg/A6HuxJamsd) · [Telegram](https://t.me/NSLSolver)

| Service | Returns | Avg. time | Price / 1,000 |
|---|---|---|---|
| [Cloudflare Turnstile](https://nslsolver.com/solutions/cloudflare-turnstile) | token | ~250 ms | $0.80 |
| [Cloudflare Challenge](https://nslsolver.com/solutions/cloudflare-challenge) | `cf_clearance` cookie | ~2.5 s | $1.00 |
| [reCAPTCHA v3 / Enterprise](https://nslsolver.com/solutions/recaptcha-v3) | token | ~4.5 s | $1.00 |
| [Kasada](https://nslsolver.com/solutions/kasada) | `x-kpsdk-*` headers | ~6 s | $1.50 |
| [Akamai Bot Manager](https://nslsolver.com/solutions/akamai) (beta) | `_abck` cookies | ~9 s | $2.00 |

Only successful solves are billed. Verify your email and get 100 free solves.

## Official libraries

| | Install |
|---|---|
| [Python](https://github.com/NSLSolver/NSLSolver-SDK-Python) | `pip install nslsolver` |
| [Node.js / TypeScript](https://github.com/NSLSolver/NSLSolver-SDK-Javascript) | `npm install nslsolver` |
| [Go](https://github.com/NSLSolver/NSLSolver-SDK-Golang) | `go get github.com/NSLSolver/NSLSolver-SDK-Golang` |
| [PHP](https://github.com/NSLSolver/NSLSolver-SDK-PHP) | `composer require nslsolver/nslsolver` |
| [Java](https://github.com/NSLSolver/NSLSolver-SDK-Java) | `com.nslsolver:nslsolver-java` |
| [C# / .NET](https://github.com/NSLSolver/NSLSolver-SDK-CSharp) | `dotnet add package NSLSolver` |
| [Rust](https://github.com/NSLSolver/NSLSolver-SDK-Rust) | `cargo add nslsolver` |

## For AI agents: MCP server

[NSLSolver-MCP](https://github.com/NSLSolver/NSLSolver-MCP) lets Claude Code, Claude Desktop, Cursor, VS Code and Windsurf agents solve captchas on their own.

```bash
claude mcp add nslsolver -e NSLSOLVER_API_KEY=YOUR_API_KEY -- npx -y nslsolver-mcp
```

Setup for every client: [nslsolver.com/mcp](https://nslsolver.com/mcp)
