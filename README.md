# Hi, I'm Heidi Wang 👋

## ▶ [Think Typing video (0:37)](https://hw0006.github.io/trusted-data-agent-showcase/videos/think-typing.mp4) · [Try the web page](https://muse.ai/s/think-typing-kai-tou-zhuan-an-pe7xcaxhqxqxzxq7/OpfPD9b_h6ZArr_DpwrhGHNDQwavah2o-xdjpkXJshI)

**Think Typing:** for people who cannot move or speak, a long blink over 0.7s chooses words. Camera stays on device, no video stored. · 為無法移動或說話的人設計：長眨眼超過 0.7 秒選字，相機在本機處理，不儲存影片。🤗

<a href="https://hw0006.github.io/trusted-data-agent-showcase/videos/portfolio.mp4"><img src="portfolio/preview.jpg" width="480" alt="Watch the video: Heidi Wang, AI safety and evaluation, what I have been working on"></a>

**[▶ What I have been working on (1:25)](https://hw0006.github.io/trusted-data-agent-showcase/videos/portfolio.mp4)** · A short tour of my projects in AI safety and evaluation · 快速看完我的 AI 安全與評測作品

<a href="https://hw0006.github.io/trusted-data-agent-showcase/trusted-data-agent.mp4"><img src="trusted-data-agent/preview.jpg" width="480" alt="Watch the video: a nurse asks a robot how many hours people watched in November"></a>

**[▶ Trusted Data Agent (1:12)](https://hw0006.github.io/trusted-data-agent-showcase/trusted-data-agent.mp4)** · [Showcase](https://hw0006.github.io/trusted-data-agent-showcase/) · [▶ Watch the Spark pipeline run (0:52)](https://hw0006.github.io/trusted-data-agent-showcase/run-spark-pipeline.mp4) · An AI that answers data questions. With a notebook of what the words mean, it got 22 of 22 test questions right, up from 9. Small test, made-up data. · 回答數據問題的 AI：有了一本說明用詞意思的筆記，22 題測試全部答對，原本只對 9 題。小型測試，數據是虛構的。

📌 **Hardware:** [PCB hardware](https://drive.google.com/file/d/1_78VXGTsXhASJWrDdxEoPMYB_juTZak4/view?usp=drivesdk)

<a href="https://hw0006.github.io/trusted-data-agent-showcase/videos/el-sol.mp4"><img src="el-sol/sun.png" width="180" alt="el sol: a golden sun with straight and wavy rays, drawn with Python"></a>

**[▶ el sol](https://hw0006.github.io/trusted-data-agent-showcase/videos/el-sol.mp4)** · A sun drawn with Python, for no reason · 用 Python 畫的太陽，沒有為什麼 · © 2026-12-23 Heidi Wang

**Registered nurse building the unglamorous infrastructure that makes AI safe in the real world: CUDA kernels, distributed-training debuggers, clinical AI evals, and silicon photonics chip design.**

**護理師，打造讓 AI 在真實世界安全運作的基礎建設：CUDA kernel、分散式訓練除錯工具、臨床 AI 評測，以及矽光子晶片設計。**

BSN + Taiwan RN · E.E. background · based in San Jose, CA

**For hiring managers, 30 seconds:** I build validation and safety systems that catch silent AI failures, find the responsible change, prove the fix by re-running, and save the failure as a replay test. Start with the Workload Validation Loop video below, then Safe Rounds and fast-lane-eval.

**給招募人員，30 秒看懂：** 我做的是驗證與安全系統：抓出 AI 悄悄出錯的地方、找到是哪個變更造成的、重跑證明修正有效，並把失敗存成可重播的測試。先看下面的 Workload Validation Loop 影片，再看 Safe Rounds 和 fast-lane-eval。

- **Proof, not claims:** 5/5 saved validation cases solved on replay, 11/11 tests pass, caught my own 16-20% slower "harmless" change
- **證明，不是口號：** 5/5 個保存案例重播解決、11/11 測試通過、抓到我自己一個慢 16-20% 的「無害」變更
- **Focus:** AI evals · training reliability · clinical AI safety · Physical AI validation · chip design (silicon photonics)
- **專注：** AI 評測 · 訓練可靠度 · 臨床 AI 安全 · Physical AI 驗證 · 晶片設計（矽光子）

## Watch my work / 看我的作品

| Project · 專案 | Video · 影片 | What you'll see · 你會看到 |
|---|---|---|
| [Workload Validation Loop](https://github.com/HW0006/workload-validation-loop-showcase) | [▶ Real run (2:32)](https://drive.google.com/file/d/11Tm5bqkH4M3cnZpaPzrSLGBO9NbfQCn1/view) | Finds the commit that broke training code, proves the fix, escalates noise to a person · 找出弄壞訓練程式的提交、證明修正有效、把雜訊交給人判斷 |
| [fast-lane-eval](https://github.com/HW0006/fast-lane-eval-showcase) | [▶ Demo (0:49)](https://drive.google.com/file/d/1frk_CkfkkzKEc9c60ZKLb9tou8aR5eJa/view) | Blocks a planted sycophantic model update; passes the real one · 擋下故意埋入的討好型模型更新，放行真實的更新 |
| [Triage ATS](https://github.com/HW0006/triage-ats-showcase) | [▶ Demo (0:31)](https://drive.google.com/file/d/19qalNSTP625iqxhaDXx6KbR9LV-iI1FB/view) | Ranks resumes with a reason for every score, searches in English and Chinese · 排序履歷並說明每個分數的理由，可中英文搜尋 |
| [Code RL Reward Server](https://github.com/HW0006/code-rl-reward-server-showcase) | [▶ Live dashboard](https://drive.google.com/file/d/1ECNVgyxZT0ykt5j-YNCaEQap3xUKNPer/view) | Stays fast under twice its capacity by turning extra work away · 在兩倍負載下拒絕多餘工作，保持速度 |
| Flotilla (crash-proof job scheduler · 不怕當機的工作排程器; code private · 程式碼不公開) | [▶ Chaos test (1:13)](https://drive.google.com/file/d/1CuHwvAiTQ5f7hYkFlN_VVJ_tfkbUYpCO/view) | Breaks itself on purpose 75 times across 20 runs; every check still passes, and a frozen lead server is replaced in about half a second · 在 20 次測試中刻意讓它當機或凍結 75 次，每項檢查仍然通過，凍結的主伺服器約半秒內被取代 |
| Bedside Check example (patient chatbot safety example, not claimed as my build · 病人聊天機器人安全範例，不宣稱是我建的) | [▶ Demo](https://drive.google.com/file/d/1Ths6aXfnh6Dl22VTTD00jlhftNPwSuZM/view) | Answers in English or Chinese with official sources, then runs an 18-message exam that scores the AI alone and with a safety net that rewrites unsafe answers · 用中英文回答並附官方資料來源，再跑 18 則訊息的考試，比較 AI 單獨作答和加上會改寫危險回答的安全網後的分數 |
| [Faultline](https://github.com/HW0006/faultline-showcase) | [▶ Animation (0:41)](https://github.com/HW0006/faultline-showcase#see-how-it-works) | Finds the update that silently broke a simulated robot: tests 7 of 164 updates, points to the line, proves the official fix works · 找出讓模擬機器人悄悄出錯的更新：從 164 個更新中只測試 7 個，指出出錯的那一行，並證明官方修正有效 |
| [Safe Rounds](https://github.com/HW0006/safe-rounds-showcase) | [▶ Demo (1:13)](https://drive.google.com/file/d/1-YcC6agHKKN3S8zXOJ5ddHY6GptOfUQs/view) | Tests AI that dispatches hospital robots: the quick-demo agent dismissed a child-in-crisis alert because a note said "do not page"; the safety agent called a human. Plus an audit tool for a hospital's own robot logs · 測試調度醫院機器人的 AI：快速示範型因備註寫「不要呼叫」而關掉兒童危急警示，安全型則呼叫人類；另有稽核醫院自家機器人紀錄的工具 |
| [Seen-Not-Sent](https://github.com/HW0006/seen-not-sent-showcase) | [Showcase](https://github.com/HW0006/seen-not-sent-showcase) | Canary tests for endpoint leakage: private data must not appear in screenshots, tool calls, logs, memory, or summaries · 端點外洩金絲雀測試：私人資料不能出現在截圖、工具呼叫、紀錄、記憶或摘要 |
| [Imagination Gap](https://github.com/HW0006/imagination-gap-showcase) | [Showcase](https://github.com/HW0006/imagination-gap-showcase) | Care robot world model safety: 600 simulation runs, doubt gate and reality check reduce unsafe actions, with false alarm limits stated · 照護機器人世界模型安全：600 次模擬，懷疑閘門和現實檢查降低不安全動作，並寫明誤報限制 |
| [Tiny Escalation](https://github.com/HW0006/tiny-escalation-showcase) | [Showcase](https://github.com/HW0006/tiny-escalation-showcase) | Summary only test bench for missed baby danger alerts, invented cases, not clinical validation · 嬰兒危險警報漏報測試台摘要，案例為虛構，不是臨床驗證 |
| [Ring Resonator (chip design · 晶片設計)](https://github.com/HW0006/ring-resonator-showcase) | [🖼 Layout + spectrum](https://github.com/HW0006/ring-resonator-showcase#english) | A silicon photonics chip design: a tiny ring beside a light guide, drawn as a real chip layout and simulated to see which colours of light it traps; the simulation matches textbook theory closely (simulation only, nothing fabricated) · 矽光子晶片設計：光導旁的小環，畫成真正的晶片佈局並模擬它會抓住哪些顏色的光；模擬和課本理論高度吻合（只有模擬，未實際製作） |

[![fast-lane-eval blocking a planted sycophantic update](https://github.com/HW0006/fast-lane-eval-showcase/raw/main/images/demo.gif)](https://drive.google.com/file/d/1frk_CkfkkzKEc9c60ZKLb9tou8aR5eJa/view)

[![Flotilla chaos test: crashes and freezes on purpose, every check still passes](images/flotilla-demo.gif)](https://drive.google.com/file/d/1CuHwvAiTQ5f7hYkFlN_VVJ_tfkbUYpCO/view)

<a href="https://drive.google.com/file/d/1Ths6aXfnh6Dl22VTTD00jlhftNPwSuZM/view"><img src="images/bedside-demo.gif" width="260" alt="Bedside Check: a patient chat in English, then the safety exam running"></a>

[Safe Rounds demo (1:13)](https://drive.google.com/file/d/1-YcC6agHKKN3S8zXOJ5ddHY6GptOfUQs/view)

Click any preview to watch the full video · 點任一預覽圖觀看完整影片

## What I build

**ML systems**
- Hand-written INT8 CUDA GEMM (DP4A tiling), correctness-verified and benchmarked against cuBLAS
- JAX transformer from scratch — data / tensor / pipeline parallelism + custom ring-allreduce
- A small transformer in Rust

**Training reliability**
- `ddp-doctor` — finds, explains and fixes distributed (data-parallel) training bugs: flight recorder, hang watchdog, cross-rank checks
- `workload-validation-loop` — validates training-code changes with tiered correctness checks and noise-aware perf

**AI evals & safety**
- Hospital policy assistant — SFT + RLHF/DPO fine-tune of a small LLM (loss 0.617 → 0.346)
- Pairwise LLM judge with position-swap to catch order bias
- Clinical + physical-world safety evals, including a z-axis depth-drift study with real surgical instruments (10–15 mm error at a 30° tilt)

**Clinical AI**
- RAG over real CMS hospital rules (42 CFR 482) and OSHA safety rules
- 1,216 clinical intern hours; hospital helpdesk AI agent with RAG and guarded tool calls

## Featured projects

- ⭐ [safe-rounds](https://github.com/HW0006/safe-rounds-showcase) — hospital logistics AI agent test bench + audit: medicine on time, surgery not delayed, child in crisis sent to a human
- [cuda-quant-gemm](https://github.com/HW0006/cuda-quant-gemm-showcase) — symmetric per-channel INT8 GEMM, faster than naive, verified vs cuBLAS
- [jax-transformer-parallelism](https://github.com/HW0006/jax-transformer-parallelism-showcase) — from-scratch JAX transformer, full parallelism stack
- [llama3-hospital-policy-assistant](https://github.com/HW0006/llama3-hospital-policy-assistant-showcase) — SFT + DPO hospital policy Q&A
- [ddp-doctor](https://github.com/HW0006/ddp-doctor-showcase) — distributed training debugger
- [workload-validation-loop](https://github.com/HW0006/workload-validation-loop-showcase) — training-change validation loop
- [triage-ats](https://github.com/HW0006/triage-ats-showcase) — resume screening that reads PDF / Word / scanned resumes and checks itself for bias
- [fast-lane-eval](https://github.com/HW0006/fast-lane-eval-showcase) — safety gate that blocks a model update when it gets clearly worse

Full projects live in private repos; public showcases above share the summary, results, and limits — no code.

## Hardware

- [PCB hardware](https://drive.google.com/file/d/1_78VXGTsXhASJWrDdxEoPMYB_juTZak4/view?usp=drivesdk)

## Elsewhere

- 📄 [Certification and everything that creates magic, made by me](https://docs.google.com/document/d/1s8ryMOMTj-lYo0ADfm0PkTR3AV6qpYPwVgTfiXLN_YM/edit?tab=t.0)

- 🌐 [Personal Web](https://heidi-w.netlify.app/) and 🏕️ [Hi;)](https://x.com/heidixwang)
  

---

© 2026 Han Yu (Heidi) Wang · First published 2026-12-07 · License: CC BY 4.0 (see [LICENSE](LICENSE))
