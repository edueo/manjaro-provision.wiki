## Atualização do Python, autojump para de funcionar.

```
 Traceback (most recent call last):
 File "/usr/bin/autojump", line 39, in <module>
from autojump_argparse import ArgumentParser
ModuleNotFoundError: No module named 'autojump_argparse'
```

```bash
sudo cp /usr/lib/python3.11/site-packages/autojump_* /usr/lib/python3.12/site-packages/

```