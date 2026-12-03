# Smart India Hackathon Workshop
# Date:29.10.2026
## Reference Number:26007865
## Name: Harish Bakavadh j

## Problem Title
SIH 26033: Multiple intermediaries reduce farmers earnings and increase consumer prices.

## Problem Creater's Organization
Ministry of Consumer Affairs, Food & Public Distribution

## Theme
Agriculture, FoodTech & Rural Development

## Problem Description
Expected Solution: Create a digital marketplace that:

• Connects farmers/FPOs directly with consumers and bulk buyers.
• Provides logistics support.
• Uses AI for demand forecasting and route optimization.

Benefits:

• Better prices for farmers.
• Lower prices for consumers.
• Reduced supply chain inefficiencies.

## Proposed Solution
Our solution: Pool the demand First. 
1. Pre-order: Wards pool 7 to 10 days of demand per crop.
2. Commit: A farmer cluster fills it at a fair price band.
3. Collect : Village micro-hub grades; weighs and QR-tags lots.
4. Move: Return leg trucks carry pooled loads to the city.
5. Pick-Up: Collect at a ward kirana or society gate.

## Technical Approach
```
1. Platforms
Mobile app (Android first): Farmers, consumers and pickup-point shopkeepers all use it, with a different screen set for each role.
Web admin dashboard (simple): Hub staff and coordinators use it to see orders, lots and the ledger.
Backend server and database: These hold the matching, pricing and ledger logic.
2. Programming languages
Language	Used for
Dart (Flutter)	The mobile app, from one codebase
Python	Backend APIs, price forecasting, route pooling, ledger logic
SQL	Database queries (PostgreSQL)
JavaScript / HTML / CSS (optional)	The admin dashboard, if you build it as a web page. Flutter Web can replace it.

Python is the main language. If your team doesn't know Dart, use React Native (JavaScript) instead of Flutter.

3. Tech stack by layer
Layer	Technology	Why
Mobile UI	Flutter	One codebase, good Tamil text support
Backend API	FastAPI (Python)	Fast to build, auto-generates API docs
Database	PostgreSQL, with the PostGIS extension	Orders and ledger, plus location queries for the nearest hub or pickup point
Authentication	Phone OTP login (Firebase Auth or similar) and JWT tokens	Farmers and consumers log in with a phone number
Forecasting	pandas, scikit-learn, Prophet	Fair-price band from Agmarknet history
Route pooling	Google OR-Tools (vehicle routing)	Groups hub lots onto return-trip vehicles
Ledger	SHA-256 hashing (Python hashlib) in a PostgreSQL table	Each entry stores the hash of the previous one, so edits are detectable
QR codes	Flutter QR generate and scan packages	Lot tagging and pickup verification
Notifications	Firebase Cloud Messaging, plus SMS for farmers	Order and harvest reminders
Maps	OpenStreetMap or Google Maps API	Pickup points and routes
Payments	A UPI-capable payment gateway (for example Razorpay or Cashfree)	Individual developers normally integrate UPI through a gateway. Use sandbox mode for the demo.
Hosting	A cloud free tier (AWS, Azure, GCP, Render) with Docker	Easy to deploy and demo
Version control	Git and GitHub	Team collaboration
4. External data and APIs
Agmarknet / data.gov.in: Historical mandi prices for the forecast. You need a free data.gov.in API key. The portal is sometimes slow or down, so download and cache a dataset.
Weather API (optional): Harvest and delivery planning.
Map and geocoding API: Distances and pickup-point lookup.
5. Main database tables

users (with role), farmers, crops, harvest_offers, consumer_orders, ward_demand_pools, hubs, lots (with QR id), vehicles_trips, pickup_points, price_bands, and ledger_entries (order id, farmer share, transport, hub, shop commission, platform fee, previous hash, hash).

6. Functional requirements
Role-based sign-up and login for farmer, consumer, shopkeeper and admin.
Farmers post crop, quantity and harvest date.
Consumers pre-order for the next cycle and pick a pickup point.
Orders are pooled per ward and crop, then matched to farmers.
The system computes a fair-price band for each crop.
Hub staff grade lots and attach QR tags.
Trips are pooled and tracked.
The consumer scans a QR code to collect the order.
Every order shows its price breakdown from the ledger.
7. Non-functional requirements
Language: Tamil and English UI, with voice input for farmers (device speech-to-text support varies, so test it).
Low connectivity: Farmer screens cache data locally and sync when the network returns.
Security: HTTPS, hashed credentials, role-based access, and no payment card data stored on your servers.
Performance: Responses within a couple of seconds on a normal mobile network.
Scalability: Stateless API servers behind a load balancer when you grow beyond the pilot.
8. Development environment
Computer: A laptop with 8 GB RAM or more (16 GB is more comfortable for the Android emulator).
Tools: VS Code and Android Studio, Flutter SDK, Python 3 with a virtual environment, PostgreSQL, Postman for testing APIs, Git, and Figma for UI mockups.
Test device: One real Android phone, which is better than relying on the emulator.
9. User device requirements

An ordinary Android smartphone with mobile data. The app should work on low-end phones, so keep images small and avoid heavy animations.

10. Suggested build order for the hackathon prototype
Login, plus the farmer and consumer screens.
Ward demand pooling, with dummy data.
Fair-price band from a downloaded Agmarknet dataset.
The price-split ledger with hash chaining.
QR lot tagging and pickup.
Route pooling, even if it is a simplified demo.
```
<img width="1481" height="833" alt="image" src="https://github.com/user-attachments/assets/761ef03b-3d1b-4047-8f74-9ba849f2db85" />


