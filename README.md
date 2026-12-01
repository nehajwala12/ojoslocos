# Ojos Locos: growing sales and EBITDA (CreditSwan, presentation to management, edition 4.7)

DRAFT, built on Ojos's system data to FY2026 period 11 (closed monthly pack) and the weekly sales reports to 22 Nov 2026. Prepared 1 Dec 2026. This is the edition for Ojos Locos's management team. The Comvest edition stays at 4.5 and is not changed by this build.

One file, `index.html`. Open it in a browser, or deploy the folder as a static site to the management Vercel project; it carries its own password page (below). `vercel.json` and `robots.txt` set clean URLs and block indexing, and `.vercelignore` keeps this README off the site.

## What is new in 4.7 (1 Dec 2026)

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
- New in 4.7: the access cookie was renewed (prefix `ol47m`), so every reader is asked for the password once on this edition, including anyone who opened 4.4 to 4.6 in the last 7 days. The password itself is unchanged.
- To change the password, edit `PASSWORD` in `middleware.js` and redeploy.
- The lock works on the deployed site only. `index.html` opened straight from this folder or from the zip does not ask for a password, so share the link, not the file.
- Checked with `analysis/v47-mgmt-presentation/scripts/test_gate.mjs` (17 checks).

## Deploy

1. Open Terminal.
2. `cd ~/Desktop/"OJOS LOCOS"/ojos-locos-sales-ebitda-plan-mgmt-v4.7`
3. `npx vercel --prod`
4. Link to the existing management project when asked (do not create a new one), and accept the defaults for the rest. Framework preset: Other.
5. Open the Production link in a private window. The password page should appear. After the password, the first screen should read "Growing sales and profit at Ojos Locos."

## Files

- `index.html`: the packet.
- `middleware.js`, `package.json`: the password page.
- `vercel.json`, `robots.txt`, `.vercelignore`: site settings (unchanged from 4.6).
- Build and check scripts: `Desktop/OJOS LOCOS/analysis/v47-mgmt-presentation/scripts` (`build.py` and its configuration files, `qa47.py`, `test_gate.mjs`).
