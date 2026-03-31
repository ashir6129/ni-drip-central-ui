# NI DRIP CENTRAL — Figma Design System

> Production-level specification for converting into Figma.  
> All screens, components, tokens, and interactions documented.

---

## 1. DESIGN TOKENS

### 1.1 Color Palette

| Token Name             | Hex       | Usage                                   |
|------------------------|-----------|-----------------------------------------|
| `brand/pink`           | `#FF3399` | Sidebar BG, Primary Buttons, Links      |
| `brand/pink-light`     | `#FF66B3` | Button hover, gradient end              |
| `brand/pink-bg`        | `#FFEDF5` | Pink stat card icon container           |
| `brand/green`          | `#7ED957` | Green accent, success badge             |
| `brand/green-bg`       | `#F0FDF4` | Green stat card icon container          |
| `surface/white`        | `#FFFFFF` | Card backgrounds, inputs                |
| `surface/bg`           | `#F9FAFB` | Page background, main content area      |
| `surface/sidebar`      | `#FF3399` | Sidebar solid pink                      |
| `text/primary`         | `#111827` | Headings, bold values                   |
| `text/secondary`       | `#6B7280` | Labels, subtitles, descriptions         |
| `text/white`           | `#FFFFFF` | Text on sidebar / pink surfaces         |
| `border/light`         | `#E5E7EB` | Input borders, table dividers           |
| `border/card`          | `#F1F5F9` | Card border                             |
| `status/pending`       | `#F59E0B` | Pending badge text                      |
| `status/pending-bg`    | `#FFFBEB` | Pending badge background                |
| `status/processing`    | `#8B5CF6` | Processing badge text                   |
| `status/processing-bg` | `#F5F3FF` | Processing badge background             |
| `status/active`        | `#10B981` | Active badge text                       |
| `status/active-bg`     | `#ECFDF5` | Active badge background                 |
| `status/not-verified`  | `#EF4444` | Not Verified badge                      |
| `status/not-ver-bg`    | `#FEF2F2` | Not Verified badge background           |
| `stat/blue`            | `#3B82F6` | Inventory icon                          |
| `stat/blue-bg`         | `#EFF6FF` | Inventory icon container                |
| `stat/purple`          | `#A855F7` | Customers icon                          |
| `stat/purple-bg`       | `#FAF5FF` | Customers icon container                |
| `stat/cyan`            | `#06B6D4` | Orders icon                             |
| `stat/cyan-bg`         | `#ECFEFF` | Orders icon container                   |
| `stat/lime`            | `#84CC16` | Tickets icon                            |
| `stat/lime-bg`         | `#F7FEE7` | Tickets icon container                  |

### 1.2 Typography

| Style Name      | Font    | Weight   | Size | Line-Height | Usage                     |
|-----------------|---------|----------|------|-------------|---------------------------|
| `heading/h1`    | Outfit  | Bold 700 | 32px | 40px        | Page titles               |
| `heading/h2`    | Outfit  | Bold 700 | 28px | 36px        | Section headers           |
| `heading/h3`    | Outfit  | Bold 700 | 24px | 32px        | Card stat values          |
| `body/large`    | Inter   | Medium   | 16px | 24px        | Descriptions, input text  |
| `body/regular`  | Inter   | Regular  | 14px | 20px        | Table cells, body text    |
| `body/small`    | Inter   | Medium   | 13px | 18px        | Links, badges, captions   |
| `label`         | Inter   | SemiBold | 14px | 20px        | Form labels, card titles  |
| `caption`       | Inter   | Medium   | 12px | 16px        | Tooltips, timestamps      |
| `nav`           | Inter   | Medium   | 15px | 22px        | Sidebar navigation        |
| `logo/title`    | Outfit  | Bold     | 18px | 24px        | NI DRIP CENTRAL logo text |
| `logo/subtitle` | Inter   | Medium   | 10px | 14px        | ELECTRONICS sub-line      |

### 1.3 Spacing Scale (8px Grid)

| Token     | Value |
|-----------|-------|
| `space/4` | 4px   |
| `space/8` | 8px   |
| `space/12`| 12px  |
| `space/16`| 16px  |
| `space/20`| 20px  |
| `space/24`| 24px  |
| `space/32`| 32px  |
| `space/40`| 40px  |
| `space/48`| 48px  |
| `space/64`| 64px  |

