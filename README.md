# Ojos Locos: growing sales and EBITDA (CreditSwan, presentation to management, edition 4.12)

DRAFT, built on Ojos's system data to FY2026 period 11 (closed monthly pack) and the weekly sales reports to 22 Nov 2026. Prepared 1 Dec 2026; edition 4.12 on 2 Dec 2026. This is the edition for Ojos Locos's management team. The Comvest edition stays at 4.5 and is not changed by this build.

One file, `index.html`. Open it in a browser, or deploy the folder as a static site to the management Vercel project; it carries its own password page (below). `vercel.json` and `robots.txt` set clean URLs and block indexing, and `.vercelignore` keeps this README off the site.

## What is new in 4.12 (2 Dec 2026)

4.12 is 4.11 with a closer look at the BOGO wings offer in 05 Sales actions. No figure in any other exhibit changes, the savings totals are unchanged ($7.81M, and $3.75M of quick hits), and no exhibit is renumbered.

- **A new section, "Wings offer"** (05 Sales actions, after "Events and offers"), with Exhibits 5.32 to 5.35:
  - 5.32 the offer runs on Wednesdays, Thursdays and Saturdays (discounts and comps by day; 34 of 35 stores, and R365's wings promotion account posts on no other day);
  - 5.33 what it gives away on each day: $1.06M, $0.61M and $0.71M a year at menu price, $2.38M in all, about $0.89M of food and packaging;
  - 5.34 against Monday, Tuesday and Friday, sales on the offer days fell short of the gain the free food needs (Wednesday -4.7% against +4.4% needed);
  - 5.35 the same per store and day, with the range the data allows: a small gain cannot be ruled out, and no large one shows.
- **Five more exhibits in "More detail"** at the foot of the tab: 5.36 dayparts (about 40% at happy hour, little late at night), 5.37 each day's share of the week's checks and sales, 5.38 five ways of reading the result (Wednesday below zero in each), 5.39 and 5.40 Wednesday by store.
- **Action 2 now reads** "End it on Wednesdays with the December menu, and test the other two days in some stores" (Exhibits 6.43 and 1.06); the wings rows of 5.02 and 5.22, the FAQ answer on the offer and the background links of 6.43 and 6.45 follow. The saving counted stays $0.46M a year at the base case.
- New register row A-61 (how the offer days are read).
- Built from 4.11 by `build412.py` from the analysis in `Desktop/OJOS LOCOS/analysis/v412-bogo-by-day` (`bogo412.py`, tables 01 to 08, `exhibits412.json`).

## What was new in 4.11 (2 Dec 2026)

4.11 is 4.10 with the detail behind each of the ten quick hits added to 06 Savings. No other exhibit, figure, headline or section changes, and no exhibit is renumbered.

- **One exhibit for each action, by store or by vendor.** In 06 Savings, "Ten actions now", after the action table (Exhibit 6.43), Exhibits 6.44 to 6.56 show what each saving is made of:
  - 6.44 crew hours by store (all 35 stores: the saving, crew hours above need, sales and hours change, and the late-night excess);
  - 6.45 the wings offer by store (its share of sales and its dollars, weeks 34 to 46);
  - 6.46 travel by how it was paid or claimed;
  - 6.47 and 6.48 repairs over $1,000 by store and by vendor;
  - 6.49 and 6.50 restaurant supplies by store against similar stores, and by vendor;
  - 6.51 the outsourced accounting engagement;
  - 6.52 and 6.53 subscriptions by vendor and by store;
  - 6.54 TV and entertainment by vendor (DirecTV and EverPass);
  - 6.55 overtime by store;
  - 6.56 cash over and short by store.
- **Click an action to see its detail.** Each action's name in the bar charts (6.42 and, on the Presentation, 1.05) and in the action tables (6.43 and 1.06) opens its exhibit. Each detail exhibit has a link back to the ten actions and one to the section it draws on.
- **The Detail column of 6.43** now names the exhibit and, under it, the background section by the name the left menu uses (in 4.10 three of them did not match the menu).
- Long store tables show the first twelve stores, with a button for the rest; clicking a column header sorts the table and shows every store. Print shows every row.
- Built from 4.10 by `build411.py`; the detail tables by `detail411.py`, from the analysis tables of workstreams 1 to 5 and the late-night re-check. Every total ties to the saving it explains ($1.82M crew hours, $0.70M late night, $0.09M overtime).

## What was new in 4.10 (1 Dec 2026)

4.10 is 4.9 with two changes to the frame around the page and none to the page: no exhibit, figure, headline or section differs.

- **The menu marks the slide you are on.** In 4.7 to 4.9, moving through the Presentation with the arrow keys or by scrolling, the left menu highlighted the slide before on some slides: 4 of 15 on a 1440x900 screen, 7 on 1512x982, 9 on 1728x1117. The slide counter and the slides themselves were right. The menu now follows every slide at each of those sizes.
- **The edition marker is a square-cornered tag.** `Management edition` at the top right was a rounded badge with a dot; the CreditSwan brand has no pill shapes. It is now a small flat teal tag with a 2px corner, in the same place, drawn by the brand's standard packet block from one line in the page's head.
- Both come from the CreditSwan brand skill's packet block v3.3 (saved 1 Dec), which this edition uses. The header is still one line, 44px tall, at every window width (checked again at 292 widths from 320px to 2560px).

## What was new in 4.9 (1 Dec 2026)

4.9 is 4.8 with a new header and nothing else changed: no exhibit, figure, headline or section differs.

- **Fixes a fault in 4.8.** On any window wider than 1500px (most Mac laptops at their default size) the edition badge, Print, Theme and the version dropped to a second row and sat on top of the draft band. 4.8 had been checked only at 1440px and narrower.
- **The whole header is one line**, 44px tall, at every window width: the name on the left, then `Draft`, the date, the edition badge, Print, Theme and the version on the right. The draft band under the masthead is gone; its words are in that one line and in the footer. The header took 120px of every tab in 4.8 and takes 49px now.
- As the window narrows, pieces give way in this order, and nothing ever wraps: the data cut-off (shown from 1640px), "Prepared for Comvest" and the long badge (from 1360px), the "Presentation to management" label (from 1100px), the date (from 768px). On a phone the line is the logo, `Draft`, the badge and the version; Theme stays at the foot of the menu.
- Checked at every window width from 320px to 2560px, in steps of 8px, with the menu docked and with it hidden: one line, nothing overlapping, nothing cut off, at all 292 widths.

## What was new in 4.8 (1 Dec 2026)

4.8 is 4.7 with five changes to how it reads and none to what it says. No exhibit was added, removed or renumbered, and no figure changed.

- **Tab 01 opens at the top.** In 4.7 the Presentation tab opened about 100px down the page on a laptop: the masthead was off screen and could not be scrolled back, and a clipped strip of the draft band showed along the top edge. The title slide now shares the first screen with the masthead and the band.
- **Smaller menu.** The menu's type is about one size smaller (tab names 12.5px, section names 11.5px) on a rail 16px narrower, so the page is a little wider.
- **Version number.** `V4.8` shows in small type at the top right of the masthead, after Theme. It is the only place a version shows.
- **Shorter headlines.** Every tab and section headline is ten words or fewer with one number at most (the median was 12 words and is now 9; 49 of 77 ran over ten). 47 section headlines and 7 tab headlines were reworded, mostly by dropping the second clause, which the exhibit titles under it still carry. On the slides a headline now sits on one line. One exhibit title (5.04) was over fifteen words and was shortened.
- **Shorter menu names.** Every name in the menu sits on one line: tab names are the short ones (What happened, Outside view, Stores and so on), and eight section names were shortened (for example "Who earns the profit" is "Profit by store").
- Also: the ten-actions table and the slide padding were tightened so that every slide fits a 1440x900 screen and none runs more than 63px over on 1366x768; a 28px gap at the right of the masthead was closed.
- The slides now run on the standard slide component of the CreditSwan brand skill (as saved on 1 Dec). The arrow keys, the counter, Present and Escape work as before.

Not changed: the introductions under the section headlines (34 of 42 run longer than the brand skill's new 40-word limit), the exhibit titles apart from 5.04, the FAQ, the assumptions, and the password page.

## What was new in 4.7 (1 Dec 2026)

- **Tab 01 is a presentation.** Fifteen slides for a thirty-minute call, one headline and one chart each: where the business is, why it happened, what to do about it. Scroll, or use the arrow keys (right and left, or Page Down and Page Up). The control at the bottom right steps through the slides and has a Present button that hides the menu and goes full screen; Escape leaves it.
- **Fewer sections, plainer words.** Tabs 02 to 09 keep their exhibits and exhibit numbers, but have about half as many sections. Each section is a headline, a short introduction and its exhibits. Secondary exhibits sit in a closing "More detail" section on each tab. Words such as lever, run-rate, workstream and flow-through are replaced with plain ones (saving, today's pace, piece of work, share of sales reaching profit).
- **Nothing is asked of management in the packet.** The lists of items still wanted from Ojos are out (the tables that were Exhibits 5.12 and 8.01, the "still needed" and "holder" columns of 8.14, the last column of 6.40, two rows of 8.13 and one of 6.23). They are in a separate email for Vidya to send.
- **Illustrative exhibits are out.** The ten placeholder exhibits (3.06, 3.08, 3.09, 8.02 to 8.04, 8.20, 8.22, 8.23, 8.25) are removed, with 3.18, 3.19, 8.06 (a copy of 4.34), 8.32 and the two reporting-consistency tables (9.28, 9.29). Every exhibit left is drawn from real data.
- **Latest outside readings.** Section 03 has a new section with Exhibit 3.32 (gas prices) and Exhibit 3.33 (eleven readings from outside: grocery chains serving the same households, industry traffic, fuel, beer by brand, drinking, consumer mood, minimum wage, liquor-liability insurance, wing prices, a rival's menu, the fight calendar). Each source is linked in Section 10.
- **FAQ.** Rewritten for the management team: 36 questions in five groups (23 before).
- **Assumptions.** Each "Assumptions in this section" block is folded to one line until clicked. The register has 50 rows (the row for illustrative exhibits is gone).
- **Fixed:** the assumptions register in Section 10 was blank on screen in earlier editions, because a table several screens tall never triggered its reveal. It now shows.
- **No figure changed.** Every saving, total and run-rate figure is as in 4.6. Exhibit numbers are unchanged, so gaps in the numbering are expected. Tab 01 keeps Exhibits 1.01, 1.04 to 1.07, 1.09, 1.10, 1.12, 1.14, 1.16 to 1.18 and adds 1.19 (a copy of 9.02) and 1.20 (a copy of 3.32).

## Password

- Before anything loads, the site shows a CreditSwan page with a single password box (no username). Password: **OjosLocos2026**. A correct password sets a cookie for 7 days, so the reader is not asked again on that browser. It is enforced on Vercel's servers by `middleware.js`, on every request.
- New in 4.12: the access cookie was renewed (prefix `ol412m`), so every reader is asked for the password once on this edition, including anyone who opened 4.4 to 4.11 in the last 7 days. The password itself is unchanged.
- To change the password, edit `PASSWORD` in `middleware.js` and redeploy.
- The lock works on the deployed site only. `index.html` opened straight from this folder or from the zip does not ask for a password, so share the link, not the file.
- Checked with `analysis/v412-bogo-by-day/scripts/test_gate412.mjs` (22 checks).

## Deploy

1. Open Terminal.
2. `cd ~/Desktop/"OJOS LOCOS"/ojos-locos-sales-ebitda-plan-mgmt-v4.12`
3. `npx vercel --prod`
4. At "Set up and deploy?" answer `y`. At "Link to existing project?" answer `y`, and give the name of the management project (it was set up as `ojos-locos-management`). Do not create a new project. Accept the defaults for the rest. Framework preset: Other.
5. Open the Production link in a private window. The password page should appear. After the password, the page should open at the top: a one-line header with a square teal `MANAGEMENT EDITION` tag and ending in `V4.12`, and under it "Growing sales and profit at Ojos Locos." Then open 05 Sales actions and choose "Wings offer" in the menu: it should open "The wings offer shows no sales gain on its days." with Exhibit 5.32 under it.

## Files

- `index.html`: the packet.
- `middleware.js`, `package.json`: the password page.
- `vercel.json`, `robots.txt`, `.vercelignore`: site settings (unchanged from 4.6).
- 4.12 was built from 4.11 by `Desktop/OJOS LOCOS/analysis/v412-bogo-by-day/scripts/build412.py` (figures from `bogo412.py`; checks in `qa410.py`, `compare412.py` and `test_gate412.mjs`).
- 4.11 was built from 4.10 by `Desktop/OJOS LOCOS/analysis/v411-mgmt-action-detail/scripts/build411.py` (detail tables by `detail411.py`; checks in `qa411_links.py`, `qa410.py`, `qa410_deck.py`, `qa410_menu.py` and `test_gate.mjs`).
- 4.10 was built from 4.9 by `Desktop/OJOS LOCOS/analysis/v410-mgmt-edition-tag/scripts/build410.py` (checks in `qa410_header.py`, `qa410.py`, `qa410_deck.py`, `qa410_menu.py` and `test_gate.mjs`).
- 4.9 was built from 4.8 by `Desktop/OJOS LOCOS/analysis/v49-mgmt-one-line-header/scripts/build49.py` (checks in `qa49_header.py`, `qa49.py`, `qa49_deck.py` and `test_gate.mjs`).
- 4.8 was built from 4.7 by `Desktop/OJOS LOCOS/analysis/v48-mgmt-refresh/scripts/build48.py` (wording in `cfg48.py`; checks in `qa48.py`, `qa48_deck.py` and `test_gate.mjs`).
- Build and check scripts: `Desktop/OJOS LOCOS/analysis/v47-mgmt-presentation/scripts` (`build.py` and its configuration files, `qa47.py`, `test_gate.mjs`).
