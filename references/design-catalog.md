# Design catalog

The skill bundles UI/UX Pro Max’s offline Python search and data. Use Python 3 and the absolute path to `catalog/scripts/search.py` inside this skill. The examples use relative paths from the skill directory.

```bash
python3 catalog/scripts/search.py "analytics dashboard compact" --design-system -f markdown
python3 catalog/scripts/search.py "error summary validation" --domain ux
python3 catalog/scripts/search.py "dashboard" --domain style --rtl=full
python3 catalog/scripts/search.py "form validation" --stack react
```

Use design-system mode for a new visual system, a domain for one design concern, and a stack query when the project’s implementation stack is known. Keep queries focused and verify that results match the intended product and interaction. Retry once with a narrower query if needed. Use general guidance if the catalog has no relevant match. For RTL, check any mirroring caveats against the actual reading order, icons, charts, and transitions.

Use `--tokens dtcg` or `--tokens css` with `--design-system` for token output. When the user requests persistence, check for existing design-system files and pass `--persist --output-dir "<project-root>"`. Use `--page` for a scoped override. Existing files are preserved by default. Overwrite only with explicit authorization.

For app-specific accessibility and layout guidance, see the bundled [app checklist](pro-rules.md). For detailed rules by topic, see the bundled [UX rule reference](quick-reference.md).