### 1.4 Radii

| Token      | Value |
|------------|-------|
| `radius/sm`| 8px   |
| `radius/md`| 12px  |
| `radius/lg`| 16px  |
| `radius/xl`| 24px  |
| `radius/full`| 999px |

### 1.5 Shadows

| Token          | Value                                    |
|----------------|------------------------------------------|
| `shadow/card`  | `0 4px 6px -1px rgba(0,0,0,0.05)`       |
| `shadow/modal` | `0 25px 50px -12px rgba(0,0,0,0.25)`    |
| `shadow/btn`   | `0 4px 15px rgba(255,51,153,0.3)`       |

---

## 2. COMPONENT LIBRARY

### 2.1 Nav-Item
**Auto Layout**: Horizontal  
**Padding**: 12px 16px  
**Gap**: 12px  
**Radius**: `radius/md` (12px)  
**Width**: Fill Parent  

| Variant    | Background              | Text Color     | Icon Color |
|------------|-------------------------|----------------|------------|
| `Default`  | Transparent             | White (85%)    | White      |
| `Active`   | White                   | `brand/pink`   | brand/pink |
| `Hover`    | rgba(255,255,255,0.1)   | White (100%)   | White      |

**Children**: [Icon 20x20] + [Label: nav text]

---

### 2.2 Stat-Card
**Auto Layout**: Horizontal  
**Padding**: 24px  
**Gap**: 20px  
**Radius**: `radius/lg` (16px)  
**Border**: 1px `border/card`  
**Shadow**: `shadow/card`  
**Width**: Flexible (min 240px)  

**Children**:
1. **Icon-Container** (48x48, radius 12px)
   - Background: Variant-specific tint color
   - Icon: 24x24 centered, variant-specific icon color
2. **Text-Stack** (Vertical, gap 4px)
   - Title: `label` style, `text/secondary`
   - Value: `heading/h3` style, `text/primary`

| Variant     | Icon BG        | Icon Color     |
|-------------|----------------|----------------|
| `pink`      | `brand/pink-bg`| `brand/pink`   |
| `blue`      | `stat/blue-bg` | `stat/blue`    |
| `green`     | `stat/lime-bg` | `stat/lime`    |
| `purple`    | `stat/purple-bg`| `stat/purple` |
| `cyan`      | `stat/cyan-bg` | `stat/cyan`    |

---

### 2.3 Status-Filter-Chip
**Auto Layout**: Vertical  
**Padding**: 16px 24px  
**Radius**: `radius/md`  
**Border**: 1px variant-color (20%)  
**Width**: Fill (equal distribution)  

**Children**:
1. Label: `caption` (uppercase), variant color
2. Count: `heading/h3`, `text/primary`

| Variant       | Border Color        | Label Color        |
|---------------|---------------------|--------------------|
| `total`       | `border/light`      | `text/secondary`   |
| `pending`     | `status/pending`    | `status/pending`   |
| `processing`  | `status/processing` | `status/processing`|
| `shipped`     | `stat/cyan`         | `stat/cyan`        |
| `delivered`   | `brand/green`       | `brand/green`      |
| `refunded`    | `brand/pink`        | `brand/pink`       |

---

### 2.4 Status-Badge
**Auto Layout**: Horizontal  
**Padding**: 4px 12px  
**Radius**: `radius/full`  
**Font**: `body/small`, Uppercase  

| Variant        | Background              | Text Color           |
|----------------|-------------------------|----------------------|
| `pending`      | `status/pending-bg`     | `status/pending`     |
| `processing`   | `status/processing-bg`  | `status/processing`  |
| `active`       | `status/active-bg`      | `status/active`      |
| `not-verified` | `status/not-ver-bg`     | `status/not-verified`|
| `paid`         | `status/active-bg`      | `status/active`      |

---

### 2.5 Data-Table
**Auto Layout**: Vertical  
**Padding**: 0  
**Radius**: `radius/lg` (top)  
**Border**: 1px `border/light`  
**Width**: Fill Parent  

**Children**:
1. **Table-Header-Row**: Horizontal, Padding 16px 24px, BG `surface/bg`
   - Each cell: `label`, `text/secondary`, Uppercase
