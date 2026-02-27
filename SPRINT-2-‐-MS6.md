# Value Proposition

## 1.1 Problem We Solve
Students within the Universidad de los Andes community frequently buy and sell second-hand items such as furniture, technology, academic materials, and everyday household goods. However, current peer-to-peer solutions rely on fragmented channels like social media groups or messaging apps that are unreliable and not designed for the university environment.

These platforms lack trust mechanisms, verified identities, proximity-based discovery, and structured transaction processes. As a result, students face uncertainty when meeting strangers, risk receiving items that do not match descriptions, waste time searching across multiple channels, and experience inefficient coordination when arranging purchases.

The absence of a centralized, trusted marketplace tailored to campus life makes buying and selling slow, unsafe, and cognitively demanding for students operating in a high-pressure academic context.

## 1.2 Target Users
* **Primary Users:**

  * University students who need fast and reliable access to academic materials during peak academic periods.

  * Students with limited budgets seeking affordable second-hand alternatives.

  * Students who want to sell items they no longer use, such as electronics, furniture, or study materials.

  * Students living in shared housing who frequently exchange everyday goods within the campus community.

* **Secondary Users:**

  * Owners of local stores near the university (e.g., stationery shops, printing services, technology repair stores, bookstores, and small convenience businesses) who want direct visibility and access to the student market.

  * New students looking for guidance on commonly needed items and services when adapting to campus life.

## 1.3 Our Solution
The proposed solution is a mobile marketplace exclusively designed for the Universidad de los Andes community, enabling students and nearby local businesses to buy and sell products within a trusted and efficient environment.

The platform centralizes listings and leverages verified university identities, proximity, and reputation mechanisms to simplify peer-to-peer transactions. By adapting to campus dynamics and student needs, the app transforms informal buying and selling into a secure, fast, and reliable experience.

## 1.4 What Makes It Different
Unlike generic marketplaces such as Facebook Marketplace or general classified platforms, this solution is purpose-built for a university ecosystem.

**Unique Features:**

* Exclusive access through verified university affiliation.

* Trust-driven transactions supported by identity verification and reputation systems.

* In-app authenticated item photography to reduce fraud.

* Proximity and campus-aware recommendations.

* Smart meetup coordination adapted to university locations.

* Integration of both students and nearby local businesses within one ecosystem.

**Competitive Advantage:**

* Higher trust compared to open marketplaces.

* Faster transactions due to geographic and social proximity.

* Reduced risk in payments and product quality.

* Lower publishing effort for sellers.

* Promotion of affordability, reuse, and sustainability within the university community.

---

# UI/UX Design Definition

## 2.1 Color Palette

### Primary Colors
- Color 1: Uniandes Black #1A1A1A
- Color 2: Primary Yelow #F4D03F

### Secondary Colors
- Color 3: Action Amber #F59E0B
- Color 4: Dark Amber #D97706
- Color 5: Accent Brown #922400E

### Neutrals: 
- Color 6: Primary Text #374151 
- Color 7: Secondary Text # 6B7280
- Color 8: Placeholder #9CA3AF
- Color 9: Border #E5E7EB
- Color 10: Soft Background #F9FAFB

### Semantic: 
- Color 11: Available #10b981
- Color 12: Error/Sold out #EF4444
- Color 13: Info/Link #3B82F6

### Rationale

The selected color palette is intentionally built around Uniandes’ institutional identity, using **black and yellow as the core foundation**, complemented by warm ambers, structured neutrals, and clear semantic indicators.

#### Brand Alignment

