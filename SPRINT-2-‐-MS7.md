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

# 2. UI/UX Native Prototype Implementation

The visual and interaction design defined in previous milestones is applied to the native prototype implementation. The following elements guide the interface design.

---

## 2.1 Color Palette

### Primary Colors
- Color 1: Uniandes Black `#1A1A1A`
- Color 2: Primary Yellow `#F4D03F`

### Secondary Colors
- Color 3: Action Amber `#F59E0B`
- Color 4: Dark Amber `#D97706`
- Color 5: Accent Brown `#922400`

### Neutrals
- Primary Text `#374151`
- Secondary Text `#6B7280`
- Placeholder `#9CA3AF`
- Border `#E5E7EB`
- Soft Background `#F9FAFB`

### Semantic Colors
- Available `#10B981`
- Error / Sold Out `#EF4444`
- Info / Link `#3B82F6`

### Rationale
The palette leverages **Uniandes institutional colors (black and yellow)** to strengthen brand identity and create a sense of belonging among students.  
Neutral grays reduce cognitive overload, while semantic colors clearly communicate system states such as success, availability, or errors.

---

## 2.2 Typography

**Primary Font:** DM Sans (Google Fonts)

### Hierarchy

| Element | Font | Size |
|---|---|---|
| H1 | DM Sans Bold | 48px |
| H2 | DM Sans SemiBold | 36px |
| H3 | DM Sans SemiBold | 28px |
| H4 | DM Sans Medium | 22px |
| Body | DM Sans Regular | 16px |
| Caption | DM Sans Regular | 13px |

### Rationale
DM Sans provides:
- High readability on mobile devices
- A modern and approachable tone
- Clear hierarchy for listing‑based interfaces

---

## 2.3 Icons and Images

### Icon System
The application uses a **hybrid icon system** combining outline and filled states.

- Outline icons represent inactive navigation states.
- Filled icons represent active selections.

A custom **dinosaur shopping cart logo** represents the brand identity, referencing the Uniandes student nickname *“UniDino.”*

### Image Style
Listings rely on **real product photography captured by users**, displayed inside rounded card containers.  
Verification badges appear on authenticated photos captured through the app camera.

**Design goals:**
- Maintain authenticity of second‑hand items  
- Increase trust in product listings  
- Provide visual consistency across listings  

---

## 2.4 UI Prototype

Prototype link:

Figma  
https://www.figma.com/design/NtI9QlqMHn4vkewWvvlHf7/Untitled?node-id=10-3191

Example interface from the prototype:

![UI Prototype Screenshot](/mnt/data/file_000000001d5071f8a6dc2e1f53c96117)

The prototype demonstrates the main marketplace flows including:

- Product browsing  
- Product detail pages  
- Chat with seller  
- Listing creation  
- Purchase confirmation  
- User profile and transaction tracking  

---

## 2.5 Navigation Pattern

The application uses a **Bottom Navigation Bar**, which is a widely adopted pattern in mobile marketplaces.

### Navigation Sections

1. Home  
2. Search  
3. Create Listing (+)  
4. Chats  
5. Profile  

### User Flow

1. User lands on **Home** and browses recommended products.  
2. User searches or filters items.  
3. User opens **Product Detail**.  
4. User contacts seller through **Chat**.  
5. User confirms purchase and coordinates delivery.  
6. Transaction is tracked in **Profile → My Purchases**.

### Rationale

This navigation structure provides:

- Fast access to core marketplace actions  
- Low learning curve due to familiar mobile patterns  
- Clear user orientation within the application  
- Scalability for future feature expansion  