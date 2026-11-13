# Recipe: Reduce File Complexity

Target hotspot: [`legacy/beacon5.c`](https://github.com/grisuno/blacksandbeacon/blob/ad6093f58ba94c83ced39faf1d217ef9770c4e40/legacy/beacon5.c)
(complexity 0.4, centrality 0.9)

1. Read dependents: `grep -n 'legacy/beacon5.c' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
