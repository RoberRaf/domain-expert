# LLM Wiki


A personal knowledge base maintained by Claude Code.


## Purpose


This wiki is a structured, interlinked knowledge base for buildin a valid and verified knowledge about economy in general, and qtar economy specifically.
Claude maintains the wiki. The human curates sources, asks questions, and guides the analysis.


## Folder structure


```
raw/          -- source documents (immutable -- never modify these)
wiki/         -- markdown pages maintained by Claude
wiki/index.md -- table of contents for the entire wiki
wiki/log.md   -- append-only record of all operations
```


## Ingest workflow


When the user adds a new source to `raw/` and asks you to ingest it, use `ingest-source` skill.

## Lint


When the user asks you to lint or audit the wiki, use `ingest-source` skill.


## Question answering


When the user asks a question about the wiki subject (economy - Qatar economy) use `question-answer` skill.



