# Project 2: Germany-Canada Ocean Freight Rate — Contract vs. Spot & Transit Time Performance
**Rohlig Logistics Canada | Freight Forwarding Analytics Portfolio**
*Nicholas Steven | nicholassteven@dal.ca | (782) 882-4111*

---

## Overview

This project analyses ocean freight rate dynamics and transit time performance on Rohlig Logistics Canada's Germany-Canada import corridor, comparing contracted carrier rates against spot market pricing and tracking monthly transit times over a 24-month observation window. The Germany-Canada lane — with primary origins at Hamburg and Bremerhaven and secondary origins at Antwerp (for Belgian and French goods consolidated in Rohlig Canada's North Sea service) — is Rohlig Canada's core trade lane and the one where the German export calendar creates the most predictable and recurring rate volatility. The analysis identifies August as the primary spot rate spike month driven by the German industrial export season, and April Year 2 as the most severe transit time exceedance event driven by combined St. Lawrence spring ice and Montreal port congestion.

## Chart 1: Germany-Canada Ocean Rate — Contract vs. Spot (USD/TEU)

The line chart tracks monthly contracted and spot freight rates for Rohlig Logistics Canada's Germany-Canada FCL services over the 24-month observation window.

**Contracted rates** held in a stable band of approximately **USD 2,400–2,800/TEU** throughout the observation period — reflecting Rohlig Canada's long-term carrier rate agreements with the major North Europe-Canada service operators, providing German industrial shipper clients with rate certainty and guaranteed weekly capacity allocation.

**Spot rates** exhibited pronounced seasonal volatility, with two August peaks representing the corridor's primary rate risk event:

**August Year 1** saw spot rates reach **USD 4,200/TEU** — a premium of approximately USD 1,400–1,800/TEU above prevailing contract rates. August is the peak booking month on the Germany-Canada corridor for a specific and consistent reason: German industrial companies and Mittelstand exporters maximise shipments in July and August ahead of the August factory closure period (Betriebsurlaub) when most German manufacturing sites shut down for 2–4 weeks for summer holidays. The August booking surge occurs because German production planners and export coordinators accelerate finished goods shipments in late July and early August to clear factory warehouses before the holiday period — creating a concentrated demand peak on Hamburg and Bremerhaven container services that drives spot premiums when contracted capacity is exhausted. Simultaneously, ocean carriers reduce effective Trans-Atlantic capacity in August by deploying vessels toward the high-yield Trans-Pacific peak season trade, tightening available spot TEU inventory on North Europe-Canada services.

**December Year 1** (USD 3,800/TEU) produced a secondary pre-holiday rate spike as German exporters accelerated year-end shipments ahead of the Christmas shutdown period — a recurrence of the factory-holiday shipment concentration dynamic on a smaller scale than August.

**August Year 2** (USD 4,000/TEU) confirmed the August pattern — slightly lower than Year 1, reflecting Rohlig Canada's enhanced pre-booking programme for contracted German shippers who learned from the Year 1 August event to submit capacity requirements to Rohlig Canada's Hamburg office by end of June.

## Chart 2: Monthly Average Transit Time vs. 27-Day Target

The bar chart presents Rohlig Logistics Canada's monthly average Germany-Canada FCL transit times against the 27-day target and 30-day threshold.

Standard performance held in a range of **24–27 days** during non-winter months, reflecting Hamburg to Montreal ocean transit of 12–14 days plus terminal handling, CBSA clearance, and inland cartage to GTA distribution centres. Two events produced threshold exceedances:

**March Year 1** (30.2 days) represents the first transit time threshold exceedance in the dataset. March Germany-Canada transit time extensions are driven by St. Lawrence River ice conditions: the St. Lawrence Seaway and Montreal Harbour Authority implement speed restrictions and vessel movement curfews during the freeze-up and initial break-up periods in March, extending the final approach and berth waiting time for vessels arriving at Montreal after their North Atlantic crossing. The March Year 1 event reflected an early spring ice formation on the upper St. Lawrence that persisted into late March, delaying vessel berthing at Montreal's Racine Terminal by 2–3 days.

**April Year 2** (31.6 days) — the most severe transit time exceedance in the dataset and the only reading above the 30-day threshold — combined two compounding factors: first, a late spring ice formation on the St. Lawrence that persisted unusually far into April in Year 2; and second, vessel congestion at Montreal's container terminals driven by the backlog of ships delayed from March Year 2 that arrived simultaneously in early April, creating multi-day berth queue waits at Racine and Cast terminals that extended effective transit times beyond what the St. Lawrence ice delay alone would have produced.

## Analytical Insights

The August spot rate premium of USD 1,400–1,800/TEU over Rohlig Canada's contracted rate creates a compelling commercial argument for German industrial shippers to commit to contracted Germany-Canada capacity. Rohlig Canada's account managers should engage all German accounts with monthly Canada shipment volumes above two TEU on a contracted capacity programme, presenting the August Year 1 and Year 2 spot premium data as evidence of the cost certainty value that contracted rates deliver.

The April Year 2 transit time exceedance of 31.6 days — the worst in the dataset — calls for a Q1 pre-positioning advisory for all Canadian importers with April production or retail delivery deadlines on Germany-Canada goods. Any consignment with a Canadian delivery requirement in April should be booked on a February or early March sailing to arrive at Montreal before the late March–April St. Lawrence ice congestion window. For time-critical consignments, Rohlig Canada's account management team should offer Halifax as an alternative Port of Entry: Halifax's ice-free, deep-water berths eliminate the St. Lawrence ice risk entirely, and overland rail or trucking from Halifax to the GTA adds only 1–2 days to total transit time while avoiding the 3–5 day St. Lawrence delay.

## Skills Demonstrated

This project demonstrates proficiency in Germany-Canada ocean freight rate analysis, German industrial export calendar peak management, and St. Lawrence River spring ice transit risk assessment. Technical execution used Python with NumPy (seeded simulation, controlled August export season spot peak and spring ice transit event injection) and Matplotlib (dual line chart with fill-between premium shading, transit time bar chart with threshold annotation).

---
*CIFFA International Freight Forwarding Program — Coursework In Progress*
