import html
import urllib.request
import xml.etree.ElementTree as ET
from datetime import datetime, timezone
from email.utils import parsedate_to_datetime
from pathlib import Path

ATOM = "{http://www.w3.org/2005/Atom}"
WEB = ("http://", "https://")


def when(text):
    for parse in (datetime.fromisoformat, parsedate_to_datetime):
        try:
            date = parse(text.strip().replace("Z", "+00:00"))
            return date if date.tzinfo else date.replace(tzinfo=timezone.utc)
        except (AttributeError, TypeError, ValueError):
            pass
    return datetime(1970, 1, 1, tzinfo=timezone.utc)


def read(url):
    request = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0 (chapter-tracker)"})
    with urllib.request.urlopen(request, timeout=30) as response:
        root = ET.fromstring(response.read().strip())
    channel = root.find("channel")
    if channel is not None:  # RSS
        novel = channel.findtext("title") or url
        for item in channel.findall("item"):
            yield (when(item.findtext("pubDate")), novel,
                   item.findtext("title") or "", (item.findtext("link") or "").strip())
    else:  # Atom
        novel = root.findtext(ATOM + "title") or url
        for entry in root.findall(ATOM + "entry"):
            link = next((a.get("href", "") for a in entry.findall(ATOM + "link")
                         if a.get("rel", "alternate") == "alternate"), "")
            date = entry.findtext(ATOM + "published") or entry.findtext(ATOM + "updated")
            yield when(date), novel, entry.findtext(ATOM + "title") or "", link


PAGE = """<!doctype html>
<html lang="ar" dir="rtl">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta http-equiv="refresh" content="900">
<title>جديد الروايات</title>
<link href="https://fonts.googleapis.com/css2?family=Amiri:wght@700&family=Tajawal&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light dark}
body{margin:auto;max-width:640px;padding:16px;font:16px/1.7 Tajawal,sans-serif;background:light-dark(#eef1f4,#101826);color:light-dark(#17243a,#e8edf5)}
h1{font:700 2.2rem Amiri,serif;border-bottom:3px double}
input{width:100%;box-sizing:border-box;font:inherit;padding:8px 12px}
a{display:block;margin:8px 0;padding:8px 12px;text-decoration:none;color:inherit;border-inline-start:5px solid #8893a5;background:light-dark(#fff,#18233a)}
a:visited{color:#7d889a}
a.new{border-color:#d93a55}
a b{display:block;font:700 1.3rem Amiri,serif}
[hidden]{display:none}
</style>
<h1>جديد الروايات</h1>
<input id="q" type="search" placeholder="ابحث عن رواية أو فصل">
<p>__NOTE__</p>
<main>__ROWS__</main>
<script>
const links = [...document.querySelectorAll("main a")];
for (const a of links)
  if (Date.now() / 1000 - a.dataset.t < 259200) {
    a.classList.add("new");
    a.querySelector("small").append("، جديد");
  }
document.getElementById("q").oninput = e => {
  const q = e.target.value.trim().toLowerCase();
  for (const a of links) a.hidden = !a.textContent.toLowerCase().includes(q);
};
</script>
"""

items, failed = [], 0
for line in Path("feeds.txt").read_text(encoding="utf-8-sig").splitlines():
    url = line.strip()
    if url.startswith(WEB):
        try:
            items += list(read(url))
        except Exception as error:
            failed += 1
            print("failed:", url, error)

items.sort(key=lambda item: item[0], reverse=True)
rows = "".join(
    f'<a href="{html.escape(link)}" data-t="{int(date.timestamp())}" target="_blank" rel="noopener">'
    f"<b>{html.escape(novel)}</b>{html.escape(title)} <small>{date:%Y-%m-%d}</small></a>"
    for date, novel, title, link in items[:500]
    if link.startswith(WEB)
)
note = f"تعذر جلب {failed} من الروابط، راجع سجل Actions." if failed else ""
empty = "<p>لا توجد فصول بعد. أضف روابط RSS إلى ملف feeds.txt</p>"

Path("site").mkdir(exist_ok=True)
Path("site/index.html").write_text(
    PAGE.replace("__NOTE__", note).replace("__ROWS__", rows or empty), encoding="utf-8")
# ضع رابط RSS لكل رواية في سطر مستقل، والأسطر التي تبدأ بـ # تُتجاهل
# ابحث عن زر RSS في صفحة الرواية
# في مواقع ووردبريس أضف /feed/ بعد رابط تصنيف الرواية، مثل:
# https://example.com/category/novel-name/feed/
name: update
on:
  schedule:
    - cron: "7,37 * * * *"
  push:
  workflow_dispatch:
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: pages
jobs:
  build:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deploy.outputs.page_url }}
    steps:
      - uses: actions/checkout@v7
      - run: python3 build.py
      - uses: actions/upload-pages-artifact@v5
        with:
          path: site
      - id: deploy
        uses: actions/deploy-pages@v5
