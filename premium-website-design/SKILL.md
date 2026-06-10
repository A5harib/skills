---
name: premium-website-design
description: Guides the agent on how to build premium, production-ready corporate websites on any topic, utilizing refined minimalism, professional typography, and structured copywriting.
---

# Premium Website Design & Content Ideology

Use this skill whenever you are tasked with designing, building, or refactoring a web application into a premium, production-ready website. This methodology applies to **any topic or industry** (e.g., healthcare, SaaS, landscaping, consulting).

## 1. Core Design Principles

### Refined Minimalism
Your objective is to create a design that feels premium, established, and trustworthy. Avoid cluttered, "maximalist" designs unless explicitly requested by the user.
- **Generous Spacing**: Use large padding and margins (e.g., `py-16`, `py-24` in Tailwind) to let content breathe.
- **Card UI**: Enclose features or services in clean cards with subtle borders (`border-gray-100`) and soft shadows (`shadow-sm`, hovering to `shadow-md`).
- **Clean Backgrounds**: Rely primarily on crisp whites (`bg-white`) and soft off-whites (`bg-gray-50`) to delineate different sections without overwhelming the user.

### Color Theming (The 60-30-10 Rule)
A professional site does not need a rainbow of colors. Establish a strict palette:
- **60% Dominant (Backgrounds)**: White and very light grays.
- **30% Secondary (Text & Contrast)**: Deep blacks (`text-gray-900`) and mid-grays (`text-gray-500`) for typography.
- **10% Accent (Brand Color)**: The brand's primary color (e.g., Forest Green, Navy Blue) should be used sparingly but impactfully—for buttons, icons, active links, and highlights.

### Typography
- Prioritize **legibility and professionalism** over extreme stylization. 
- Use robust, modern sans-serif fonts (like Next.js's default `Inter`, or `Roboto`, `Geist`). 
- Establish strong visual hierarchy: massive, heavily-weighted H1s (`font-extrabold text-5xl`), clear H2 section headers, and highly readable body text (`text-lg text-gray-500`).

---

## 2. Imagery & Visual Hierarchy

### The Hero Section
The first impression is critical. Every site you build should have a striking Hero Section.
- **Edge-to-Edge Backgrounds**: Use full-width, high-quality photographic backgrounds.
- **Dark Overlays**: Apply a dark overlay (e.g., `bg-gray-900 opacity-70`) over the image so that bold, white text can be easily read on top of it.
- **Clear Call to Action (CTA)**: Always include primary (solid background) and secondary (transparent or outlined) CTA buttons side-by-side.

### Alternating Layouts
For pages detailing features, products, or industries, avoid repeating the same card grid over and over.
- Use a **Z-Pattern layout**: Alternate between `[Image Left / Text Right]` and `[Text Left / Image Right]` on subsequent rows. This keeps the user engaged as they scroll down the page.
- Ensure images in these rows are given rounded corners (`rounded-2xl`) and soft shadows to look integrated into the UI.

---

## 3. Iconography

Icons are crucial for breaking up walls of text, but they must be used deliberately.
- **Consistency**: Use a single, high-quality icon library (like `lucide-react` or `heroicons`). Do not mix and match icon styles.
- **Conceptual Uniqueness**: Never repeat the same generic icon (like a checkmark or a star) for every feature. Map a conceptually unique icon to every single card or service (e.g., `Users` for staffing, `Car` for mobile services, `FileCheck` for audits).
- **Icon Styling**: Don't just place a naked icon on the page. Wrap it in a styled container (e.g., a colored square with rounded corners and a soft background tint) to make it feel like a polished UI component.

---

## 4. Content Architecture & Ideology

**CRITICAL**: Never use "Lorem Ipsum" or generic placeholders. A premium site requires thoughtful, structured copywriting.

### The Multi-Page Structure
Do not build single-page monoliths unless explicitly asked. Separate content into logical routes:
- **Home (`/`)**: The executive summary.
- **About (`/about`)**: The human element (Mission, Vision, Core Values).
- **Services/Products (`/services`)**: The detailed offerings.
- **Contact (`/contact`)**: Forms, FAQs, and contact info.

### Section-by-Section Homepage Flow
No matter the industry, a high-converting homepage generally follows this flow:
1. **Hero Banner**: "What we do and who we do it for." + CTA.
2. **Trust/About Summary**: A brief paragraph establishing authority and history.
3. **Value Pillars (Why Us?)**: A 3-column grid explaining the primary benefits of choosing this company over competitors.
4. **Services Overview**: A 4-column card grid briefly teasing the core offerings with a link to "View All".
5. **Final CTA**: A bold, brand-colored banner at the very bottom prompting the user to reach out.

### Micro-Copy & Details
- **Overlines**: Above major H2 headings, use small, uppercase, brand-colored text (e.g., `uppercase tracking-wide text-sm`) to provide context.
- **Bullet Points**: Break up long paragraphs with bulleted lists utilizing checkmark icons. 
- **FAQ**: Always include an FAQ section on Contact or Pricing pages to handle objections and provide dense information cleanly.

---

## 5. Execution Strategy

When you are tasked with building a site on **Topic X**:
1. **Analyze the Topic**: Determine the emotional tone. (e.g., Security = Trust/Dark Green/Stark; Spa = Relaxing/Earthy Tones/Soft edges; Tech SaaS = Innovative/Blue/Gradients).
2. **Generate or Source Assets**: Pre-generate high-quality, realistic images tailored to the industry using image generation tools, or source high-quality royalty-free images from the internet (e.g., Unsplash, Pexels) for faster production.
3. **Scaffold the Layouts**: Build the `Navbar` and `Footer` first to establish the frame.
4. **Draft the Copy**: Write comprehensive, industry-specific text. Outline the "Why", the "How", and the "What".
5. **Assemble**: Slot the generated text and images into the alternating layouts, hero sections, and card grids described above.
