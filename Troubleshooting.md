
---

**Troubleshooting**
```markdown
# Troubleshooting

## Import error: config
**Symptom**
- `NameError` or module collision with `config`

**Fix**
- Use `v2/app_config.py` and import `ERRP_MARKERS_PATH` from there.

## VR tracking not updating
- Check UDP sender and port (default 5555)
- Confirm JSON payload keys: `left`, `right`, `head`

## Isaac Sim fails to launch
- Verify Isaac Sim 4.5 install
- Try a clean run with no other heavy processes

See also: [Getting Started](Getting-Started), [Development Guide](Development-Guide)