2. **Table-Body-Row** (repeating): Horizontal, Padding 16px 24px
   - Each cell: `body/regular`, `text/primary`
   - Border-bottom: 1px `border/light`
   - Last cell: Actions (⋮ kebab menu)

---

### 2.6 Input-Field
**Auto Layout**: Vertical  
**Gap**: 8px  

**Children**:
1. **Label**: `label` style
2. **Field-Box**: Horizontal auto-layout
   - Padding: 14px 16px
   - Radius: `radius/md`
   - Border: 1.5px `border/light`
   - Gap: 12px
   - Children: [Icon 20x20 optional] + [Input Text / Placeholder]

| State     | Border          | Shadow                                   |
|-----------|-----------------|------------------------------------------|
| `default` | `border/light`  | none                                     |
| `focus`   | `brand/pink`    | `0 0 0 4px rgba(255,51,153,0.1)`        |
| `error`   | `#EF4444`       | `0 0 0 4px rgba(239,68,68,0.1)`         |

---

### 2.7 Button
**Auto Layout**: Horizontal  
**Padding**: 12px 24px  
**Gap**: 8px  
**Radius**: `radius/md`  
**Font**: `body/large`, SemiBold  

| Variant     | Background        | Text      | Shadow         |
|-------------|-------------------|-----------|----------------|
| `primary`   | `brand/pink`      | White     | `shadow/btn`   |
| `secondary` | White             | `brand/pink`| 1px border   |
| `danger`    | `#EF4444`         | White     | none           |
| `add`       | `brand/pink`      | White     | `shadow/btn`   |

---

### 2.8 Search-Bar
**Auto Layout**: Horizontal  
**Padding**: 12px 16px  
**Radius**: `radius/md`  
**Border**: 1px `border/light`  
**Width**: 300px Fixed  

