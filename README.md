# AI_study_Basic
### Study about AI (Artificial Intelligence) from the basics


## AI Study: Make Agent

Catatan dan latihan harian kurikulum **AI & Agent Engineering** menggunakan Python dan `google-genai` SDK (`gemini-3.5-flash-lite`). Repository ini berfungsi sebagai arsip belajar dan navigasi cepat untuk *spaced-repetition review*.

### Daftar Materi Harian

- **Day 01 – Day 05:** Dasar Prompt Engineering (zero-shot, few-shot, prompt priming, Chain-of-Thought) & konsep dasar agen AI.
- **Day 06:** Setup awal Google AI Studio, konfigurasi `GEMINI_API_KEY` di Colab Secrets, dan materi pembukaan.
- **Day 07 – Day 08:** Pendalaman prompting, eksplorasi parameter model, dan Structured Outputs (Pydantic).
- **Day 09:** Function Calling dasar (*type hints*, *docstrings*, `tools`, `temperature=0`, dan manual AFC dengan `disable=True`).
- **Day 10:** Pengembangan *custom tools* (`cek_daftar_topik_belajar`, `konversi_suhu_c_ke_f`) dan manajemen sesi chat.
- **Day 11:** Manual ReAct Loop (`run_agent_loop`, `TOOL_MAP` vs `DAFTAR_TOOL`, dan *guardrail* `max_steps`).
- **Day 12:** Persistent Memory & State Management (`memori_agent.json`, `json.dump()` / `json.load()`, dan pengambilan memori lintas sesi).
- **Day 13:** Structured Error Recovery (`json.JSONDecodeError`), validasi input fungsi simpan, dan System Prompt Memory Injection.
- **Day 14:** Memory Summarization & Context Window Management (`batas_pesan`, `ringkasan_sesi`, dan pembaruan ringkasan otomatis).

## Tech Stack
- Python & Google Colab
- `google-genai` SDK (`gemini-3.5-flash-lite`)
