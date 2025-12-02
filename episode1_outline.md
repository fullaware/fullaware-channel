# Episode 1 Show Outline - Full Aware AI Homelab

## Episode Metadata

**Title:** Baseline Performance: Testing Local LLM Inference on M4 Pro MacBook

**Target Duration:** 15 minutes (max)

**Episode Description:** 
We're establishing baseline performance metrics for our AI homelab setup. In this episode, we'll configure our MacBook Pro M4 Pro for optimal LLM inference, select models that fit within our VRAM constraints, and set up our testing methodology to measure tokens per second, time to first token, and tool usage capabilities for each model.

**Channel:** Full Aware - AI Homelab

---

## Segment Breakdown

### Segment 1: Intro (0:00 - 2:00)
**Duration:** 2 minutes

**Key Talking Points:**
- Welcome to Full Aware - AI Homelab channel
- Quick hook: "Can a MacBook Pro run production-grade private LLMs?"
- Today's episode: Establishing baseline performance metrics
- Why this matters: Setting up for future episodes on AI memory management, S3 object storage, MongoDB integration
- What we'll cover: Hardware overview, VRAM configuration, model selection, testing methodology

**Visual Notes:**
- **Opening Shot:** Medium shot of host at desk with MacBook Pro visible
- **B-roll:** Quick cuts of MacBook Pro (close-up of Apple logo, keyboard, screen)
- **Graphics:** Channel logo/branding overlay
- **Screen Recording:** None yet

**Production Notes:**
- Energetic, engaging tone to hook viewers
- On-screen text: "Episode 1: Baseline Performance"
- Transition: Fade to hardware overview

---

### Segment 2: Hardware Overview (2:00 - 4:00)
**Duration:** 2 minutes

**Key Talking Points:**
- MacBook Pro M4 Pro specifications
- Model Identifier: Mac16,8 (G1FBDLL/A)
- 500GB SSD Storage
- 24GB Unified Memory - why this is crucial for LLM inference
- 12 cores (8 performance, 4 efficiency) - CPU capabilities
- 16 GPU cores with Metal 3 support
- Why unified memory architecture matters for AI workloads
- Setting expectations: We're testing models that fit within VRAM constraints

**Visual Notes:**
- **Camera:** Medium shot of host, MacBook Pro on desk
- **B-roll:** 
  - Close-up of MacBook Pro (side profile showing thickness)
  - Screen showing System Information (About This Mac)
  - Close-up of keyboard/trackpad
- **Screen Recording:** 
  - System Information window showing specs
  - Highlight key numbers: 24GB Unified Memory, M4 Pro chip, 12 cores
- **Graphics:** 
  - Overlay key specs on screen: "24GB Unified Memory", "M4 Pro", "12 Cores"
  - Animated callouts for important numbers

**Production Notes:**
- Technical but accessible explanation
- On-screen text for key specs
- Transition: Cut to terminal/command line

---

### Segment 3: VRAM Configuration (4:00 - 7:00)
**Duration:** 3 minutes

**Key Talking Points:**
- Default VRAM allocation is 16GB
- We need more VRAM to fit larger models with maximum context windows
- Explaining the trade-off: More VRAM = less system RAM
- Two options: 17GB or 18GB VRAM allocation
- Why 18GB might be too aggressive (system RAM concerns)
- Live demonstration: Setting VRAM to 17GB
- Explaining the sysctl command and what it does

**Visual Notes:**
- **Camera:** Medium shot transitioning to close-up of screen
- **Screen Recording:** 
  - Terminal window with command prompt
  - Show current VRAM settings (if possible)
  - Execute: `sudo sysctl iogpu.wired_limit_mb=17408`
  - Show confirmation/output
- **B-roll:** 
  - Close-up of terminal window
  - Split screen: Terminal on one side, Activity Monitor showing memory on other
- **Graphics:**
  - Overlay explaining: "17GB VRAM = 7GB System RAM remaining"
  - Visual diagram showing memory allocation (optional)
  - Command syntax highlight box

**Production Notes:**
- Technical segment - keep it clear and concise
- On-screen text: Command syntax, memory allocation breakdown
- Transition: Smooth cut to model selection discussion

---

### Segment 4: Model Selection (7:00 - 10:00)
**Duration:** 3 minutes

