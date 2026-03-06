# MS7 – Value Proposition Extension and Native UI/UX Application

## 1. Value Proposition – Smart Features and CAS Contribution

In previous milestones, the value proposition focused on transforming fragmented, low‑trust peer‑to‑peer exchanges among students into a centralized and reliable marketplace tailored to the Universidad de los Andes community.  

At this stage, the value proposition is further strengthened by explicitly incorporating **smart features** and **Context‑Aware Services (CAS)** that leverage mobile device capabilities and contextual data to generate additional value for users.

### 1.1 Smart Features that Generate Value

Smart features rely on **device sensors, embedded capabilities, or intelligent processing** to automate tasks, reduce friction, and increase trust in transactions.

#### Authenticated In‑App Item Photography
When creating a listing, users capture product photos **directly within the application**.  
The system attaches metadata such as **timestamp, device signature, and capture context**, generating a verification badge indicating that the image was captured through the app rather than uploaded externally.

**Value generated:**
- Reduces fraud by discouraging the use of stolen or misleading product images.
- Increases buyer confidence in the authenticity of listings.
- Creates a trust signal without requiring manual moderation.

This feature directly reinforces the platform's core value proposition: **trustworthy peer‑to‑peer transactions.**

---

#### Secure In‑Person Payment Confirmation (NFC / QR)
The platform includes a **smart in‑person payment confirmation mechanism** based on technologies such as **NFC tap or QR code exchange between smartphones**.  
During the physical exchange of the product, both buyer and seller confirm the transaction through their devices, generating an **instant digital validation recorded in the system**.

**Value generated:**
- Prevents payment fraud such as fake transfer screenshots.
- Ensures that the seller hands over the item only after verified payment.
- Provides a secure digital trace of the transaction.

This smart feature increases **transaction safety**, which is one of the main barriers students face when trading with strangers.

---

#### Smart Price Suggestions
When publishing a listing, the system analyzes **historical marketplace data and similar items** to suggest a reasonable price range based on category and condition.

**Value generated:**
- Helps inexperienced sellers price items more accurately.
- Prevents extreme overpricing or underpricing.
- Improves transaction success rates by aligning listings with market expectations.

By reducing uncertainty in pricing, the feature improves **market efficiency within the student ecosystem.**

---

#### Quick Listing with AI‑Assisted Descriptions
The quick‑list feature allows users to upload product photos and automatically generate a basic product description.

**Value generated:**
- Reduces the effort required to publish listings.
- Encourages more users to sell unused items.
- Increases marketplace liquidity and product availability.

This smart feature directly supports the platform’s goal of **reducing friction in the selling process.**

---

### 1.2 Context‑Aware Services (CAS) that Generate Value

Context‑Aware Services leverage **environmental or user context information** (location, academic profile, time of semester, or behavioral patterns) to provide personalized experiences.

---

#### Proximity‑Based Product Discovery
The system uses **location context within the university campus** to prioritize nearby listings.

**Value generated:**
- Reduces logistical friction when arranging exchanges.
- Encourages faster transactions due to geographic proximity.
- Supports spontaneous purchases when users discover nearby available items.

This CAS feature aligns the marketplace with the **physical structure of campus life.**

---

#### Academic Context Personalization
Users can register their **academic program and courses**, allowing the system to highlight relevant items such as textbooks, calculators, or equipment used in those classes.

**Value generated:**
- Reduces search effort for highly specific academic materials.
- Improves relevance of recommendations.
- Enables targeted notifications when required items appear.

This feature transforms the marketplace into a **context‑aware academic support tool**, not just a generic marketplace.

---

#### Academic Calendar Awareness
Marketplace activity is influenced by the **academic semester timeline** (exam periods, semester start, course enrollment changes).

The system can use this context to trigger **timely notifications or highlight trending items** relevant to those moments.

**Value generated:**
- Anticipates student needs before they become urgent.
- Supports time‑sensitive purchases (e.g., textbooks before exams).
- Increases transaction efficiency during peak demand periods.

---

#### Smart Meetup Coordination
The system suggests **common campus locations** for exchanges based on user context and campus facilities.

**Value generated:**
- Simplifies coordination between buyers and sellers.
- Reduces messaging overhead when arranging meetings.
- Improves safety by recommending well‑known campus locations.

---