## Feasibility and Viability

1. Pilot first: One cluster of 20 to 30 farmers; a few wards in one city, 3 to 5 crops.
2. Low capital: No fleet or warehouse to buy: shared trips and existing shops do the work.
3. Risks handled: Small advance for cancellations, QR traceability for disputes,voice UI for           farmers.

## Impact and Benefits

1. On Farmers: A larger share of the price, earlier and more certain payment, less dumping.
2. On Consumers and Society: Fresher produce at lower prices, with full price transparency. Less       food waste, local jobs at hubs and shops, and a model other states can copy.

## Research and References
1. Problem: intermediaries and farmer share of price
RBI Bulletin, pan-India survey of farmers, traders and retailers. It found that the average farmer share of the consumer’s rupee ranges from 28% to 78% across 16 major food items. rbi.org.in 
rbi
RBI rabi-crop survey (summary, March 2025). Farmers’ share in fruits and vegetables ranged from 40% to 63%, and traders and retailers together took more than 50% for most perishables except tomatoes. Drishti IAS summary 
drishtiias
RBI paper on tomato, onion and potato (via The Tribune). Farmers’ shares were 33% for tomato, 36% for onion and 37% for potato. tribuneindia.com 
tribuneindia
Lok Sabha answer, Ministry of Agriculture (2011). It reports 6 to 8 intermediaries for agricultural produce, and a 32% to 68% producer share for fruits, vegetables and flowers. eparlib.nic.in 
eparlib

2. Waste and dumping
Lok Sabha answer on spoilage (2023 and later). Estimated harvest and post-harvest losses are 6.02% to 15.88% for fruits and 4.87% to 12.44% for vegetables, depending on whether the ICAR-CIPHET or NABCONS study is used. eparlib.nic.in 
eparlib
ICRIER Policy Brief 20, “Reducing Post-Harvest Losses in Indian Agriculture”. icrier.org
3. Existing models (your differentiation)
Uzhavar Sandhai (Tamil Nadu farmers’ markets). A government study found that farmers get 15% to 40% more than wholesale prices and consumers pay 15% to 30% less than retail prices under direct-selling schemes like Uzhavar Sandhai. RBI Bulletin 
rbi
TN Agricultural Marketing Department. Uzhavar Sandhais were introduced in 1999-2000 for direct selling of fruits and vegetables. agritech.tnau.ac.in The department’s own site is agrimark.tn.gov.in. 
tnau
A limitation of Uzhavar Sandhai. In Tiruvallur, farmers preferred street-hawking to selling inside the Sandhai because they believed it gave more visibility and earnings. DT Next 
dtnext
e-NAM (national electronic mandi platform). By February 2024 it had integrated 1,389 mandis in 23 states and 4 UTs, with more than 1.77 crore farmers registered. PIB factsheet 
pib

4. Technical approach
Mandi price data for the fair-price band. Agmarknet provides daily price and arrival data for more than 300 commodities from wholesale markets across India. Open data listing. The dataset is also on data.gov.in, and its portal is agmarknet.gov.in. 
indiadataportal
Forecasting with Prophet. Taylor and Letham, “Forecasting at Scale”, PeerJ Preprints (2017). It describes a practical forecasting approach that combines configurable models with analyst-in-the-loop review. 
peerj