**Key Talking Points:**
- Why we selected these three models
- All models fit within our 17GB VRAM constraint
- Importance of maximum context window for our use case
- Model breakdown:
  - qwen/qwen3-14b: Q4 quantization, 8.32GB, 40,960 context
  - mlx-community/gpt-oss-20b: MXFP4, 12.10GB, 131,072 context
  - mistralai/magistral-small-2509: Q4, 14.12GB, 131,072 context
- Why context window matters for AI memory management (future episodes)
- Trade-offs: Model size vs. context window vs. inference speed
- We'll test tool usage capabilities for each model (important for production AI applications)

**Visual Notes:**
- **Camera:** Medium shot of host
- **Screen Recording:**
  - Split screen or slides showing model comparison table
  - Model cards with key stats highlighted
- **B-roll:**
  - Close-up of screen showing model information
  - Terminal or browser showing Hugging Face model pages (optional)
- **Graphics:**
  - Comparison table overlay:
    - Model name | Size | Quantization | Max Context
  - Animated highlights for each model
  - Visual indicator showing which models fit in 17GB VRAM

**Production Notes:**
- Use graphics to make comparison clear
- On-screen text: Model comparison table
- Transition: Cut to testing methodology

---

### Segment 5: Testing Methodology (10:00 - 13:00)
**Duration:** 3 minutes

**Key Talking Points:**
- Two testing approaches: LM Studio API and llama.cpp
- Leveraging `llama-bench` for standardized inference speed benchmarking
- Why both? Different use cases and performance characteristics
- Primary metric: Tokens per second (throughput)
- Secondary metric: Time to first token (latency)
- Why these metrics matter for production AI applications
- Overview of testing scripts (Python and bash)
- Installing llama.cpp: `brew install llama.cpp`
- What we'll test: Same prompts across all models, repeated runs for consistency, varying prompt lengths (2k, 8k, 16k, 32k)
- Testing for tool usage: Each model will be tested for function calling and tool usage capabilities
- Why tool usage matters: Critical for AI applications that need to interact with external systems (S3, MongoDB, APIs)
- Preview: Results will be in next episode or later in series

**Visual Notes:**
- **Camera:** Medium shot of host
- **Screen Recording:**
  - Terminal showing: `brew install llama.cpp`
  - Terminal running server: `llama-server -hf ggml-org/gpt-oss-20b-GGUF --n-cpu-moe 12 -c 132096 --jinja --no-mmap`
  - Terminal running benchmark: `llama-bench -m ~/Library/Caches/llama.cpp/ggml-org_gpt-oss-20b-GGUF_gpt-oss-20b-mxfp4.gguf -t 1 -fa 1 -b 2048 -ub 2048 -p 2048,8192,16384,32768`
  - LM Studio interface (if available)
  - Brief glimpse of testing script structure (code editor)
  - Example tool usage test (function calling demonstration)
- **B-roll:**
  - Close-up of terminal during installation
  - Split screen: LM Studio on one side, terminal on other
  - Code editor showing Python/bash scripts (blurred or highlighted sections)
- **Graphics:**
  - Overlay: "Primary Metric: Tokens/Second"
  - Overlay: "Secondary Metric: Time to First Token"
  - Overlay: "Tool Usage Testing: Function Calling Capabilities"
  - Visual diagram: Testing flow (Model → API/llama.cpp → Metrics)
  - Testing checklist overlay: "Tokens/sec | Time to First Token | Tool Usage"

**Production Notes:**
- Keep technical but show the practical setup
- On-screen text: Key metrics, testing tools
- Transition: Tease results

---

### Segment 6: Preview/Teaser (13:00 - 14:00)
**Duration:** 1 minute

**Key Talking Points:**
- What's coming next: Actual performance results
- How we'll use these baselines for architectural decisions
- Tease: S3 object storage integration, MongoDB memory management
- Why baseline matters: Can't optimize what you can't measure

**Visual Notes:**
- **Camera:** Medium shot of host
- **B-roll:**
  - Quick montage: Terminal outputs, graphs/charts (if available)
  - Future episode preview visuals (optional)
- **Graphics:**
  - "Coming Up" overlay
  - Quick text: "Performance Results", "S3 Integration", "MongoDB Memory"