### 1.3 Overall Value Created by Smart + CAS Features

Together, smart features and context‑aware services reinforce the core value proposition by addressing the main barriers in peer‑to‑peer student marketplaces:

| Marketplace Barrier | Smart/CAS Feature Contribution |
|---|---|
| Lack of trust between strangers | Verified identities, authenticated photos, secure payment confirmation |
| Fraud or misleading listings | In‑app photo verification and transaction validation |
| Difficulty finding relevant items | Personalized recommendations and academic context filtering |
| Logistical friction in exchanges | Proximity discovery and campus meetup suggestions |
| Effort required to publish listings | Quick listing and automated descriptions |

As a result, the marketplace evolves from a simple listing platform into a **context‑aware digital infrastructure for trusted student exchanges**, aligned with the physical, academic, and social environment of the university.

---


# UI/UX Native Implementation

> As per the announcement made in the MS Teams for the course, only the mockups are needed for the MS7 deliverable.

## 2.1 Color Palette

### Primary Colors
- Color 1: Uniandes Black `#1A1A1A` ![#1A1A1A](https://img.shields.io/badge/%20-1A1A1A?style=flat-square)
- Color 2: Primary Yellow `#F4D03F` ![#F4D03F](https://img.shields.io/badge/%20-F4D03F?style=flat-square)

### Secondary Colors
- Color 3: Action Amber `#F59E0B` ![#F59E0B](https://img.shields.io/badge/%20-F59E0B?style=flat-square)
- Color 4: Dark Amber `#D97706` ![#D97706](https://img.shields.io/badge/%20-D97706?style=flat-square)
- Color 5: Accent Brown `#922400` ![#922400](https://img.shields.io/badge/%20-922400?style=flat-square)

### Neutrals
- Color 6: Primary Text `#374151` ![#374151](https://img.shields.io/badge/%20-374151?style=flat-square)
- Color 7: Secondary Text `#6B7280` ![#6B7280](https://img.shields.io/badge/%20-6B7280?style=flat-square)
- Color 8: Placeholder `#9CA3AF` ![#9CA3AF](https://img.shields.io/badge/%20-9CA3AF?style=flat-square)
- Color 9: Border `#E5E7EB` ![#E5E7EB](https://img.shields.io/badge/%20-E5E7EB?style=flat-square)
- Color 10: Soft Background `#F9FAFB` ![#F9FAFB](https://img.shields.io/badge/%20-F9FAFB?style=flat-square)

### Semantic
- Color 11: Available `#10B981` ![#10B981](https://img.shields.io/badge/%20-10B981?style=flat-square)
- Color 12: Error / Sold out `#EF4444` ![#EF4444](https://img.shields.io/badge/%20-EF4444?style=flat-square)
- Color 13: Info / Link `#3B82F6` ![#3B82F6](https://img.shields.io/badge/%20-3B82F6?style=flat-square)

### Rationale

The selected color palette is intentionally built around Uniandes’ institutional identity, using **black and yellow as the core foundation**, complemented by warm ambers, structured neutrals, and clear semantic indicators.

#### Brand Alignment

The use of **Uniandes Black (#1A1A1A)** and **Primary Yellow (#F4D03F)** directly connects the app to the university’s official colors. This strengthens brand recognition, institutional belonging, and trust among students. Yellow is historically associated with Uniandes, reinforcing legitimacy and community identity within the campus ecosystem.

#### Color Psychology

- **Black `#1A1A1A`** ![#1A1A1A](https://img.shields.io/badge/%20-1A1A1A?style=flat-square) communicates sophistication, authority, and stability. It provides strong contrast and gives the interface a modern and structured look.

- **Yellow `#F4D03F`** ![#F4D03F](https://img.shields.io/badge/%20-F4D03F?style=flat-square) represents optimism, energy, clarity, and attention. Psychologically, yellow stimulates mental activity and encourages action, making it ideal for highlights and key interactive elements.

- **Amber tones `#F59E0B` `#D97706`**  
  ![#F59E0B](https://img.shields.io/badge/%20-F59E0B?style=flat-square)
  ![#D97706](https://img.shields.io/badge/%20-D97706?style=flat-square) add warmth and approachability. Warm colors increase engagement and create a friendly marketplace atmosphere, reducing the perception of risk in transactions.

- **Accent Brown `#92400E`** ![#92400E](https://img.shields.io/badge/%20-92400E?style=flat-square) adds depth and visual hierarchy, grounding the palette and balancing the brightness of yellow.

- **Neutrals (grays and soft backgrounds)** provide visual stability and prevent cognitive overload. They allow primary elements to stand out without overwhelming the user.

- **Green `#10B981`** ![#10B981](https://img.shields.io/badge/%20-10B981?style=flat-square) signals success and availability, leveraging universal associations with safety and confirmation.

- **Red `#EF4444`** ![#EF4444](https://img.shields.io/badge/%20-EF4444?style=flat-square) communicates urgency and error clearly, aligning with global usability conventions.

- **Blue `#3B82F6`** ![#3B82F6](https://img.shields.io/badge/%20-3B82F6?style=flat-square) is used for informational and navigational elements because it conveys trust, reliability, and clarity.

#### Emotional Impact

The combination of black and yellow creates a dynamic yet structured interface:
- Energetic but not chaotic
- Institutional but modern
- Professional yet accessible

The warm ambers soften the contrast and make the marketplace feel inviting rather than purely transactional.

#### Accessibility Considerations

- High contrast between **black `#1A1A1A`** ![#1A1A1A](https://img.shields.io/badge/%20-1A1A1A?style=flat-square) and **yellow `#F4D03F`** ![#F4D03F](https://img.shields.io/badge/%20-F4D03F?style=flat-square) ensures readability and visibility.

- Text colors `#374151` ![#374151](https://img.shields.io/badge/%20-374151?style=flat-square) and `#6B7280` ![#6B7280](https://img.shields.io/badge/%20-6B7280?style=flat-square) are selected to maintain WCAG-compliant contrast ratios against light backgrounds.

- Semantic colors  
  green `#10B981` ![#10B981](https://img.shields.io/badge/%20-10B981?style=flat-square)  
  red `#EF4444` ![#EF4444](https://img.shields.io/badge/%20-EF4444?style=flat-square)  
  blue `#3B82F6` ![#3B82F6](https://img.shields.io/badge/%20-3B82F6?style=flat-square)  
  follow widely recognized UI standards, improving usability and reducing cognitive friction.

- Soft background tones `#F9FAFB` ![#F9FAFB](https://img.shields.io/badge/%20-F9FAFB?style=flat-square) reduce eye strain during prolonged use.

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

The marketplace uses a **hybrid icon system** that combines filled and outlined styles depending on context and interaction state. Navigation icons in the bottom bar appear in their outline form when inactive and switch to a filled version when selected, providing clear visual feedback on the user's current location within the app. Action icons (such as the search magnifier, location pin, and verification checkmark) follow a **minimal rounded style** to maintain consistency with the DM Sans typeface's geometric and approachable character.

The app logo features a **custom icon** — a shopping cart with a small dinosaur silhouette integrated into it. This mascot is a direct nod to the affectionate student nickname *unianDINO*, the colloquial term for a Universidad de los Andes student. It transforms a generic commerce symbol into something with cultural belonging and campus identity, making the brand immediately recognizable and emotionally resonant within the community it serves.

**Icon sources:** Custom-designed primary icons (logo, mascot), supplemented by a minimal rounded icon set compatible with both iOS and Android conventions.

![Dino icon](https://github.com/user-attachments/assets/814bbd4c-cb63-45e1-9ae4-7ecee26c2af0)

### Image Style

Product listings in UniMarket rely on **real photography** taken by sellers. To support quality and trust, the platform's UI is designed to frame and present these photos consistently — full-bleed within rounded card containers, with condition badges ("Like New", "Good") overlaid at the bottom-left corner. This gives listings a clean, editorial feel similar to consumer marketplaces while retaining authenticity.

The overall image tone is **friendly and modern**: product cards use real photos rather than illustrations, which is deliberate — in a second-hand marketplace, authenticity of the item matters more than stylized visuals. The verified checkmark badge (displayed as a circular icon overlaid on product images) adds a layer of trust without cluttering the photo itself.

Placeholder states and empty screens can lean on the UniDino mascot as an illustration, keeping the tone light and on-brand rather than resorting to generic empty-state graphics.

![Image style](https://github.com/user-attachments/assets/65a051a0-bd98-4afb-9af0-c9bb741dcf21)

### Rationale

**Visual consistency** is maintained through the shared use of rounded corners (the card radius system spans 4px to fully rounded), the yellow/black accent system applied to active states, badges, and CTAs, and the consistent icon weight across the interface. This prevents the UI from feeling fragmented as users move between browsing, searching, and transacting.

**Usability** is supported by the dual-state icon system (outline → filled) in the navigation bar, which reduces ambiguity about location within the app. Emoji-based category icons leverage pre-existing mental models students already have, lowering the learning curve. Real product photography, rather than stock imagery, sets accurate expectations and reduces post-transaction disputes — a critical usability concern in peer-to-peer commerce.

**Emotional perception** is shaped most distinctly by the Dino mascot. In a marketplace built on trust between strangers, small humanizing details matter. The dinosaur creates a sense of shared identity and lightheartedness that counterbalances the inherently transactional nature of the platform. It signals to students: *this was made for us, by people who understand our culture* — which is a meaningful differentiator from generic open marketplaces.

![components](https://github.com/user-attachments/assets/77cea7be-dad7-44c8-a358-cff658f46743)

---

## 2.4 Navigational Patterns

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

---

## 2.5 UI Prototype (12 Views)

> As per the announcement made in the MS Teams for the course, only the mockups are needed for the MS7 deliverable.

### Prototype Link
The complete interactive prototype, including all implemented screens and navigation flows, can be explored in the following Figma file:

- **Figma Prototype:**  
https://www.figma.com/design/NtI9QlqMHn4vkewWvvlHf7/Untitled?node-id=10-3191

Due to space considerations in the Wiki, the full UI screens are not embedded here.  
Instead, the following list summarizes the **12 implemented views** in the prototype.  
To explore the full interface and interactions, please refer to the Figma link above.

---

### Implemented Views

**View 1 – Splash Screen**
Initial loading screen displaying the Dino marketplace logo and branding associated with Universidad de los Andes. It establishes visual identity and prepares the user for authentication.

**View 2 – Welcome / Onboarding Screen**
Introductory screen explaining the purpose of the app: buying and selling within the campus community. It highlights core trust features such as verified university accounts and campus locker pickup.

**View 3 – Profile Setup Screen**
First-time user setup interface where students complete their profile by entering their name, selecting their academic major, and optionally adding courses. This information enables personalization features.

**View 4 – Home Feed**
Main landing page of the application. It displays personalized recommendations ("Featured for You"), sponsored listings, trending products, and category shortcuts. It also includes the bottom navigation bar.

**View 5 – Search & Discovery Screen**
Product discovery interface where users can search for items using keywords, browse categories, and see recent searches and popular listings.

**View 6 – Messages / Chat List Screen**
Inbox screen showing all active conversations between the user and other students. Each thread displays the item being discussed, the other user's name, a message preview, timestamp, and unread message count badges.

**View 7 – Add Photos Screen (Step 1 of 3)**
First step of the listing creation flow. Users can upload up to 5 photos of their item, with the first image automatically set as the cover. A contextual tip encourages good lighting and condition-detail shots to improve sell-through rates.

**View 8 – My Purchases Screen**
Order tracking interface displaying the user's active and completed purchases. Each entry shows the item image, name, price in COP, seller name, pickup location, scheduled date, and a status badge (e.g., "Ready!" or "Pending").

**View 9 – My Listings Screen**
Seller dashboard listing all items the user has posted. Each card shows the product image, title, price, view count, listing date, and a color-coded status badge: Active, Sale Pending, Sold, or Expired.

**View 10 – Profile Screen**
Personal profile hub showing the user's name, academic program, verified university email, and summary stats (items sold, bought, and average rating). From here, users can navigate to My Purchases, My Listings, Notifications, and Settings, or log out.

**View 11 – Notifications Screen**
Activity feed aggregating all relevant alerts for the user, including new messages, item-ready-for-pickup confirmations, price drop alerts on watched items, and listing expiration warnings. Unread notifications are marked with a yellow dot.

**View 12 – Settings Screen**
Account configuration page organized into three sections: Account (Edit Profile, Payment Methods), Notifications (toggle controls for Push Notifications, Email Notifications, Search Alerts, and Price Drop Alerts), and Support (Report a Problem, Help Center, Terms of Service).

