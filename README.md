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

For your slide 2, I suggest replacing “four intermediaries” with “up to 6 to 8”, citing the Lok Sabha answer. Use the RBI range for the farmer share.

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

Uzhavar Sandhai and e-NAM are both supply-side or trader-side markets. Pasumai Pool pools consumer demand first and adds shared-trip logistics and the price-split ledger. Say this explicitly in your “unique” slide.

4. Technical approach
Mandi price data for the fair-price band. Agmarknet provides daily price and arrival data for more than 300 commodities from wholesale markets across India. Open data listing. The dataset is also on data.gov.in, and its portal is agmarknet.gov.in. 
indiadataportal
Forecasting with Prophet. Taylor and Letham, “Forecasting at Scale”, PeerJ Preprints (2017). It describes a practical forecasting approach that combines configurable models with analyst-in-the-loop review. 
peerj
