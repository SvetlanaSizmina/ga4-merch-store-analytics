# Analytical Case Study & Project Documentation
## E-Commerce Traffic, Device Funnel & SKU Performance Analysis (GA4)

**Data Source:** Google Analytics 4 (GA4) — Google Merchandise Store (Demo Account)
**Analysis Period:** Sep 3, 2026 – Dec 1, 2026 (`03.09.2026 – 01.12.2026`)
**Primary Tools:** GA4 Explore, Google Sheets, Gemini (AI assistant for documentation structuring & text editing)

---

### 1. Executive Summary & Business Context
This report documents a full-cycle e-commerce diagnostic based on Google Analytics 4 (GA4) reporting and custom Explore funnels. The objective was to answer three core business questions:
1. Where does revenue come from versus where is marketing traffic wasted?
2. At which funnel stage do users drop off across device categories?
3. Which products drive revenue, and are there underperforming or problematic items?

**Core Diagnostic Takeaways:**
* **Channel Imbalance:** Direct and Organic bring **74%** of revenue ($834.8K of $1.13M), while **12%** of revenue ($133.3K) sits in Unassigned traffic, and Paid Acquisition accounts for **10%** of sessions but only **3%** of revenue amid `(not set)` shares and low-value item traffic leaks.
* **Mobile Funnel Bottleneck:** Mobile generates **67.5%** of sessions (203,911) but only **9.0%** of purchases (416) at a **0.20%** overall CR — 20x lower than Desktop (**4.00%** CR, **90.8%** of purchases), driven mainly by weak early-funnel progression (**11%** session-to-view and **15%** view-to-cart).
* **SKU Concentration & Leaks:** Top 2 items drive **56%** of analyzed SKU revenue ($91.9K of $165.1K), whereas high-traffic fleece/hoodie items convert poorly (0.5%–1.8% View-to-Purchase CR) and Android Classic Plushie exhibits a 320% view-to-cart anomaly.

---

### 2. Methodology & Data Preparation
To ensure consistent calculations across all analytical blocks, GA4 standard reports and custom exploration tables were exported into Google Sheets, cleaned, and structured into standardized KPI models:

* **Step 1 — Traffic Acquisition & Channel Efficiency:** Exported the GA4 *Traffic acquisition* report (*Session primary channel group / Default Channel Group*) into Google Sheets, grouped granular channels into 6 core buckets (*Direct, Organic, Unassigned, Referral, Email, Paid Acquisition*), and calculated key metrics (CR, AOV, Revenue per Session, Share of Sessions, and Share of Revenue). For the paid acquisition audit, opened *Landing page* reports and created channel-specific views for *Paid Search* and *Cross-network* to calculate *Broken traffic (not set) share* and *Low-value item pages share of sessions*.
* **Step 2 — Device Purchase Funnel (GA4 Explore):** Reviewed the *Purchase journey: Device category* report first, then built a detailed **Closed funnel** in GA4 Explore across five sequential stages (*session_start → view_item → add_to_cart → begin_checkout → purchase*) broken down by device category (*Mobile, Desktop, Tablet, Smart TV*). Exported the data to Google Sheets and calculated *Sessions Share by Device*, *Share of Purchases by Device*, *Step-to-step CR*, overall session-to-purchase CR, and *Drop-off Rate*.
* **Step 3 — Product Category (SKU) Performance:** Exported data from the GA4 *Ecommerce purchases: Item name* report into Google Sheets for the top 10 products by item revenue, and calculated *Share of Revenue*, *Average Item Price*, *View-to-Cart Rate*, *Cart-to-Purchase Rate*, and *View-to-Purchase Rate* to distinguish top revenue drivers from high-traffic conversion leaks and item-level anomalies.
* **Data Integrity Note:** All metrics reflect a fixed GA4 reporting snapshot. Minor variations in repeated exports for the same date range are expected in GA4 due to behavioral modeling, privacy thresholding, and retroactive attribution updates; therefore, all dashboard visuals and tables are locked to one verified baseline snapshot.

---

### 3. Traffic Acquisition & Channel Efficiency
Across **442,120** grouped sessions and **$1,125,529** in total revenue (**6,334** purchases), performance varies sharply between organic/direct demand and paid acquisition channels:

