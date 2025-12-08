## Purpose

This guide provides a standardized approach for writing compelling UX case studies that:

- Tell a clear story (Context → Problem → Approach → Solution → Outcomes)
- Fit the content model established in Phase 6
- Maintain consistent voice, structure, and length
- Include properly formatted images and media

**Output of Phase 9:**
- Completed case study content files (`src/content/case-studies/*.js`)
- Supporting images in `public/images/case-studies/`
- No code changes to layout, routing, or components

---

## Case Study Narrative Structure

Every case study follows a **6-part narrative arc**:

| Section | Purpose | Target Length |
|---------|---------|---------------|
| **Context** | Set the stage — company, product, market | 100-150 words |
| **Problem** | What challenge needed solving? | 150-200 words |
| **Approach** | How did you tackle it? (research, methods) | 200-300 words |
| **Solution** | What did you design/build? | 300-400 words |
| **Outcomes** | Measurable impact and results | 150-200 words |
| **Learnings** | Reflections, what you'd do differently | 100-150 words |

**Total target:** 1,000-1,400 words per case study

---

## Content Model Reference

Each case study file exports an object matching this structure:

```js
export const caseStudyName = {
  id: "unique-id",
  slug: "url-slug",
  
  meta: {
    title: "SEO title (50-60 chars)",
    description: "SEO description (150-160 chars)",
    ogImage: "/images/case-studies/[slug]/og.png"
  },
  
  hero: {
    eyebrow: "Case Study",  // or category
    title: "Main Headline",
    subtitle: "One-line hook that draws readers in",
    tags: ["Tag1", "Tag2", "Tag3"],
    image: {
      src: "/images/case-studies/[slug]/hero.png",
      alt: "Descriptive alt text"
    }
  },
  
  intro: {
    role: "Your Role",
    company: "Company or Client",
    timeframe: "2023-2024",
    location: "Remote, US",
    team: ["PM", "Tech Lead", "2 Engineers"],
    responsibilities: [
      "Responsibility 1",
      "Responsibility 2"
    ],
    summary: [
      "Paragraph 1 of intro...",
      "Paragraph 2 (optional)..."
    ]
  },
  
  outcomes: {
    summary: ["High-level impact statement..."],
    metrics: [
      { label: "Metric name", value: "+40%", note: "Context for metric" }
    ],
    highlights: [
      "Key achievement 1",
      "Key achievement 2"
    ]
  },
  
  sections: [
    // See Section Structure below
  ],
  
  toc: {
    enabled: true,  // false for short case studies
    sectionIds: ["context", "problem", "approach", "solution", "outcomes", "learnings"]
  }
};
```

---

## Section Structure

Each section in the `sections[]` array follows this shape:

```js
{
  id: "context",           // Used for anchors and TOC
  kind: "narrative",       // Optional classification
  eyebrow: "Background",   // Small label above title
  title: "Context & Setting",
  kicker: "Why this matters",  // Optional subtitle
  body: [
    // Body blocks (see below)
  ],
  media: [
    // Media items (see below)
  ]
}
```

### Body Block Types

**Paragraph:**
```js
{ type: "paragraph", text: "Your narrative text here..." }
```

**Bulleted List:**
```js
{ 
  type: "list", 
  style: "bulleted", 
  items: ["Item 1", "Item 2", "Item 3"] 
}
```

**Numbered List:**
```js
{ 
  type: "list", 
  style: "numbered", 
  items: ["Step 1", "Step 2", "Step 3"] 
}
```

### Media Items

**Image:**
```js
{
  id: "workflow-diagram",
  type: "image",
  src: "/images/case-studies/[slug]/workflow-diagram.png",
  alt: "Descriptive alt text explaining what the image shows",
  caption: "Optional caption providing context"
}
```

**Before/After (Phase 10):**
```js
{
  id: "redesign-comparison",
  type: "beforeAfter",
  before: {
    src: "/images/case-studies/[slug]/before.png",
    alt: "Original design showing..."
  },
  after: {
    src: "/images/case-studies/[slug]/after.png",
    alt: "Redesigned version showing..."
  },
  caption: "Comparison of old vs new approach"
}
```

---

## Writing Guidelines

### Voice & Tone

| Do | Don't |
|----|-------|
| Write in first person ("I led...") | Use passive voice ("It was decided...") |
| Be specific and concrete | Use vague superlatives ("amazing results") |
| Show your thinking process | Just show final outputs |
| Acknowledge constraints | Pretend everything was perfect |
| Credit collaborators | Take sole credit for team work |