**Children**: [Search Icon 20x20, #9CA3AF] + [Placeholder text: "Search"]

---

### 2.9 Sidebar
**Auto Layout**: Vertical  
**Width**: 140px Fixed  
**Height**: Fill Parent  
**Background**: `brand/pink` (#FF3399)  
**Padding**: 24px 12px  

**Children**:
1. **Logo-Group** (Horizontal, gap 8px): Logo icon + Text
2. **Nav-Stack** (Vertical, gap 6px): List of Nav-Items
3. **Spacer** (fill)

---

### 2.10 Page-Header
**Auto Layout**: Horizontal  
**Width**: Fill Parent  
**Alignment**: Space Between, Center  

**Children**:
1. **Title-Stack** (Vertical, gap 4px):
   - Page Title: `heading/h1`
   - Subtitle: `body/regular`, `text/secondary`
2. **Search-Bar** (optional, right-aligned)

---

### 2.11 Context-Menu (Dropdown)
**Auto Layout**: Vertical  
**Padding**: 8px  
**Radius**: `radius/md`  
**Shadow**: `shadow/modal`  
**Background**: White  
**Border**: 1px `border/light`  

**Menu-Item**: Horizontal, Padding 10px 16px, gap 12px  
- [Icon 16x16] + [Label: body/regular]  
- Hover: BG `surface/bg`

Items: View Details | Change Order Status | Update Payment Status | Delete Order

---

### 2.12 Info-Section (Order Detail)
**Auto Layout**: Vertical  
**Padding**: 24px  
**Gap**: 16px  
**Radius**: `radius/lg`  
**Border**: 1px `border/light`  

**Header**: Pink left-bar (4px wide) + Section title (label, uppercase)  
**Rows**: Horizontal, label + value pairs  

---

### 2.13 Product-Spec-Section
**Auto Layout**: Vertical  
**Padding**: 0  
**Gap**: 0  

**Children**:
1. **Section-Header**: Horizontal, bg `surface/bg`, padding 16px  
   - Section Name (bold) + Delete button (red X)
2. **Spec-Row** (repeating): Horizontal, padding 12px 16px  
   - Key (label) + Value (body) + Delete icon
3. **Add-Item-Link**: "+ Add Item", pink text, padding 12px 16px

---

## 3. SCREEN FRAMES

### Screen 01: Login Page (1440×1024)
**Layout**: Horizontal split  
- **Left Panel** (480px, `brand/pink` gradient to green):
  - Logo Group
  - Email Input (filled: nidripcentralelectronics@gmail.com)
  - Password Input
  - "Forgot password?" link (right-aligned)
  - SIGN IN button (full-width, pink gradient)
  - "Don't have an account? Sign up"
- **Right Panel** (960px, light gray #F0F4F8):
  - Floating colored circles (decorative): Green, Pink, Cyan, Red, Purple
  - Soft glow/blur effects on each circle

---

### Screen 02: Admin Dashboard (1440×900)
**Layout**: Sidebar (140px) + Main Content  
- **Sidebar**: Dashboard active  
- **Main Content** (padding: 40px):
  - Page Title: "Admin Dashboard"
  - Toast notification: "Logged out successfully" (green, top-center)
  - **Stat-Grid** (3-col first row, 2-col second row, gap 24px):
    - Stat-Card (pink): Total Products Available → 1
    - Stat-Card (blue): Total Inventory Units → 39
    - Stat-Card (lime): Total Support Tickets → 0
    - Stat-Card (purple): Total Customers → 2
    - Stat-Card (cyan): Total Orders → 2

---

### Screen 03: Orders List (1440×900)
**Layout**: Sidebar + Main Content  
- **Sidebar**: Manage Orders active  
- **Main Content**:
  - Page-Header: "Orders" + subtitle + Search-Bar
  - **Status Filters** (Horizontal, gap 16px, 5 cols + 1 below):
    - Total Orders: 2, Pending: 1, Processing: 1, Shipped: 0, Delivered: 0, Refunded: 0
  - **Data-Table**:
    - Columns: Order ID | Customer | Status | Payment | Total | Date | Actions
    - Row 1: #50409F, Zain-Ul-Abideen, PENDING, PENDING, $599.99, 6 Feb 2026, ⋮
    - Row 2: #A88B7B, Test User, PROCESSING, PAID, $599.99, 5 Feb 2026, ⋮

---

### Screen 04: Orders — Context Menu (overlay on Screen 03)
- **Context-Menu** dropdown appears near the ⋮ action button  
- Items: View Details | Change Order Status | Update Payment Status | Delete Order

---

### Screen 05: Order Detail (1440×900)
**Layout**: Sidebar + Main Content (scrollable)  
- **Sidebar**: Manage Orders active  
- **Main Content**:
  - "← Back to Orders" link
  - "Order #A88B7B" + PROCESSING badge
  - **Product Image Gallery** (Left, 360px): PS5 image + thumbnails
  - **Right Column**:
    - **ORDER OVERVIEW** section:
      - Total Amount: $599.99 | Payment Status: PAID
      - Payment Method: STRIPE | Shipping Cost: $50
    - **CUSTOMER INFORMATION** section:
      - Name: Test User
      - Email: muhammadshahzaib9556@gmail.com
      - Phone: Not Provided
      - Shipping Address: Amphitheatre Parkway, Mountain View...
    - **ORDER ITEMS** section:
      - Sony PlayStation 5 Console, Qty 1, Price $549.99, Subtotal $549.99
    - **ORDER TIMELINE** section:
      - Placed At: 5 February 2026

---

### Screen 06: Customer Management (1440×900)
**Layout**: Sidebar + Main Content  
- **Sidebar**: Manage Customers active  
- **Main Content**:
  - Page-Header: "Customer Management" + subtitle + Search-Bar
  - **Status Filters** (3 chips):
    - Total Users: 2, Verified Users: 0, Not Verified Users: 2
  - **Data-Table**:
    - Columns: Customer | Email | Orders | Verification | Join Date | Actions
    - Row 1: Zain-Ul-Abideen, muhammadzainulabideen292@gmail.com, 1, Not Verified, 5 Feb 2026, ⋮
    - Row 2: Test User, muhammadshahzaib9556@gmail.com, 1, Not Verified, 5 Feb 2026, ⋮

---

### Screen 07: Products List (1440×900)
**Layout**: Sidebar + Main Content  
- **Sidebar**: Manage Products active  
- **Main Content**:
  - Page-Header: "Products" + subtitle + Search-Bar
  - **Status Filters** (2 chips) + ADD PRODUCT button (pink, right):
    - Total Products: 1, Active: 1
  - **Data-Table**:
    - Columns: Product | Category | Status | Price | Actions
    - Row 1: Sony PlayStation 5 Console (1TB Disc Edition), ["playstations"], Active (green badge), $549.99, ⋮

---

### Screen 08: Add Product (1440×900)
**Layout**: Sidebar + Main Content  
- **Sidebar**: Manage Products active  
- **Main Content**:
  - Page Title: "Add Product" + subtitle
  - **Form Grid** (2-col):
    - Title input + Price input
    - Category input + Stock input
    - Description textarea (full-width)
  - **Product Specifications**:
    - "+ Add Section" button (pink)
    - Section Name input + delete (red X)
    - Key-Value rows within each section

---

### Screen 09: Update Product (1440×900)
**Layout**: Sidebar + Main Content  
- **Sidebar**: Manage Products active  
- **Main Content**:
  - Page Title: "Update Product" + subtitle
  - Same form as Add Product, pre-filled with PS5 data
  - **Specifications Sections**:
    - General Features (Key-Value pairs + delete icons)
    - Connectivity (Ports, Wireless)
    - Sound & Immersion (Audio, Controller)
    - Each section: "+ Add Item" link in pink

---

### Screen 10: Inventory / Manage Stock (1440×900)
**Layout**: Sidebar + Main Content  
- **Sidebar**: Manage Stock active  
- **Main Content**:
  - Page-Header: "Inventory" + subtitle + Search-Bar
  - Stock list (minimal data shown in video)

---

### Screen 11: Customer Reviews (1440×900)
**Layout**: Sidebar + Main Content  
- **Sidebar**: Manage Reviews active  
- **Main Content**:
  - Page-Header: "Customer Reviews" + subtitle + Search-Bar
  - Stat chip: Total Reviews: 0
  - Empty state with loading spinner

---

### Screen 12: Support Tickets (1440×900)
**Layout**: Sidebar + Main Content  
- **Sidebar**: Manage Tickets active  
- **Main Content**:
  - Page-Header: "Support Tickets" + subtitle + Search-Bar
  - **Status Filters** (5 chips):
    - Total Tickets: 0, Open: 0, InProgress: 0, Resolved: 0, Closed: 0
  - **Data-Table**:
    - Columns: Ticket ID | Customer | Subject | Reason | Status | Priority | Date | Actions
  - **Empty State**: Ticket icon + "Ticket Not Found" text

---

## 4. LAYER NAMING CONVENTION

```
Screen-Name/
├── Sidebar/
│   ├── Logo-Group/
│   │   ├── Logo-Icon
│   │   └── Logo-Text/
│   ├── Nav-Stack/
│   │   ├── Nav-Item [Dashboard] ← active
│   │   ├── Nav-Item [Manage Orders]
│   │   └── ...
├── Main-Content/
│   ├── Page-Header/
│   │   ├── Title-Stack/
│   │   └── Search-Bar/
│   ├── Filter-Row/
│   │   ├── Status-Filter-Chip [Total]
│   │   └── ...
│   ├── Data-Table/
│   │   ├── Table-Header-Row/
│   │   └── Table-Body-Row [1]/
│   └── Stat-Grid/
│       ├── Stat-Card [Products]
│       └── ...
```

## 5. FIGMA FILE STRUCTURE

```
📁 NI DRIP CENTRAL
├── 📄 Cover Page
├── 📁 🎨 Design System
│   ├── Color Palette
│   ├── Typography Scale
│   ├── Spacing & Grid
│   └── Shadow & Effects
├── 📁 🧩 Components
│   ├── Nav-Item (3 variants)
│   ├── Stat-Card (5 variants)
│   ├── Status-Badge (5 variants)
│   ├── Status-Filter-Chip (6 variants)
│   ├── Button (4 variants)
│   ├── Input-Field (3 states)
│   ├── Search-Bar
│   ├── Data-Table
│   ├── Context-Menu
│   ├── Info-Section
│   └── Product-Spec-Section
├── 📁 📱 Screens
│   ├── 01-Login
│   ├── 02-Dashboard
│   ├── 03-Orders-List
│   ├── 04-Orders-Context-Menu
│   ├── 05-Order-Detail
│   ├── 06-Customer-Management
│   ├── 07-Products-List
│   ├── 08-Add-Product
│   ├── 09-Update-Product
│   ├── 10-Inventory
│   ├── 11-Customer-Reviews
│   └── 12-Support-Tickets
└── 📁 🔗 Prototype Flows
    └── Login → Dashboard → Orders → Detail → ...
```
