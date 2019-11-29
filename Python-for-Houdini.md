#### Check Environment Path

```
import os
for i in os.environ["PATH"].split(":"):
    print i
```