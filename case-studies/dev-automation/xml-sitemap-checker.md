---
layout: default
title: XML Sitemap Checker
---

<div class="container" style="max-width: 900px; margin: 0 auto; padding: 40px 20px;">
  <div style="margin-bottom: 30px;">
    <a href="/dev-tech-automation.html" style="text-decoration: none; color: #2563EB; font-weight: 500; display: inline-flex; align-items: center; gap: 5px;">
      ← Back to Dev &amp; Automation
    </a>
  </div>

  <header style="border-bottom: 1px solid #E2E8F0; padding-bottom: 25px; margin-bottom: 35px;">
    <span style="color: #64748B; font-family: monospace; font-size: 0.9rem; text-transform: uppercase; letter-spacing: 0.05em;">Dev &amp; Automation // Case Study</span>
    <h1 style="font-size: 2.25rem; color: #0F172A; margin-top: 5px; margin-bottom: 15px; font-weight: 700;">
      Automated XML Sitemap &amp; Redirect Auditor
    </h1>
    <p style="color: #475569; font-size: 1.1rem; line-height: 1.6; margin: 0;">
      A lightweight Python workflow that recursively parses XML sitemaps and sitemap index files, checks live HTTP status codes and redirect chains concurrently, and exports a spreadsheet-ready CSV for crawl hygiene and post-migration QA.
    </p>
  </header>

  <section style="margin-bottom: 35px;">
    <h2 style="font-size: 1.4rem; color: #0F172A; margin-bottom: 10px;">The Problem</h2>
    <p style="color: #475569; line-height: 1.65;">
      Manual sitemap spot-checks don't scale, and heavy desktop crawlers can be overkill when you need a fast pre-flight check on what you're actively feeding search engines. Dead pages (<code>404</code>s) and redirect hops (<code>301</code>/<code>302</code>s) inside an XML sitemap waste crawl budget and dilute canonical signals.
    </p>
  </section>

  <section style="margin-bottom: 35px;">
    <h2 style="font-size: 1.4rem; color: #0F172A; margin-bottom: 12px;">How It’s Built (Section-by-Section)</h2>
    <ul style="color: #475569; line-height: 1.65; padding-left: 20px;">
      <li style="margin-bottom: 10px;">
        <strong>1. Configuration &amp; Politeness:</strong> Centralizes the target sitemap URL, request timeout, custom <code>User-Agent</code>, capped thread pool (<code>MAX_WORKERS = 5</code>), and date-stamped CSV output filename so audits stay repeatable without hammering live hosts.
      </li>
      <li style="margin-bottom: 10px;">
        <strong>2. Recursive Sitemap Parser (<code>fetch_sitemap_urls</code>):</strong> Handles XML namespaces automatically, distinguishes <code>sitemapindex</code> from <code>urlset</code>, recurses into child sitemaps, and tracks visited URLs in a <code>seen</code> set to prevent circular loops.
      </li>
      <li style="margin-bottom: 10px;">
        <strong>3. HTTP Status &amp; Redirect Checker (<code>check_url</code>):</strong> Follows redirects while recording initial and final status codes, full hop chains, and request errors without aborting the batch.
      </li>
      <li style="margin-bottom: 10px;">
        <strong>4. Concurrent Execution &amp; Export:</strong> Deduplicates URLs in order, runs checks via <code>ThreadPoolExecutor</code>, exports a CSV for Excel, Sheets, or Looker Studio, and prints a quick terminal summary of clean <code>200</code>s, redirects, and errors.
      </li>
    </ul>
  </section>

  <section id="source-code" style="margin-bottom: 35px;">
    <h2 style="font-size: 1.4rem; color: #0F172A; margin-bottom: 15px;">Python Implementation</h2>

    {% highlight python %}
import csv
import xml.etree.ElementTree as ET
from concurrent.futures import ThreadPoolExecutor, as_completed
from datetime import datetime
import requests

# Audit configuration & polite concurrency limits
SITEMAP_URL = "https://example.com/sitemap.xml"
TIMEOUT = 10
MAX_WORKERS = 5
HEADERS = {"User-Agent": "Mozilla/5.0 (compatible; SEOSitemapChecker/1.0)"}
OUTPUT_FILE = f"sitemap_audit_{datetime.now().strftime('%Y-%m-%d')}.csv"

