# Contributing

Thanks for helping keep this map useful.

- One project per pull request.
- Link the canonical public URL. GitHub repositories should point to the source maintained by the project, not a mirror or repost.
- Describe the memory mechanism in one concrete sentence: what is written, retrieved, updated or forgotten.
- State one limitation — deployment model, research-only status, missing benchmark or maintenance risk.
- Add or update the entry in `data/catalog.json`, then run:

```bash
python scripts/build.py
python scripts/build.py --check
python -m unittest discover -s tests -v
```

Do not edit `README.md` or `README.zh-CN.md` by hand; both are generated from the catalog. Promotional copy, dead links and entries unrelated to agent memory are out of scope.