| Channel Group | Sessions | Share of Sess. | Purchases | Total Revenue | Share of Rev. | CR | AOV | Rev / Sess. |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Direct | 244,890 | 55% | 3,009 | $449,300 | 40% | 1.23% | $149 | $1.83 |
| Organic | 112,899 | 26% | 1,758 | $385,460 | 34% | 1.56% | $219 | $3.41 |
| Unassigned | 20,213 | 5% | 810 | $133,280 | 12% | 4.01% | $165 | $6.59 |
| Referral | 14,285 | 3% | 303 | $75,316 | 7% | 2.12% | $249 | $5.27 |
| Email | 6,086 | 1% | 272 | $42,813 | 4% | 4.47% | $157 | $7.03 |
| Paid Acquisition | 43,747 | 10% | 182 | $39,360 | 3% | 0.42% | $216 | $0.90 |
| **Total** | **442,120** | **100%** | **6,334** | **$1,125,529** | **100%** | **1.43%** | **$178** | **$2.55** |

* **Reporting Reconciliation Note:** Channel summary totals (`442,120` sessions, `6,334` purchases, `$1,125,529` revenue) reflect the summed channel table used for cross-channel KPIs, whereas GA4's native *Traffic acquisition* summary row (`437,310` sessions) and filtered *Landing page* views (*Paid Search*: `40,337` sessions; *Cross-network*: `2,847` sessions) show minor differences due to GA4 report aggregation, filtering scope, and snapshot timing.

**Key Findings & Paid Landing Page Leaks:**
* **Core Revenue Reliance:** Direct (40%) and Organic (34%) generate **74%** of total revenue. Email leads on conversion rate (**4.47% CR**, **$7.03** revenue/session), while Referral combines strong conversion (**2.12% CR**) with the highest AOV (**$249**).
* **Attribution Blind Spot (Unassigned):** Unassigned traffic drives **12%** of revenue ($133,280) from only **5%** of sessions with a 4.01% CR, indicating missing UTM parameters or broken cross-domain/redirect tracking.
* **Paid Search & Cross-network Leaks:** Paid Acquisition accounts for **10%** of sessions but only **3%** of revenue (0.42% CR). Landing page analysis highlights two main leaks:
  * Broken tracking landing pages labeled `(not set)` capture **20%** of Paid Search sessions (7,993 of 40,337) and **49%** of Cross-network sessions (1,394 of 2,847) with $0 revenue.
  * Low-value item pages (stickers, patches, pens) represent **30%** of the tracked Paid Search leak share and **8%** for Cross-network with $0 revenue, whereas the Home page (`/`) generates **52%** of Paid Search revenue ($15,230) and **94%** of Cross-network revenue ($7,447).

---

### 4. Purchase Funnel by Device
Closed-funnel analysis across **301,139** active device sessions (excluding 3 Smart TV sessions with 0 purchases) highlights a severe structural gap between mobile traffic volume and desktop purchasing power:

| Device | Session Start | View Item | Add to Cart | Checkout | Purchases | Sess. Share | Purch. Share | Overall CR |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Mobile | 203,911 | 23,063 | 3,352 | 1,503 | 416 | 67.5% | 9.0% | 0.20% |
| Desktop | 94,468 | 39,921 | 13,121 | 7,283 | 4,192 | 31.4% | 90.8% | 4.00% |
| Tablet | 2,760 | 629 | 84 | 34 | 10 | 0.9% | 0.2% | 0.36% |
| **Total** | **301,139** | **63,614** | **16,557** | **8,820** | **4,618** | **100.0%** | **100.0%** | **1.53%** |

* **Note:** `Total` in `View Item` (`63,614`) matches `Total Real` in the sheet (including 1 Smart TV view); rounded device shares sum to `99.8%`.

**Step-to-Step Conversion & Drop-Off Diagnosis:**
* **Top-of-Funnel Mobile Friction:** Mobile users drop off sharply before engaging with products: `Session → View item` is only **11%** (89% drop-off) versus **42%** on Desktop (58% drop-off), and `View → Add to cart` is **15%** (85% drop-off) versus **33%** on Desktop (67% drop-off).
* **Checkout Completion Gap:** Even when Mobile users reach checkout, only **28%** complete a purchase (`Checkout → Purchase`, 72% drop-off) compared to **58%** on Desktop (42% drop-off). Combined, early-stage friction and checkout drop-offs make Desktop **20x more likely** to convert per session.

---

### 5. Product Category (SKU) Performance
Analysis of the top 10 products (**$165,128** total revenue across **2,508** units sold and **59,881** item views) shows heavy dependence on two flagship apparel items alongside distinct conversion anomalies:

| Product Name | Views | Add to Cart | Purchased | Revenue | Rev. Share | Avg. Price | View→Cart | Cart→Purch. | View→Purch. |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Chrome Dino Cozy Cabin Sweater | 10,108 | 4,237 | 745 | $50,736 | 31% | $68 | 42% | 18% | 7.4% |
| Google Marine Layer 1998 Pullover | 12,001 | 3,127 | 405 | $41,200 | 25% | $102 | 26% | 13% | 3.4% |
| Google Black Sesame Jacket | 6,079 | 1,008 | 186 | $18,000 | 11% | $97 | 17% | 18% | 3.1% |
| Google Timbuk2 Tuck Backpack | 4,943 | 900 | 147 | $14,706 | 9% | $100 | 18% | 16% | 3.0% |
| Android Classic Plushie | 4,766 | 15,239 | 453 | $13,327 | 8% | $29 | 320% | 3% | 9.5% |
| Google Wellfleet 1/2 Zip | 4,304 | 425 | 138 | $8,769 | 5% | $64 | 10% | 32% | 3.2% |
| Google Driftwood 1/4 Zip | 3,572 | 425 | 111 | $6,210 | 4% | $56 | 12% | 26% | 3.1% |
| Google Recycled Black Hoodie | 5,339 | 359 | 98 | $6,015 | 4% | $61 | 7% | 27% | 1.8% |
| Super G Gradient Tee | 3,993 | 631 | 203 | $4,968 | 3% | $24 | 16% | 32% | 5.1% |
| Super G Camp Fleece Black Pullover | 4,776 | 180 | 22 | $1,197 | 0.7% | $54 | 3.8% | 12.2% | 0.5% |
| **Total** | **59,881** | **26,531** | **2,508** | **$165,128** | **100%** | **$66** | **—** | **—** | **—** |

**SKU Insights & Anomalies:**
* **56% Revenue Concentration in Top 2 SKUs:** Chrome Dino Cozy Cabin Sweater ($50,736; 745 units; 7.4% View-to-Purchase CR) and Google Marine Layer 1998 Pullover ($41,200; 405 units; $102 avg. price) generate **$91,936** combined — creating revenue and stock/supply concentration risk.
* **High-Traffic Conversion Leaks:** Google Recycled Black Hoodie (5,339 views) converts at **1.8%** View-to-Purchase, and Super G Camp Fleece Black Pullover (4,776 views) converts at **0.5%** (22 units), signaling potential sizing gaps, pricing friction, or weak product page merchandising.
* **Add-to-Cart Anomaly (Android Classic Plushie):** Records 15,239 add-to-cart events on 4,766 views (**320%** View-to-Cart rate) alongside a **3%** Cart-to-Purchase rate (453 units), pointing to quick-add actions from grids, repeated/bulk quantity clicks, or cart/free-shipping threshold testing.
* **High-Intent Growth Candidates:** Google Wellfleet 1/2 Zip and Super G Gradient Tee both achieve a **32%** Cart-to-Purchase rate, indicating strong buyer intent once added to cart despite lower top-of-funnel visibility.

---

### 6. Summary of Problems & Actionable Recommendations

| Analytical Area | Identified Problem | Recommended Business Action | Expected Impact |
| :--- | :--- | :--- | :--- |
| **Traffic & Attribution** | 12% of revenue in Unassigned; 20% (Paid Search) and 49% (Cross-network) sessions hit `(not set)`; 30% of Paid Search goes to $0 accessory pages; 52%–94% of paid revenue relies on Home page (`/`). | Fix UTM/redirect tracking, review paid product/ad strategy, exclude low-value accessory pages, and direct paid traffic to stronger-converting pages. | Cleaner channel attribution and higher Paid ROAS. |
| **Mobile Conversion Funnel** | Mobile drives 67.5% of traffic but only 9.0% of purchases (0.20% CR vs. 4.00% Desktop), losing 89% of users before product view and 85% before add-to-cart. | Test the mobile site for slow loading, clunky menus/filters, and checkout friction, and break down mobile traffic by source to see which ads bring poor clicks. | Lift in mobile `Session → View` and overall checkout CR. |
| **SKU Assortment & Merchandising** | 56% revenue concentration in top 2 SKUs; severe traffic leaks on Camp Fleece (0.5% CR) and Recycled Hoodie (1.8% CR); 320% cart spike with 97% abandonment on Android Plushie. | Keep an eye on stock for Dino Sweater and Marine Pullover; check sizes, photos, and pricing on Camp Fleece and Recycled Hoodie; check if add-to-cart tracking is working properly on Plushie; and give more visibility to Wellfleet 1/2 Zip and Gradient Tee since buyers finish checking out with them more often. | More balanced revenue across SKUs and better product-page conversion. |
