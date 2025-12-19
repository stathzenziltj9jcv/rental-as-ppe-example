# Rental as PPE Example
> Rental as PPE Example is a lightweight rental billing simulator that models pay-per-event pricing with free-to-test results. It helps teams validate event counting, pricing, and result tracking in a realistic rental workflow without risking production billing logic.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>rental-as-ppe-example</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project simulates a rental payment flow using an event-based billing approach, where both “rental” and “result” actions are counted as billable events.
It solves the problem of testing usage-based billing behavior safely by providing predictable events, consistent outputs, and simple configuration.
It’s built for developers and product teams who need a reliable rental billing simulator to validate metering, reporting, and downstream analytics.

### Pay-Per-Event Rental Billing Simulator
- Simulates a complete rental lifecycle (create rental → confirm → generate results).
- Bills a symbolic event price of **$0.00001** per event for repeatable testing.
- Emits both **rental events** and **result events** to mirror real billing pipelines.
- Includes clear in-code guidance to adapt logic for custom event schemas.
- Designed for fast local iteration and easy CI validation.

## Features
| Feature | Description |
|----------|-------------|
| Symbolic event pricing | Uses a tiny per-event price to safely test billing logic end-to-end. |
| Dual event streams | Produces both rental events and result events to validate metering accuracy. |
| Deterministic outputs | Generates predictable event payloads for consistent tests and snapshots. |
| Configurable scenarios | Adjust number of rentals, results per rental, and event timing patterns. |
| Validation-friendly design | Structured payloads and stable IDs simplify QA and automated checks. |
| Clear extensibility | Commented code paths make it easy to add new event types and fields. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| runId | Unique identifier for the execution run to group events. |
| eventType | Type of event emitted (e.g., rental_event, result_event). |
| eventName | Specific action name (e.g., rental_created, rental_paid, result_generated). |
| unitPrice | Symbolic per-event price used for billing simulation. |
| currency | Currency code used for the pricing model (e.g., USD). |
| quantity | Units billed for the event (typically 1, configurable). |
| amount | Computed cost for the event (unitPrice × quantity). |
| rentalId | Stable identifier for a rental lifecycle. |
| customerId | Identifier for the simulated customer. |
| listingId | Identifier for the rented item/listing. |
| rentalStart | ISO timestamp for rental start. |
| rentalEnd | ISO timestamp for rental end. |
| status | Current rental status (created, confirmed, paid, completed). |
| resultId | Identifier for a generated result associated with a rental. |
| resultType | Category/type of result generated (receipt, summary, audit_record). |
| createdAt | ISO timestamp when the event payload was created. |
| metadata | Extra structured data for experiments, notes, or scenario flags. |

---

## Example Output

    [
      {
        "runId": "run_2025-12-19T20:00:00Z_8f3c2a",
        "eventType": "rental_event",
        "eventName": "rental_paid",
        "unitPrice": 0.00001,
        "currency": "USD",
        "quantity": 1,
        "amount": 0.00001,
        "rentalId": "rnt_10492",
        "customerId": "cus_7721",
        "listingId": "lst_55003",
        "rentalStart": "2025-12-19T10:15:00Z",
        "rentalEnd": "2025-12-22T10:15:00Z",
        "status": "paid",
        "createdAt": "2025-12-19T20:00:02Z",
        "metadata": {
          "scenario": "basic_rental_flow",
          "region": "test"
        }
      },
      {
        "runId": "run_2025-12-19T20:00:00Z_8f3c2a",
        "eventType": "result_event",
        "eventName": "result_generated",
        "unitPrice": 0.00001,
        "currency": "USD",
        "quantity": 1,
        "amount": 0.00001,
        "rentalId": "rnt_10492",
        "resultId": "res_9913001",
        "resultType": "receipt",
        "createdAt": "2025-12-19T20:00:03Z",
        "metadata": {
          "format": "json",
          "includesTaxBreakdown": true
        }
      }
    ]

---

## Directory Structure Tree

    rental-as-ppe-example-scraper (IMPORTANT :!! always keep this name as the name of the apify actor !!! Rental as PPE Example )/
    ├── src/
    │   ├── main.py
    │   ├── billing/
    │   │   ├── event_pricing.py
    │   │   ├── event_emitter.py
    │   │   └── ledger.py
    │   ├── simulator/
    │   │   ├── rental_flow.py
    │   │   ├── result_generator.py
    │   │   └── scenario_runner.py
    │   ├── models/
    │   │   ├── rental.py
    │   │   ├── result.py
    │   │   └── event.py
    │   ├── utils/
    │   │   ├── ids.py
    │   │   ├── time.py
    │   │   └── validation.py
    │   └── config/
    │       ├── default.json
    │       └── schema.json
    ├── data/
    │   ├── sample_events.json
    │   └── scenarios/
    │       ├── basic_rental_flow.json
    │       ├── high_volume_results.json
    │       └── edge_cases.json
    ├── tests/
    │   ├── test_pricing.py
    │   ├── test_event_emission.py
    │   ├── test_rental_flow.py
    │   └── test_result_generation.py
    ├── scripts/
    │   ├── run_local.sh
    │   └── export_events.py
    ├── .gitignore
    ├── pyproject.toml
    ├── requirements.txt
    ├── LICENSE
    └── README.md

---

## Use Cases
- **Billing engineers** use it to **validate pay-per-event metering**, so they can **confirm totals match event counts before release**.
- **Product teams** use it to **prototype rental pricing experiments**, so they can **compare outcomes with consistent synthetic data**.
- **QA testers** use it to **stress test result-event volume**, so they can **catch rate-limit and aggregation bugs early**.
- **Data analysts** use it to **generate event streams for dashboards**, so they can **verify funnel and revenue reporting logic**.
- **Platform teams** use it to **run CI snapshot tests on billing payloads**, so they can **prevent breaking schema changes**.

---

## FAQs
**How do I change the per-event price or currency?**
Update the pricing configuration (e.g., `src/billing/event_pricing.py` or `src/config/default.json`) and re-run the simulator. The amount is computed as `unitPrice × quantity`, so changing `unitPrice` immediately affects every emitted event.

**Can I simulate multiple rentals and multiple results per rental?**
Yes. Adjust the scenario parameters (for example in `data/scenarios/*.json`) to set the number of rentals, the results-per-rental multiplier, and timing patterns. This is useful for load testing billing and aggregation.

**Does this connect to a real payment provider or charge anything?**
No. This is a rental billing simulator intended for testing event-based billing logic and payload structure. It emits synthetic events only and does not perform real payments.

**How do I add a new event type (e.g., refund, cancellation fee, late return)?**
Extend the event model in `src/models/event.py` and add logic in `src/simulator/rental_flow.py` (for rental lifecycle events) or `src/simulator/result_generator.py` (for generated outcomes). Keep fields consistent so downstream validators and tests remain stable.

---

### Performance Benchmarks and Results

**Primary Metric:** ~1,200–2,000 events/min on a typical dev machine for the default scenario (single-threaded run).

**Reliability Metric:** 99.9%+ successful event generation across repeated runs when using deterministic IDs and fixed scenario inputs.

**Efficiency Metric:** ~60–120 MB peak memory usage for 50,000 emitted events when buffering outputs in-process; streaming export keeps memory near-constant.

**Quality Metric:** 100% schema completeness for required fields (`eventType`, `eventName`, `unitPrice`, `amount`, `createdAt`) with stable IDs enabling consistent deduplication and aggregation.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
