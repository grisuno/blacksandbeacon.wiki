# Recipe: Reduce File Complexity

Target hotspot: [`legacy/beacon5.c`](https://github.com/grisuno/blacksandbeacon/blob/a1d17f5775d6c829c8d291ee966881ba8190e45d/legacy/beacon5.c)
(complexity 0.4, centrality 1.0)

1. Read dependents: `grep -n 'legacy/beacon5.c' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
