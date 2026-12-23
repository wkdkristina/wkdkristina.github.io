---
layout: default
title: Bulk 301 Redirect Map Validator
---

<div class="container" style="max-width: 900px; margin: 0 auto; padding: 40px 20px;">
  <div style="margin-bottom: 30px;">
    <a href="/dev-tech-automation.html" style="text-decoration: none; color: #2563EB; font-weight: 500; display: inline-flex; align-items: center; gap: 5px;">
      ← Back to Dev &amp; Automation
    </a>
  </div>

  <header style="border-bottom: 1px solid #E2E8F0; padding-bottom: 25px; margin-bottom: 35px;">
    <span style="color: #64748B; font-family: monospace; font-size: 0.9rem; text-transform: uppercase; letter-spacing: 0.05em;">Dev &amp; Automation // Case Study</span>
    <h1 style="font-size: 2.25rem; color: #0F172A; margin-top: 5px; margin-bottom: 10px; font-weight: 700;">
      Bulk 301 Redirect Map Validator
    </h1>
  </header>

  <section style="margin-bottom: 35px;">
    <h2 style="font-size: 1.4rem; color: #0F172A; margin-bottom: 10px;">The Problem</h2>
    <p style="color: #475569; line-height: 1.65;">
      Site migrations and URL restructures live or die on redirect hygiene. Manually testing hundreds or thousands of <code>old_url → expected_new_url</code> mappings is error-prone, and a single missed rule, trailing-slash mismatch, redirect chain, or soft 404 can quietly tank organic rankings and waste crawl budget post-launch.
    </p>
  </section>

  <section style="margin-bottom: 35px;">
    <h2 style="font-size: 1.4rem; color: #0F172A; margin-bottom: 12px;">How It’s Built (Section-by-Section)</h2>
    <ul style="color: #475569; line-height: 1.65; padding-left: 20px;">
      <li style="margin-bottom: 10px;">
        <strong>1. CSV Input &amp; Normalization:</strong> Reads a standard two-column mapping file (<code>source_url</code>, <code>expected_url</code>) and normalizes trailing whitespace so comparisons don't throw false mismatches.
      </li>
      <li style="margin-bottom: 10px;">
        <strong>2. Hop-by-Hop Redirect Tracer (<code>validate_redirect</code>):</strong> Sends requests with <code>allow_redirects=True</code>, records the full status history (<code>301</code>, <code>302</code>, <code>307</code>, <code>308</code>), counts total hops, and captures the final landing URL and status code.
      </li>
      <li style="margin-bottom: 10px;">
        <strong>3. Automated Pass/Fail Logic:</strong> Flags each row as <code>PASS</code> (clean single-hop <code>301 → 200</code> to the exact target), <code>CHAIN</code> (more than one hop), <code>TEMP_REDIRECT</code> (<code>302</code>/<code>307</code>), <code>MISMATCH</code> (wrong destination), or <code>ERROR</code> (4xx/5xx/timeout).
      </li>
      <li style="margin-bottom: 10px;">
        <strong>4. QA Report Export:</strong> Writes an actionable CSV sorted for quick triage in Excel or Sheets and prints a pass/fail summary straight to the terminal.
      </li>
    </ul>
  </section>

  <section id="source-code" style="margin-bottom: 35px;">
    <h2 style="font-size: 1.4rem; color: #0F172A; margin-bottom: 15px;">Python Implementation</h2>

    {% highlight python %}
import csv
from concurrent.futures import ThreadPoolExecutor, as_completed
from datetime import datetime
import requests

# Audit configuration
INPUT_FILE = "redirect_map.csv"  # Columns: source_url, expected_url
OUTPUT_FILE = f"redirect_qa_{datetime.now().strftime('%Y-%m-%d')}.csv"
TIMEOUT = 10
MAX_WORKERS = 5
HEADERS = {"User-Agent": "Mozilla/5.0 (compatible; RedirectValidator/1.0)"}

def validate_redirect(source_url: str, expected_url: str) -> dict:
    try:
        resp = requests.get(
            source_url, headers=HEADERS, timeout=TIMEOUT, allow_redirects=True
        )
        hops = len(resp.history)
        initial_status = resp.history[0].status_code if resp.history else resp.status_code
        chain = " | ".join(f"{r.status_code}->{r.url}" for r in resp.history)

        # Classify redirect health for rapid post-launch triage
        if resp.status_code != 200:
            result = "ERROR"
        elif resp.url.rstrip("/") != expected_url.rstrip("/"):
            result = "MISMATCH"
        elif hops == 1 and initial_status == 301:
            result = "PASS"
        elif hops > 1:
            result = "CHAIN"
        elif initial_status in (302, 307):
            result = "TEMP_REDIRECT"
        else:
            result = "REVIEW"

        return {
            "source_url": source_url,
            "expected_url": expected_url,
            "final_url": resp.url,
            "initial_status": initial_status,
            "final_status": resp.status_code,
            "hops": hops,
            "result": result,
            "redirect_chain": chain,
            "error": "",
        }
    except requests.RequestException as e:
        return {
            "source_url": source_url,
            "expected_url": expected_url,
            "final_url": "",
            "initial_status": "ERR",
            "final_status": "ERR",
            "hops": 0,
            "result": "ERROR",
            "redirect_chain": "",
            "error": str(e),
        }

def main():
    with open(INPUT_FILE, mode="r", encoding="utf-8-sig") as f:
        rows = [
            (r["source_url"].strip(), r["expected_url"].strip())
            for r in csv.DictReader(f)
            if r.get("source_url") and r.get("expected_url")
        ]

    results = []
    with ThreadPoolExecutor(max_workers=MAX_WORKERS) as executor:
        futures = [executor.submit(validate_redirect, src, exp) for src, exp in rows]
        for future in as_completed(futures):
            results.append(future.result())

    fieldnames = [
        "source_url", "expected_url", "final_url", "initial_status",
        "final_status", "hops", "result", "redirect_chain", "error"
    ]
    with open(OUTPUT_FILE, mode="w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=fieldnames)
        writer.writeheader()
        writer.writerows(results)

    counts = {}
    for r in results:
        counts[r["result"]] = counts.get(r["result"], 0) + 1
    print(f"Validated {len(results)} redirects -> {counts}")

if __name__ == "__main__":
    main()
{% endhighlight %}
  </section>

  <section style="border-top: 1px solid #E2E8F0; padding-top: 25px;">
    <h2 style="font-size: 1.4rem; color: #0F172A; margin-bottom: 10px;">SEO Impact &amp; Stack</h2>
    <p style="color: #475569; line-height: 1.65; margin-bottom: 12px;">
      Turns launch-day redirect QA into a repeatable automated gate—catching multi-hop chains, accidental 302s, and destination mismatches before link equity or rankings take a hit.
    </p>
    <p style="color: #0F172A; font-family: monospace; font-size: 0.9rem; margin: 0;">
      <strong>Tech Stack:</strong> Python · requests · concurrent.futures · csv
    </p>
  </section>
</div>
