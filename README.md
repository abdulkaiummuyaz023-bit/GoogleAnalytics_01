# 📊 Google Analytics & Meta Pixel Tracking Setup

> A professional implementation of GA4 event tracking, Google Tag Manager (GTM) configuration, and Meta Pixel integration across multiple client websites.

---

## 🧩 Overview

This project documents the full tracking infrastructure setup for multiple client websites, including:

- **Google Analytics 4 (GA4)** property configuration and event tracking
- **Google Tag Manager (GTM)** container setup with custom tags, triggers, and variables
- **Meta Pixel** integration with custom conversion events
- **DebugView** testing and validation workflows
- **Facebook Events Manager** verification via Test Events

---

## 🗂️ Project Structure

```
├── GA4 Setup
│   ├── Property & Data Stream Configuration
│   ├── Custom Event Tracking (form_start, form_submission, generate_lead, etc.)
│   ├── DebugView Validation
│   └── Admin Panel Configuration
│
├── Google Tag Manager (GTM)
│   ├── Container Setup & Versioning
│   ├── Tags (GA4 Config, GA4 Events, Facebook Pixel, Google Ads Conversion)
│   ├── Triggers (All Pages, Form Submission, Click Events, Visibility)
│   └── Variables & Data Layer
│
└── Meta Pixel (Facebook Pixel)
    ├── Pixel Base Code via GTM
    ├── Custom Events (PageView, Lead, ViewContent, AddToCart, InitiateCheckout)
    ├── Test Events Validation
    └── Events Manager Configuration
```

---

## ✅ Tracked Events

### GA4 Custom Events

| Event Name | Description |
|---|---|
| `page_view` | Fires on every page load |
| `session_start` | New session initiated |
| `scroll` | User scroll depth tracking |
| `form_start` | User begins filling a form |
| `form_submission` | Form successfully submitted |
| `generate_lead` | Lead generation conversion |
| `get_started_click` | CTA button click |
| `user_engagement` | User engagement signal |
| `add_to_cart` | Product added to cart |
| `view_item` | Product page viewed |
| `begin_checkout` | Checkout process initiated |

### Meta Pixel Events

| Event Name | Type |
|---|---|
| `PageView` | Standard |
| `ViewContent` | Standard |
| `AddToCart` | Standard |
| `InitiateCheckout` | Standard |
| `Lead` | Standard |
| `SubscribedButtonClick` | Auto-logged |

---

## 🛠️ Tech Stack

- **Google Analytics 4 (GA4)**
- **Google Tag Manager (GTM)**
- **Meta Business Suite — Events Manager**
- **Facebook / Meta Pixel**
- **Tag Assistant** (for GTM preview & debugging)
- **GA4 DebugView** (for real-time event validation)

---

## 🚀 Client Implementations

| Client | Platform | Tracking Stack |
|---|---|---|
| **NearFeast** | Website | GA4 + GTM + Meta Pixel |
| **Blue Transportations** | Website | GA4 + GTM + Google Ads |
| **LEI Landingpage** | Landing Page | GA4 + GTM + Meta Pixel |
| **Mygustosa** | E-commerce | GA4 + Meta Pixel |
| **Masculine Clothes** | Shopify | GTM + Meta Pixel |
| **Czgeruisi** | Website | GTM + FB Pixel |
| **Elevate Site Shop** | Website | GA4 Admin Setup |
| **EMM Elevate** | Website | Meta Pixel |

---

## 🔧 Setup Process

### 1. GA4 Property Configuration
- Create GA4 property and data stream
- Install tracking via GTM (Google Tag — GA4 Config)
- Configure data retention and consent settings

### 2. GTM Container Setup
- Create GTM account and container
- Add GTM snippet to website `<head>` and `<body>`
- Build tags for GA4, Google Ads, and Meta Pixel
- Set triggers for page views, form events, and click events
- Preview and test via Tag Assistant before publishing

### 3. Meta Pixel Integration
- Create Pixel in Meta Business Suite → Events Manager
- Deploy Pixel base code via GTM as a custom HTML or Facebook Pixel tag
- Map custom conversion events to GTM triggers
- Validate using **Test Events** tab in Events Manager

### 4. Validation & QA
- Use **GA4 DebugView** to verify real-time event firing
- Use **GTM Preview Mode** to inspect tag firing sequence
- Use **Facebook Test Events** to confirm pixel data reception
- Check `first_party_collection: true` and fbp parameters in event payloads

---

## 📸 Screenshots

Screenshots documenting each implementation are included in the `/screenshots` directory, covering:

- GA4 DebugView event timelines
- GTM container tag summaries
- Meta Pixel Test Events confirmations
- GA4 Analytics dashboard overviews
- Facebook Events Manager dataset views

---

## 📋 Notes

- All events use **Partner Integration** (GTM) as the setup method
- Advanced matching parameters include **IP address** and **User agent**
- `first_party_collection` is enabled for improved signal quality
- Calendly integration events (`calendly_event_scheduled`, `calendly_date_and_time_selected`, `calendly_event_type_viewed`) are tracked for booking-focused clients

---

## 👤 Author

**[Your Name]**
Digital Marketing & Analytics Specialist
Tracking & Tag Management | GA4 | GTM | Meta Pixel

---

## 📄 License

This project is for portfolio and documentation purposes.
