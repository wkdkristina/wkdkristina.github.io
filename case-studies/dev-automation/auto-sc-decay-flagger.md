---
layout: default
title: Automated Search Console Decay & Anomaly Flagger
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
      Automated Search Console Decay &amp; Anomaly Flagger
    </h1>
  </header>

  <section style="margin-bottom: 35px;">
    <h2 style="font-size: 1.4rem; color: #0F172A; margin-bottom: 10px;">The Problem</h2>
    <p style="color: #475569; line-height: 1.65;">
      Waiting for a quarterly traffic audit to spot slipping pages means losing months of compounding organic clicks. Manually comparing two Search Console date exports in spreadsheets is tedious, prone to VLOOKUP breaks, and buries meaningful declines under low-volume noise.
    </p>
  </section>

  <section style="margin-bottom: 35px;">
    <h2 style="font-size: 1.4rem; color: #0F172A; margin-bottom: 12px;">How It’s Built (Section-by-Section)</h2>
    <ul style="color: #475569; line-height: 1.65; padding-left: 20px;">
      <li style="margin-bottom: 10px;">
        <strong>1. Period-over-Period Merge:</strong> Loads two Google Search Console page-level exports (<code>prev_period.csv</code> and <code>curr_period.csv</code>) with <code>pandas</code> and outer-joins them on the URL so dropped and newly appearing pages are both preserved.
      </li>
      <li style="margin-bottom: 10px;">
        <strong>2. Delta &amp; Percent-Change Calculation:</strong> Computes raw click change, impression change, CTR shift, and average position delta while safely handling zero-division cases.
      </li>
      <li style="margin-bottom: 10px;">
        <strong>3. Noise Filtering &amp; Severity Tiering:</strong> Ignores micro-pages below a configurable minimum baseline (<code>MIN_PREV_CLICKS</code>) and assigns each URL a clear triage tag: <code>CRITICAL_DECAY</code>, <code>WATCHLIST</code>, <code>CTR_DROP</code>, <code>RANK_SLIP</code>, or <code>STABLE</code>.
      </li>
      <li style="margin-bottom: 10px;">
        <strong>4. Prioritized CSV Output:</strong> Sorts the worst absolute click losses to the top so editorial and SEO teams immediately know which URLs to refresh first.
      </li>
    </ul>
  </section>

  <section id="source-code" style="margin-bottom: 35px;">
    <h2 style="font-size: 1.4rem; color: #0F172A; margin-bottom: 15px;">Python Implementation</h2>

    {% highlight python %}
from datetime import datetime
import pandas as pd

# Audit configuration
PREV_FILE = "gsc_prev_90d.csv"   # Columns: Top pages, Clicks, Impressions, CTR, Position
CURR_FILE = "gsc_curr_90d.csv"
OUTPUT_FILE = f"decay_triage_{datetime.now().strftime('%Y-%m-%d')}.csv"
MIN_PREV_CLICKS = 50             # Ignore low-volume noise

def load_gsc_export(path: str, suffix: str) -> pd.DataFrame:
    df = pd.read_csv(path)
    df.columns = [c.strip().lower().replace(" ", "_") for c in df.columns]
    url_col = "top_pages" if "top_pages" in df.columns else "page"
    df = df.rename(columns={url_col: "url"})

    # Strip '%' sign from CTR exports if present
    if df["ctr"].dtype == object:
        df["ctr"] = df["ctr"].str.replace("%", "", regex=False).astype(float)

    keep = ["url", "clicks", "impressions", "ctr", "position"]
    df = df[keep].copy()
    return df.rename(columns={c: f"{c}_{suffix}" for c in keep if c != "url"})

def classify_row(row: pd.Series) -> str:
    if row["clicks_pct_chg"] <= -30:
        return "CRITICAL_DECAY"
    if row["clicks_pct_chg"] <= -15:
        return "WATCHLIST"
    if row["pos_delta"] >= 2.0:
        return "RANK_SLIP"
    if row["impressions_curr"] >= row["impressions_prev"] * 0.9 and row["ctr_delta"] <= -1.0:
        return "CTR_DROP"
    return "STABLE"

def main():
    prev_df = load_gsc_export(PREV_FILE, "prev")
    curr_df = load_gsc_export(CURR_FILE, "curr")

    merged = pd.merge(prev_df, curr_df, on="url", how="outer").fillna(0)
    merged = merged[merged["clicks_prev"] >= MIN_PREV_CLICKS].copy()

    merged["clicks_delta"] = merged["clicks_curr"] - merged["clicks_prev"]
    merged["clicks_pct_chg"] = (merged["clicks_delta"] / merged["clicks_prev"] * 100).round(1)
    merged["ctr_delta"] = (merged["ctr_curr"] - merged["ctr_prev"]).round(2)
    # Positive pos_delta means average ranking worsened (higher number = lower on SERP)
    merged["pos_delta"] = (merged["position_curr"] - merged["position_prev"]).round(2)

    merged["status"] = merged.apply(classify_row, axis=1)
    merged = merged.sort_values(by="clicks_delta", ascending=True)

    merged.to_csv(OUTPUT_FILE, index=False)
    print(f"Flagged {len(merged)} URLs -> {merged['status'].value_counts().to_dict()}")

if __name__ == "__main__":
    main()
{% endhighlight %}
  </section>

  <section style="border-top: 1px solid #E2E8F0; padding-top: 25px;">
    <h2 style="font-size: 1.4rem; color: #0F172A; margin-bottom: 10px;">SEO Impact &amp; Stack</h2>
    <p style="color: #475569; line-height: 1.65; margin-bottom: 12px;">
      Replaces manual spreadsheet diffing with a repeatable weekly or monthly triage gate—separating true content decay, ranking slips, and snippet/CTR drops so refresh bandwidth goes strictly to high-value pages.
    </p>
    <p style="color: #0F172A; font-family: monospace; font-size: 0.9rem; margin: 0;">
      <strong>Tech Stack:</strong> Python · pandas · Google Search Console Exports · csv
    </p>
  </section>
</div>
