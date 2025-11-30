# Episode 2 Show Outline - Full Aware AI Homelab

## Episode Metadata

**Title:** NAS Infrastructure: Dell R740 Server & Network Storage Baseline

**Target Duration:** 15 minutes (max)

**Episode Description:** 
We're exploring our NAS infrastructure and establishing network storage performance baselines. In this episode, we'll dive into our Dell R740 server running Proxmox 9.x, examine its specifications, and set up testing methodology for network storage speed. This baseline is crucial for future architectural decisions around S3 object storage integration and AI memory management.

**Channel:** Full Aware - AI Homelab

---

## Segment Breakdown

### Segment 1: Intro (0:00 - 2:00)
**Duration:** 2 minutes

**Key Talking Points:**
- Welcome back to Full Aware - AI Homelab
- Quick recap: Episode 1 covered MacBook Pro LLM inference baselines
- Today's episode: NAS infrastructure and network storage performance
- Why this matters: Network storage speed affects AI memory management, S3 object storage decisions
- What we'll cover: Dell R740 server specs, Proxmox overview, network storage testing methodology
- Connection to Episode 1: How MacBook and NAS work together in our AI homelab

**Visual Notes:**
- **Opening Shot:** Medium shot of host, transition to NAS/server location
- **B-roll:** 
  - Quick recap montage from Episode 1 (MacBook Pro)
  - Transition to Dell R740 NAS server
  - Close-up of server front panel
- **Graphics:** Channel logo/branding overlay
- **Screen Recording:** None yet

**Production Notes:**
- Build on Episode 1 momentum
- On-screen text: "Episode 2: NAS Infrastructure"
- Transition: Cut to server hardware overview

---

### Segment 2: Hardware Overview - Dell R740 (2:00 - 5:00)
**Duration:** 3 minutes

**Key Talking Points:**
- Dell R740 server specifications
- 2 x Xeon Gold 6132 processors
  - 14 cores per processor = 28 total cores
  - 28 threads per processor = 56 total threads
  - Why dual processors matter for virtualization
- 256GB RAM - massive memory capacity
  - Why this matters for AI memory management workloads
  - Future use cases: MongoDB, vector databases, large context windows
- 2TB NVME storage - high-speed storage
  - Why NVME matters for AI data access
  - Storage speed impact on AI applications
- Network infrastructure: NETGEAR 8-Port Gigabit Ethernet Unmanaged PoE Switch (GS108PP)
  - Gigabit Ethernet connection between MacBook and NAS
  - PoE capability for future expansion
  - Unmanaged switch - simple, reliable networking
- Server form factor: Rack mount vs. location in homelab
- Power consumption and cooling considerations

**Visual Notes:**
- **Camera:** 
  - Wide shot: Server location/rack
  - Medium shot: Host explaining server
  - Close-up: Server front panel, status lights
- **B-roll:** 
  - Close-up of Dell R740 front panel
  - Status lights and indicators
  - Server branding/model number
  - Side/rear view showing ports (if accessible)
  - Server in context (rack or location)
  - NETGEAR switch (close-up of ports, status lights)
  - Network cables connecting MacBook and NAS through switch
- **Screen Recording:** 
  - Proxmox dashboard showing hardware specs
  - System information from within Proxmox
  - CPU, RAM, storage details highlighted
- **Graphics:** 
  - Overlay key specs: "256GB RAM", "2 x Xeon Gold 6132", "28 Cores / 56 Threads", "2TB NVME"
  - Network switch: "NETGEAR GS108PP - Gigabit Ethernet"
  - Animated callouts for important numbers
  - Visual breakdown: CPU cores, threads, memory allocation
  - Network topology: MacBook ↔ Switch ↔ NAS

**Production Notes:**
- Technical but accessible explanation
- On-screen text for key specs
- Compare/contrast with MacBook Pro from Episode 1 (optional)
- Transition: Cut to Proxmox overview

---

### Segment 3: Proxmox Overview (5:00 - 8:00)
**Duration:** 3 minutes

**Key Talking Points:**
- What is Proxmox? Enterprise-grade virtualization platform
- Proxmox 9.x - latest version features
- Why Proxmox for AI homelab?
  - Container and VM support
  - Resource management
  - Network configuration
  - Storage management
- Proxmox web interface overview
- Key features we'll use:
  - Virtual machines for services
  - Containers for lightweight workloads
  - Storage pools and management
  - Network configuration
- How Proxmox fits into our AI architecture

**Visual Notes:**
- **Camera:** Medium shot of host, transition to screen
- **Screen Recording:** 
  - Proxmox web interface/dashboard
  - Navigation through interface
  - Show key sections: VMs, Containers, Storage, Network
  - System information panel
  - Resource usage graphs
