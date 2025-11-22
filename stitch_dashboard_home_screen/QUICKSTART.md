# 🚀 Quick Start Guide - EnergyFlow Website

## How to Run the Website

### Option 1: Direct File Opening
1. Navigate to the `stitch_dashboard_home_screen` folder
2. Double-click `index.html` to open in your default browser
3. Start exploring the website!

### Option 2: Local Server (Recommended)
Using Python:
```bash
cd stitch_dashboard_home_screen
python -m http.server 8000
```
Then open: http://localhost:8000

Using Node.js (with npx):
```bash
cd stitch_dashboard_home_screen
npx serve
```

## 🗺️ Navigation Guide

### Starting Point
**index.html** - Beautiful landing page with cards for each section

### Main Application
**dashboard_(home_screen).html** - Your central hub
- View real-time energy data
- Check battery levels
- Monitor grid status
- Access quick actions

### Explore Features

1. **📊 Analytics** (energy_analytics.html)
   - View generation vs consumption charts
   - Check your energy health score
   - See environmental impact
   - Filter by day/week/month

2. **💳 Billing** (billing_&_payments.html)
   - View current bill
   - Choose payment method
   - Enable auto-pay
   - Download past invoices

3. **🛟 Support** (support_hub.html)
   - Search FAQs
   - View active tickets
   - Quick issue categories
   - Get help fast

4. **💰 Plans** (subscription_plans.html)
   - Compare 3 subscription tiers
   - Toggle monthly/yearly billing
   - See detailed feature comparison
   - Subscribe to a plan

5. **🚀 Onboarding** (onboarding_wizard.html)
   - Set up your property
   - Configure roof area
   - Step-by-step wizard
   - Save progress

## 🎯 Key Features to Try

### On Dashboard
- ✅ Click "Pay Bill" → Goes to Billing page
- ✅ Click "Raise Ticket" → Goes to Support page
- ✅ Use sidebar navigation to switch pages

### On Analytics
- ✅ Toggle between Day/Week/Month views
- ✅ Check your Energy Health Score
- ✅ View environmental impact stats

### On Billing
- ✅ Select different payment methods
- ✅ Toggle auto-pay switch
- ✅ View bill breakdown details

### On Support
- ✅ Click quick issue cards
- ✅ Expand FAQ accordions
- ✅ View ticket statuses

### On Plans
- ✅ Switch between Monthly/Yearly billing
- ✅ Compare features in the table
- ✅ Click Subscribe buttons

## 📱 Test Responsive Design

1. Open browser DevTools (F12)
2. Toggle device toolbar (Ctrl+Shift+M)
3. Try different screen sizes:
   - Mobile: 375px
   - Tablet: 768px
   - Desktop: 1440px

## 🔗 Navigation Patterns

Every page has multiple ways to navigate:

1. **Logo** - Always returns to dashboard
2. **Sidebar** - Quick access to main sections (Dashboard, Analytics)
3. **Breadcrumbs** - Shows current location (Billing)
4. **Action Buttons** - Context-specific navigation
5. **Cards** - Interactive navigation elements

## 🎨 Visual Highlights

- **Live Animations** - Pulsing energy indicator on dashboard
- **Hover Effects** - Cards lift and change on hover
- **Color Coding** - Green for generation, Blue for consumption
- **Icons** - Material Symbols throughout
- **Gradients** - Smooth color transitions

## ✨ Pro Tips

1. Start at `index.html` to see the full site overview
2. The dashboard is your main hub - everything connects there
3. Use sidebar navigation for quick switching between sections
4. All pages are fully functional with working links
5. No backend required - pure frontend HTML/CSS

## 🐛 Troubleshooting

**Issue**: Styles not loading
- **Solution**: Ensure internet connection (uses Tailwind CDN)

**Issue**: Icons not showing
- **Solution**: Check internet connection (uses Google Fonts CDN)

**Issue**: Links not working
- **Solution**: Make sure all HTML files are in the same folder

## 📂 File Structure
```
stitch_dashboard_home_screen/
├── index.html                      ← Start here!
├── dashboard_(home_screen).html    ← Main hub
├── energy_analytics.html
├── billing_&_payments.html
├── support_hub.html
├── subscription_plans.html
├── onboarding_wizard.html
├── README.md                       ← Full documentation
├── SITEMAP.md                      ← Navigation map
└── QUICKSTART.md                   ← This file
```

## 🎉 Enjoy Exploring!

The website is fully functional and all pages are linked together. Have fun exploring the EnergyFlow solar energy management platform!
