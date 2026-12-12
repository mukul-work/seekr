# Seekr

A search engine built from scratch in Go: a concurrent web crawler, an inverted index in PostgreSQL ranked with BM25, and a web interface with a JSON API. It runs as a single process and uses no external search library.

> **Status:** v2.0. v1.0 was the crawler, indexer and CLI. v2 restructures the code into layers, adds BM25 ranking, a web UI and JSON API, a per-host crawl scheduler, and a test suite.

![Search results](docs/screenshot.png)

## Features

**Crawler**
- Breadth-first crawl with a pool of concurrent workers (goroutines and channels)
- **Per-host scheduling:** one queue per site, so a slow or busy site never holds up the others, with a configurable gap between requests to the same host
- `robots.txt` handling per RFC 9309, cached per site and shared by concurrent workers
- URL normalization and deduplication (fragments, default ports, tracking parameters)
- Crawl limits: maximum depth, page budget, and a host allowlist (defaults to the hosts of your seeds)
- Timeouts, response size caps, graceful shutdown on Ctrl-C, structured logs and an end-of-crawl summary

**Index and ranking**
- Tokenizer with stopword filtering, building an inverted index in PostgreSQL
- Results ranked with **BM25**, computed in SQL
- Re-crawled pages replace their old words in a single transaction
- Schema managed with versioned migrations ([goose](https://github.com/pressly/goose))

**Search interfaces**
- Web page with term highlighting and pagination
- JSON API (`/api/search`)
- Command-line search

**Engineering**
- Layered design: configuration, crawler, storage, search service, web server
- Interfaces at slow boundaries (HTTP fetching, database) so logic is tested against fakes
- Table-driven unit tests and PostgreSQL integration tests, run with the race detector
- Per-client rate limiting, security headers, and escaped output on the web server

## Architecture

```mermaid
flowchart LR
    Seeds[Seeds file] --> Crawler
    subgraph Crawl["Crawl (cmd/crawler)"]
        Crawler[Workers] <--> Frontier[Per-host frontier]
        Crawler --> Robots[robots.txt cache]
        Crawler --> Fetcher[HTTP fetcher]
        Fetcher --> Web[(Web)]
        Crawler --> Parser[Parser and tokenizer]
    end
    Parser --> DB[(PostgreSQL)]
    subgraph Serve["Search (cmd/server, cmd/search)"]
        UI[HTML page and JSON API] --> Service[Search service]
        CLI[CLI] --> Service
    end
    Service --> DB
    User((Visitor)) --> UI
```

**Crawl flow.** A seed enters the frontier. A worker takes a URL once its host is allowed to be contacted again, checks the cached `robots.txt`, fetches the page, extracts text and links, writes the page and its words to PostgreSQL, and queues the new links. Each link is normalized and checked against the depth, host and page-budget limits before it is queued.

**Search flow.** A query is tokenized with the same rules as the index. The database finds pages containing every query word, scores them with BM25, and returns one page of results plus the total count. The search service highlights the matched words and the web layer renders them.

## Getting started

### Prerequisites
- Go (see `go.mod` for the required version)
- PostgreSQL

### Setup

```bash
git clone https://github.com/mukul-work/seekr.git
cd seekr
go mod download
createdb search_engine
cp .env.example .env.local     # then set DB_URL in .env.local
```

`.env.local` is optional and never committed. The one required setting is the database URL:

```
DB_URL=postgres://USER:PASSWORD@localhost:5432/search_engine
```

Create the tables:

```bash
go run ./cmd/migrate up        # also: status, and "down --yes" to roll back one migration
```

### Crawl

Put the sites you want in a seeds file (one URL per line, `#` for comments), for example `seeds/corpus.txt`:

```bash
go run ./cmd/crawler -seeds-file=seeds/corpus.txt -max-depth=3 -max-pages=2000 -host-interval=2s
```

Press Ctrl-C once to stop cleanly. Pages already indexed are kept. The crawler logs a summary at the end (URLs seen, indexed, failed, disallowed by `robots.txt`, out of scope).

**Crawl politely.** The crawler obeys `robots.txt`, identifies itself with a `User-Agent` that links back to this repository, and waits `-host-interval` between requests to the same host. Use a longer interval for small personal sites. It does not read `Crawl-delay`, so set the interval yourself when a site asks for one.

### Search from the command line

```bash
go run ./cmd/search -n 10 goroutine
go run ./cmd/search -n 10 -page 2 goroutine channel
```

`-n` is results per page and `-page` selects the page. All query words must appear in a result.

### Run the web app

```bash
go run ./cmd/server
```

Open http://localhost:8080. The JSON API:

```bash
curl 'localhost:8080/api/search?q=goroutine&per_page=2'
```

```json
{
  "query": "goroutine",
  "page": 1,
  "per_page": 2,
  "total": 37,
  "total_pages": 19,
  "has_prev": false,
  "has_next": true,
  "results": [
    { "title": "...", "url": "https://...", "snippet": "...", "score": 4.12 }
  ]
}
```

| Endpoint | Purpose |
|---|---|
| `GET /` | search page (`?q=...&page=...`) |
| `GET /api/search` | JSON results. Parameters: `q` (required, up to 256 bytes), `page`, `per_page` (up to 50) |
| `GET /healthz` | liveness check |

Errors: `400` for invalid parameters, `429` with `Retry-After` when rate limited, `503` if a search times out (5 s), `500` for server errors (details are logged, not sent to the client).

## Configuration

Settings come from command-line flags, then environment variables, then defaults, in that order. `DB_URL` is environment-only so the password never appears in the process list. Run any command with `-h` for its flags.

**Crawler**

| Flag | Environment variable | Default | Meaning |
|---|---|---|---|
| `-seeds` | `CRAWLER_SEEDS` | none | comma-separated seed URLs |
| `-seeds-file` | `CRAWLER_SEEDS_FILE` | none | file of seed URLs (replaces `-seeds`) |
| `-workers` | `CRAWLER_WORKERS` | 10 | concurrent workers |
| `-host-interval` | `CRAWLER_HOST_INTERVAL` | 1s | minimum gap between requests to one host (0 disables) |
| `-timeout` | `CRAWLER_TIMEOUT` | 10s | timeout per HTTP request |
| `-max-page-bytes` | `CRAWLER_MAX_PAGE_BYTES` | 5 MiB | most bytes read per page |
| `-max-depth` | `CRAWLER_MAX_DEPTH` | 2 | link hops from a seed (seeds are depth 0) |
| `-max-pages` | `CRAWLER_MAX_PAGES` | 500 | most distinct URLs queued |
| `-allowed-hosts` | `CRAWLER_ALLOWED_HOSTS` | the seed hosts | hosts to stay on; an entry also allows its subdomains; `*` allows any host |
| `-log-level`, `-log-format` | `LOG_LEVEL`, `LOG_FORMAT` | info, text | `debug`/`info`/`warn`/`error`; `text`/`json` |

**Server**

| Flag | Environment variable | Default | Meaning |
|---|---|---|---|
| `-addr` | `HTTP_ADDR` | `127.0.0.1:8080` | listen address (loopback by default) |
| `-rate-limit` | `RATE_LIMIT_PER_MIN` | 60 | requests per minute per client (0 disables) |
| `-rate-burst` | `RATE_LIMIT_BURST` | 10 | requests allowed in a quick burst |
| `-trusted-proxies` | `TRUSTED_PROXIES` | none | reverse proxies whose `X-Forwarded-For` header is believed |
| `-log-level`, `-log-format` | `LOG_LEVEL`, `LOG_FORMAT` | info, text | as above |

## Design decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| One queue per host, kept in a min-heap ordered by next allowed request time; a single goroutine owns it | a busy site cannot hold up the others, and no locks are needed around the queue | spacing counts request starts, not concurrency, so a hanging host can still occupy several workers |
| One shared fetch of `robots.txt` per site (`sync.Once` per origin), with a 24 h TTL and a 5 min TTL for failures | many workers asking for one site cause one request | a `Once` cannot be reset, so expiry replaces the entry |
| Conservative URL normalization | only rules that cannot change which page is served | `http` and `https`, or trailing-slash variants, stay separate URLs |
| BM25 computed in SQL | ranking runs next to the data, with no separate index service | each query recomputes corpus statistics (a precomputed table is the fix) |
| Offset pagination with a stable tiebreak and a window-function total | the UI needs page numbers and a total, and the sort key is a computed score, which keyset pagination handles poorly | deep pages cost more, so the page number is capped at 1000 |
| Delete-then-insert of a page's words in one transaction | re-crawls drop stale words, and searches never see a half-updated page | all of a page's rows are rewritten on each crawl |
| Interfaces only at slow boundaries (fetcher, store, search service) | tests run against fakes, with no network or database | a few more types to read |
| Server-rendered HTML with `html/template`; highlighting returns text segments, never markup | output is escaped by default, and no JavaScript is needed | every search is a full page load |
| Token-bucket rate limit per client; `X-Forwarded-For` is read from the right and trusted only from configured proxies | a forged header cannot buy a fresh allowance | the limiter lives in memory, per process |

## Project structure

| Path | Purpose |
|---|---|
| `cmd/crawler/` | crawl command |
| `cmd/server/` | web server: HTML page and JSON API |
| `cmd/search/` | command-line search |
| `cmd/migrate/` | database migrations (`up`, `down`, `status`) |
| `internal/config/` | settings from flags, environment and `.env.local`, with validation |
| `internal/crawler/` | crawler, per-host frontier and scheduler, robots cache, fetcher, HTML parsing |
| `internal/urlnorm/` | URL normalization |
| `internal/indexer/` | tokenizer and word positions |
| `internal/db/` | PostgreSQL store, BM25 query, embedded SQL migrations |
| `internal/search/` | search service, pagination, highlighting |
| `internal/server/` | handlers, middleware, rate limiter, templates and static files |
| `internal/logging/` | structured logging setup |
| `internal/models/` | shared types |
| `seeds/` | seed URL lists |

## Testing

```bash
go test -race ./...
go test -race -cover ./...
```

Most tests use fakes and run anywhere. The database tests run against a real PostgreSQL and are skipped unless `TEST_DB_URL` is set. Point it at a throwaway database; each test creates and drops its own schema:

```bash
TEST_DB_URL="postgres://USER:PASSWORD@localhost:5432/search_engine_test" go test -race ./internal/db
```

## Known limitations

- Image and PDF links are fetched and then rejected, which wastes requests
- The host allowlist includes every subdomain, and there is no way to exclude one
- `Crawl-delay` is ignored, there is no backoff on 429 or 503, and a 5xx `robots.txt` result is cached for 24 hours
- The tokenizer is ASCII-only, with no stemming and no cap on word length
- Result snippets are the first 200 characters of a page, not the text around the match
- Queries match only pages containing every term, with no phrase search
- The crawl queue and visited set live in memory, so a stopped crawl cannot resume
- There is no deployment setup; the project runs locally
