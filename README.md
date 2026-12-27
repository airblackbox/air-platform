# This moved into airblackbox

The one-command stack now lives in the main repository:
**[github.com/airblackbox/airblackbox](https://github.com/airblackbox/airblackbox)**

```bash
git clone https://github.com/airblackbox/airblackbox.git
cd airblackbox
cp .env.example .env    # optional settings
make up                 # gateway, collector, Jaeger and prompt vault
```

This repository is no longer updated. Your `.env` settings keep the same names.
To keep your existing audit records, copy your `runs/` folder, including the
hidden `.air-signing-key` file, into the new checkout before you start it.
Prompts stored in the old vault stay in its Docker volume.

Apache 2.0.
