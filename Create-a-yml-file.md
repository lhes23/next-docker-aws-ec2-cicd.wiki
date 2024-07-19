1. Create a yml file inside .github/workflows/ci.yml

```
name: Deploy To Staging Server
on:
  push:
    branches:
      - staging

jobs:
  deploy:
    runs-on: self-hosted
    steps:
      - name: Run gitpull.sh
        run: ~/actions-runner/gitpull.sh
```