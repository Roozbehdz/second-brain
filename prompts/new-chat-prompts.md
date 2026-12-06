# Prompts for new top-level chats on your Mac (1–2: Ad Revenue folder; 3: Marketplace folder)

Open each as a new top-level chat in the folder named in its heading, and paste the prompt.

---

## 1. Peak hours for GoWit auto-bid day-parting

Task: "Send Halit (GoWit) the lunch/dinner peak hours for auto-bid day-parting". It's due for the GoWit >< Baly weekly, Wed 25 Nov, 15:00 Baghdad time.

Background:
- 18 Nov GoWit weekly: GoWit agreed to make auto-bid more aggressive and proactive through the day. My note says "send time intervals of the day". The meeting has no transcript, so no format was agreed.
- 4 Nov: I asked for campaigns that spend only in certain hours (day-parting). Example: cheap fried-chicken and falafel vendors who want their budget spent in the 1–2 hours of lunch or dinner. GoWit said personalized ads reach ~20% of users from 04:00 to 12:00 and ~6% after midday.
- Caveat from the Ad-Agent repo: hourly ad ROAS is unreliable, because ~27% of orders land in the wrong hour. Build the windows from Baly ORDER counts by hour, not from hourly ROAS.

Do a standard analysis:
1. Orders by hour (Baghdad time, UTC+3) over the last 4 full weeks, for the network and per main city. Split weekdays from Friday/weekend if the shape differs.
2. Define the windows (lunch peak, dinner peak, shoulder, off-peak), each with its share of daily orders. Note any city differences that matter.
3. If the data allows, compare the hourly share of CPC-attributed orders with the share of all orders, keeping the wrong-hour caveat in mind.
4. Output a one-page note ready to send to Halit: a short table of windows plus 3–5 bullets on how GoWit should pace auto-bid. Save the supporting tables and SQL here. State your assumptions.

Rules: read-only on data. Don't send anything to GoWit, Teams or anyone, and don't change any campaign.

---

## 2. Zain Alabdeen's 17 Nov campaign edits (study only)

Task: "Find and revert the GoWit campaign edits Zain Alabdeen made on 17 Nov". This chat is the study step: identify the edits and propose the revert. Don't change anything in GoWit.

Background:
- Zain Alabdeen Jasim Mohammed (zainalabdeen.mohammed@baly.iq) is an AM with 27 advertisers.
- 17 Nov, 22:11 (Teams 1:1, msg 1794942716161): he wrote that he changed "a few" campaigns that day to test performance, before reading my "leave them as they are" message. He never said which ones.
- 19 Nov, 11:15: I replied "no problem, I'll fix them". He hasn't written since.
- Baseline files are in analysis/q4-gap/leakage/deep-dive/:
  - am_question_list_17nov.csv: the 17 Nov snapshot sent to AMs.
  - am_budget_correction_19nov.csv: corrects the snapshot. The snapshot overstated budgets where finished campaigns were counted as live. Advertiser 4124 (Zain's) is in the correction file; that row was our reporting error, not his edit.
- Probably normal AM actions, not test edits: on 19 Nov at 10:35 he topped up بيت الزربيان اليمني and paused مشويات سيد جاسم (ch:769).

Do:
1. For his 27 advertisers, find every campaign change made on 17 Nov: bid/CPC, daily budget, status, dates, placements. Use GoWit change history if it's available; otherwise compare the 16 Nov and 18 Nov states.
2. Build a table: advertiser, campaign, field, value before, value after 17 Nov, current value, proposed revert. Flag anything changed again since, or anything that looks intentional.
3. Give a confidence level per row and list what you couldn't verify.
4. Draft, but don't send, a short Teams message to Zain listing the findings and asking him to confirm.

Rules: read-only. No campaign, bid or budget changes, and no messages to anyone.

---

## 3. Mosul/Kirkuk: can less courier wait (later dispatch) add supply? (Marketplace folder)

Run this as a standard analysis (my usual analysis workflow in this Marketplace folder). Do not change any settings in production and do not message anyone; I'll decide and reply myself.

## Question
Mosul and Kirkuk are "bleeding in refunds" (Omar Mahir, 22 Nov and again 23 Nov in Marketplace Alignments). Omar asked whether we should stop immediate dispatch, at least in Kirkuk. My concern, which I told him: making dispatch non-immediate does not necessarily increase supply, so it may not reduce refunds.

Test it with data: **can we actually improve effective supply in Mosul and Kirkuk by reducing courier wait time at the vendor (later dispatch / longer EPT-dispatch delay), and would that cut refunds?**

## Context you should use
- Alhamza (22 Nov): the last 3 days brought unexpected demand in Mosul/Kirkuk; ops is working on biker acquisition. Omar agrees for Kirkuk but says Mosul "wasn't super unusual".
- Batching was switched off in all cities from 17 Nov; per-vendor batching (vendor label + biker tag) was planned for 22 Nov but was not live on 23 Nov. I said we should activate it for the top vendors.
- Hold Your Horses: new EPT/dispatchTime at ~166–170 vendors, effective from op day 18 Nov (Kirkuk: 5 vendors with ~12% of orders changed). The 22 Nov re-read (output/vendor_ept_dispatch_2026-11-16/impact_2026-11-22/REPORT.md) found the settings took effect as designed but no proven net saving and no proven harm: 472 courier h/week saved on paper only (replay), observed courier waiting did not fall, Ready-triggered orders −57% in replay but soft. Use that report's method and caveats; the 19 Nov read (impact_2026-11-19) is withdrawn.
- Remember the AR fix: filter IN_RIDE offer rows before measuring acceptance.

## What I need
1. Refunds in Mosul and Kirkuk: daily trend for the last 3–4 weeks, split by reason (late delivery / no biker / vendor / customer), and how much is supply-driven.
2. Supply picture per city and hour: active bikers, online hours, orders per online hour / UTR, acceptance, biker wait at vendor, courier-after-food share, unassigned / late-assigned orders.
3. The core estimate: if we delayed dispatch at the vendors where couriers wait longest, how many courier minutes per day would be freed in each city, and at which hours? Would those minutes land in the hours where orders go unassigned or late (i.e. turn into real extra capacity), or not? Compare with what actually happened at the Hold Your Horses vendors since 18 Nov.
4. Alternatives that would move supply/refunds more, if any (batching for top vendors, acquisition, peak incentives, prep-time fixes for the worst vendors).
5. Recommendation for Kirkuk and for Mosul separately: keep immediate dispatch, switch to later dispatch (where, how much), or something else, with the expected effect on refunds and DT and how confident we are.

## Output
- A short brief (one page) I can bring to the Marketplace Weekly Tue 24 Nov, 12:00 Baghdad time, with the key numbers and the recommendation.
- A 3–5 line draft reply to Omar (do not send it).
- Save files under output/ with today's date, and flag clearly any figure that is a model/replay estimate rather than observed.