### Section-by-Section Guidance

#### Context (100-150 words)
- What company/product/domain?
- What was the business context?
- Why were you brought in?
- What was at stake?

**Example opener:**
> "In 2023, I joined [Company] to lead UX for their enterprise workflow platform. The product served complex organizations managing thousands of cases daily, but adoption was stalling..."

#### Problem (150-200 words)
- What specific challenge needed solving?
- What were the symptoms vs. root causes?
- What constraints existed?
- What had been tried before?

**Structure tip:** Start with the observable problem, then dig into underlying causes.

#### Approach (200-300 words)
- What research methods did you use?
- How did you frame the problem space?
- What frameworks or mental models helped?
- How did you collaborate with stakeholders?

**Include:**
- Research activities (interviews, audits, analytics)
- Synthesis methods (affinity mapping, journey maps)
- Key insights that shaped direction

#### Solution (300-400 words)
- What did you actually design?
- Walk through key design decisions
- Explain trade-offs you made
- Show the evolution (not just final state)

**Structure tip:** Use 2-3 focused subsections rather than one long block.

#### Outcomes (150-200 words)
- What measurable impact resulted?
- Include 2-3 specific metrics when possible
- Note qualitative feedback
- Be honest about what's still unknown

**Metrics guidance:**
- Prefer relative change ("+40%") over absolutes when context helps
- Include timeframe ("within 3 months")
- Note sample size or confidence when relevant

#### Learnings (100-150 words)
- What would you do differently?
- What surprised you?
- What skills did you develop?
- What remains unsolved?

**This section humanizes you.** Show growth mindset.

---

## Image Guidelines

### File Organization

```
public/
  images/
    case-studies/
      [slug]/
        hero.png           # Hero image (required)
        og.png             # Social sharing image
        [descriptive-name].png  # Section images
```

### Naming Convention

Use lowercase, hyphenated, descriptive names:
- ✅ `workflow-diagram.png`
- ✅ `user-interview-synthesis.png`
- ✅ `final-dashboard-mobile.png`
- ❌ `IMG_1234.png`
- ❌ `Screenshot 2024-01-15.png`
- ❌ `final_v3_FINAL.png`

### Resolution & Size

| Image Type | Dimensions | Max File Size |
|------------|------------|---------------|
| Hero | 2400 × 1350px (16:9) | 300KB |
| Section images | 1600 × 900px (16:9) | 200KB |
| UI screenshots | 1600px wide, variable height | 250KB |
| Diagrams | 1200px wide, variable height | 150KB |
| OG/Social | 1200 × 630px | 100KB |

**All images at 2× for retina.** Actual display size is half.

### Format Priority

1. **WebP** — Default for all photos and complex images
2. **PNG** — Screenshots, UI with transparency, diagrams
3. **SVG** — Icons, simple diagrams, logos

### Alt Text Rules

Alt text is **required** for all images. Write alt text that:

| Do | Don't |
|----|-------|
| Describe what the image shows | Start with "Image of..." |
| Include relevant details | Be overly verbose |
| Convey the image's purpose | Describe decorative elements |
| Be concise (125 chars max) | Duplicate the caption |

**Examples:**

✅ Good:
```
alt: "Dashboard showing case queue with status filters and assignment controls"
```

❌ Bad:
```
alt: "Screenshot"
alt: "Image of the dashboard"
alt: "This is a screenshot of the main dashboard interface showing the case management queue with various filters on the left side including status, priority, and date range, and the main table view showing cases with columns for ID, title, status, assignee, and last updated date"
```

### Caption Style

Captions are optional but recommended for:
- Complex diagrams that need explanation
- Before/after comparisons
- Images showing process or evolution

**Caption format:** Brief, present tense, no period unless multiple sentences.

```
caption: "Mapping the end-to-end case lifecycle across three departments"
caption: "Final dashboard design. Users can filter by status, priority, or assignee."
```

---

## Metadata Guidelines

### Tags

Use 3-5 tags per case study from this taxonomy:

**Domain:**
- Enterprise
- Consumer (B2C)
- B2B
- Healthcare
- Fintech
- E-commerce

**Discipline:**
- Product Design
- UX Strategy
- Design Systems
- Interaction Design
- Research
- Information Architecture

**Method:**
- Systems Thinking
- User Research
- Prototyping
- Workshop Facilitation
- Data Analysis

**Platform:**
- Web
- Mobile
- Cross-platform
- Desktop

### Eyebrow Text

Short, uppercase label above the title:
- "Case Study" (default)
- "Product Design"
- "UX Strategy"
- "Design Systems"

