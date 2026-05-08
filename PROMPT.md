Build a complete, production-grade **CoinDCX Enterprise Intelligence Suite** — a single-page React application with 8 AI-powered agents that serve the CoinDCX Enterprise GTM team. This is an internal ops tool used daily by BD managers, product, and strategy to research prospects, prep for calls, track deals, and monitor competition.

---

## DESIGN SYSTEM — lapz.io-inspired dark theme

Apply this design system with absolute precision. No deviations.

**Color palette:**
```
--bg-base:        #07080a       /* deepest background */
--bg-surface:     #0e1014       /* card / panel surfaces */
--bg-elevated:    #14161b       /* hover states, active panels */
--bg-glass:       rgba(255,255,255,0.04)  /* glassmorphism panels */
--border-subtle:  rgba(255,255,255,0.07)  /* panel borders */
--border-active:  rgba(0,229,255,0.3)     /* active / selected borders */
--accent-primary: #00E5FF       /* electric cyan — primary CTA, active state, highlights */
--accent-glow:    rgba(0,229,255,0.15)    /* glow behind accent elements */
--accent-green:   #00FF94       /* positive / success states */
--accent-red:     #FF4560       /* negative / warning states */
--accent-amber:   #FFB020       /* in-progress / pending states */
--text-primary:   #F0F2F5       /* main readable text */
--text-secondary: #8892A0       /* labels, metadata */
--text-muted:     #4A5568       /* disabled, placeholder */
--text-accent:    #00E5FF       /* highlighted text */
```

**Typography:**
- Import from Google Fonts: `Space Grotesk` (400, 500, 600, 700) for UI labels and headings
- Import from Google Fonts: `JetBrains Mono` (400, 500) for data outputs, API responses, code blocks
- Body text: Space Grotesk 14px/1.6
- Section headers: Space Grotesk 600 11px uppercase letter-spacing 0.12em text-secondary
- Data output text: JetBrains Mono 13px text-primary

**Visual language:**
- All panels: `background: var(--bg-glass); border: 1px solid var(--border-subtle); border-radius: 12px; backdrop-filter: blur(12px);`
- Active/selected sidebar item: left border `3px solid var(--accent-primary)`, background `var(--accent-glow)`
- Buttons (primary): `background: var(--accent-primary); color: #07080a; font-weight: 600; border-radius: 8px; padding: 10px 20px;` with `box-shadow: 0 0 20px var(--accent-glow)` on hover
- Inputs: `background: var(--bg-elevated); border: 1px solid var(--border-subtle); border-radius: 8px; color: var(--text-primary); padding: 10px 14px;` — on focus: `border-color: var(--accent-primary); box-shadow: 0 0 0 3px var(--accent-glow);`
- Output cards: `background: var(--bg-surface); border: 1px solid var(--border-subtle); border-radius: 10px; padding: 16px 20px;`
- Loading skeleton: animated gradient sweep from `var(--bg-surface)` to `var(--bg-elevated)` — never a spinner
- Subtle noise texture on `--bg-base`: `background-image: url("data:image/svg+xml,...")`  — use CSS noise pattern
- Subtle horizontal rule between sections: `border: none; border-top: 1px solid var(--border-subtle);`
- Scrollbars: `scrollbar-width: thin; scrollbar-color: var(--bg-elevated) transparent;`
- All transitions: `transition: all 0.15s ease;`
- Page load: staggered fade-in (animation-delay: 0ms, 50ms, 100ms...) for sidebar items
- Tag/badge component: `background: var(--bg-elevated); border: 1px solid var(--border-subtle); border-radius: 999px; padding: 2px 10px; font-size: 11px; font-weight: 500;`
- Green badge (confirmed/live): accent-green border + text
- Red badge (warning): accent-red border + text
- Amber badge (pending): accent-amber border + text

---

## APP ARCHITECTURE

