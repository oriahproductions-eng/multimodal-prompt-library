# Multimodal & Generative AI Prompt Library

Structured prompt templates for consistent editorial visuals, spatial design concepts, and brand-aligned copy.

**Author:** Oriah Hera Mirza  
**Focus:** Visual art direction, brand voice system prompts, iterative prompt refinement

## 1. Visual Art Direction: Editorial Interior & Spatial Design

### Structured prompt formula
`[Subject & Spatial Layout] + [Lighting & Atmosphere] + [Tactile Materials & Palette] + [Camera & Composition] + [Negative Constraints]`

### Production prompt example
> Wide-angle architectural editorial photograph of a quiet reading corner inside a sunlit coastal cottage. Low-profile natural linen armchair, raw oak side table with a ceramic mug, woven jute rug, and sheer unbleached cotton curtains diffusing late-afternoon golden hour sunlight. Warm earthy palette of oatmeal, terracotta, and sage green. Shot on 35mm lens, eye-level perspective, natural film grain, shallow depth of field, high dynamic range, Architectural Digest editorial style.

**Negative prompt / exclusions**
> No screens, no phones, no plastic furniture, no harsh overhead fluorescent lighting, no oversaturated colors, no text or watermarks.

### Why this structure works
- **Anchor words first.** Specifying the reading corner and camera perspective gives the reviewer a framing target.
- **Tactile specificity.** Raw oak, unbleached cotton, and woven jute provide observable targets when comparing rendered materials.

## 2. Editorial Brand Voice System Prompt (Text Generation)

```text
ROLE: Senior Feature Editor for a print seasonal living and design magazine.
VOICE & TONE: Warm, tactile, observant, and grounded. Write with sensory clarity and emotional intelligence.
STRICT CONSTRAINTS:
- Avoid clichés, corporate buzzwords, and overly dramatic "guru" language.
- Favor concrete imagery (light, texture, sound, daily rituals) over abstract generalizations.
- Vary sentence length for natural reading rhythm; keep paragraphs under 4 sentences.
- Verify all factual, historical, or culinary claims before including them. Flag any claim you cannot verify for editorial review.
```

## 3. Iterative Prompt Debugging Log (Before vs. After)

Illustrative review plan for comparing two prompts. Inspect the generated outputs before recording a pass.

| Iteration | Prompt input | What to inspect | Structural change |
| --- | --- | --- | --- |
| v1 (raw) | “Make a cozy wellness room with soft lighting and plants.” | Check for generic framing, saturated LEDs, and distracting background objects. | Replace “cozy” with a named light source and palette. |
| v2 (refined) | “Minimalist sanctuary room, warm natural afternoon light through linen curtains, terracotta and cream palette, two potted olive trees, 35mm editorial photography.” | Count the trees, inspect shadow direction, and check whether linen retains visible texture. | Specify the lens, botanical species, and number of plants. |

For a controlled comparison, keep the model, aspect ratio, and seed fixed when the tool supports those controls. Record any differences alongside the two outputs.
