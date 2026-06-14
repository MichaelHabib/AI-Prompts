# **My AFK AI – Idle Progressive Game Framework**

---

## **1\. Progress Tracker**

* Directory Structure  
* Configuration (JSON files)  
* Core Systems (EventBus, ConfigManager, SaveManager)  
* Game Logic (GameState, GameLoop)  
* UI System (Vue components & panels)  
* Assets & Styling  
* Integration (index.html)  
* Testing & Validation

---

## **2\. Core Design Principles**

* System Separation  
  * Technical Requirements  
  * UI/UX  
  * Game Logic & Behavior  
  * Story & Content  
* Object Standardization  
  * codeName (internal)  
  * displayName (UI)  
* Scalability  
  * Infinite scaling supported  
  * All values configurable  
* Progression Phases  
  * Early Game (fast unlocks)  
  * Mid Game (systems & synergy)  
  * Late Game (optimization & prestige)  
  * End Game (long-term scaling)

---

## **3\. Game Theme & Content**

* Setting  
  * Time & Space universe  
  * Planets & Asteroids  
* Resources  
  * Primary: Time Shards  
  * 12 total resources  
* Materials  
  * Copper, Iron, Gold, Diamond  
  * Platinum, Vibranium, Unobtainium

---

## **4\. Technical Requirements**

* Architecture  
  * Client-side SPA  
  * No server dependencies  
* Framework  
  * Vue 3 (CDN)  
  * shadcn-vue  
  * animate.css  
* Structure  
  * Config / Logic / UI separation  
  * No inline CSS or JS  
* State  
  * Central GameState  
  * localStorage persistence

---

## **5\. UI / UX Design**

* Layout  
  * Left vertical tabs (icons only)  
  * Responsive, mobile-first (max width 640px)  
  * Top resource bar (primary \+ secondary highlighted)  
  * Tooltips Modal with info on click/tap hold for 3 seconds  
  * Locked tabs are visible but disabled (greyed \+ lock icon)  
  *   
* Interaction  
  * Purchase multipliers: 2 dropdowns to select the base \+ multi: eg. 1 \* 1 , 10 \* 1M (for 1 million) , 100 \* 1B (1B for 1 Billion) allowing an ever expanding amount of purchase multipliers.  
  * Selected multiplier is highlighted  
  * Disabled if insufficient resources  
  * “Max” shows estimated purchases preview  
* Dashboards  
  * Stats overview  
  * PPS breakdown  
* Unlock & Discovery  
  * Progressive tab unlocks  
  * Hidden content reveal  
  * Next unlock indicators  
* Advanced Stats  
  * PPS breakdown  
  * Multipliers list  
  * Lifetime stats  
* UX Safeguards  
  * Clear PPS breakdown ("why is value increasing")  
  * Highlight best upgrades  
  * Dead-end detection warnings

---

## **6\. Core Gameplay Loop**

* Active Play  
  * Click generates resource  
  * Click \= 1% PPS  
* Passive Play  
  * Generators produce per second  
* Core Formula  
  * PPS \= Σ(upgrades × qty × bonuses)  
* Feedback Systems  
  * Floating numbers  
  * Visual pulses  
  * Milestone effects  
* Synergy Systems  
  * Generator interactions  
  * Cross-resource multipliers  
  * Character \+ item synergy  
* Anti-Stall Systems  
  * Minimum progress guarantees  
  * Catch-up mechanics  
  * Slowdown boosts  
* Early Game Acceleration  
  * First generator \< 30s  
  * First upgrade \< 2 min

---

## **7\. Economy Model (Critical System)**

* Growth Curves  
  * Early: Linear  
  * Mid: Exponential  
  * Late: Logarithmic / soft caps  
* Balancing Targets  
  * Time-to-upgrade benchmarks  
  * Prestige cycle duration targets  
* Inflation Control  
  * Hard caps  
  * Soft caps  
  * Diminishing returns

---

## **8\. Tick System & Game Loop**

* Tick Definition  
  * Visual: 60 FPS  
  * Logic: 1 tick/sec (configurable)  
* Delta Time Handling  
* Offline Simulation Rules  
* Event Queue Processing Order

---

## **9\. Resources System**