- **B-roll:**
  - Close-up of Proxmox interface
  - Split screen: Interface on one side, host explaining on other
- **Graphics:**
  - Overlay: "Proxmox 9.x - Virtualization Platform"
  - Highlight key interface elements
  - Annotations for important features

**Production Notes:**
- Show practical interface usage
- On-screen text: Key Proxmox features
- Transition: Cut to network storage testing

---

### Segment 4: Network Storage Testing Methodology (8:00 - 12:00)
**Duration:** 4 minutes

**Key Talking Points:**
- Why network storage speed matters for AI applications
- Connection to future S3 object storage integration
- Impact on AI memory management (MongoDB, vector databases)
- Network infrastructure: NETGEAR Gigabit Ethernet switch
  - Gigabit Ethernet limitations (1 Gbps theoretical max)
  - Real-world throughput expectations
  - How switch affects performance testing
- Testing approach:
  - Read/write speeds from MacBook to NAS
  - Sequential vs. random I/O
  - Large file transfers (simulating AI model weights, datasets)
  - Small file transfers (simulating memory chunks, embeddings)
- Tools for testing:
  - iperf3 for network throughput
  - dd for disk I/O testing
  - rsync for real-world transfer speeds
  - Custom Python scripts for AI-specific scenarios
- Metrics we'll measure:
  - Network throughput (Gbps)
  - Storage I/O (MB/s, IOPS)
  - Latency
  - Real-world transfer speeds
- Setting up test scenarios

**Visual Notes:**
- **Camera:** Medium shot of host
- **Screen Recording:**
  - Terminal on MacBook showing test commands
  - Terminal/SSH session on NAS showing server-side
  - Running iperf3 tests
  - Running storage I/O tests
  - Python scripts for custom testing
  - Results/output from tests
- **B-roll:**
  - Split screen: MacBook terminal and NAS terminal
  - Close-up of test results
  - Network activity indicators (if visible)
- **Graphics:**
  - Overlay: "Network Storage Testing"
  - Test metrics callouts: "Throughput", "I/O Speed", "Latency"
  - Visual diagram: MacBook ↔ NETGEAR Switch ↔ NAS flow
  - Network topology diagram showing switch in path
  - Testing checklist overlay

**Production Notes:**
- Show practical testing setup
- On-screen text: Test commands, metrics
- Transition: Preview results

---

### Segment 5: Preview/Teaser (12:00 - 13:30)
**Duration:** 1.5 minutes

**Key Talking Points:**
- What's coming next: Actual network storage performance results
- How these baselines inform architectural decisions
- Tease: S3 object storage integration, MongoDB memory management
- Connection between Episode 1 (LLM inference) and Episode 2 (storage)
- Why both baselines matter: Complete picture of AI homelab performance
- Upcoming: Integration episodes, AI memory management deep dives

**Visual Notes:**
- **Camera:** Medium shot of host
- **B-roll:**
  - Quick montage: Test results, graphs/charts (if available)
  - MacBook and NAS together (visual connection)
  - Future episode preview visuals (optional)
- **Graphics:**
  - "Coming Up" overlay
  - Quick text: "Storage Results", "S3 Integration", "MongoDB Memory", "AI Architecture"
  - Visual connection: MacBook + NAS = AI Homelab

**Production Notes:**
- Build anticipation for results and future episodes
- On-screen text: "Next Episode" teaser
- Transition: Fade to outro

---

### Segment 6: Outro (13:30 - 15:00)
**Duration:** 1.5 minutes

**Key Talking Points:**
- Thank viewers for watching
- Subscribe for more AI homelab content
- Next episode preview: Network storage performance results and analysis
- Call to action: Like, subscribe, comment with questions
- Social media handles/links (if applicable)
- Series overview: Where we're heading (AI memory management, S3 integration, etc.)

**Visual Notes:**
- **Camera:** Medium shot of host
- **B-roll:**
  - Channel branding/logo
  - Subscribe button animation (if available)
  - Series roadmap/overview (optional)
- **Graphics:**
  - Subscribe button overlay
  - Social media icons/links
  - "Next Episode" preview card
  - Channel logo
  - Episode roadmap (optional)

**Production Notes:**
- Professional, friendly closing
- On-screen text: Subscribe button, social links
- End screen: Channel branding, next video thumbnail

---

## Technical Setup Notes

### Equipment Shots Needed:
1. **Dell R740 NAS Close-ups:**
   - Front panel with status lights
   - Dell logo/branding
   - Server in rack or location (wide shot)
   - Close-up of front panel showing drive bays/status
   - Side/rear view showing ports and connections (if accessible)
   - Status indicators and LEDs

