# The Surge Pricing Trap: Uber vs. Ola
**By Sana P** | *Quantitative Risk, Conditional Probability & Tech Policy Analysis*

---

## 1. Research Question
When ride-hailing apps raise fares to **2x surge pricing** during peak demand or heavy rain, does it actually change rider behavior—or are surge pricing and cancellations independent events?

Using **Conditional Probability**, **Game Theory**, and **Indian Regulatory Policy**, this project models the strategic risk of aggressive surge pricing.

---

## 2. Primary Survey & Chart (`n = 10`)
A pilot survey was conducted asking respondents:
> *"If a ₹150 Uber ride suddenly jumped to ₹300 (2x surge), would you still book it, cancel outright, or switch to a rival app (Ola/Rapido)?"*

* **Switch to Rival App:** 7 / 10 (**70%**)
* **Cancel Ride Outright:** 3 / 10 (**30%**)
* **Still Book at 2x Surge:** 0 / 10 (**0%**)

![Rider Response to 2x Surge Pricing](surge_survey_chart.png)

### Conditional Probability Finding
* **100% of respondents refused to pay at 2x surge**, and **70% actively defected to a rival platform**.
* $P(\text{Switch} \mid \text{2x Surge}) = 0.70$, proving mathematically that price spikes and customer churn are **not independent events**.

---

## 3. Macro Market & Policy Context (India)
* **LocalCircles / Times of India Survey (April 2022, 65,000+ users across 324 districts):**
  * **71%** reported ongoing driver ride cancellations.
  * **45%** reported being charged **over 1.5x surge pricing** despite existing 2020 rules capping surge at 1.5x.
* **Central Guidelines — MoRTH MVAG 2025 (issued July 1, 2025):**
  * Replaced the 2020 rules and allows aggregators to charge up to **2x the base fare** during peak hours (with a 50% off-peak floor).
  * Drivers using their own vehicles must receive at least **80% of the fare**.
  * Sets a **10% cancellation penalty (capped at ₹100)** for both drivers and passengers without a valid reason.
* **Central vs. State Regulatory Tension (2025–2026):**
  * States can add stricter provisions—for example, **Maharashtra's October 2025 draft rules** proposed capping surge at **1.5x**.
  * In **December 2026**, **Tamil Nadu** actively began drafting its own Motor Vehicle Aggregator Rules, with driver associations demanding a **20% surge cap (1.2x)** instead of the Centre's 2x limit.

---

## 4. Game Theory Matrix (Uber vs. Ola)
Because **70% of riders switch** when hit with a 2x surge, two rival apps face a classic **Pricing Dilemma**:

| | **Ola: Cap Surge (1.2x–1.5x)** | **Ola: Max Surge (2.0x)** |
| :--- | :--- | :--- |
| **Uber: Cap Surge (1.2x–1.5x)** | Both keep stable riders & trust *(Moderate profit, low churn)* | **Uber steals Ola's switching riders** *(High market share gain for Uber)* |
| **Uber: Max Surge (2.0x)** | **Ola steals Uber's switching riders** *(High market share gain for Ola)* | Both trigger massive cancellations & switching *(High churn risk)* |

---

## 5. Policy Recommendations
1. **Strict Surge Ceiling During Extreme Weather:** Enforce a clear cap (e.g., 1.2x–1.5x) during notified emergencies or heavy rainfall to prevent exploitation.
2. **Upfront Fare Breakdown Transparency:** Mandate displaying base fare, distance fee, and surge multiplier clearly before a rider clicks "Book."
3. **Automated Penalty Enforcement:** Make cancellation penalties genuinely enforceable for both sides to eliminate off-app extortion and ride rejections.

---

### Tools Used
* **Python** (`pandas`, `matplotlib`)
* **Google Colab** (analysis & visualization)
* **GitHub** (version control & public portfolio hosting)
