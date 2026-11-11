# Recipe: Change a File Safely

Riskiest file: [`include/config_py.py`](https://github.com/grisuno/blacksandbeacon/blob/a1d17f5775d6c829c8d291ee966881ba8190e45d/include/config_py.py) (12 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