The use of **Uniandes Black (#1A1A1A)** and **Primary Yellow (#F4D03F)** directly connects the app to the university’s official colors. This strengthens brand recognition, institutional belonging, and trust among students. Yellow is historically associated with Uniandes, reinforcing legitimacy and community identity within the campus ecosystem.

#### Color Psychology

- **Black (#1A1A1A)** communicates sophistication, authority, and stability. It provides strong contrast and gives the interface a modern and structured look.
- **Yellow (#F4D03F)** represents optimism, energy, clarity, and attention. Psychologically, yellow stimulates mental activity and encourages action, making it ideal for highlights and key interactive elements.
- **Amber tones (#F59E0B, #D97706)** add warmth and approachability. Warm colors increase engagement and create a friendly marketplace atmosphere, reducing the perception of risk in transactions.
- **Accent Brown (#92400E)** adds depth and visual hierarchy, grounding the palette and balancing the brightness of yellow.
- **Neutrals (grays and soft backgrounds)** provide visual stability and prevent cognitive overload. They allow primary elements to stand out without overwhelming the user.
- **Green (#10B981)** signals success and availability, leveraging universal associations with safety and confirmation.
- **Red (#EF4444)** communicates urgency and error clearly, aligning with global usability conventions.
- **Blue (#3B82F6)** is used for informational and navigational elements because it conveys trust, reliability, and clarity.

#### Emotional Impact

The combination of black and yellow creates a dynamic yet structured interface:
- Energetic but not chaotic
- Institutional but modern
- Professional yet accessible

The warm ambers soften the contrast and make the marketplace feel inviting rather than purely transactional.

#### Accessibility Considerations

- High contrast between **black and yellow** ensures readability and visibility.
- Text colors (#374151, #6B7280) are selected to maintain WCAG-compliant contrast ratios against light backgrounds.
- Semantic colors (green, red, blue) follow widely recognized UI standards, improving usability and reducing cognitive friction.
- Soft background tones (#F9FAFB) reduce eye strain during prolonged use.

Overall, the palette balances **institutional identity, emotional warmth, usability, and accessibility**, making it appropriate for a university-centered digital marketplace.

<img width="845" height="605" alt="image" src="https://github.com/user-attachments/assets/46b22598-dc1b-4919-bf2f-2ba15293e1fc" />

---

## 2.2 Typography (Fonts)

### Primary Font
- **Font Family:** DM Sans
- **Style:** Modern, geometric sans-serif
- **Platform:** Google Fonts (web and mobile compatible)

### Font Hierarchy

#### Headings

- **H1:** DM Sans Bold – 48px  
  Used for main hero titles and high-impact section headers.

- **H2:** DM Sans SemiBold – 36px  
  Used for primary section headings and feature highlights.

- **H3:** DM Sans SemiBold – 28px  
  Used for secondary titles and content grouping.

- **H4:** DM Sans Medium – 22px  
  Used for subsection titles and card headers.

- **H5:** DM Sans Medium – 18px  
  Used for smaller section titles such as “Trending categories”.

#### Body Text

- **Body Large:** DM Sans Regular – 18px  
  Used for important descriptions and introductory paragraphs.

- **Body Medium:** DM Sans Regular – 16px  
  Used for standard content, product descriptions, and messages.

- **Caption:** DM Sans Regular – 13px  
  Used for metadata such as timestamps, location, and category labels.

### Rationale

#### Brand and Tone Alignment

DM Sans was selected because it conveys **modernity, clarity, and trustworthiness**, which aligns with a university-based marketplace. Its clean geometric structure supports a professional yet accessible tone, appropriate for a student community.

#### Readability and Legibility

- The sans-serif structure improves readability on mobile devices.
- Clear weight differentiation (Bold, SemiBold, Medium, Regular) establishes strong visual hierarchy.
- Larger body sizes (16–18px) enhance usability and reduce eye strain.
- Consistent spacing ensures scannability in listing-based interfaces.

#### Psychological Impact

- Rounded letterforms create a friendly and approachable feel.
- SemiBold headings add confidence without appearing aggressive.
- The overall typography supports clarity and reduces cognitive load in transactional contexts.

#### Usability Considerations

- Clear hierarchy guides user attention from titles to actions.
- Caption size (13px) allows metadata to remain visible but secondary.
- Compatible across web and mobile platforms for design consistency.

Overall, the typography system reinforces **clarity, trust, and accessibility**, supporting efficient interaction within a university marketplace environment.

<img width="508" height="412" alt="image" src="https://github.com/user-attachments/assets/bd66154c-a899-40e1-aded-f63b4dd41e06" />


---

## 2.3 Icons and Images

### Icon Style
- Outline / Filled / Minimal / Rounded / Custom
- Source (Material, SF Symbols, custom set, etc.)

### Image Style
- Real photos / Illustrations / 3D / Minimal
- Tone (Professional, Friendly, Academic, Modern, etc.)

### Rationale
- Visual consistency.
- Usability.
- Emotional perception.

---

## 2.4 UI Prototype

### Prototype Link
- Figma: https://www.figma.com/design/NtI9QlqMHn4vkewWvvlHf7/Untitled?node-id=10-3191

---

## 2.5 Navigational Patterns

### Navigation Type

The navigation is centered around a Bottom Navigation Bar with five options, the user can either go to the main page, the Home, the user can Search, Create, go to their chats and finally the user profile. The Create (+) is the main call to action for selling.


### User Flow
- Entry point: The default landing is on the Home page with a set of recommended sections such as: Featured for you, Browse categories and Trending now. 
- Main action flow: 
1. Home browse featured/trending items or go to Search
2. Apply category tabs + search bar / filters
3. Open an item and checks for Item Detail
4. Buy desired item
5. The seller delivers the item on a locker and marks it as delivered.
5.Outcome: purchase tracked under Profile/My Purchases
- Exit points:
* Buy completed (order tracked in My Purchases)
* Listing published / updated / sold
* Conversation resolved
* Logout from Profile

### Rationale
- Why this navigation pattern?
* This navigation pattern provides quick acces to the main features of the application. Also, having a navbar matches a common mobile interface the friction to get started with the app. On the other side it gives the user a clear indication of where he is located inside the whole navigation process. Finally, this approach can be easily expanded being a right approach for a marketplace application.