### Title Guidelines

- 6-10 words
- Active, specific
- Avoid generic terms ("Improving UX")

**Examples:**
- ✅ "Designing a Low-Code Case Management Platform"
- ✅ "Rethinking Enterprise Search for Legal Teams"
- ❌ "UX Improvements"
- ❌ "My Work at Company X"

### Subtitle Guidelines

- One sentence, 10-20 words
- Hook the reader
- Hint at the challenge or outcome

**Example:**
> "Rethinking how complex organizations build, adapt, and scale workflows across distributed teams."

---

## Outcomes Metrics

### Types of Metrics

**Quantitative:**
- Task completion rate
- Time on task
- Error rate
- Adoption/engagement
- NPS/CSAT change
- Revenue impact

**Qualitative:**
- User feedback themes
- Stakeholder sentiment
- Team alignment

### Formatting

```js
metrics: [
  {
    label: "Time-to-launch new workflows",
    value: "−40%",
    note: "Measured across 12 pilot teams over 3 months"
  },
  {
    label: "Admin satisfaction (CSAT)",
    value: "+25 pts",
    note: "Post-launch survey, n=47"
  }
]
```

**Notes:**
- Use minus sign (−) not hyphen (-) for negative values
- Include context in the `note` field
- Be honest about sample sizes and timeframes

---

## Quality Checklist

Before marking a case study complete:

### Content
- [ ] All 6 sections written (Context, Problem, Approach, Solution, Outcomes, Learnings)
- [ ] Word count within guidelines (1,000-1,400 total)
- [ ] No placeholder text remaining
- [ ] Outcomes include at least 2 specific metrics
- [ ] Learnings section shows reflection, not just success

### Structure
- [ ] `meta.title` is 50-60 characters
- [ ] `meta.description` is 150-160 characters
- [ ] `slug` matches folder name
- [ ] `hero.tags` has 3-5 relevant tags
- [ ] All `section.id` values are unique and URL-safe
- [ ] `toc.sectionIds` matches actual section IDs

### Images
- [ ] Hero image exists and is 16:9 aspect ratio
- [ ] All images are 2× resolution
- [ ] All images are under size limits
- [ ] All images have descriptive `alt` text
- [ ] File names are lowercase and hyphenated
- [ ] OG image exists for social sharing

### Voice
- [ ] Written in first person
- [ ] Active voice throughout
- [ ] Specific and concrete (no vague claims)
- [ ] Credits collaborators appropriately
- [ ] Acknowledges constraints and trade-offs

---

## Template: Empty Case Study

```js
// src/content/case-studies/[slug].js

export const [camelCaseName] = {
  id: "[slug]",
  slug: "[slug]",

  meta: {
    title: "",
    description: "",
    ogImage: "/images/case-studies/[slug]/og.png",
  },

  hero: {
    eyebrow: "Case Study",
    title: "",
    subtitle: "",
    tags: [],
    image: {
      src: "/images/case-studies/[slug]/hero.png",
      alt: "",
    },
  },

  intro: {
    role: "",
    company: "",
    timeframe: "",
    location: "",
    team: [],
    responsibilities: [],
    summary: [],
  },

  outcomes: {
    summary: [],
    metrics: [],
    highlights: [],
  },

  sections: [
    {
      id: "context",
      eyebrow: "Background",
      title: "Context",
      body: [],
      media: [],
    },
    {
      id: "problem",
      eyebrow: "Challenge",
      title: "Problem",
      body: [],
      media: [],
    },
    {
      id: "approach",
      eyebrow: "Process",
      title: "Approach",
      body: [],
      media: [],
    },
    {
      id: "solution",
      eyebrow: "Design",
      title: "Solution",
      body: [],
      media: [],
    },
    {
      id: "outcomes",
      eyebrow: "Impact",
      title: "Outcomes",
      body: [],
      media: [],
    },
    {
      id: "learnings",
      eyebrow: "Reflection",
      title: "Learnings",
      body: [],
      media: [],
    },
  ],

  toc: {
    enabled: true,
    sectionIds: ["context", "problem", "approach", "solution", "outcomes", "learnings"],
  },
};
```

---

## Phase 9 Completion Criteria

Phase 9 is complete when:

- [ ] Case Study Writing Guide is finalized (this document)
- [ ] At least 2 case studies are fully written following this guide
- [ ] All images are prepared and placed in correct folders
- [ ] Content passes quality checklist
- [ ] No code changes were required (content-only phase)

---

*This guide ensures consistency across all case studies while allowing each story to be told authentically.*
