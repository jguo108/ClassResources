## Goal

Build a web based application for user practice and learn debate online.

## Target Audience

The target users of the system are children aged between 8 to 14, who are enthusiastic about debating. They can be either completely new to debating or experienced debaters.

## User Stories

### Account

- I can sign up/login to the system

### Debate

- I can have a live debate with AI.
- I can search and view all my previous debates

## Functional Requirements

### Account

- When signing up, the user needs to provide a unique username, email and password.
- User uses the email and password to sign in.

### Debate

- To debate with AI, users need to decide the topic, the AI model, and duration. The topic is a sentence with fewer than 100 characters.
- The duration can be 1 min, 5 minutes, 10 minutes, 30 minutes and 60 minutes.
- The AI model can be one of the following three: Kimi, Llama and Mistral.
- A "Start Debate" button can be clicked to start the date immediately.
- In a debate, a debater can type in his/her argument in an input box and send it to the chat window above.
- A debate ends when the time is up, in which case, an AI judge is going to evaluate the arguments from both sides and notify the debater who won and why. Or when a debater decides to exit the debate, in which case the debater loses automatically.
- All debates that are ended are added to the user's debate history
- Each debate history is marked with the topic, the date and time, the opponent and whether it is a win, lost or tie.
- User can click each historical debate to see the full transcript, who won and the reason for winning.
- User can search historical debates by topic, opponent, date and time and winning status

## UI/UX Guidelines

### 1. Layout Architecture

- **Grid:** Dynamic **Bento-Box Modular Grid**. Flexible-width columns (typically a 4 or 6-column base) with fixed 24px gutters. Containers should span variable heights and widths to create a masonry-like information hierarchy.

- **Header:** Ultra-slim **Integrated Top Bar**. Navigation is icon-centric with minimal text labels. Search and Profile clusters are pushed to the extreme peripheries to maximize the "dashboard" canvas area.

- **Body:** A "Container-First" approach. Every functional group (charts, lists, CTAs) is encapsulated in a distinct, high-contrast card.

### 2. Visual Style Tokens

- **Color Theme:** **Warm Pastel High-Contrast.** Avoids pure whites or blacks in favor of organic, saturated neutrals.

- **Palette:**
  
  - **Base/Canvas:** Warm Cream or Eggshell (`#FDFCE5`).
  
  - **Primary Accent:** Vibrant Watermelon Pink (`#FF5C8D`).
  
  - **Secondary Accent:** Deep Forest Green (`#214F3F`) for grounding and high-readiness text.
  
  - **Tertiary Accents:** Mustard Yellow (`#FFC107`) and Sage Green (`#C4D7B2`).

- **Shadows & Depth:** **Zero-Diffusion Flat Depth.** No soft glows or blurs. Depth is achieved via **2px solid dark-charcoal borders** on all containers and buttons, mimicking a "sticker" or "paper-cut" aesthetic.

- **Effects:** **Hyper-Rounded Geometry.** All corners must have a radius between **24px and 36px**. Subtle use of diagonal "hazard" stripe patterns within progress bars or background fills to add tactile texture.

### 3. Component Details

- **Buttons:**
  
  - **Action:** Pill-shaped (fully rounded ends) with high-contrast fills (Black or Dark Green).
  
  - **Ghost:** Transparent background, icon-led, using the primary accent color for text and borders.

- **Typography:** **Geometric Sans-Serif Stack** (e.g., *Poppins* or *Lexend*). Headlines use "Extra-Bold" weights with tight letter-spacing. Data points (numbers) should be 200% larger than accompanying labels for "at-a-glance" readability.

- **Micro-Interactions:** Progress indicators should use thick, non-tapered circular strokes or fluid, organic "wavy" lines for data visualization.

### 4. Content Strategy

- **Imagery:** **3D Clay-morphism & High-Key Portraits.** Icons should appear as matte-finish, 3D isometric objects with soft internal gradients. User avatars are always circular with a defined 2px border stroke.

- **Tone:** **Energetic & Rewarding.** The interface should feel like a premium "Game Dashboard" rather than a utility. Every data point is treated as a "score" or a "milestone."

- **Grid:** Modular **Bento Box layout** utilizing a multi-column masonry grid. Containers vary in aspect ratio (1x1, 2x1, and vertical 1x2 spans) with 20px gutters.

- **Header:** Slim horizontal top-bar. Brand logo ("EduMaster") on the far left; center-aligned icon-based navigation (Home, Courses, Schedule, etc.); search bar and profile/notification cluster on the far right.

- **Body:** Multi-pane dashboard. Left-heavy visual hierarchy with a large "hero" typography section followed by a wavy line-graph card and three square "Action" cards at the bottom.

### 2. Visual Style Tokens

- **Color Theme:** Light, "Vanilla & Pastel" high-contrast theme.

- **Palette:** * **Base:** Cream/Off-white (`#FDFCE5`) background.
  
  - **Primary:** Watermelon Pink/Coral (`#FF5C8D`).
  
  - **Secondary:** Forest Green (`#214F3F`) and Sage Green (`#C4D7B2`).
  
  - **Accents:** Golden Yellow (`#FFC107`), Soft Lavender, and Sky Blue.

- **Shadows:** Zero soft shadows. Instead, it uses **2px - 3px solid dark borders** (Dark Charcoal) on all containers to create a "sticker" or "cut-out" depth effect.

- **Effects:** High corner radius (**28px to 32px**) on all cards. Occasional use of diagonal "hazard" stripe patterns in progress bars for texture.

### 3. Component Details

- **Buttons:** * **Primary:** Pill-shaped, solid black/dark green background with white sans-serif text.
  
  - **Secondary:** Transparent with icon and "Learn More" text, featuring a subtle hover-state border.

- **Typography:** Modern, geometric Sans-Serif (e.g., *Montserrat* or *Poppins*). Heavy weights (700-800) for headlines; medium weights for data points.

- **Data Viz:** * **Line Chart:** Organic, wavy fluid lines (Pink) with circular data-point markers.
  
  - **Progress Rings:** Thick-stroke circular loaders with percentage centered in the middle.
  
  - **Leaderboard:** Horizontal ranked bars with rounded avatars and numeric badges.

### 4. Content Strategy

- **Imagery:** Mix of high-quality circular headshots (User/Teacher) and **3D Isometric Assets**. The icons (books, medals, headphones) have a clay-morphism feel with soft internal gradients.

- **Tone:** Energetic, gamified, and approachable. The UI uses "Streaks," "Rewards," and "Levels" to drive engagement.
