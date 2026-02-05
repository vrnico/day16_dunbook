# Dunbook: A Data Structures Teaching Tool

A single-page educational web application that teaches fundamental data structures through the lens of social relationships. The name "Dunbook" is a playful nod to Dunbar's Number and social network platforms.

---

## Table of Contents

1. [Why Dunbar's Number Matters](#why-dunbars-number-matters)
2. [How the Visualization Maps to Data](#how-the-visualization-maps-to-data)
3. [Data Structures Covered](#data-structures-covered)
4. [Running the Application](#running-the-application)
5. [Features](#features)
6. [Class Discussion Moments](#class-discussion-moments)
7. [Guided Questions](#guided-questions)
8. [Extension Ideas](#extension-ideas)
9. [Code Tour for Teachers](#code-tour-for-teachers)

---

## Why Dunbar's Number Matters

### The Science

In the 1990s, anthropologist Robin Dunbar studied primate brains and social group sizes. He found a direct correlation: bigger neocortex, bigger social group. Extrapolating to humans, he proposed a cognitive limit of approximately **150 stable relationships**. This isn't a rule—it's a constraint of the hardware we're running on.

These relationships aren't flat. They form concentric layers:

| Layer | Size | Description |
|-------|------|-------------|
| **Inner Circle** | ~5 | The people you'd call at 3 AM |
| **Close Friends** | ~15 | Weekly contact, real emotional investment |
| **Casual Friends** | ~50 | Monthly contact, genuine but limited |
| **Acquaintances** | ~150 | You know their name and face |

Beyond 150, relationships become transactional. You might recognize someone, but there's no mutual investment.

### The Radical Implications

Dunbar's Number is quietly subversive because it asserts that **human beings have limits**—and that those limits are features, not bugs.

**Against infinite growth**: Capitalism assumes more is always better. More followers, more connections, more reach, more engagement. Dunbar's Number says no. Your brain physically cannot maintain meaningful relationships with 5,000 Facebook friends. The platform profits from the illusion that you can.

**Against algorithmic mediation**: When you exceed your cognitive capacity for relationships, you need an algorithm to decide who you see. You surrender your social life to a feed optimized for engagement, not for your wellbeing. Staying within Dunbar's limits means you choose who matters—not an ad-revenue model.

**Against loneliness at scale**: We're more "connected" than ever and lonelier than ever. This isn't a paradox. Shallow connections displace deep ones. Knowing you only have room for ~150 people forces intentionality. It's permission to stop performing for strangers and invest in people who actually show up.

**Against replaceable relationships**: Capitalism treats people as fungible—lose one customer, gain another. Dunbar's Number suggests that your close relationships are cognitively expensive to build. You can't just swap them out. This makes community resilient: if you've invested in 15 real relationships, you have 15 people who might actually help you move, lend you money, or sit with you in a hospital.

### Survivability

This isn't abstract. In practical terms:

- **Mutual aid networks** work best at Dunbar-scale. You can't coordinate 10,000 strangers, but 150 people who actually know each other can share resources, skills, and labor effectively.

- **Crisis response** depends on trust, and trust requires repeated interaction. Your inner circle of 5 is who you can count on without asking. Your 15 close friends will help if you ask. Beyond that, it's transactional.

- **Information hygiene**: You can actually vet information from 150 people. You can know who's reliable and who's prone to panic. You can't do that with a feed of thousands.

- **Economic resilience**: Informal economies—borrowing tools, trading skills, sharing childcare—only function within trust networks. Those networks max out around 150.

Dunbar's Number isn't about limiting yourself. It's about recognizing that depth requires limits. The constraint creates the value.

---

## How the Visualization Maps to Data

### The Metaphor

```
VISUAL CONCEPT          →    DATA STRUCTURE
─────────────────────────────────────────────
Concentric rings        →    Dictionary (ring config)
People in rings         →    List of tuples
A single person         →    Tuple (fixed structure)
Ring levels in use      →    Set (unique values)
Lines between people    →    List of connection tuples
How you know someone    →    Context (type + group)
```

### Visual → Data Mapping

```
┌─────────────────────────────────────────────────────────────────┐
│                          VISUALIZATION                          │
│                                                                 │
│                         ┌───────┐                               │
│                         │  YOU  │  ← Center of the universe     │
│                         └───────┘                               │
│                    ┌─────────────────────┐                      │
│                    │    Ring 0 (Pink)    │ ← Inner Circle       │
│                    │   [Photo] [Photo]   │   Limit: 5           │
│                    └─────────────────────┘                      │
│               ┌─────────────────────────────┐                   │
│               │      Ring 1 (Purple)        │ ← Close Friends   │
│               │  [Photo] [Photo] [Photo]    │   Limit: 15       │
│               └─────────────────────────────┘                   │
│          ┌─────────────────────────────────────┐                │
│          │         Ring 2 (Blue)               │ ← Casual       │
│          │ [Photo] [Photo] [Photo] [Photo] ... │   Limit: 130   │
│          └─────────────────────────────────────┘                │
│                                                                 │
│    Connection lines: Pink=Family, Orange=Work, Green=Friends    │
└─────────────────────────────────────────────────────────────────┘
```

---

## Data Structures Covered

### 1. Tuple (Fixed-Length Array)

```javascript
// Person tuple - 7 elements, fixed structure
// [id, name, age, photoUrl, ringLevel, contextType, contextGroup]

const person = [5, "Sarah", 32, "https://...", 1, "work", "techcorp"];
//              ↑    ↑      ↑        ↑          ↑     ↑         ↑
//              ID  Name   Age     Photo      Ring  Context   Group
```

**Why a tuple?** Fixed structure enforces consistency. Every person has exactly these fields.

### 2. List (Array)

```javascript
let peopleList = [
    [1, "Alice", 25, "...", 0, "family", "spouse"],
    [2, "Bob", 30, "...", 1, "work", "techcorp"],
    // ...
];
```

**Why a list?** Dynamic collection that supports add, remove, filter, iterate.

### 3. Set

```javascript
let activeGroupsSet = new Set(["family:spouse", "work:techcorp", "friends:gym"]);
```

**Why a set?** Automatic uniqueness, fast membership checking.

### 4. Dictionary (Object)

```javascript
const RING_CONFIG = {
    0: { name: "Inner Circle", limit: 5, color: "#e91e63" },
    1: { name: "Close Friends", limit: 15, color: "#9c27b0" },
    2: { name: "Casual", limit: 130, color: "#3f51b5" }
};
```

**Why a dictionary?** Maps keys to structured values with O(1) lookup.

### 5. Connection Tuples (Triples)

```javascript
// [personId1, personId2, connectionType]
let connectionsList = [
    [0, 1, "to_you"],      // You → Alice
    [1, 2, "work"],        // Alice ↔ Bob (coworkers)
    [1, 3, "family"],      // Alice ↔ Carol (family)
];
```

**Why triples?** Connections have two endpoints AND a type.

---

## Running the Application

Open `index.html` in any browser. No server, no dependencies, works offline.

---

## Features

### Controls

| Control | Action |
|---------|--------|
| **Generate My Social Circle** | Auto-fills all 150 people with realistic relationships |
| **+ Custom Person** | Opens form to add person with custom name, age, photo, context |
| **+ 1 Random** | Instantly adds one random placeholder person |
| **[number] + Bulk** | Adds multiple random people at once (1-50) |
| **Ring dropdown** | Choose which ring quick-adds go to |
| **Clear All** | Reset everything |

### Quick-Add Behavior

Quick-add picks contextually appropriate relationships:
- **Inner Circle**: Family (spouse, child, sibling, parent) or closest friends
- **Close Friends**: Family, close coworkers, college friends, bandmates
- **Casual**: All contexts - all workplaces, all friend groups, extended family

Bulk add respects ring limits. If you request 20 but only 8 slots remain, it adds 8.

### Profile Panel

Click any person to see their full profile:
- **Photo** with context-colored border
- **Name, age, context badge**
- **Ring info** with description
- **Generated biography** - procedural text based on context
- **Stats** - connection count, group size
- **Connected people** - clickable navigation
- **Actions** - Move ring, Remove

### Connections

People automatically connect based on shared context:
- **Family**: 100% connection rate (family members all know each other)
- **Work/Friends**: ~60% connection rate (realistic partial overlap)
- **Cross-group**: Some connections across contexts (college friends at same job, etc.)

---

## Class Discussion Moments

### PAUSE & DISCUSS: When a Ring Fills Up

**Trigger:** Student tries to add someone to a full ring

**Questions:**
1. What should happen at the limit—hard stop or soft warning?
2. If you had to remove someone to add someone new, who would you remove? What does that feel like?
3. How do real relationships handle this? Do people get "demoted" as new people enter your life?

### PAUSE & DISCUSS: When Connections Explode

**Trigger:** Many people with many inter-connections

**Questions:**
1. With N people, you can have N×(N-1)/2 possible connections. With 150 people, that's 11,175 potential lines. What breaks first—the UI or your brain?
2. Why do social media platforms need algorithms? Could you actually see posts from 5,000 friends?
3. What's lost when an algorithm decides who you see?

### PAUSE & DISCUSS: The Full Circle

**Trigger:** 150 people generated

**Questions:**
1. Can you name 150 people you actually know? Try it.
2. Look at the distribution: 5 inner, 15 close, 130 casual. Does that match your life?
3. What would change if you took this limit seriously?

---

## Guided Questions

### On Human Limits

1. **What does it feel like to have a full inner circle?** If you can only have 5 people there, who are they? Who's not there that you wish was?

2. **Should software enforce human limits?** Social media doesn't cap your friends. What if it did? What if your phone only allowed 150 contacts?

3. **What happens when you exceed your capacity?** Do relationships get shallower? Do old ones atrophy? Do you just feel more exhausted?

### On Technology and Capitalism

4. **Who profits from you ignoring Dunbar's Number?** Every "friend" and "follower" is engagement data. What would change if platforms respected cognitive limits?

5. **Why is "more connections" the default?** Is it actually better for you, or better for the platform?

6. **What would social media look like if it was designed around Dunbar's Number?** Limited friends list? Automatic archiving of inactive relationships? No follower counts?

### On Data Structures

7. **Why use a tuple for Person?** What would change if it were an object instead?

8. **Why use a Set for active groups?** What problem does uniqueness solve here?

9. **How would you model relationship decay?** Relationships fade without contact. What data would you add to track this?

---

## Extension Ideas

### Beginner
1. **Move people between rings** via drag-and-drop
2. **Search/filter** by name or context
3. **Persist to localStorage** so data survives refresh

### Intermediate
4. **Relationship decay** - add timestamps, fade inactive relationships
5. **Connection strength** - track interaction frequency, visualize with line thickness
6. **Custom contexts** - let users define their own groups

### Advanced
7. **Force-directed graph** - alternative visualization using physics simulation
8. **Import real contacts** - parse a CSV of actual contacts
9. **Time simulation** - watch relationships evolve over simulated months
10. **Network analysis** - identify clusters, bridges, isolated nodes

---

## Code Tour for Teachers

### File Structure

Single `index.html` with embedded CSS and JavaScript, organized into labeled sections:

| Section | Lines | Contents |
|---------|-------|----------|
| 1. Configuration | ~700-760 | `RING_CONFIG`, `SOCIAL_CONTEXTS`, `CONNECTION_COLORS` |
| 2. Data Structures | ~760-810 | `peopleList`, `connectionsList`, `activeRingsSet`, `activeGroupsSet` |
| 3. Tuple Accessors | ~810-840 | `getId()`, `getName()`, `getContextType()`, etc. |
| 4. Name Generation | ~840-900 | Random name/age generation |
| 5. Controller | ~900-1050 | `addPerson()`, `removePerson()`, `connectToGroupMembers()` |
| 6. Auto-Fill | ~1050-1200 | `generateFullSocialCircle()`, `addCrossGroupConnections()` |
| 7. View | ~1200-1550 | `renderRings()`, `renderStats()`, `renderConsole()` |
| 8. UI Helpers | ~1550-1900 | Profile panel, custom form, quick-add, tooltips |
| 9. Initialization | ~1900-1950 | Event binding, startup |

### Key Patterns

**List operations:**
```javascript
peopleList.push(person);           // Add
peopleList.splice(index, 1);       // Remove
peopleList.filter(predicate);      // Filter
peopleList.find(predicate);        // Find
```

**Set operations:**
```javascript
activeGroupsSet.add(key);          // Add (ignores duplicates)
activeGroupsSet.has(key);          // Check membership
activeGroupsSet.size;              // Count unique values
```

**Dictionary access:**
```javascript
RING_CONFIG[ringLevel].name;       // Get property by key
SOCIAL_CONTEXTS[type].groups[group].name;  // Nested access
```

---

## Philosophy

This tool prioritizes **legibility over cleverness**. The code is:

- **Verbose**: Every step explicit
- **Commented**: Explains why, not just what
- **Unabstracted**: No hidden state, no magic
- **Inspectable**: Data visible in real-time console

The goal is for students to trace data from user action → data structure → visualization and understand every step.

---

## License

MIT License. Use freely for educational purposes.

---

*Built for people who believe relationships should be intentional, not algorithmic.*
