<div align="center">
  <h1 align="center">
    <a href="https://memos.openmem.net/">
      <img src="https://statics.memtensor.com.cn/logo/memos_color_m.png" alt="MemOS Logo" width="48"/>
    </a>&nbsp;
    MemOS 3.0
  </h1>

  <p align="center">
    <a href="https://memos-docs.openmem.net/home/overview/"><img src="https://img.shields.io/badge/Docs-Get--Start-002FA7?labelColor=gray&style=for-the-badge&logo=googledocs&logoColor=white" alt="Docs"></a>
    <a href="https://arxiv.org/abs/2507.03724"><img src="https://img.shields.io/badge/ArXiv-2507.03724-B31B1B?labelColor=gray&style=for-the-badge&logo=arxiv&logoColor=white" alt="ArXiv"></a>
    <a href="https://x.com/MemOS_dev"><img src="https://img.shields.io/badge/Follow-MemOS-000000?labelColor=gray&style=for-the-badge&logo=x&logoColor=white" alt="X"></a>
    <a href="https://discord.gg/Txbx3gebZR"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdiscord.com%2Fapi%2Fv10%2Finvites%2FTxbx3gebZR%3Fwith_counts%3Dtrue&query=%24.approximate_presence_count&suffix=%20online&label=Discord&color=404EED&labelColor=gray&style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
    <br>
    <a href="https://github.com/IAAR-Shanghai/Awesome-AI-Memory"><img src="https://img.shields.io/badge/Resources-Awesome--AI--Memory-8A2BE2?labelColor=gray&style=for-the-badge&logo=awesomelists&logoColor=white" alt="Resources"></a>
  </p>

  <p align="center">
    <strong>From Individual Intelligence to Collective Evolution.</strong><br/>
  </p>

  <p align="center">
<a href="https://trendshift.io/repositories/18526?utm_source=repository-badge&amp;utm_medium=badge&amp;utm_campaign=badge-repository-18526" target="_blank" rel="noopener noreferrer"><img src="https://trendshift.io/api/badge/repositories/18526" alt="MemTensor%2FMemOS | Trendshift" width="250" height="55"/></a>
  </p>

  <p align="center">
    <strong>English</strong> | <a href="README_ZH.md">中文</a>
  </p>
</div>


<div align="center">
  <img width="1660" alt="MemOS 3.0 Project Memory. Two engineers and their AI agents share a notebook as they turn a paper bird sketch into a working mechanical bird." src="./assets/readme/memos-project-memory.png" />
</div>

