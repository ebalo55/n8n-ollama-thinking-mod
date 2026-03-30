# N8N Ollama Thinking Mod

This repository contains the patch files for the N8N Ollama Thinking Mod. The mod enhances the thinking process of the
N8N Ollama, allowing you to enable or disable the thinking feature as needed in each and all Ollama nodes.

> **NOTE**: This mod has been tested on n8n version 2.12.3 and (should) work on all 2.x.x versions. It may not be compatible with future versions of n8n, so please ensure you are using a compatible version before applying the patches.

## Installation

To install the N8N Ollama Thinking Mod, follow these steps:

1. Clone this repository to your local machine.
2. Navigate to the directory where you cloned the original n8n repository.
3. Run git patch utility for all the patches

```bash
cd path/to/n8n-repo
git apply /path/to/this-repo/*.patch
```

4. Install dependencies and build n8n as per the original repository instructions.

```bash
pnpm install
pnpm run build
```

5. Start n8n

```bash
pnpm run start
```
