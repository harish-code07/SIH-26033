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

1. Benefits for each audience

###Farmers (primary users)

Higher income. Fewer hands between farm and buyer means less margin taken along the way. In RBI's survey, traders and retailers together took more than 50% of the consumer price for most perishable crops. Pasumai Pool replaces part of that chain with a fixed, visible hub and pickup fee. 
drishtiias
Price certainty. The fair-price band is shown before harvest, so the farmer knows the minimum they will get.
Less guesswork and less dumping. Farmers harvest against confirmed orders instead of hoping to find a buyer.
Faster, direct payment. UPI payment goes to the farmer's bank account, with no commission agent holding money.
Better bargaining position. The ledger shows every rupee, so no one can hide a margin.
Easier planning. Seeing aggregated demand over weeks helps farmers decide what to grow.

###Consumers

Fresher produce. Harvest-to-plate time is shorter, because produce moves in one planned trip.
Lower or fairer prices. Fewer margins and pooled delivery should lower the price. The pilot has to confirm the saving.
Transparency. Consumers see where their money goes and who grew the food, through the QR code.
Convenience at low cost. Pickup at a nearby shop avoids doorstep delivery charges.
Predictable weekly supply. Pre-orders make repeat purchasing simple.

Pickup-point shopkeepers (kirana stores, ration shops)

Extra footfall and a fixed commission with no stock risk, since produce is pre-ordered. They become partners instead of competitors.

Transporters (return-trip truck and tempo owners)

Income from legs that would otherwise run empty, with more steady loads.

Hub workers and local youth

Local jobs in grading, weighing, packing and QR tagging.

###Government agencies and FPOs

Data. Pooled demand and price data show real demand and supply gaps.
A delivery channel. Farmer Producer Organisations can use the platform as a ready sales channel.
A complement to existing schemes. It adds to Uzhavar Sandhai and e-NAM rather than replacing them.
2. Benefits for society
Rural livelihoods and distress. More stable income reduces the pressure to take distress sales and makes small farming more viable.
Food affordability and access. Lower consumer prices and a steady supply help low and middle-income households, especially in the neighbourhoods where pickup points are located.
Nutrition. Fresher, more affordable fruit and vegetables make a healthier diet more reachable.
Fairness and trust. Open price breakdowns reduce suspicion between farmers, traders and consumers.
Local employment. Jobs at hubs, shops and transport reduce migration out of villages.
Inclusion. A voice-based Tamil UI and local agri-volunteers let farmers with low digital literacy take part.
Women's participation. Women farmers and self-help groups can run micro-hubs and grading, and earn income from that role.
A scalable model. The same design applies to other crops, districts and states.
3. Benefits for the environment
Less food waste. Estimated harvest and post-harvest losses are 6.02% to 15.88% for fruits and 4.87% to 12.44% for vegetables. Demand-first harvesting targets the part of that loss caused by selling without a confirmed buyer. 
eparlib
Lower emissions per kilogram. Pooled, ward-level deliveries and use of existing return trips mean fewer new vehicle kilometres than separate trips by each farmer or buyer. No new delivery fleet is created.
Fewer resources wasted. Wasted food also wastes the water, fertiliser, land and energy used to grow it.
Less methane from rotting produce. Less waste dumped in landfills or open areas means less methane.
Shorter supply chains. Moving produce from nearby clusters to nearby wards reduces transport distance.
Less packaging. Bulk movement to pickup points can use reusable crates, which cuts single-use packaging.
Better crop planning. Demand data can encourage seasonal and locally suited crops, reducing overproduction of a single crop.

For the emission claim, calculate it for your pilot. For example, compare kilometres per kilogram for the shared-trip model against the traditional chain, and say that it depends on your route data.

4. Economic benefits
More of the consumer rupee stays in rural areas.
Lower cost per kilogram for logistics as volume grows.
A lower-capital model (no fleet or warehouse), which makes it easier to start and scale.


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
