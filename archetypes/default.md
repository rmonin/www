---
title: '{{ replace .File.ContentBaseName "-" " " | title }}'
date: {{ .Date | time.Format "2006-01-02" }}
stage: seedling
category: Other
---
