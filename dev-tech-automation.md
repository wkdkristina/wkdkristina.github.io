---
layout: default
title: Dev/Technical Automation
---

<h1>Dev & Automation</h1>

<p>Strategy is only as strong as the systems that execute it. My approach to development and automation focuses on eliminating repetitive manual bottlenecks by building lightweight Python scripts, API pipelines, and repeatable audit tools that keep technical SEO, reporting, and content workflows fast and accurate.</p>

<div style="display: flex; flex-wrap: wrap; align-items: center; gap: 40px; margin: 40px 0;">

  <div style="flex: 1; min-width: 300px; text-align: center;">
    <div style="background-color: #FFFFFF; border: 1px solid #E2E8F0; border-radius: 12px; padding: 25px; box-shadow: 0 4px 15px rgba(0,0,0,0.05);">
      <img src="/assets/images/py-automation.webp" 
           alt="Technical Automation Workflow Visualization" 
           style="width: 100%; height: auto; display: block; margin: 0 auto;">
    </div>
    <p style="font-size: 0.75rem; color: #64748B; margin-top: 12px; font-style: italic;">
      Conceptual Visualization: Automated SEO & Data Pipeline Architecture
    </p>
  </div>

  <div style="flex: 2; min-width: 320px;">
    <h2 style="margin-top: 0;">Dev & Automation Capability Matrix</h2>
    <p>I bridge the gap between SEO strategy and engineering by building custom scripts and automated workflows tailored to real-world marketing and site ops problems.</p>
    <h3 style="margin-bottom: 5px;">Core Languages & Web</h3>
    <p style="margin-top: 0; color: #475569;">Python | SQL | HTML5 | CSS3 | JSON / JSON-LD Schema | Markdown / Jekyll</p>
    <h3 style="margin-bottom: 5px;">Automation & Scripting</h3>
    <p style="margin-top: 0; color: #475569;">XML Parsing | Concurrent HTTP Audits | Bulk CSV Processing | Regex Redirect Mapping | API Data Extraction</p>
    <h3 style="margin-bottom: 5px;">AI & Agentic Workflows</h3>
    <p style="margin-top: 0; color: #475569;">Prompt Architecture | Multi-Agent Concepts | Human-in-the-Loop QA | LLM Output Validation</p>
    <h3 style="margin-bottom: 5px;">Version Control & Tooling</h3>
    <p style="margin-top: 0; color: #475569;">Git & GitHub | GitHub Pages | VS Code | Google Search Console API | Screaming Frog CLI / Exports</p>
  </div>

</div>

<h2>Automation Deep-Dives</h2>

<p><b>Automated Technical Auditing</b></p>
<p>Enterprise crawlers are great, but sometimes you don't need to spin up a heavy desktop crawl just to answer one urgent question. I build targeted Python utilities; like recursive XML sitemap checkers and bulk meta tag auditors—that run in minutes, catch broken links or redirect chains early, and drop clean, spreadsheet-ready CSVs straight into the team's workflow.</p>

<p><b>Repeatable Data Pipelines</b></p>
<p>Manual copy-pasting between Search Console, analytics exports, and spreadsheets is where errors creep in. I automate data ingestion and transformation using Python and API connectors so reporting stays consistent, timestamped, and ready for visualization without weekly manual cleanup.</p>

<p><b>AI-Assisted Search & Content Ops</b></p>
<p>Rather than treating AI as a black-box content generator, I integrate it into structured workflows—handling bulk keyword intent clustering, competitive gap checks, and schema validation while keeping human review firmly in the loop for accuracy and brand voice.</p>

<h3 style="margin-top: 40px;">Automation in Action</h3>
<p>Lightweight, readable code built to solve everyday technical SEO headaches—no bloated frameworks required.</p>

<style>
  .highlight, pre {
    background-color: #0F172A !important; /* Slate Dark */
    color: #F8FAFC !important;            /* Off-White Text */
    padding: 20px;
    border-radius: 8px;
    overflow-x: auto;
    font-family: 'Fira Code', Consolas, Monaco, monospace;
    font-size: 0.9rem;
    line-height: 1.5;
    box-shadow: inset 0 2px 4px rgba(0,0,0,0.1);
  }

  .highlight .c, .highlight .c1 {
    color: #64748B !important; /* Muted slate comment color */
    font-style: italic;
  }
</style>

<h3>Recursive XML Sitemap Status Check (Python)</h3>

{% highlight python %}
import xml.etree.ElementTree as ET
import requests

def fetch_sitemap_urls(sitemap_url, seen=None):
    seen = seen or set()
    if sitemap_url in seen:
        return []
    seen.add(sitemap_url)

    resp = requests.get(sitemap_url, timeout=10)
    resp.raise_for_status()
    root = ET.fromstring(resp.content)
    ns = {"sm": root.tag.split("}")[0].strip("{")} if "}" in root.tag else {}

    if root.tag.endswith("sitemapindex"):
        locs = root.findall(".//sm:sitemap/sm:loc", ns) if ns else root.findall(".//sitemap/loc")
        return [u for loc in locs if loc.text for u in fetch_sitemap_urls(loc.text.strip(), seen)]

    locs = root.findall(".//sm:url/sm:loc", ns) if ns else root.findall(".//url/loc")
    return [loc.text.strip() for loc in locs if loc.text]
{% endhighlight %}