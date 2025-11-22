# EnergyFlow Website Sitemap

## Page Links Overview

### 🏠 index.html (Landing Page)
**Links to:**
- dashboard_(home_screen).html
- energy_analytics.html
- billing_&_payments.html
- support_hub.html
- subscription_plans.html
- onboarding_wizard.html

---

### 📊 dashboard_(home_screen).html (Main Dashboard)
**Navigation Menu:**
- Home → dashboard_(home_screen).html (active)
- Billing → billing_&_payments.html
- Analytics → energy_analytics.html
- Support → support_hub.html
- Plans → subscription_plans.html

**Quick Actions:**
- Pay Bill → billing_&_payments.html
- Raise Ticket → support_hub.html
- Optimize Usage → energy_analytics.html

---

### 📈 energy_analytics.html (Analytics)
**Sidebar Navigation:**
- Dashboard → dashboard_(home_screen).html
- Analytics → energy_analytics.html (active)
- Billing → billing_&_payments.html
- Support → support_hub.html
- Plans → subscription_plans.html

**Logo:** Links to dashboard_(home_screen).html

---

### 💳 billing_&_payments.html (Billing)
**Breadcrumb:**
- Dashboard → dashboard_(home_screen).html
- Billing (current)

**Logo:** Links to dashboard_(home_screen).html

**Actions:**
- Pay Now → Processes payment (stays on page)

---

### 🛟 support_hub.html (Support)
**Logo:** Links to dashboard_(home_screen).html

**Quick Issue Cards:**
- Grid & Power Issues → dashboard_(home_screen).html
- Billing & Payments → billing_&_payments.html
- Schedule Maintenance → dashboard_(home_screen).html
- System Questions → energy_analytics.html

---

### 💰 subscription_plans.html (Plans)
**Logo:** Links to dashboard_(home_screen).html

**Subscribe Buttons (all 3 plans):**
- Subscribe → dashboard_(home_screen).html

---

### 🚀 onboarding_wizard.html (Setup)
**Actions:**
- Exit & Resume Later → dashboard_(home_screen).html
- Next Step → subscription_plans.html

---

## Navigation Flow Diagram

```
                    index.html
                        |
        +---------------+---------------+
        |               |               |
    Dashboard      Analytics        Billing
        |               |               |
        +-------+-------+-------+-------+
                |               |
            Support         Plans
                |               |
                +-------+-------+
                        |
                  Onboarding
```

## Cross-Page Navigation Summary

| From Page | To Pages |
|-----------|----------|
| index.html | All 6 pages |
| dashboard_(home_screen).html | billing, analytics, support, plans |
| energy_analytics.html | dashboard, billing, support, plans |
| billing_&_payments.html | dashboard |
| support_hub.html | dashboard, billing, analytics |
| subscription_plans.html | dashboard |
| onboarding_wizard.html | dashboard, plans |

## Navigation Types

1. **Sidebar Navigation** - Full menu (Dashboard, Analytics)
2. **Header Logo** - Returns to dashboard (All pages)
3. **Breadcrumbs** - Path navigation (Billing)
4. **Quick Action Cards** - Direct links (Landing, Support)
5. **Call-to-Action Buttons** - Feature-specific links (Plans, Onboarding)

All pages are interconnected and users can navigate between any sections easily!