2. **NETGEAR Switch Close-ups:**
   - Front panel showing ports
   - Status lights and indicators
   - Network cables connected
   - Switch in context (showing connection to MacBook and NAS)

3. **Screen Recordings:**
   - Proxmox web interface/dashboard
   - Proxmox system information
   - Terminal sessions (SSH to server)
   - Network testing tools (iperf3, dd, etc.)
   - Test results and outputs
   - MacBook terminal showing network tests
   - Python scripts for custom testing

4. **Camera Angles:**
   - Medium shot: Host at desk (primary)
   - Close-up: Host explaining technical concepts
   - Wide shot: NAS/server location
   - Close-up: NAS front panel, status indicators
   - Medium shot: Host pointing to/explaining NAS
   - Overhead/down angle: Server (if accessible)

### Terminal/Command Display:
- Use large, readable font in terminal
- Consider dark theme for better visibility
- Highlight important commands with graphics overlay
- Show command output clearly
- Split screen: MacBook terminal and NAS terminal side-by-side

### Graphics Requirements:
- Channel branding/logo
- Server spec comparison tables
- Proxmox interface annotations
- Network testing flow diagram (MacBook ↔ Switch ↔ NAS)
- Network topology diagram
- Test metrics callouts (Throughput, I/O Speed, Latency)
- MacBook ↔ NAS visual connection
- Testing checklist overlay
- Subscribe button animation
- Social media icons

---

## Production Checklist

### Pre-Production:
- [ ] Verify all server specs are accurate
- [ ] Set up Proxmox dashboard access for screen recording
- [ ] Prepare network testing scripts/tools
- [ ] Test iperf3, dd, and other testing tools
- [ ] Prepare test scenarios (large files, small files, sequential, random)
- [ ] Set up Dell R740 for filming (ensure good lighting, accessible location)
- [ ] Prepare terminal with readable font/theme
- [ ] Test network connectivity between MacBook and NAS
- [ ] Prepare Python scripts for custom AI-specific testing scenarios

### During Production:
- [ ] Record all B-roll footage (Dell R740 close-ups)
- [ ] Record screen captures for each segment
- [ ] Ensure good lighting for host shots and server
- [ ] Check audio quality
- [ ] Verify all on-screen text/graphics are readable
- [ ] Capture network test results clearly

### Post-Production:
- [ ] Add graphics overlays for key information
- [ ] Insert B-roll at appropriate segments
- [ ] Add transitions between segments
- [ ] Include channel branding
- [ ] Add end screen with subscribe button
- [ ] Verify timing stays within 15-minute limit
- [ ] Add visual connections between MacBook and NAS

---

## Notes for Cinematographer

### Visual Style:
- Clean, professional tech channel aesthetic
- Good lighting on host and server
- Clear, readable screen recordings
- Smooth transitions between segments
- Consistent color grading with Episode 1

### Pacing:
- Keep segments moving - technical content but engaging
- Use B-roll to break up talking head segments
- Screen recordings should be clear and well-framed
- Show practical server interaction

### Audio:
- Clear host audio (lavalier mic recommended)
- Minimal background noise
- Consider server fan noise (may need audio filtering)
- Consider background music (subtle, tech-focused)

### Special Considerations:
- Server may be in a location with different lighting - plan accordingly
- Terminal commands need to be clearly visible
- Server specs and Proxmox interface should be easy to read
- Graphics should enhance, not distract from content
- Maintain consistent visual style with Episode 1
- Show connection between MacBook (Episode 1) and NAS (Episode 2)

---

## Timing Summary

| Segment | Start | End | Duration |
|---------|-------|-----|----------|
| Intro | 0:00 | 2:00 | 2:00 |
| Hardware Overview - Dell R740 | 2:00 | 5:00 | 3:00 |
| Proxmox Overview | 5:00 | 8:00 | 3:00 |
| Network Storage Testing Methodology | 8:00 | 12:00 | 4:00 |
| Preview/Teaser | 12:00 | 13:30 | 1:30 |
| Outro | 13:30 | 15:00 | 1:30 |
| **Total** | **0:00** | **15:00** | **15:00** |

---

## Additional Notes / Future Additions

*This section is for gathering information and ideas as they come up.*

### Potential Additions:
- [ ] Specific network configuration details
- [ ] Storage pool setup and configuration
- [ ] Network topology diagram
- [ ] Comparison with other storage solutions
- [ ] Cost analysis
- [ ] Power consumption details
- [ ] Cooling considerations
- [ ] Future expansion plans

