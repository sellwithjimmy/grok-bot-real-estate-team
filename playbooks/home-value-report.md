# Home value report

A branded comparative market analysis (CMA) you can email to a homeowner. This is how a Grok Bot agent drafts the report. The human agent still sends it.

## Purpose

When someone asks what their home is worth, turn recent nearby sales into a clear report: a low / likely / high range, three comparable sales, and a short note on what the numbers mean. The owner can also get a short “want the report?” request email first.

## Trigger

- A homeowner asks for a value, or replies to an outreach asking for one.
- The agent says “run a CMA” or “send a home value report” for a property.

## Steps

1. Confirm the subject property: beds, baths, heated square feet, year built, property type, and the neighborhood or building. Use the MLS. Do not guess.
2. Pull recent comparable sales from the MLS only. Same product type (house, condo, or townhouse — do not mix). Stay close in beds, baths, size, and location. Note days on market and list-to-sale ratio when the MLS has them.
3. Set a low / likely / high range you can defend from those comps. This is an opinion from recent sales, not an appraisal. Say that in the report.
4. Fill the report template (request email or finished report). Keep the opener short and in the agent’s voice.
5. Put the draft in front of the agent. **Do not send until the agent says yes on that file.**
6. After approval, send the approved version only. Offer a short call if they want to talk through the numbers.

## Rules that matter

- Comparable sales come from the MLS, never from memory or a made-up sample.
- Never invent a price, a view count, or a comp that was not in the MLS pull.
- Mark sample or demo numbers clearly if you are only showing the design.
- Nothing goes to a client until the agent approves it.
- Include a simple opt-out line on outreach.

## Template fields

Use placeholders. Swap in your own name, brokerage, phone, and booking link.

**Request email (short)**

```
Hi {{first_name}},

Want to know what your home at {{property}} is worth today?

Your free report includes:
- A price range for your home (low / likely / high)
- Recent nearby sales just like yours
- How fast homes in {{neighborhood}} are selling
- No cost, no pressure, no obligation

Reply to this email, or call or text {{agent_phone}}, and I will send it.

{{agent_name}}
{{team_name}}
{{brokerage}}
```

**Finished report (short)**

```
Hi {{first_name}}, your home value report is ready.

Property: {{property}} — {{beds}} bed / {{baths}} bath / {{sqft}} sq ft

Estimated market value
Most likely: {{value_likely}}
Range: {{value_low}} – {{value_high}}

Recent nearby sales
1. {{comp_1}} — sold {{price_1}} on {{date_1}}
2. {{comp_2}} — sold {{price_2}} on {{date_2}}
3. {{comp_3}} — sold {{price_3}} on {{date_3}}

What this means
Median days on market: {{median_dom}}
Sellers received: {{list_to_sale_pct}} of list price
{{short_market_note}}

This is a comparative market analysis, not an appraisal.
Want to talk through the numbers? {{booking_link}} or {{agent_phone}}.

{{agent_name}}
{{team_name}}
{{brokerage}}
```

## Example prompt

```
Draft a home value report for a 3-bed, 2-bath, about 1,850 sq ft house in [neighborhood].
Use only the three MLS comps I am pasting in. Give a low / likely / high range and a short
note on days on market. Do not invent comps. Put it in my report template and hold it for
my approval. Do not send it.
```