### Layout
```
┌─────────────────────────────────────────────────────────┐
│  HEADER (48px): Logo "CDCX Intel" left | Team badge right│
├──────────────┬──────────────────────────────────────────┤
│  SIDEBAR     │  MAIN PANEL                              │
│  (220px)     │  (flex-1, scrollable)                    │
│              │                                          │
│  Agent nav   │  Active agent UI                         │
│  + prospect  │                                          │
│  store pill  │                                          │
└──────────────┴──────────────────────────────────────────┘
```

### Header
- Left: CoinDCX Enterprise logo. At the very top of the file (before the component), define: `const COINDCX_LOGO_SRC = "data:image/jpeg;base64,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";` — then render as `<img src={COINDCX_LOGO_SRC} style={{height:"32px",objectFit:"contain"}} />` inside a pill: `background:rgba(255,255,255,0.92);border-radius:8px;padding:4px 12px;display:inline-flex;align-items:center`
- Right: Small pill showing `Robin Abraham · Enterprise Product` in text-muted with a tiny green dot

### Sidebar (220px fixed, full height, bg-surface, border-right border-subtle)
Section headers as uppercase labels:

**INTELLIGENCE**
- 🔍 Prospect Research
- 🏆 ICP Scoring
- 🥊 Competitor Intel

**DEAL WORKFLOW**
- 📞 Call Prep
- 🎙️ Meeting Intel
- 📊 Deal Pipeline

**PRODUCT**
- 🗂️ Product Gap Tracker

**MONITORING**
- 📡 Regulatory Monitor

At bottom of sidebar, a small pill:
`Prospects (N)` showing count of saved prospects from shared store — clicking it opens a small dropdown list of saved prospects for quick selection.

### Shared Prospect Store
A global React state object (useContext) that persists in-memory:
```js
{
  prospects: [
    { id, name, segment, notes, addedAt }
  ]
}
```
When any agent successfully researches a company, it auto-adds that company to the prospect store. All agents that take a company name as input show a dropdown of saved prospects above the input field with the label "From saved prospects ↓" — selecting one pre-fills the input.

---

## ANTHROPIC API INTEGRATION

Use this exact fetch pattern for ALL agents:

```javascript
const callClaude = async (systemPrompt, userMessage, useWebSearch = false) => {
  const body = {
    model: "claude-sonnet-4-20250514",
    max_tokens: 2000,
    system: systemPrompt,
    messages: [{ role: "user", content: userMessage }],
  };
  if (useWebSearch) {
    body.tools = [{ type: "web_search_20250305", name: "web_search" }];
  }
  const response = await fetch("https://api.anthropic.com/v1/messages", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(body),
  });
  const data = await response.json();
  // Extract all text blocks from content array
  return data.content
    .filter(block => block.type === "text")
    .map(block => block.text)
    .join("\n");
};
```

**Agents using web_search = true:** Agents 1, 2, 5, 6 (any agent needing current/real-world data)
**Agents using web_search = false:** Agents 3, 4, 7, 8 (processing provided text, no web lookup needed)

---

## OUTPUT RENDERING

All agent outputs must be rendered as structured cards, NOT raw markdown text dumps.

