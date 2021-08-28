Relaxed-Poetry provides a custom installer that will install `relaxed-poetry` isolated from the rest of your system and expose it via the `rp` command.

### osx / linux / bashonwindows install instructions
```bash
curl -sSL https://raw.githubusercontent.com/bennylut/relaxed-poetry/master/install-poetry.py | `which python3 || which python` -
```
### windows powershell install instructions
```powershell
(Invoke-WebRequest -Uri https://raw.githubusercontent.com/bennylut/relaxed-poetry/master/install-poetry.py -UseBasicParsing).Content | python -
```

## Differences from poetry's original installer
The installer is mostly kept as in the original poetry with minor changes:
- The `--preview` flag was removed as it not make sense here 
- RP_HOME is the POETRY_HOME environment variable counterpart
- Installation directory changed so to allow installation side by side with the original poetry.