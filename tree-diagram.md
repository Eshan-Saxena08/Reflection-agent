```mermaid
flowchart TD
    START([🌙 START]) --> A1_OPEN

    subgraph AX1["AXIS 1 — LOCUS OF CONTROL (Victim ↔ Victor)"]
        A1_OPEN["❓ Weather report today?<br/><i>Clear / Mixed / Storm / Fog</i>"]

        A1_OPEN -->|Clear / Mixed| A1_Q_GOOD["❓ Good day: what do you credit?"]
        A1_OPEN -->|Storm| A1_Q_STORM["❓ Storm: where did attention go?"]
        A1_OPEN -->|Fog| A1_Q_FOG["❓ Fog: what did you do?"]
        A1_OPEN -->|Mixed| A1_Q_MIXED["❓ Mixed: first move when blocked?"]

        A1_Q_GOOD -->|Internal options| A1_Q_AGENCY2_INT
        A1_Q_GOOD -->|External options| A1_Q_AGENCY2_EXT
        A1_Q_STORM -->|Internal options| A1_Q_AGENCY2_INT
        A1_Q_STORM -->|External options| A1_Q_AGENCY2_EXT
        A1_Q_MIXED -->|Internal options| A1_Q_AGENCY2_INT
        A1_Q_MIXED -->|External options| A1_Q_AGENCY2_EXT
        A1_Q_FOG -->|Internal options| A1_Q_AGENCY2_INT
        A1_Q_FOG -->|External options| A1_Q_AGENCY2_EXT

        A1_Q_AGENCY2_INT["❓ [Internal] Where was your choice?<br/><i>signal: axis1:internal</i>"]
        A1_Q_AGENCY2_EXT["❓ [External] How did that land?<br/><i>signal: axis1:external</i>"]

        A1_Q_AGENCY2_INT -->|Clear choice seen| A1_R_STRONG_INT["💡 R: You stayed in the<br/>driver's seat"]
        A1_Q_AGENCY2_INT -->|Unsure of choice| A1_R_SOFT_INT["💡 R: You found some<br/>footing"]
        A1_Q_AGENCY2_EXT -->|Adapted/accepted| A1_R_SOFT_INT
        A1_Q_AGENCY2_EXT -->|Knocked off balance| A1_R_SOFT_EXT["💡 R: Today tilted you<br/>outward"]
        A1_Q_AGENCY2_EXT -->|Hard to shake| A1_R_STRONG_EXT["💡 R: Events felt like<br/>they happened TO you"]
    end

    A1_R_STRONG_INT --> BRIDGE_1_2
    A1_R_SOFT_INT --> BRIDGE_1_2
    A1_R_SOFT_EXT --> BRIDGE_1_2
    A1_R_STRONG_EXT --> BRIDGE_1_2

    BRIDGE_1_2{{"🌉 Bridge: from responding → to giving"}} --> A2_OPEN

    subgraph AX2["AXIS 2 — ORIENTATION (Entitlement ↔ Contribution)"]
        A2_OPEN["❓ Texture of interactions today?<br/><i>Giving / Mutual / Seeking / Deserving more</i>"]

        A2_OPEN -->|Giving| A2_Q_CONTRIB["❓ Did you do something<br/>unrequested?<br/><i>signal: axis2:contribution</i>"]
        A2_OPEN -->|Mutual| A2_Q_MUTUAL["❓ When receiving — how did it feel?"]
        A2_OPEN -->|Seeking acknowledgment| A2_Q_ENTITLE_SOFT["❓ What were you hoping<br/>someone would notice?<br/><i>signal: axis2:entitlement</i>"]
        A2_OPEN -->|Deserved more| A2_Q_ENTITLE_HARD["❓ What does that feeling<br/>point to, honestly?<br/><i>signal: axis2:entitlement</i>"]

        A2_Q_CONTRIB -->|Discretionary acts| A2_R_STRONG_CONTRIB["💡 R: You went beyond<br/>the transaction"]
        A2_Q_CONTRIB -->|Only expected help| A2_R_SOFT_CONTRIB["💡 R: Solid — but was<br/>there a moment you held back?"]

        A2_Q_MUTUAL -->|Grateful/Natural| A2_R_SOFT_CONTRIB
        A2_Q_MUTUAL -->|Frustrated/Entitled| A2_R_SOFT_ENTITLE["💡 R: Wanting recognition<br/>vs entitlement — the distinction"]
        A2_Q_MUTUAL -->|Strongly entitled| A2_R_STRONG_ENTITLE["💡 R: When tracking what<br/>you're owed, you miss what you can give"]

        A2_Q_ENTITLE_SOFT --> A2_R_SOFT_ENTITLE
        A2_Q_ENTITLE_HARD -->|Comparison/unclear| A2_R_STRONG_ENTITLE
        A2_Q_ENTITLE_HARD -->|Genuine under-recognition| A2_R_SOFT_ENTITLE
    end

    A2_R_STRONG_CONTRIB --> BRIDGE_2_3
    A2_R_SOFT_CONTRIB --> BRIDGE_2_3
    A2_R_SOFT_ENTITLE --> BRIDGE_2_3
    A2_R_STRONG_ENTITLE --> BRIDGE_2_3

    BRIDGE_2_3{{"🌉 Bridge: from giving → to who else was in today"}} --> A3_OPEN

    subgraph AX3["AXIS 3 — RADIUS OF CONCERN (Self-centric ↔ Altrocentric)"]
        A3_OPEN["❓ Whose experience comes to mind<br/>beyond your own?<br/><i>Just mine / Team / Someone harder hit / Customer</i>"]

        A3_OPEN -->|Just mine| A3_Q_SELF["❓ Was anyone affected by<br/>how you showed up?<br/><i>signal: axis3:self</i>"]
        A3_OPEN -->|Team| A3_Q_TEAM["❓ Did you act on that<br/>awareness?<br/><i>signal: axis3:team</i>"]
        A3_OPEN -->|Someone harder| A3_Q_OTHER["❓ Did you do anything with<br/>that recognition?<br/><i>signal: axis3:other</i>"]
        A3_OPEN -->|Customer/Mission| A3_Q_MISSION["❓ Does that frame change<br/>how you see today's work?<br/><i>signal: axis3:mission</i>"]

        A3_Q_SELF -->|Hadn't thought/Maybe| A3_R_SOFT_SELF["💡 R: Frame stayed inward.<br/>Even one act shifts the weight."]
        A3_Q_SELF -->|Compartmentalized| A3_R_NEUTRAL["💡 R: Noticed others from<br/>a distance. The seed is there."]

        A3_Q_TEAM -->|Checked in/Adjusted| A3_R_STRONG_OTHER["💡 R: You widened your frame.<br/>Self-transcendence."]
        A3_Q_TEAM -->|Noticed but didn't act| A3_R_NEUTRAL
        A3_Q_TEAM -->|Too absorbed| A3_R_SOFT_SELF

        A3_Q_OTHER -->|Helped/Held back complaint| A3_R_STRONG_OTHER
        A3_Q_OTHER -->|Noticed only/Reset| A3_R_NEUTRAL

        A3_Q_MISSION -->|Makes friction worth it| A3_R_STRONG_OTHER
        A3_Q_MISSION -->|Gives context| A3_R_NEUTRAL
        A3_Q_MISSION -->|Abstract/Doesn't land| A3_R_SOFT_SELF
    end

    A3_R_STRONG_OTHER --> SUMMARY
    A3_R_NEUTRAL --> SUMMARY
    A3_R_SOFT_SELF --> SUMMARY

    SUMMARY["📊 SUMMARY<br/><i>Dominant axis signals →<br/>personalized reflection + closing prompt<br/>12 unique closing messages</i>"]
    SUMMARY --> END([🌙 END])

    %% Styling
    classDef question fill:#1c2a1c,stroke:#7c9e8c,color:#c8e6c8
    classDef reflection fill:#1a1a2e,stroke:#9e8ec9,color:#d8ccf0
    classDef bridge fill:#2a1e0e,stroke:#c9a96e,color:#f0deb8
    classDef special fill:#0d1117,stroke:#555,color:#ccc
    classDef summary fill:#1a2a1a,stroke:#7c9e8c,stroke-width:2px,color:#e8f5e9

    class A1_OPEN,A1_Q_GOOD,A1_Q_STORM,A1_Q_FOG,A1_Q_MIXED,A1_Q_AGENCY2_INT,A1_Q_AGENCY2_EXT question
    class A2_OPEN,A2_Q_CONTRIB,A2_Q_MUTUAL,A2_Q_ENTITLE_SOFT,A2_Q_ENTITLE_HARD question
    class A3_OPEN,A3_Q_SELF,A3_Q_TEAM,A3_Q_OTHER,A3_Q_MISSION question
    class A1_R_STRONG_INT,A1_R_SOFT_INT,A1_R_SOFT_EXT,A1_R_STRONG_EXT reflection
    class A2_R_STRONG_CONTRIB,A2_R_SOFT_CONTRIB,A2_R_SOFT_ENTITLE,A2_R_STRONG_ENTITLE reflection
    class A3_R_STRONG_OTHER,A3_R_NEUTRAL,A3_R_SOFT_SELF reflection
    class BRIDGE_1_2,BRIDGE_2_3 bridge
    class START,END special
    class SUMMARY summary
```

## Legend

| Color | Node Type |
|---|---|
| 🟢 Green border | Question nodes (employee sees + interacts) |
| 🟣 Purple border | Reflection nodes (insight/reframe) |
| 🟠 Amber border | Bridge nodes (axis transitions, auto-advance) |
| ⬛ Gray border | Start/End |
| 🟢 Dark green fill | Summary (signal aggregation → personalized output) |

## Reading the diagram

- **Solid arrows**: direct parent-child traversal
- **Labeled arrows**: decision routing based on answer content
- **Decision nodes** are invisible to the employee (auto-advance), shown here as routing logic on arrow labels
- All paths converge at SUMMARY, which reads accumulated `axis1/axis2/axis3` signal tallies to produce a personalized 3-axis summary + one of 12 closing prompts