**Production Notes:**
- Build anticipation for next episode
- On-screen text: "Next Episode" teaser
- Transition: Fade to outro

---

### Segment 7: Outro (14:00 - 15:00)
**Duration:** 1 minute

**Key Talking Points:**
- Thank viewers for watching
- Subscribe for more AI homelab content
- Next episode preview: Performance results and analysis
- Call to action: Like, subscribe, comment with questions
- Social media handles/links (if applicable)

**Visual Notes:**
- **Camera:** Medium shot of host
- **B-roll:**
  - Channel branding/logo
  - Subscribe button animation (if available)
- **Graphics:**
  - Subscribe button overlay
  - Social media icons/links
  - "Next Episode" preview card
  - Channel logo

**Production Notes:**
- Professional, friendly closing
- On-screen text: Subscribe button, social links
- End screen: Channel branding, next video thumbnail

---

## Technical Setup Notes

### Equipment Shots Needed:
1. **MacBook Pro Close-ups:**
   - Apple logo
   - Keyboard/trackpad
   - Screen (closed and open)
   - Side profile
   - Ports (if visible)

2. **Screen Recordings:**
   - System Information window
   - Terminal sessions (VRAM configuration, llama.cpp installation)
   - LM Studio interface (if available)
   - Code editor with testing scripts
   - Activity Monitor (memory usage)

3. **Camera Angles:**
   - Medium shot: Host at desk (primary)
   - Close-up: Host explaining technical concepts
   - Overhead/down angle: MacBook Pro on desk
   - Side angle: MacBook Pro profile

### Terminal/Command Display:
- Use large, readable font in terminal
- Consider dark theme for better visibility
- Highlight important commands with graphics overlay
- Show command output clearly

### Graphics Requirements:
- Channel branding/logo
- Spec comparison tables
- Model comparison table
- Memory allocation diagram (optional)
- Testing flow diagram
- Metric callouts (Tokens/sec, Time to First Token, Tool Usage)
- Tool usage testing checklist/overlay
- Subscribe button animation
- Social media icons

---

## Production Checklist

### Pre-Production:
- [ ] Verify all hardware specs are accurate
- [ ] Test VRAM configuration commands
- [ ] Prepare model comparison table/graphics
- [ ] Set up screen recording software
- [ ] Prepare terminal with readable font/theme
- [ ] Test LM Studio interface (if using)
- [ ] Prepare code snippets for testing scripts (can be blurred/highlighted)
- [ ] Prepare tool usage test cases/function calling examples for each model

### During Production:
- [ ] Record all B-roll footage (MacBook Pro close-ups)
- [ ] Record screen captures for each segment
- [ ] Ensure good lighting for host shots
- [ ] Check audio quality
- [ ] Verify all on-screen text/graphics are readable

### Post-Production:
- [ ] Add graphics overlays for key information
- [ ] Insert B-roll at appropriate segments
- [ ] Add transitions between segments
- [ ] Include channel branding
- [ ] Add end screen with subscribe button
- [ ] Verify timing stays within 15-minute limit

---

## Notes for Cinematographer

### Visual Style:
- Clean, professional tech channel aesthetic
- Good lighting on host
- Clear, readable screen recordings
- Smooth transitions between segments
- Consistent color grading

### Pacing:
- Keep segments moving - this is technical content but should remain engaging
- Use B-roll to break up talking head segments
- Screen recordings should be clear and well-framed

### Audio:
- Clear host audio (lavalier mic recommended)
- Minimal background noise
- Consider background music (subtle, tech-focused)

### Special Considerations:
- Terminal commands need to be clearly visible
- Model names and specs should be easy to read
- Graphics should enhance, not distract from content
- Maintain consistent visual style throughout

---

## Timing Summary

| Segment | Start | End | Duration |
|---------|-------|-----|----------|
| Intro | 0:00 | 2:00 | 2:00 |
| Hardware Overview | 2:00 | 4:00 | 2:00 |
| VRAM Configuration | 4:00 | 7:00 | 3:00 |
| Model Selection | 7:00 | 10:00 | 3:00 |
| Testing Methodology | 10:00 | 13:00 | 3:00 |
| Preview/Teaser | 13:00 | 14:00 | 1:00 |
| Outro | 14:00 | 15:00 | 1:00 |
| **Total** | **0:00** | **15:00** | **15:00** |