* Structure  
  * 12 resources  
* Properties  
  * codeName  
  * displayName  
  * quantity  
  * PPS  
* Scaling  
  * Value \= Base × (Increment × Index)

---

## **10\. Generators System**

* Structure  
  * Primary generator  
  * Multi-resource output  
* Properties  
  * quantityPurchased  
  * PPS  
  * totalSpend  
* Mechanics  
  * Cost scaling  
  * Multi-output  
* UI  
  * Cards \+ modal  
* Cost Scaling Model  
  * Exponential scaling  
  * Each generator should be purchasable after achieving a target number of purchased on all previous generators & currency they generate .  
  *   
  * 

---

## **11\. Items & Inventory**

* Inventory  
  * Item storage  
* Types  
  * Equipable  
  * Consumable  
  * Ingredient  
* Equipment  
  * Slot-based  
  * Character-bound

---

## **12\. Character System**

* Properties  
  * Bonuses  
  * Equipment slots  
* Mechanics  
  * Active limit  
  * Unlock slots

---

## **13\. Modifier System (Core Engine)**

* Types  
  * Additive  
  * Multiplicative  
* Rules  
  * Priority order  
  * Source tagging (upgrade, item, event)  
* Constraints  
  * Caps  
  * Diminishing returns

---

## **14\. Dependency Graph**

* Generators → Resources  
* Resources → Upgrades  
* Upgrades → Multipliers  
* Characters → Modifiers  
* Rules  
  * No circular dependencies  
  * Deterministic execution order

---

## **15\. Drop & Loot System**

* Drops  
  * JSON-defined  
* Formula  
  * dropRate \= log(GeneratorTotalPurchases) / 10  
* Modifiers  
  * Character boosts

---

## **16\. Prestige System**

* Formula  
  * Prestige \= log(total resource)  
* Tiers  
  * Tier 1 (reset resources)  
  * Tier 2 (reset items)  
  * Tier 3 (reset artifacts)  
* Structure  
  * Expandable  
  * Configurable

---

## **17\. Achievement System**

* Structure  
  * 10 achievements  
* Rewards  
  * Items  
  * Resources

---

## **18\. Upgrade System**

* Structure  
  * Categories (Generators, Global, Characters)  
* Types  
  * Flat bonuses  
  * Multipliers  
  * Unlocks  
  * Conditional  
* Scaling  
  * One-time  
  * Repeatable  
* Visibility  
  * Hidden until unlocked

---

## **19\. Events System**

* Random Events  
  * Timed spawns  
* Types  
  * Instant rewards  
  * Temporary boosts  
* Scaling  
  * Progress-based  
  * Rarity tiers

---

## **20\. Artifact System**

* Acquisition  
  * Generator drops  
  * Event rewards  
* Effects  
  * Permanent bonuses  
  * Unique modifiers  
* Rarity  
  * Tiered system

---

## **21\. Save System**

* Storage  
  * localStorage  
* Auto Save  
  * 10s interval  
  * 5 min rolling saves  
* Features  
  * Import/export  
  * Save history  
* Offline Progression  
  * Time-based calculation  
  * Cap limits  
  * Return summary

---

## **22\. Save Versioning (Critical)**

* version field  
* Migration functions  
* Backward compatibility rules

---

## **23\. Data Schema Definitions**

/config schemas

* resources.json  
* generators.json  
* upgrades.json  
* items.json  
* events.json

Each includes:

* Required fields  
* Validation rules  
* Default values

---

## **24\. Dev Tools (Required)**

* Debug panel  
* Resource injection  
* Speed multiplier  
* Manual event triggers

---

## **25\. Content Pipeline**

* Add new generator workflow  
* Add new resource workflow  
* Balancing checklist  
* Testing checklist

---

## **26\. Performance Constraints**

* Max calculations per tick  
* Batch processing  
* Lazy UI rendering

---

## **27\. Architecture & File Structure**

* index.html  
* /css  
* /js (core, game, ui)  
* /config (JSON files)  
* /assets

---

## **28\. Validation & Success Criteria**

* Gameplay functions correctly  
* Systems scale predictably  
* Save/load stable  
* UI responsive  
* Config-driven behavior works  
* No build tools required

---

   
