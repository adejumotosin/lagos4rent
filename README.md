# Lagos4Rent

Rental website and admin workflow for a Lagos rental service and developing marketplace.

## Project scope and role

I am building Lagos4Rent around clearer total move-in costs, reliable property information and more accountable agent interactions. My work includes defining the renter and agent journeys, testing registration and listing submission, reviewing the admin workflow and prioritising fixes from what I find. The site is an evolving product, with its public listings and admin tools already available.

## Live deployment

- Public website: https://lagosforrent.com
- Admin: https://lagosforrent.com/admin

## Features

- Premium public real estate website
- Searchable rental and sale listings
- Individual property pages with photo/video galleries
- WhatsApp-first property enquiries
- Secure Supabase-backed admin area
- Listing creation and editing
- Multiple image/video uploads, cover media and ordering
- Featured, draft, published and availability states
- Enquiry inbox
- Responsive UI
- Nigerian naira formatting
- SEO metadata, sitemap and robots rules

## Product status and roadmap

The current release supports property discovery, enquiries and listing administration. Roommate matching, renter and agent trust profiles, and partner-led rent financing are proposed future features; they are not available in the current site. This distinction is part of the product scope and should be clear to renters and partners.

## Backend

The application uses the dedicated `lagos4rent` Supabase project. Client access uses a publishable key. Database and Storage access are protected through Row Level Security.

## Admin

Open `/admin` on the deployed site. When no administrator exists, the first authenticated user can claim the initial administrator role. After that, the first-admin claim is permanently disabled for other users.

## Deployment

The source is maintained in this repository and the production site is deployed on Vercel.
