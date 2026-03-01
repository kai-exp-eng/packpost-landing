# PackPost MVP Spec

## Overview
iPad app for gift shop checkout that enables "Ship to Home" for tourist purchases.

## MVP Scope (4-6 weeks)

### Core Features

**1. Checkout Flow (iPad)**
- [ ] Enter customer address (autocomplete via SmartyStreets/Google)
- [ ] Show real-time shipping rates (via Shippo API)
- [ ] Multiple carrier options (FedEx, UPS, USPS)
- [ ] Collect payment (shipping cost + item price + markup)
- [ ] Generate & print shipping label

**2. Package Details**
- [ ] Select package size (preset options)
- [ ] Enter item value (for insurance)
- [ ] Add item description (for customs if international)
- [ ] Weight input (manual or scale integration later)

**3. Retailer Dashboard (Web)**
- [ ] View pending shipments
- [ ] Print/reprint labels
- [ ] Track package status
- [ ] Daily pickup summary
- [ ] Basic analytics (shipments, revenue)

**4. Customer Experience**
- [ ] Email confirmation with tracking
- [ ] SMS updates (optional)
- [ ] Delivery confirmation

## Tech Stack

**Frontend (iPad App)**
- React Native or PWA (for speed)
- Works offline (queue shipments)

**Backend**
- Node.js / Next.js API routes
- PostgreSQL (Supabase)
- Shippo API (multi-carrier rates & labels)

**Infrastructure**
- Vercel or Netlify (web dashboard)
- Label printing via AirPrint / Dymo

## Integrations

**Shipping (MVP)**
- Shippo API - multi-carrier rates, label generation
- Address validation - SmartyStreets or Google

**Payments (MVP)**
- Stripe - card processing, connected accounts for retailers

**Later**
- POS integrations (Square, Shopify POS, Lightspeed)
- Scale integration (for automatic weight)
- Customs forms automation

## Data Model

```
Retailer
  - id, name, address, stripe_account_id
  - branding (logo, colors)
  - markup_percent

Shipment
  - id, retailer_id
  - customer_name, customer_email, customer_phone
  - destination_address
  - package_size, weight, value
  - carrier, service_level
  - shipping_cost, markup, total_charged
  - label_url, tracking_number
  - status (pending, picked_up, in_transit, delivered)
  - created_at, updated_at
```

## Success Metrics

- **Conversion rate**: % of transactions with ship-to-home
- **Average shipment value**: Should be higher than walk-out purchases
- **Customer satisfaction**: Delivery success rate, time to delivery
- **Retailer adoption**: Active shops per month

## Pilot Requirements

1. iPad with printer
2. Daily FedEx/UPS pickup (most locations have this)
3. Staff training (30 min)
4. Packaging supplies (we provide or they source)

## Timeline

**Week 1-2**: Shippo integration, basic checkout flow
**Week 3-4**: Retailer dashboard, label printing
**Week 5**: Payment processing, customer notifications
**Week 6**: Polish, pilot prep

## Open Questions

1. Do we provide packaging materials or retailer sources?
2. Handling returns/damaged items?
3. International shipping in MVP or later?
4. Insurance included or optional add-on?
