# Facts

Every claim the site makes, where it came from, and whether it can be used.
Only **sourced** claims appear on the site.

Sources:
- **Brief**: your rebuild prompt (the final master prompt).
- **Content brief**: the copy you supplied for the content and accuracy pass
  (saved in the old site's `lib/content.ts`, now `_old/lib/content.ts`).
- **Repo**: the named GitHub repository (README, code, or CLAUDE.md).
- **Live**: checked on the live site from this session.
- **Notebook**: 1695A Notebook 2026-27 (Google Drive).
- **Griffin**: supplied by Griffin.

## About you

| Claim | Source | Status |
| --- | --- | --- |
| Griffin Brodie | Content brief | sourced |
| Madison, CT | Content brief | sourced |
| Class of 2027 | Content brief | sourced |
| Admitted Early Decision to Northeastern University (Boston), will study civil engineering with business, starting fall 2027 (replaces "applying to study civil engineering", Dec 2026) | Griffin | sourced |
| Applying to study civil engineering, paired with business where the school offers it; wants to go into construction management (replaces "entrepreneurship minor", Dec 2026) | Griffin | sourced |
| Wants to combine engineering and entrepreneurship, with a focus on leadership and hands-on project management | Content brief | sourced |
| Senior year: AP Calculus BC, AP Physics C (Mechanics and E&M) | Content brief | sourced |
| National Honor Society member | Content brief | sourced |

## Engineering

### Robotics

| Claim | Source | Status |
| --- | --- | --- |
| Team 1695A, Daniel Hand Tigers A, nicknamed Autobots, 2026-27 season | Notebook | sourced |
| Captain and lead designer, builder and driver | Griffin | sourced |
| State-qualifying, ranked second in our school (corrected from "first" by Griffin) | Griffin | sourced |
| Keeps the team's engineering notebook | Notebook | sourced |
| Notebook first entries: 8/26/26 (brain port setup, controller port setup) and 10/14/26 (claw setup) | Notebook | sourced |
| Six-motor drive: four 11W motors and two 5.5W center motors | Griffin | sourced |
| 2.75 inch wheels | Griffin | sourced |
| 36:60 gear ratio | Griffin | sourced |
| Inertial sensor, no tracking wheels | Griffin | sourced |
| A lift and a pneumatic claw | Griffin | sourced |
| Port map: motors for left drive, right drive, lift, claw pitch and claw roll, plus an inertial sensor and the radio | Notebook | sourced |
| Programmed in C++ in VEXcode V5 | Griffin | sourced |
| In progress: record-and-playback autonomous that saves a driven run to an SD card and replays it | Griffin | sourced |
| In progress: custom 3D-printed claw to replace the pneumatic one | Griffin | sourced |
| Game: Pinnacle, with Match and Solo fields | Notebook | sourced |

Robot systems diagram labels, and only these: drivetrain (six motors, 36:60,
2.75 inch wheels), sensing (inertial sensor), lift, claw (pitch and roll). No
motor counts for the lift or claw, no broken parts, no results beyond
"state-qualifying" and "ranked second in our school".

### Other engineering

| Claim | Source | Status |
| --- | --- | --- |
| At age 8 (corrected from "around" by Griffin), at Eli Whitney summer camp, built a bridge strong enough to stand on | Griffin | sourced |
| In Architectural Design, designed a house | Griffin | sourced |
| The house was designed for the Madison Public Schools superintendent | Griffin | sourced |
| Senior year: AP Calculus BC and AP Physics C (Mechanics and E&M) | Griffin | sourced |

## Projects

| Claim | Source | Status |
| --- | --- | --- |
| GolfTradr LLC, started and develops the site, golftradr.com | Content brief | sourced |
| GolfTradr started junior year | Griffin | sourced |
| GolfTradr: list golf equipment, propose trades, counter-offers, digital agreements, shipping tracking, identity-verified sellers | Content brief | sourced |
| GolfTradr: about 15 beta testers | Griffin | sourced |
| GolfTradr: payment idempotency with advisory locks, 3D Secure enforcement, SSRF protection, a Cloudflare firewall with bot blocking and rate limiting; fixed a critical mass-assignment vulnerability | Griffin | sourced |
| GolfTradr stack: React, Supabase, Stripe, Firebase | Content brief | sourced |
| GripFitr: grip fitting tool at gripfitr.com; a quiz feeds a deterministic recommendation engine covering seven major grip brands | Content brief | sourced |
| SellDeck: pulls a seller's eBay inventory and orders into one dashboard and buys the shipping label in one click, writing tracking back to eBay | Repo `GBrodie6/selldeck` README | sourced |
| SellDeck: Vite, React, Supabase (direct REST), Vercel serverless functions, Shippo; eBay tokens AES-256-GCM encrypted server side | Repo `GBrodie6/selldeck` README and CLAUDE.md | sourced |
| SellDeck live at selldeck.vercel.app, and it is his | Griffin; Live page title matches the README | sourced |
| SellDeck built in 2026 | Griffin | sourced |
| Uphill Golf built in 2026 | Griffin | sourced |
| Uphill Golf: drag back and let go to hit, climb to the pin at the top in as few strokes as you can | Live (game start screen) | sourced |
| Paige's babysitting site built in 2026 | Griffin | sourced |
| Triple G Landscaping: first paying client, built and deployed it, keeps revising it with the owner, triple-g-landscaping.com | Content brief; domain from the site's canonical URL | sourced |
| Triple G stack: Next.js, TypeScript, Tailwind, Vercel | Content brief | sourced |
| Paige's babysitting site: for a classmate's babysitting business, 3D hero elements and a GSAP animation layer, paigegrendi-babysitting.vercel.app | Content brief | sourced |
| Shoreline Golf: site for the golf shop in Westbrook where you work as manager and lead fitter (the title on your Common App, replaces "assistant manager and head fitter"), shoreline-golf.com | Griffin | sourced |
| Uphill Golf: a vertical physics golf game, 20 holes (pars 3 to 11), a daily hole and leaderboards, now at uphill-golf.higgsfield.app (replaces the 8 hole version at gbrodie6.github.io/uphill-golf) | Live, Dec 9 2026 (hole table on the start screen) | sourced |
| Fairway: calm 3D browser golf game, one gesture per shot (drag back, push up through the line); five original courses; six times of day; quick rounds of 3 to 18 holes, six chapter campaign with bosses, range, create and share a hole, daily challenge, leaderboards; accounts and cloud save with a username and password and no email; three.js, Vite, Supabase; built 2026; gbrodie6.github.io/Fairway | Repo `GBrodie6/Fairway` README; Live, Dec 9 2026 (start menu) | sourced |
| WikiDash: multiplayer Wikipedia race game at wikidash5.higgsfield.app (replaces wikidash3) | Repo `GBrodie6/wikidash` README; Live, Dec 9 2026 | sourced |
| WikiDash: party rooms up to 24 players, four modes (race, fewest clicks, teams, elimination), server-side click verification, host rules (back button, find in page, leaving the tab), daily challenge with leaderboard, replay of each round; JavaScript, TypeScript, Cloudflare Workers | Repo `GBrodie6/wikidash` README; Live | sourced |
| Brinefall: daily dive game, seven prompts, rare answers sink you deeper; daily dive, practice, host a party with a code; name only, no sign-in; built 2026; brinefall.higgsfield.app | Live, Dec 9 2026; Griffin | sourced |
| ClubTunr: hosel setting tool; drag where the ball starts and ends; Cobra, Titleist, TaylorMade, Callaway, Ping, PXG, Mizuno; right and left hands; settings from each brand's published loft and lie charts; advises checking on a launch monitor; built 2026; clubtunr.higgsfield.app | Live, Dec 9 2026; Griffin | sourced |
| Physics Playground: shared 3D world with twelve labs for AP Physics C Mechanics, AP Physics C E&M and AP Calculus BC; labs include Projectile, Orbit, Collision, Rotation, Oscillation; each lab shows how many people are inside; built 2026; physics-playground.higgsfield.app | Live, Dec 9 2026; Repo `GBrodie6/physics-playground` README | sourced |
| Pinnacle Match Board: pick a Connecticut Pinnacle tournament, enter a team number, see matches and community-reported scores; dates from RECFevents.org; five letter event codes, schedule added once from photos or pasted text; built because no easy way existed to see match schedules; built 2026; pinnacle-matches.higgsfield.app | Live, Dec 9 2026; Griffin | sourced |
| Shoreline Golf: you build and maintain shoreline-golf.com, including staff tools and Square and eBay sync | Griffin | sourced |

## Leadership and extracurriculars

| Claim | Source | Status |
| --- | --- | --- |
| Teeing Off Against Cancer: Head of Outreach; the charity tournaments raised over $15,000 for Yale's Smilow Cancer Hospital | Griffin | sourced |
| "In a few months" (time taken to raise it) | Content brief | sourced, not repeated in your latest list |
| Supercell Club: co-founder; about 30 members at its peak | Content brief | sourced |
| MYFS Peer Advocate (Madison Youth & Family Services), at Daniel Hand High School | Content brief | sourced |
| Worked with Make-A-Wish to bring golf opportunities to kids | Content brief | sourced |
| Kleins Golf Range: managed it from 9th to 11th grade | Content brief | sourced |
| Shoreline Golf: manager and lead fitter, since April 2026 | Griffin | sourced |
| Fencing: foil for Daniel Hand in 9th and 10th grade, winning varsity record | Griffin | sourced |
| Fencing: mentored younger fencers (corrected from "helped" by Griffin) | Griffin | sourced |

## Golf (supporting detail)

| Claim | Source | Status |
| --- | --- | --- |
| Plays golf for Daniel Hand; team won the CT state championship; finished fourth individually with a 73 | Content brief | sourced |
| The state championship was in 2026 | Griffin | sourced |
| July 2026: shot 69 at the DeNicolo Memorial Junior Open, runner-up | Content brief | sourced |

## Timeline order

| Claim | Source | Status |
| --- | --- | --- |
| Order: bridge at Eli Whitney (age 8), fencing (9th and 10th grade), Architectural Design house, started GolfTradr (junior year), GripFitr, robotics captain, Teeing Off Against Cancer, Triple G, WikiDash | Content brief (Highlights list, in your order) | sourced |

## Decisions

- Drivetrain detail stays sourced but is off the site, because it does not
  matter to admissions readers (Griffin): the 36:60 gear ratio, 2.75 inch
  wheels, the 11W and 5.5W motor split, and the notebook entry dates. The site
  keeps the role, results, systems, code, notebook and work in progress.

- House: the site says he designed a house in Architectural Design, for the
  Madison Public Schools superintendent, and never says built (Griffin).
- The timeline has no item numbers (Griffin).
- No robot or house photos exist. The site uses the drawn systems diagram and
  text only, and no generated images (Griffin).

## Unsourced, left off the site (confirm to add)

- Robot details beyond the list above: dimensions, weight, lift and claw
  motor counts, match results, scores, competition names, states ranking.
- Month or order of SellDeck, Uphill Golf and Paige's site within 2026, so
  they can join the numbered timeline (the timeline keeps only items whose
  order you gave).
- Number of SellDeck users, if any (it runs Shippo in test mode).
- Year GolfTradr, GripFitr, Triple G and WikiDash were built, beyond
  "junior year" for GolfTradr.
