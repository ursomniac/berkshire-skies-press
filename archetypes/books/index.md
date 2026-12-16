---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
draft: true            # delete this line when the book is ready to show
subtitle: ""
author: "Bob Donahue"
description: ""
status: "In preparation"
publication_date: ""   # "YYYY-MM-DD" once the date is fixed
pages: 0
pages_final: false     # true once the page count is exact
cover: "cover.jpg"
running: ""      # year-sequence; shown as BSP-27-001
sample_chapter: ""     # e.g. "sample-chapter.pdf" in this folder; adds a link on the home page card

formats:
  - type: "Paperback"
    schema_format: "Paperback"
    price: "TBA"
    isbn: ""             # 13-digit ISBN once assigned
    retailers: []        # when on sale, replace [] with entries like:
    #  - name: "Buy from <store name>"
    #    url: "https://..."
  - type: "eBook"
    schema_format: "EBook"
    price: "TBA"
    isbn: ""
    retailers: []

chapters:              # contents list; one entry per chapter, numbered automatically
  - title: "Chapter title"
    summary: "One short descriptive phrase."

extras:
  - label: "Media & Press Kit (PDF)"
    file: "press-kit.pdf"
    note: "Press one-sheet, high-res cover art, and virtual talk topics"
  - label: "Sample Chapter (PDF)"
    file: "sample-chapter.pdf"
    note: "Preview excerpt"
---

One-paragraph description of the book.