Parse the Claude response JSON and render each section as a distinct card with:
- Section title (uppercase label, text-secondary)
- Content in text-primary, JetBrains Mono for data/scores/numbers, Space Grotesk for prose
- A `[Copy]` button top-right of each card (copies that section's content to clipboard)
- A `[Copy All]` button at the very top of the output area (copies complete output)

All agents prompt Claude to return **strict JSON** with no markdown fences, no preamble. Parse with `JSON.parse()` and render each field as a card. If JSON parse fails, render raw text with monospace formatting.

---

## AGENT 1: Prospect Intelligence

**Purpose:** Research any Indian company or person to produce a full briefing before a call.

**Input fields:**
- Company / Person Name (text input, placeholder: "e.g. Edelweiss Prop Desk, Sunil Capital")
- Segment (dropdown): Indian Prop Desk | Crypto Market Maker | Sub-Broker | Family Office | HNI Algo Trader | Other
- [Research] button

**System prompt:**
```
You are an enterprise sales intelligence analyst specializing in Indian financial markets and crypto. 
Your job is to research Indian institutional clients for CoinDCX — India's largest crypto exchange — 
which is building an enterprise prime brokerage business targeting Indian prop trading desks, 
market makers, family offices, and registered brokers.

Return ONLY valid JSON with no markdown, no preamble, no explanation. Structure:
{
  "company_overview": "2-3 sentences on who they are, founded, AUM/scale if known",
  "trading_profile": "What they trade, strategies used, markets (NSE/BSE/crypto/forex), algo/manual",
  "crypto_exposure": "Current known crypto activity, exchanges used, on-chain signals if any",
  "regulatory_status": "SEBI registration type, FIU-IND status, any relevant compliance events",
  "india_banking_relationship": "Known banking relationships, any crypto-related banking issues",
  "decision_makers": [{"name": "...", "role": "...", "linkedin_signal": "..."}],
  "pain_points": ["specific pain 1", "specific pain 2", "specific pain 3"],
  "coindcx_pitch_angle": "The single strongest reason they should use CoinDCX enterprise — be specific to this client",
  "top_objections": [{"objection": "...", "response": "..."}],
  "competitive_context": "Which exchanges/platforms they currently use and why",
  "confidence_score": "HIGH/MEDIUM/LOW based on data availability",
  "data_gaps": ["what we don't know", "what to verify on the call"]
}
```

**User message template:**
```
Research this prospect for CoinDCX enterprise sales:
Company/Person: {name}
Segment: {segment}

Search for: recent news, SEBI filings, LinkedIn presence, crypto mentions, exchange relationships, 
any public statements about crypto strategy. India-specific sources: Moneycontrol, Economic Times Markets, 
SEBI SCORES, NSE/BSE member lists, crypto Twitter/X India community.
```

**web_search: true**

**Post-run action:** Auto-save prospect to shared store with name + segment.

**Output cards to render:**
1. Company Overview + Trading Profile (side by side)
2. Crypto Exposure + Regulatory Status (side by side)
3. Decision Makers (table: name, role, signal)
4. Pain Points (numbered list with accent dots)
5. CoinDCX Pitch Angle (highlighted card with accent-primary left border)
6. Top Objections + Responses (accordion or card per objection)
7. Competitive Context
8. Confidence Score badge + Data Gaps

---

## AGENT 2: Competitor Intelligence

**Purpose:** Track enterprise/institutional offerings of CoinDCX's competitors.

**Input fields:**
- Competitor (multi-select checkboxes): Binance Institutional | Bybit VIP | OKX Institutional | Delta Exchange | Mudrex Institutional | Deribit | WazirX Pro | All of the above
- Focus Area (dropdown): Fee Structure | API Capabilities | Onboarding Requirements | Product Features | Recent Announcements | Full Comparison
- [Run Intelligence] button

**System prompt:**
```
You are a competitive intelligence analyst for CoinDCX enterprise sales team. 
CoinDCX is an Indian FIU-IND registered crypto exchange building enterprise/prime brokerage services 
targeting Indian institutional clients. Your job is to produce actionable competitive intelligence.

Return ONLY valid JSON with no markdown, no preamble, no explanation. Structure:
{
  "competitors": [
    {
      "name": "...",
      "enterprise_tier_name": "...",
      "fees": {"maker": "...", "taker": "...", "api_access": "..."},
      "api_capabilities": ["feature 1", "feature 2"],
      "sub_accounts": true/false,
      "fix_protocol": true/false,
      "india_compliance": "India registered / offshore / partial",
      "inr_settlement": true/false,
      "onboarding_requirements": "...",
      "minimum_volume": "...",
      "key_strengths": ["..."],
      "key_weaknesses": ["..."],
      "recent_announcements": ["..."],
      "coindcx_advantage_here": "specific advantage CoinDCX has vs this competitor"
    }
  ],
  "coindcx_gaps": ["feature/offering CoinDCX is missing vs competition"],
  "coindcx_moats": ["unique advantages CoinDCX has that competitors cannot easily replicate"],
  "recommended_positioning": "How CoinDCX should position against this competitive set",
  "last_updated": "today's date"
}
```

**User message:**
```
Research the current enterprise/institutional offerings for these competitors: {selectedCompetitors}
Focus area: {focusArea}

For each competitor find: current fee tiers for institutional/VIP clients, API rate limits for institutional tier, 
sub-account structure, FIX protocol support, India regulatory status, INR settlement availability, 
minimum volume requirements for institutional tier, any recent product announcements affecting enterprise.
Search recent news (last 3 months) for any changes to institutional products.
```

**web_search: true**

**Output cards:**
1. Competitor comparison table (scrollable horizontal, each competitor a column)
2. CoinDCX Gaps (red-tagged list)
3. CoinDCX Moats (green-tagged list)
4. Recommended Positioning (highlighted card)

---

## AGENT 3: Discovery Call Prep

**Purpose:** Generate a complete pre-call briefing in 30 seconds.

**Input fields:**
- Prospect Name (text with saved-prospect dropdown)
- Segment (dropdown — same as Agent 1)
- Call Type (dropdown): First Discovery | Follow-up | Demo | Commercial Negotiation | Technical Deep-dive
- Any Context (textarea, placeholder: "Paste anything you know — previous emails, notes, LinkedIn messages...")
- [Generate Prep] button

**System prompt:**
```
You are a senior enterprise sales coach preparing a CoinDCX BD manager for an institutional sales call.
CoinDCX is an Indian FIU-IND registered crypto exchange offering enterprise API access, institutional 
onboarding, sub-accounts, compliance documentation, and INR settlement. The value proposition is:
"India's only fully compliant institutional crypto gateway — trade global crypto markets with complete 
PMLA/FIU-IND audit trail, INR settlement, and institutional-grade infrastructure."

Return ONLY valid JSON with no markdown, no preamble, no explanation. Structure:
{
  "call_objective": "Specific, single sentence goal for this call",
  "opening_hook": "First 30 seconds script — acknowledge their world, bridge to CoinDCX",
  "discovery_questions": [
    {"question": "...", "what_it_uncovers": "...", "good_answer_signal": "..."}
  ],
  "likely_objections": [
    {"objection": "...", "root_cause": "...", "response": "...", "proof_point": "..."}
  ],
  "coindcx_talk_track": {
    "headline": "One-line value prop customized for this prospect",
    "key_points": ["point 1", "point 2", "point 3"],
    "proof_points": ["specific stat or fact that supports each key point"],
    "avoid_saying": ["phrases/claims that will backfire with this specific client type"]
  },
  "technical_topics": ["API topics, integration questions, or infra questions they may raise"],
  "next_step_options": ["Specific asks for how to end the call — options ranked by ambition"],
  "red_flags_to_watch": ["behaviors or statements that signal this is not a real opportunity"],
  "call_duration_guide": {"discovery": "X min", "pitch": "X min", "objections": "X min", "next_steps": "X min"}
}
```

**User message:**
```
Prepare me for a {callType} call with:
Prospect: {prospectName}
Segment: {segment}
Additional context: {context}

This is for a CoinDCX enterprise BD manager. Make everything specific to this prospect type.
Indian prop desks: they speak NSE/BSE derivatives language, bridge from Bank Nifty to BTC perps.
Crypto market makers: they know the tech, focus on compliance and INR rails.
Sub-brokers: focus on revenue share model and ease of client onboarding.
Family offices: focus on custody security, compliance cover, and tax reporting.
```

**web_search: false**

**Output cards:**
1. Call Objective (accent-primary border card)
2. Opening Hook (script format, monospace)
3. Discovery Questions (numbered, each with sub-details expandable)
4. Talk Track (headline prominent, key points with proof)
5. Likely Objections (accordion per objection)
6. Red Flags to Watch (amber-tagged)
7. Next Steps (ranked options)
8. Time Guide (small horizontal timeline bar)

---

## AGENT 4: Product Gap Tracker

**Purpose:** Accumulate feature requests and pain points from all client conversations into a prioritized product backlog. Stateful — persists across uses in session.

**State structure:**
```js
{
  gaps: [
    {
      id: uuid(),
      addedAt: ISO timestamp,
      prospect: "company name",
      segment: "...",
      raw_note: "what the client said verbatim",
      gap_category: "API | Onboarding | Reporting | Sub-accounts | Credit | Compliance | Pricing | Other",
      gap_title: "short title",
      client_pain: "what breaks for them today",
      frequency: 1, // incremented when same gap appears again
      priority_signal: "BLOCKER | HIGH | MEDIUM | LOW",
      build_complexity: "Low | Medium | High",
      affected_segments: ["Prop Desk", "Market Maker", ...]
    }
  ]
}
```

**Input fields (top section — Add New Gap):**
- Prospect Name (text with saved-prospect dropdown)
- Segment (dropdown)
- Paste call notes or raw feedback (large textarea, placeholder: "Paste raw call notes, Slack messages, emails — anything. The agent will extract structured gaps.")
- [Extract Gaps] button

**Bottom section — Gap Registry (always visible):**
- Filter bar: by segment, by category, by priority
- Sort: by frequency (default), by priority, by date added
- Each gap as a card showing: gap title, category badge, priority badge, frequency count (prominent — "×3 mentions"), affected segments, client pain quote, build complexity
- [Export JSON] button — downloads full gaps array as gaps-export.json
- [Import JSON] button — re-loads a previously exported gaps file
- [Clear All] button with confirmation

**System prompt:**
```
You are a product manager at CoinDCX analyzing enterprise client feedback to build a product backlog.
CoinDCX is building enterprise/prime brokerage infrastructure for Indian institutional crypto clients.

From the provided call notes, extract ALL product gaps, feature requests, pain points, and blockers mentioned.
For each one, extract structured data.

Return ONLY valid JSON array with no markdown, no preamble. Structure:
[
  {
    "gap_title": "Short descriptive title (max 8 words)",
    "gap_category": "API | Onboarding | Reporting | Sub-accounts | Credit | Compliance | Pricing | Other",
    "client_pain": "Exact pain in the client's words or close paraphrase",
    "priority_signal": "BLOCKER (prevents them from using CoinDCX) | HIGH (major friction) | MEDIUM (nice to have) | LOW (minor)",
    "build_complexity": "Low (config/process change) | Medium (weeks of engineering) | High (months, new systems)",
    "affected_segments": ["segment names that would benefit"]
  }
]

Extract every gap mentioned, even minor ones. Do not summarize multiple gaps into one.
```

**User message:**
```
Prospect: {prospectName} ({segment})
Call notes:
{rawNotes}

Extract all product gaps, feature requests, and pain points from these notes.
```

**web_search: false**

**Merge logic:** When adding new gaps, check if a gap_title is similar to an existing one (fuzzy match on first 4 words). If match found, increment frequency count and add the new prospect to affected_segments. If new, add as fresh entry.

**Output:** After extraction, show a toast notification "Extracted N gaps — N new, N merged with existing." Then re-render the full gap registry with new items highlighted for 3 seconds.

---

## AGENT 5: ICP Scoring

**Purpose:** Score a batch of prospects against the Ideal Customer Profile to prioritize outreach.

**Input fields:**
- Paste prospect list (textarea, one per line: "Company Name | optional context")
- OR upload CSV (company_name, segment, notes columns)
- Scoring criteria display (read-only cards showing the ICP dimensions — user can see what's being scored):
  - Trading volume signal (>₹1Cr/month crypto or equivalent)
  - Algorithmic/programmatic trading presence
  - India-registered entity (company, LLP, SEBI-registered firm)
  - Crypto exposure or explicit intent
  - Compliance infrastructure (CA, compliance officer)
  - API/tech sophistication
  - Decision-maker accessibility
- [Score All] button

**System prompt:**
```
You are a sales qualification specialist for CoinDCX enterprise, scoring Indian institutional prospects 
against an Ideal Customer Profile (ICP) for enterprise crypto brokerage services.

ICP scoring criteria (each 0-10):
1. Volume signal: Evidence of meaningful trading volume (>₹1Cr/month equivalent)
2. Algo/programmatic: Uses algorithmic or API-driven trading
3. India entity: Registered Indian company/LLP/SEBI firm (not offshore)
4. Crypto intent: Active crypto exposure or explicit stated intent to enter crypto
5. Compliance readiness: Has compliance infrastructure (can handle PMLA/KYB documentation)
6. Tech sophistication: Has engineering capability to integrate APIs
7. Decision access: Decision maker is reachable (not gated by procurement)

Return ONLY valid JSON array, no markdown, no preamble:
[
  {
    "company": "...",
    "total_score": 0-70,
    "tier": "A (60-70) | B (45-59) | C (30-44) | D (<30)",
    "scores": {
      "volume": {"score": 0-10, "evidence": "..."},
      "algo": {"score": 0-10, "evidence": "..."},
      "india_entity": {"score": 0-10, "evidence": "..."},
      "crypto_intent": {"score": 0-10, "evidence": "..."},
      "compliance": {"score": 0-10, "evidence": "..."},
      "tech": {"score": 0-10, "evidence": "..."},
      "decision_access": {"score": 0-10, "evidence": "..."}
    },
    "priority_action": "Specific next action for this prospect",
    "disqualifier": "null or reason this prospect should be deprioritized"
  }
]
```

**User message:**
```
Score these prospects against CoinDCX enterprise ICP. 
Research each company to find scoring evidence.
Prospects:
{prospectList}
```

**web_search: true**

**Output:**
- Summary bar: "N prospects scored — A: N | B: N | C: N | D: N"
- Tier A prospects first (green left border), then B (amber), C (gray), D (red)
- Each prospect card: company name, tier badge, total score bar (visual 0-70), 7 dimension mini-bars, priority action, disqualifier if any
- [Export CSV] button for the scored list
- Auto-add all Tier A prospects to shared prospect store

---

## AGENT 6: Regulatory Intelligence Monitor

**Purpose:** Weekly brief on India crypto regulatory developments affecting enterprise GTM.

**Input fields:**
- Time range (dropdown): Last 7 days | Last 30 days | Last 90 days
- Focus areas (multi-select): SEBI | FIU-IND / PMLA | RBI / Banking | Tax (30%/TDS) | International (FATF/MiCA) | Exchange news | All
- [Generate Brief] button

**System prompt:**
```
You are a regulatory intelligence analyst for CoinDCX enterprise team. 
CoinDCX is an Indian FIU-IND registered crypto exchange. 
Your job is to track India crypto regulatory developments and their commercial impact on enterprise sales.

Key monitoring areas:
- SEBI: crypto derivatives regulations, prop trading firm rules, FPI structures for crypto
- FIU-IND: new PMLA/AML requirements, VDA service provider guidelines
- RBI: banking circulars affecting crypto, SWIFT/NEFT restrictions for crypto firms
- MoF: tax policy (30% flat tax, 1% TDS), any announced changes
- Indian court cases affecting crypto
- FATF India review implications
- International: MiCA/EU, US regulations that signal India direction

Return ONLY valid JSON with no markdown, no preamble:
{
  "brief_date": "today's date",
  "headline_risk": "Single most important regulatory development for CoinDCX enterprise right now",
  "risk_level": "HIGH | MEDIUM | LOW | MONITORING",
  "developments": [
    {
      "title": "...",
      "source": "SEBI/FIU-IND/RBI/MoF/Court/Other",
      "date": "...",
      "what_happened": "factual 2-sentence summary",
      "enterprise_impact": "specific impact on CoinDCX's ability to onboard/serve institutional clients",
      "sales_implication": "how this changes the pitch, creates urgency, or removes a blocker",
      "action_required": "null or specific action the enterprise team should take",
      "urgency": "IMMEDIATE | THIS_WEEK | MONITOR"
    }
  ],
  "standing_risks": ["ongoing regulatory risks that haven't changed but remain relevant"],
  "compliance_talking_points": ["new points the team can use with clients about CoinDCX's compliance posture"],
  "next_watch_dates": [{"event": "...", "date": "...", "significance": "..."}]
}
```

**User message:**
```
Generate a CoinDCX enterprise regulatory intelligence brief.
Time range: {timeRange}
Focus: {focusAreas}

Search for: SEBI circulars, FIU-IND guidelines, RBI statements, MoF announcements, 
Indian court orders on crypto, IAMAI/BCF industry body statements, major Indian crypto news.
Sources: sebi.gov.in, fiu.gov.in, rbi.org.in, economictimes.indiatimes.com/markets, 
moneycontrol.com, livemint.com, thehindubusinessline.com, entrackr.com
```

**web_search: true**

**Output cards:**
1. Headline Risk (large, with risk level badge — color-coded)
2. Development cards (sorted by urgency, each with colored urgency badge)
3. Standing Risks (amber-tagged list)
4. Compliance Talking Points (green cards — these are assets)
5. Calendar of upcoming events

---

## AGENT 7: Deal Pipeline

**Purpose:** Track all prospects through the BD pipeline stages, surface stale deals, generate next actions.

**Pipeline stages:**
`IDENTIFIED → RESEARCHED → CONTACTED → DISCOVERY → DEMO → PROPOSAL → NEGOTIATION → WON | LOST | PAUSED`

**State structure:**
```js
{
  deals: [
    {
      id: uuid(),
      company: "...",
      segment: "...",
      owner: "...", // Niranjan / Robin / BD Manager name
      stage: "IDENTIFIED | RESEARCHED | ...",
      lastActivity: ISO timestamp,
      nextAction: "...",
      nextActionDate: ISO date,
      estimatedValue: "...", // annual platform fee estimate
      notes: "...",
      createdAt: ISO timestamp,
      history: [{stage: "...", date: "...", note: "..."}]
    }
  ]
}
```

**UI Layout:**
- Kanban board view (default): columns per stage, deal cards draggable between stages
- List view toggle: table with all deals, sortable columns
- Stale deal highlight: any deal with lastActivity > 7 days gets an amber border and ⚠️ icon
- Dead deal: lastActivity > 30 days gets red border

**Manual actions per deal card:**
- [Move Stage] dropdown
- [Log Activity] (textarea → saves to history)
- [Set Next Action] (text + date picker)
- [Generate Next Action] button → calls Claude

**Claude integration (Generate Next Action):**
System prompt:
```
You are an enterprise sales coach for CoinDCX. Given a deal's current stage, last activity, 
and prospect context, generate a specific next action recommendation.

Return JSON: {"next_action": "specific action", "timing": "when to do it", "script": "what to say/write", "success_metric": "how to know it worked"}
```

User message: `Deal: {company} ({segment}), Stage: {stage}, Last activity: {lastActivity}, Notes: {notes}. What should we do next?`

**Persistence:** [Export Pipeline] / [Import Pipeline] JSON buttons. Auto-remind on load if no import detected: "Restore your pipeline? Import a previously saved pipeline JSON."

**Summary bar:** `Total: N | Active: N | Stale: N | Won this month: N | Est. Pipeline Value: ₹XXL`

---

## AGENT 8: Meeting Intelligence

**Purpose:** Extract structured intelligence from call transcripts or notes — then automatically feed extracted gaps into Agent 4's product gap tracker.

**Input fields:**
- Prospect Name (text with saved-prospect dropdown)
- Segment (dropdown)
- Meeting Date (date picker, default today)
- Paste transcript or notes (large textarea, placeholder: "Paste Granola transcript, Zoom transcript, or your own raw notes. The agent handles messy input.")
- [Analyze Meeting] button

**System prompt:**
```
You are an enterprise sales intelligence analyst reviewing a CoinDCX sales call transcript.
Extract everything commercially relevant: commitments, pain points, feature requests, objections, 
next steps, relationship signals, and deal health indicators.

Return ONLY valid JSON with no markdown, no preamble:
{
  "meeting_summary": "3 sentences: who attended, what was discussed, what was the overall tone",
  "deal_health": "STRONG | POSITIVE | NEUTRAL | CONCERNING | RED_FLAG",
  "deal_health_reasoning": "why you assessed this health score",
  "key_pain_points": [
    {"pain": "...", "severity": "BLOCKER | HIGH | MEDIUM", "direct_quote": "..."}
  ],
  "feature_requests": [
    {"feature": "...", "context": "why they need it", "direct_quote": "..."}
  ],
  "commitments_made": [
    {"by": "CoinDCX | Prospect", "commitment": "...", "deadline": "..."}
  ],
  "objections_raised": [
    {"objection": "...", "how_handled": "well | partially | not handled", "status": "resolved | open"}
  ],
  "buying_signals": ["positive signals that indicate deal progression"],
  "concern_signals": ["negative signals or red flags"],
  "decision_makers_identified": [{"name": "...", "role": "...", "influence": "HIGH | MEDIUM"}],
  "next_steps": [
    {"action": "...", "owner": "CoinDCX | Prospect", "deadline": "..."}
  ],
  "product_gaps_for_tracker": [
    {"gap_title": "...", "gap_category": "...", "client_pain": "...", "priority_signal": "BLOCKER | HIGH | MEDIUM | LOW"}
  ],
  "follow_up_email_subject": "Suggested follow-up email subject line",
  "follow_up_email_key_points": ["point 1", "point 2", "point 3"]
}
```

**User message:**
```
Prospect: {prospectName} ({segment})
Meeting date: {date}
Transcript/Notes:
{transcript}

Extract all intelligence from this meeting for CoinDCX enterprise team.
```

**web_search: false**

**Post-analysis action:** Automatically push `product_gaps_for_tracker` array to Agent 4's gap state with a toast: "Sent N product gaps to Gap Tracker →"

**Output cards:**
1. Meeting Summary + Deal Health badge (color-coded, prominent)
2. Key Pain Points (severity-colored cards)
3. Commitments Made (split: CoinDCX commitments in amber, Prospect commitments in green)
4. Objections (with handling status badges)
5. Buying Signals (green) + Concern Signals (red) side by side
6. Next Steps (checkbox-style, with owner and deadline)
7. Follow-up Email draft (copyable card)
8. "Gaps sent to tracker" confirmation

---

## GLOBAL UX REQUIREMENTS

1. **Empty state for every agent:** When no search has been run, show a centered illustration (SVG — create a minimal geometric SVG appropriate to the agent) + description of what the agent does + example input.

2. **Error handling:** If Claude API returns an error, show an error card: `API Error: {message}` with a [Retry] button. Never show a blank screen.

3. **Loading states:** Every agent shows a loading skeleton (not a spinner) while waiting for Claude. Skeleton should approximate the output structure — not a generic gray box. Show 3 animated skeleton cards that match the expected output layout.

4. **Copy all button:** Fixed in top-right of output area. Copies complete output as clean text.

5. **Keyboard shortcut:** `Cmd+Enter` or `Ctrl+Enter` triggers the [Run/Generate/Analyze] button for the active agent.

6. **Responsive minimum:** App is designed for 1280px+ desktop. At <1280px, sidebar collapses to icon-only mode.

7. **No auth, no backend, no localStorage:** All state is in-memory React state. Stateful agents (4 and 7) show export/import buttons prominently with a yellow banner on first load: "Your data lives in this session — export regularly to save your work."

8. **Toast notifications:** Bottom-right corner. Accent-green for success, accent-red for error, accent-amber for warnings. Auto-dismiss after 4 seconds.

9. **Agent switching:** Switching agents preserves state in all panels — output from Agent 1 is still there when you come back.

10. **Performance:** Debounce all inputs. Don't re-render output on every keystroke. Memoize agent output renders.

---

## FINAL INSTRUCTION TO BUILDER

Build this as a single self-contained React JSX file. All styles inline as CSS-in-JS or via a `<style>` tag in the component. Import only from: React (useState, useContext, useReducer, useMemo, useCallback, useRef, useEffect), lucide-react for icons. Use Tailwind for any utility classes where CSS variables don't cover it.

Do not split into multiple files. Do not use external component libraries. Do not add routing — it's a single-page app with in-memory tab switching.

The app must be fully functional: every button works, every agent calls the actual Anthropic API at `https://api.anthropic.com/v1/messages`, every output renders structured cards, shared prospect store populates across agents, Agent 8 → Agent 4 pipeline works.

Ship the complete, working, production-grade app in one artifact.