> [!TIP]
> **New in MemOS 3.0 · Project Memory**
>
> A teammate working in Codex can find a solution you tested in Claude Code. Connect both agents to the same project Space so team members can search the project records they have permission to access.
>
> [Explore Project Memory](#project-memory-overview) · [Set up MemOS CLI](#memos-cli) · [Local Plugin for OpenClaw, Hermes, and DeepSeek Harness](#local-plugin)

---

## 👾 MemOS — A Memory Operating System for LLMs and AI Agents

**MemOS** is an open-source memory operating system for large language models and AI agents. It provides a common API for storing, retrieving, and managing long-term memory. Agents can recall past conversations and user preferences, search documents and images in knowledge bases, and learn from previous tool calls.

### Key Features

- The **unified memory API** lets you add, retrieve, update, and delete memories. You can inspect and edit memories organized as a graph.
- **Multimodal memory** supports text, images, and tool traces. Retrieval can take user profiles and preferences into account.
- **MemCubes** let you combine multiple knowledge bases and control which users, projects, and agents can access them.
- **MemScheduler** extracts and updates memories asynchronously to reduce wait times under heavy load.
- **Natural language feedback** lets users correct, expand, or replace existing memories.
- **[Project Memory](#project-memory-overview)**, new in 3.0, lets people and agents share progress, decisions, and practical experience across a project.

<a id="project-memory-overview"></a>

## 🧠 Project Memory

**Project Memory is the long-term memory a team and its AI agents build together as they work on a project.** It tracks how far the work has progressed, why the team made a decision, and which approaches worked under which conditions.

Once team members connect their agents to the same project Space, MemOS extracts **progress updates, decisions, and lessons learned** from conversations and tool traces saved to that Space. MemOS groups related records by topic and preserves their sources. Team members and their agents can search for context relevant to the current task. Access depends on their permissions.

### How Project Memory helps teams

- **Spend less time on handoffs.** When someone takes over a task, switches agents, or starts a new session, they can pick up where work stopped and see which questions are still open.
- **Keep track of changing decisions.** MemOS distinguishes current decisions from earlier versions and unresolved objections. When requirements change, you can trace the reasons and check which conditions still apply.
- **Avoid repeating failed experiments.** Project Memory distinguishes verified methods, untested proposals, and failed attempts. Agents can use past results to judge whether an approach fits a new task.
- **Connect independent discoveries.** An agent can draw on findings from teammates who worked on a problem separately and propose a solution that combines their work. The team can test the proposal and save the results for the next task.

[Set up MemOS CLI](#memos-cli) · [How MemOS tracks decision history](./src/memos/project_memory/DECISION_STATUS.md) · [Self-host Project Memory](./docker/project-memory/README.md)

## 📰 News

- **MemOS 3.0** · [MemOS CLI](#memos-cli) supports Claude Code, Codex CLI, and other agents with memory stored in MemOS Cloud. Browse decisions, lessons learned, and a timeline for each topic in the Viewer.

- **2026-08-17** · 🐋 **MemOS Connects with DeepSeek Harness**
  MemOS now brings persistent memory to **DeepSeek Harness** through both local and cloud plugins. DSH can automatically recall relevant context before a task and retain new experience after a successful turn, without modifying its core.

- **2026-07-02** · 🏆 **MemOS Advances Agent and User Memory Benchmarks**
  With MemOS, **OpenClaw** improves average task completion from **36.63% to 50.87%** across five agent tasks. MemOS also achieves **88.83 on LoCoMo** and **89.20 on LongMemEval**, and leads in **OmniMemEval**, a unified evaluation of 14 commercial memory products across ten datasets.

- **2026-05-09** · 🧠 **memos-local-plugin 2.0**
  Official local memory plugin for **Hermes Agent** and **OpenClaw**. One core powers self-evolving memory across L1 traces, L2 policies, L3 world models, and crystallized Skills, with local-first storage and feedback-driven retrieval.

- **2026-04-10** · 👧🏻 **MemOS Hermes Agent Local Plugin**
  Official Hermes Agent memory plugins launched: Hybrid retrieval (FTS5 + vector), smart dedup, tiered skill evolution, multi-agent collaboration. 100% local, zero cloud dependency.

- **2026-03-08** · 🦞 **MemOS OpenClaw Plugin — Cloud & Local**
  Official OpenClaw memory plugins launched. **Cloud Plugin**: hosted memory service with 72% lower token usage and multi-agent memory sharing ([MemOS-Cloud-OpenClaw-Plugin](https://github.com/MemTensor/MemOS-Cloud-OpenClaw-Plugin)). **Local Plugin** (`v1.0.0`): 100% on-device memory with persistent SQLite, hybrid search (FTS5 + vector), task summarization & skill evolution, multi-agent collaboration, and a full Memory Viewer dashboard.

## 📊 Performance

These MemOS 2.0 results cover five user memory benchmarks and five agent tasks. This evaluation predates Project Memory.


| Benchmark       | Score |
| --------------- | ----- |
| LoCoMo          | 88.83 |
| LongMemEval     | 89.20 |
| PersonaMem v2   | 40.58 |
| HaluMem         | 80.91 |
| BEAM-10M        | 56.75 |
| GDPVal          | 62.07 |
| LiveCodeBench   | 64.96 |
| OmniMath        | 61.00 |
| SWE-Bench       | 38.46 |
| BrowseComp-Plus | 23.85 |


[OmniMemEval](https://github.com/MemTensor/OmniMemEval) · [Evaluation guide](./docs/en/open_source/evaluation/overview.md)

## 🎯 What MemOS Is For

- **AI assistants** can resume unfinished tasks across sessions.
- **Customer support systems** can combine past tickets, user history, and knowledge base articles to answer questions.
- **Personalized agents** can remember preferences and update them as users give feedback.
- **Multi-agent applications** can share memory for a task or keep each agent's memory separate.
- **Development teams** can look up experiments, design decisions, and known issues from their teammates' work.

## 🚀 Quick Start

| Option | Best for | Setup | Data storage |
| --- | --- | --- | --- |
| Cloud API | Adding managed memory to your own application | Get an API key | MemOS Cloud |
| Self-hosted service | Running MemOS on your infrastructure | Docker Compose with Neo4j and Qdrant | Your servers |
| [MemOS CLI](#memos-cli) | Connecting Claude Code, Codex, and other AI agents to cloud personal and project memory | Install MemOS CLI and configure an API key | MemOS Cloud |
| [Local plugin](#local-plugin) | Local memory for DeepSeek Harness, Hermes, or OpenClaw | Run the installer | Local SQLite database |

### ☁️ Use the Cloud API (Hosted)

You want to add memory to your app through a fully managed service — no infrastructure to run.

**1. Get an API key:**

- Sign up on the [MemOS dashboard](https://memos-dashboard.openmem.net/cn/quickstart/?source=landing).
- Go to **API Keys** and copy your key (starts with `mpg-`). Keep it server-side.

**2. Add and search memories:**

```python
import requests

API_KEY = "mpg-..."                  # keep this server-side
base = "https://memos.memtensor.cn/api/openmem/v1"
headers = {"Authorization": f"Token {API_KEY}", "Content-Type": "application/json"}

# 1. Add a memory
requests.post(f"{base}/add/message", headers=headers, json={
    "user_id": "alice",
    "conversation_id": "conv_001",
    "messages": [{"role": "user", "content": "I like strawberry"}],
})

# 2. Search memories
res = requests.post(f"{base}/search/memory", headers=headers, json={
    "query": "What do I like?",
    "user_id": "alice",
})
print(res.json())
```

**Next steps:**

- [MemOS Cloud Getting Started](https://memos-docs.openmem.net/memos_cloud/quick_start/) — connect to MemOS Cloud and enable memory in minutes.
- [MemOS Cloud Platform](https://memos.openmem.net/?from=/quickstart/) — explore the Cloud dashboard, features, and workflows.

### 🖥️ Self-Host the MemOS Service

You want to run MemOS as a REST service on your own machine or cluster.

**Option A — Docker (recommended):**

```bash
git clone https://github.com/MemTensor/MemOS.git
cd MemOS
cp docker/.env.example .env          # fill in your API keys in .env
cd docker
docker compose up                    # starts MemOS API + Neo4j + Qdrant
```

The API is served at `http://localhost:8000`.

**Option B — Run with uvicorn (without Docker):**

```bash
git clone https://github.com/MemTensor/MemOS.git
cd MemOS
cp docker/.env.example .env          # fill in your API keys in .env
# Ensure Neo4j and Qdrant are running, then:
cd src
uvicorn memos.api.server_api:app --host 0.0.0.0 --port 8000 --workers 1
```

See [`docker/.env.example`](./docker/.env.example) and the [REST API deployment guide](https://memos-docs.openmem.net/open_source/getting_started/rest_api_server/) for model, embedder, storage, and scheduler settings. To self-host Project Memory, use the [dedicated deployment configuration](./docker/project-memory/README.md).

**Try the API:**

```python
import requests, json

headers = {"Content-Type": "application/json"}
base = "http://localhost:8000/product"

# 1. Create a memory cube
requests.post(f"{base}/create_cube", headers=headers, data=json.dumps({
    "cube_name": "Alice's memory",
    "owner_id": "alice",
    "cube_id": "alice_cube",
}))

# 2. Add a memory
requests.post(f"{base}/add", headers=headers, data=json.dumps({
    "user_id": "alice",
    "writable_cube_ids": ["alice_cube"],
    "messages": [{"role": "user", "content": "I like strawberry"}],
    "async_mode": "sync",
}))

# 3. Search memories
res = requests.post(f"{base}/search", headers=headers, data=json.dumps({
    "query": "What do I like?",
    "user_id": "alice",
    "readable_cube_ids": ["alice_cube"],
}))
print(res.json())
```

<a id="agent-integration"></a>

### 🧠 AI Agent Integration: MemOS CLI & Local Plugin ✨

| Option | Core features | Data storage | Resources |
| --- | --- | --- | --- |
| [MemOS CLI](#memos-cli) | Unified CLI and agent integration for personal memory, Project Memory, and the Viewer | MemOS Cloud | [Setup](#memos-cli) · [Dashboard](https://memos-dashboard.openmem.net/login/) · [Decision history](./src/memos/project_memory/DECISION_STATUS.md) |
| [memos-local-plugin 2.0](./apps/memos-local-plugin/README.md) | Local storage, hybrid retrieval, skill evolution, and a memory viewer | Local SQLite database | [Website](https://memos-claw.openmem.net/) · [Docs](./docs/en/openclaw/local_plugin.md) · [NPM](https://www.npmjs.com/package/@memtensor/memos-local-plugin) |

<a id="memos-cli"></a>

#### 1. MemOS CLI

Connect Claude Code, Codex CLI, and other AI agents to MemOS through MemOS CLI. Your memories and shared project Spaces are stored in **MemOS Cloud** — no backend infrastructure to run.

You'll need Node.js 24.12.0 or later, npm, and a [MemOS Cloud API key](https://memos-dashboard.openmem.net/cn/apikeys/).

> [!IMPORTANT]
> During deployment, MemOS CLI connects any agents it detects on its default list. Once you configure your MemOS Cloud connection, conversations, tool arguments, and results may be uploaded to MemOS Cloud. By default, connecting a new Space also uploads up to 1,000 complete turns from the past 7 days. Review [data collection and uploads](./apps/memos-project-memory-plugin/README.md#数据与隐私) before installing.

From the repository root on the `project-memory` branch, run the following commands:

```bash
cd apps/memos-project-memory-plugin
npm ci
npm run deploy
npm run viewer
```

1. Open **Agent Integration** in the Viewer. Check which agents are connected, review their permissions, and remove any integrations you don't need.
2. In **Settings**, adjust **Automatic History Upload** before entering your **MemOS Cloud** API key.
3. In **Projects & Spaces**, select an agent and a local project. Create a Space or connect an existing one in MemOS Cloud.
4. Reload the agent and start a new session in the project directory. MemOS Cloud processes new records in the background. Open **Memories** to see the results.

##### Supported Agents

| Agent | Status |
| --- | --- |
| Claude Code | Supported |
| Codex CLI / ChatGPT | Supported |
| Cursor CLI | Supported |
| GitHub Copilot CLI | Supported |
| OpenCode (v1 / v2) | Supported |
| DeepSeek Harness (DSH) | Supported |
| Grok Build | Supported |
| Antigravity | Supported |
| WorkBuddy | Supported |
| Kimi Code | Supported |
| Pi | Supported |
| Prime Agent | Supported |
| DoubaoWork | Supported |
| Qianwen Office (QwenWorkCN) | Supported |

[Full configuration guide](./apps/memos-project-memory-plugin/README.md) · [Self-host Project Memory](./docker/project-memory/README.md)

<a id="local-plugin"></a>

#### 2. Local Plugin (OpenClaw, Hermes, and DeepSeek Harness)

You use DeepSeek Harness, Hermes Agent, or OpenClaw and want 100% on-device memory — nothing leaves your machine.

- **Repo:** [MemTensor/MemOS ·](https://github.com/MemTensor/MemOS/tree/main/apps/memos-local-plugin) `apps/memos-local-plugin`
- **NPM:** `[@memtensor/memos-local-plugin](https://www.npmjs.com/package/@memtensor/memos-local-plugin)`
- **Docs:** [https://memos-docs.openmem.net/cn/openclaw/local_plugin](https://memos-docs.openmem.net/cn/openclaw/local_plugin)
- **DeepSeek Harness:** [integration details](./apps/memos-local-plugin/adapters/deepseek-harness/README.md)
- **Viewer dashboard:** see `apps/memos-local-plugin/viewer/`

Install for DeepSeek Harness (macOS / Linux):

```bash
curl -fsSL https://raw.githubusercontent.com/MemTensor/MemOS/main/apps/memos-local-plugin/install.sh | bash -s -- --agent dsh --profile web
```

Install for OpenClaw or Hermes (macOS / Linux):

```bash
curl -fsSL https://raw.githubusercontent.com/MemTensor/MemOS/main/apps/memos-local-plugin/install.sh | bash
```

Install (Windows PowerShell):

```powershell
irm https://raw.githubusercontent.com/MemTensor/MemOS/main/apps/memos-local-plugin/install.ps1 -OutFile "$env:TEMP\memos-install.ps1"; powershell -ExecutionPolicy Bypass -File "$env:TEMP\memos-install.ps1"
```

Requires Node.js and an already-installed DeepSeek Harness, OpenClaw, or Hermes. The installer deploys MemOS to the selected agent runtime; the DeepSeek Harness target installs it as an out-of-tree DSH bundle, while the OpenClaw and Hermes targets write the initial `config.yaml` in their respective agent homes.

Features: hybrid retrieval (FTS5 + vector), smart dedup, tiered skill evolution (L1 traces / L2 policies / L3 world model), multi-agent collaboration, local-first SQLite storage.

## 🤝 Community

- **GitHub Issues:** [https://github.com/MemTensor/MemOS/issues](https://github.com/MemTensor/MemOS/issues)
- **GitHub Discussions:** [https://github.com/MemTensor/MemOS/discussions](https://github.com/MemTensor/MemOS/discussions)
- **Discord:** [https://discord.gg/Txbx3gebZR](https://discord.gg/Txbx3gebZR)
- **WeChat:** scan the QR code to join the group.

<div align="center">
  <img src="https://statics.memtensor.com.cn/memos/qr-code.png" alt="QR Code" width="300" />
</div>



## 📚 Citation

If you use MemOS in your research, please cite:

```bibtex
@article{li2025memos_long,
  title={MemOS: A Memory OS for AI System},
  author={Li, Zhiyu and Song, Shichao and Xi, Chenyang and Wang, Hanyu and Tang, Chen and Niu, Simin and Chen, Ding and Yang, Jiawei and Li, Chunyu and Yu, Qingchen and Zhao, Jihao and Wang, Yezhaohui and Liu, Peng and Lin, Zehao and Wang, Pengyuan and Huo, Jiahao and Chen, Tianyi and Chen, Kai and Li, Kehang and Tao, Zhen and Ren, Junpeng and Lai, Huayi and Wu, Hao and Tang, Bo and Wang, Zhenren and Fan, Zhaoxin and Zhang, Ningyu and Zhang, Linfeng and Yan, Junchi and Yang, Mingchuan and Xu, Tong and Xu, Wei and Chen, Huajun and Wang, Haofeng and Yang, Hongkang and Zhang, Wentao and Xu, Zhi-Qin John and Chen, Siheng and Xiong, Feiyu},
  journal={arXiv preprint arXiv:2507.03724},
  year={2025},
  url={https://arxiv.org/abs/2507.03724}
}

@article{li2025memos_short,
  title={MemOS: An Operating System for Memory-Augmented Generation (MAG) in Large Language Models},
  author={Li, Zhiyu and Song, Shichao and Wang, Hanyu and Niu, Simin and Chen, Ding and Yang, Jiawei and Xi, Chenyang and Lai, Huayi and Zhao, Jihao and Wang, Yezhaohui and others},
  journal={arXiv preprint arXiv:2505.22101},
  year={2025},
  url={https://arxiv.org/abs/2505.22101}
}
```



## ⚖️ License

MemOS is licensed under the [Apache 2.0 License](./LICENSE).
