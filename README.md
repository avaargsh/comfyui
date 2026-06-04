# Comfyui

A pinokio script for https://github.com/comfyanonymous/ComfyUI

This launcher is configured for CPU mode. Install uses the CPU PyTorch wheel
index, then installs the remaining dependencies from
`requirements-pinokio-cpu.txt`, and verifies the required imports before
continuing. Start runs ComfyUI with `python main.py --cpu`.

## Usage

1. Click **Install** to clone ComfyUI and install dependencies into `app/env`.
2. Click **Start** to launch ComfyUI in CPU mode.
3. Open the Web UI from the Pinokio menu after the server URL is detected.

## API

ComfyUI exposes its HTTP API from the same URL shown by the launcher.

JavaScript:

```js
const baseUrl = "http://localhost:8188"
const res = await fetch(`${baseUrl}/system_stats`)
console.log(await res.json())
```

Python:

```python
import requests

base_url = "http://localhost:8188"
print(requests.get(f"{base_url}/system_stats").json())
```

Curl:

```sh
curl http://localhost:8188/system_stats
```