# Recursively collect URLs from sitemap indexes and leaf urlsets
def fetch_sitemap_urls(sitemap_url: str, seen: set | None = None) -> list[str]:
    seen = set() if seen is None else seen
    if sitemap_url in seen:
        return []
    seen.add(sitemap_url)

    resp = requests.get(sitemap_url, headers=HEADERS, timeout=TIMEOUT)
    resp.raise_for_status()
    root = ET.fromstring(resp.content)

    # Extract XML namespace dynamically for CMS/plugin variations
    ns = {"sm": root.tag.split("}")[0].strip("{")} if "}" in root.tag else {}
    tag_name = root.tag.split("}")[-1]

    urls = []
    if tag_name == "sitemapindex":
        locs = root.findall(".//sm:sitemap/sm:loc", ns) if ns else root.findall(".//sitemap/loc")
        for loc in locs:
            if loc.text:
                urls.extend(fetch_sitemap_urls(loc.text.strip(), seen))
    elif tag_name == "urlset":
        locs = root.findall(".//sm:url/sm:loc", ns) if ns else root.findall(".//url/loc")
        for loc in locs:
            if loc.text:
                urls.append(loc.text.strip())
    return urls

# Inspect live status codes, redirect chains, and transport errors
def check_url(url: str) -> dict:
    try:
        resp = requests.get(url, headers=HEADERS, timeout=TIMEOUT, allow_redirects=True)
        history = [f"{r.status_code}->{r.url}" for r in resp.history]
        initial_status = resp.history[0].status_code if resp.history else resp.status_code
        return {
            "sitemap_url": url,
            "initial_status": initial_status,
            "final_status": resp.status_code,
            "redirected": "YES" if resp.history else "NO",
            "final_url": resp.url if resp.history else "",
            "redirect_chain": " | ".join(history),
            "error": "",
        }
    except requests.RequestException as e:
        return {
            "sitemap_url": url,
            "initial_status": "ERR",
            "final_status": "ERR",
            "redirected": "NO",
            "final_url": "",
            "redirect_chain": "",
            "error": str(e),
        }

def main():
    urls = list(dict.fromkeys(fetch_sitemap_urls(SITEMAP_URL)))
    results = []

    with ThreadPoolExecutor(max_workers=MAX_WORKERS) as executor:
        futures = {executor.submit(check_url, url): url for url in urls}
        for future in as_completed(futures):
            results.append(future.result())

    fieldnames = [
        "sitemap_url", "initial_status", "final_status",
        "redirected", "final_url", "redirect_chain", "error"
    ]
    with open(OUTPUT_FILE, "w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=fieldnames)
        writer.writeheader()
        writer.writerows(results)

    ok_count = sum(1 for r in results if r["final_status"] == 200 and r["redirected"] == "NO")
    redir_count = sum(1 for r in results if r["redirected"] == "YES")
    err_count = sum(1 for r in results if r["final_status"] not in (200, "ERR") and r["redirected"] == "NO" or r["final_status"] == "ERR")
    print(f"Audited {len(results)} URLs -> 200 OK: {ok_count} | Redirects: {redir_count} | Issues/Errors: {err_count}")

if __name__ == "__main__":
    main()
{% endhighlight %}
  </section>

  <section style="border-top: 1px solid #E2E8F0; padding-top: 25px;">
    <h2 style="font-size: 1.4rem; color: #0F172A; margin-bottom: 10px;">SEO Impact &amp; Stack</h2>
    <p style="color: #475569; line-height: 1.65; margin-bottom: 12px;">
      Turns sitemap hygiene into a repeatable post-deploy or migration gate—catching redirects, dead URLs, and stalled endpoints before Search Console reports lag behind.
    </p>
    <p style="color: #0F172A; font-family: monospace; font-size: 0.9rem; margin: 0;">
      <strong>Tech Stack:</strong> Python · requests · xml.etree.ElementTree · concurrent.futures · csv
    </p>
  </section>
</div>