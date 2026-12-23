# harvey254-del

## 🎯 ATLAS — Work Looks for People

**Non-profit, skills-first talent matching platform.**

**Vision: "Work looks for people, not people look for work."**

Instead of people chasing job postings, problems are posted and teams are assembled based on **verified skills** — not resumes, schools, or titles.

<center>
<a href="https://github.com/harvey254-del/ATLAS"><img src="https://quickchart.io/chart?c={type:%20bar,data:{datasets:[{label:%20'ATLAS',data:[1],backgroundColor:['#0f172a','#ff0000']}]},options:{plugins:{legend:{display:false},title:{display:true,text:%20'ATLAS'}}}"><br>Atlas — Non-Profit Skills Talent Matching</a>
</center>

---

### 🚀 Quick Start — Zero API Keys (Local-First)

```bash
npm install

# Docker: vector store (ChromaDB)
docker run -p 8000:8000 chromadb/chroma

# Supabase: free auth + database
#   - Go to https://supabase.com → New Project
#   - Create .env.local:
cat > .env.local << 'EOF'
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
EOF

npm run dev

# Visit http://localhost:3000, sign up / sign in
```

| What LinkedIn Does | What ATLAS Does (Non-Profit) |
|---|---|
| People chase job postings | **Problems are posted, talent is assembled** |
| Resumes, schools, titles filter candidates | **Skills-verified matching — bias-reduced** |
| $10K/year premium for visibility | **Free to run on your laptop** — ChromaDB + Supabase |
| Engagement-driven algorithms | **Best-match wins, no ads, no premium tiers** |
| Your data powers their platform | **Your data stays on your Supabase project** |

**Non-profit because best-match shouldn't cost $10K/year in API subscriptions.**  
**Skills-first because what you can do matters more than where you went to school.**  
**Local-first because talent shouldn't be locked behind API keys or subscriptions.**

**Repo:** [harvey254-del/ATLAS](https://github.com/harvey254-del/ATLAS)  
**Source:** `C:\Users\ZENAWI\atlas-local-first` (adapted from `/d/atlas-v3.tar.gz`)

---

### 📂 ATLAS — Local-First Tech Stack

| Component | Local-First Replacement | Cost |
|---|---|---|
| **Embeddings** | `all-MiniLM-L6-v2` via sentence-transformers | $0 (runs on your CPU) |
| **Vector store** | ChromaDB (embedded / Docker) | $0 (free, on your machine) |
| **Auth** | Supabase Auth (free tier) | $0 (free tier: ~50k MAU) |
| **Decomposition** | Claude API (optional) or manual input v1 | $0 or per-use |
| **Background jobs** | Manual scripts or simple cron | $0 |
| **Original Atlas** | Pinecone + OpenAI + Clerk + Inngest | Paid API keys |

**Three Deployment Modes:**
- **A: Fully Local** — $0, zero API keys, local ChromaDB + Supabase
- **B: Hybrid** — local embeddings + Pinecone (if `PINECONE_API_KEY` set) + Supabase free
- **C: Fully Hosted** (original) — all API keys required, original experience

**Bias-Reduction Honesty:**
- Profile candidates on: `skills_description`, `verified_outputs`, `motivation_tags`, `languages`, `location`, `behavioral_score` (from user-reported outputs)
- Match on: cosine similarity + timezone overlap + language match + availability + behavioral score
- **No name, gender, ethnicity, or education** used in matching math
- Vector model (`all-MiniLM-L6-v2`) choice documented and swappable in `src/lib/local/embed-local.ts`
- Acknowledged: sentence-transformers may have cultural/linguistic biases — documented in `CLAUDE.md` + `README.md`

---

### 📊 NSE Liquidity Research (Kept Separate)

*Your quantitative finance work — separate from ATLAS, not folded in.*

**Liquidity impact on trading strategies** — NSE (Nairobi Stock Exchange), 2007–2026

- Short selling, momentum, mean reversion, pairs arbitrage
- 12 NSE stocks + 4 FX pairs + T-Bill benchmarks

<details><summary>🔍 Key Findings</summary>

- **Liquidity is the dominant factor** in strategy effectiveness on NSE
- **Short selling** becomes increasingly difficult in low-liquidity regimes (broader spreads, higher borrowing costs)
- **Momentum strategies** maintain alpha but with greater tail risk in thinly traded stocks
- **Pairs arbitrage** is relatively liquidity-insensitive due to offsetting exposure
- **15-year forward stress tests** show significant drawdown risk during liquidity crunches

</details>

---

### 💻 Projects & Repositories

| Repo | Description |
|---|---|
| **[ATLAS](https://github.com/harvey254-del/ATLAS)** | 🎯 **Non-profit skills talent matching** — work looks for people. Local-first, zero API keys, bias-reduced matching. Skills-verified team assembly from posted problems. |
| [**nse-liquidity-strategies**](https://github.com/harvey254-del/nse-liquidity-strategies) | 📊 Complete research program on NSE liquidity & trading strategies (15 Python scripts, 12 stock CSVs, 4 FX series, T-Bill rates, 20-year unified dataset, interactive dashboards) |
| [**Research papers & reports**](https://github.com/harvey254-del?tab=repositories&q=paper+or+report+or+guide+or+methodology) | 📄 NSE Quantitative Edge Report, Kenyan Market Quant Master Guide, NSE Derivatives Quant Lab Report, Forward 15-Year Predictive Stress Test, ML Hedging Alpha Report, 4th Street Kenyan Market Alpha Report |
| [**gs-quant/terminal**](https://github.com/harvey254-del/gs-quant-terminal) | ⚡ NSE quantitative trading interface application (5 app files + MIT license with share-alike commercialization clause) |

---

### 📫 Contact

- **GitHub:** [@harvey254-del](https://github.com/harvey254-del)
- **ATLAS (Non-Profit):** [harvey254-del/ATLAS](https://github.com/harvey254-del/ATLAS)
- **ResearchGate:** Harvey Ochieng - Quant Finance | NSE
- **Upwork:** NSE Data Analysis & Strategy Development

---

### 🛠️ Technical Stack

**ATLAS (Non-Profit Skills Matching):**
- Local embeddings: `all-MiniLM-L6-v2` via sentence-transformers (384 dim, no API key)
- Vector store: ChromaDB (embedded / Docker, no API keys needed)
- Auth: Supabase free tier (email/password + social logins)
- Stack: Next.js + Tailwind CSS + Supabase + ChromaDB + sentence-transformers

**Quantitative Finance (NSE Liquidity):**
- Python: pandas, numpy, scipy, yfinance, vectorbt, alphalens, plotly
- Jupyter, scikit-learn for ML signals
- Custom backtest engines, hybrid AI/quant approaches
- NSE market data, FX rates, T-Bill benchmarks
- Interactive HTML dashboards (0 runtime dependencies)
- Mermaid charts, QuickChart embeds

**Infrastructure:**
- Git repository management, git history rewriting for email privacy
- Standalone dashboard HTML generation (file:/// compatible)
- ChromaDB + Supabase for ATLAS local-first

---

### 🌐 Public Repos

- **ATLAS** — `https://github.com/harvey254-del/ATLAS` — Non-profit skills talent matching (headline repo)
- **nse-liquidity-strategies** — `https://github.com/harvey254-del/nse-liquidity-strategies` — NSE research program
- **gs-quant/terminal** — `https://github.com/harvey254-del/gs-quant-terminal` — Quantitative trading interface

---

***Last updated:** December 2026 | ATLAS non-profit: zero-API-key skills matching — work looks for people | NSE data: through 2026 Q4 | Profile restructured to lead with ATLAS vision: "Work looks for people"***