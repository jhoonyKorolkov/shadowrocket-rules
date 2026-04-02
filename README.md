# shadowrocket-rules

Minimal Shadowrocket rulesets.

- `rules/proxy.list` — domains that should go through PROXY

Example:

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/jhoonyKorolkov/shadowrocket-rules/main/rules/proxy.list,PROXY
MATCH,DIRECT
```
