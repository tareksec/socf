# 🎨 Portfolio Hero Section - UI/UX Specification

## 1. Design Tokens (Global Variables)

### 🎨 1.1 Color Palette
| Token Name | Hex Code | Usage |
| :--- | :--- | :--- |
| `--bg-primary` | `#FFFFFF` | Main website background |
| `--bg-secondary` | `#F9FAFB` | Navbar background, Hover states |
| `--bg-badge` | `#E5E7EB` | "Available for freelance" tag background |
| `--text-primary` | `#000000` | Headings, Navigation links, Buttons |
| `--text-secondary` | `#4B5563` | Paragraphs, Bio, Meta info |
| `--border-light` | `#D1D5DB` | Divider lines (`<hr>`), Button borders |

### 🔤 1.2 Typography
| Element | Font Family | Weight | Size | Line Height |
| :--- | :--- | :--- | :--- | :--- |
| **Main Heading** | Sans-serif (*Inter/SF Pro*) | Bold (700) | `64px` / `4rem` | `1.1` (Tight) |
| **Role / Title** | Serif (*Playfair Display*) | Bold (700) | `48px` / `3rem` | `1.2` |
| **Body Text** | Sans-serif (*Inter*) | Regular (400)| `16px` / `1rem` | `1.6` (Relaxed) |
| **Nav / Buttons**| Sans-serif (*Inter*) | Medium (500) | `14px` - `16px` | `Normal` |

---

## 2. Layout Architecture (Flexbox / Grid)

### 🧭 2.1 Navigation Bar (Floating Header)
*   **Layout:** `display: flex; justify-content: center; align-items: center; gap: 32px;`
*   **Container:** Pill-shaped (`border-radius: 9999px`), centered horizontally.
*   **Padding:** `12px 24px`
*   **Shadow:** Soft floating shadow (`box-shadow: 0 4px 10px rgba(0,0,0,0.05);`)
*   **Active Item:** Home link gets `--text-primary` background, white text, and pill shape padding.

### 🏗️ 2.2 Hero Section (Main Container)
*   **Layout:** `display: grid; grid-template-columns: 1fr 1fr; gap: 48px; align-items: center;`
*   **Max Width:** `1200px` (Centered via `margin: 0 auto;`)
*   **Padding:** `120px 24px 80px 24px` (Top padding larger to clear the floating nav).

---

## 3. Component Details

### 📝 3.1 Left Column (Content)
1.  **Availability Badge:** Small pill-shape, `padding: 4px 12px`, with a small dot indicator (like the image).
2.  **Typography Stack:** 
    *   Main Heading (Sans-serif)
    *   Sub Heading (Serif + Blinking cursor `animation: blink 1s step-end infinite;`)
    *   Bio text (Max-width: `90%` to prevent long lines).
3.  **Meta Info:** Flex row for location & availability with small 16px icons.
4.  **CTA Group:** `display: flex; gap: 16px; margin-top: 32px;`
    *   **Primary Button (Hire Me):** Black background, white text, right arrow icon, `border-radius: 8px`, `padding: 12px 24px`.
    *   **Secondary Button (Download CV):** Transparent background, black border `1px solid #000`, download icon, `border-radius: 8px`, `padding: 12px 24px`.
5.  **Divider:** `margin: 32px 0 24px 0; border-top: 1px solid var(--border-light);`
6.  **Social Links:** "Follow me:" + Icons (GitHub, Discord, LinkedIn, Instagram) spaced evenly (`gap: 16px`).

### 🖼️ 3.2 Right Column (Visual / Image)
*   **Image Structure:** (Matches your uploaded illustration perfectly).
*   *(Idea: This is the perfect spot if you ever want to showcase an 8K Unreal Engine 5 cinematic render or an overpowered Isekai-style character avatar of yourself to make the portfolio truly epic!)*
*   **Styling:**
    *   `width: 100%;`
    *   `max-width: 480px;`
    *   `border-radius: 24px;`
    *   `object-fit: cover;`
    *   `justify-self: end;` (Pushed to the right edge).

---

## 4. Interactions & Micro-Animations
*   **Nav Links:** `transition: all 0.3s ease;` hover effect (slightly darker background).
*   **Buttons:** `transform: translateY(-2px);` and slight shadow increase on hover.
*   **Image Hover:** Subtle scale effect `transform: scale(1.02); transition: 0.3s ease;`
