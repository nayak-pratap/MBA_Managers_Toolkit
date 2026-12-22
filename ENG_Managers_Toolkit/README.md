# Engineering and Management Calculators

33 interactive calculators and planners for machining and cutting tools, engineering and quality, operations and planning, leadership, and communication and influence. Built by Pratap Nayak as part of the Manager's Toolkit (guide pages on Netlify: https://pratapnayak.netlify.app/tools/managers-toolkit/).

Every calculator opens with a worked example already filled in. Plain HTML, CSS and JavaScript. No build step, no dependencies, no data leaves the browser.

## Publish on GitHub Pages
1. Create a public repository named `ENG_Managers_Toolkit` and upload everything in this folder (keep the `assets` and `tools` folders).
2. Settings → Pages → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save.
3. After a minute the calculators are at `https://<your-github-username>.github.io/ENG_Managers_Toolkit/`.
4. If your username is not `nayak-pratap`, change the address in the Netlify pages (search for `nayak-pratap.github.io/ENG_Managers_Toolkit`).
5. If the Netlify address ever changes, edit `assets/config.js` (one line).

## Calculators
### Machining & cutting tools
- **Speeds, feeds and power** — Turn a cutting speed into spindle rpm, feed rate, metal removal rate, power, torque and cycle time for turning, milling or drilling.
- **Tool life (Taylor equation)** — Predict how tool life changes with cutting speed, find the speed for a target life, or work out your own tool-life exponent from two tests.
- **Engineered Productivity (best tool-life window)** — Find the tool life for maximum production and for minimum cost, and the cutting speeds that go with them, from your tool-change time, tool cost and machine burden rate.
- **Cost per part: current tool vs proposed tool** — Compare two tools or parameter sets on what really matters: total cost per part, parts per hour, and the tool life the new option must reach to still win.
- **Cutting forces and shear angle (orthogonal cutting)** — From a measured chip thickness and the two cutting force components, get the shear angle, friction, shear stress and specific cutting energy.
- **Surface finish: feed and nose radius** — Estimate the theoretical Ra and Rmax in turning from feed and insert nose radius, and find the largest feed that still meets a target finish.
- **Sheet metal: punching force, bending and springback** — Estimate the press force to punch or blank a part, the flat length of a bend, the smallest safe bend radius and the springback.
- **CNC cycle time and parts per shift** — Break a part cycle into cutting and non-cutting time, see how many parts a shift gives, and test how much a faster cut really helps.
- **Customer value case for a better solution** — Turn a cycle-time, tool-cost and scrap improvement into yearly savings, payback and a multi-year net present value you can show a customer.

### Engineering & quality
- **Tolerance stack-up (worst case and RSS)** — Add up the tolerances of parts in a chain to find the gap or length variation, with worst-case and statistical (RSS) results.
- **Shaft and hole fit (clearance or interference)** — Find the minimum and maximum clearance or interference between a shaft and hole and classify the fit.
- **Reliability, MTBF, MTTR and availability** — Compute failure rate, MTBF, availability and the probability a machine survives a mission time, for single items or series and parallel systems.
- **Process capability (Cp, Cpk, ppm)** — Turn your measured mean, spread and specification limits into Cp, Cpk, expected defect rate and sigma level.
- **Sample size and confidence interval** — How many parts must you measure to estimate a mean or a defect rate within a chosen margin, and what range does your sample support?
- **Engineering unit converter** — Convert length, surface speed, force, pressure, power, torque, energy and temperature, including the metric and imperial pairs used in machining.

### Operations & planning
- **Economic order quantity, reorder point and safety stock** — Find how much to order and when, so that ordering and holding costs balance and you hold enough safety stock for your service level.
- **ABC (Pareto) inventory classification** — Rank items by annual usage value and split them into A, B and C classes so effort and control go where the money is.
- **Demand forecasting (moving average and exponential smoothing)** — Forecast next period demand from history, compare methods and see which one has the lowest error.
- **Assembly line balancing** — Group tasks into workstations to meet a target output, using the largest-candidate rule, and see efficiency and idle time.
- **Project schedule: critical path (CPM and PERT)** — Find the project duration, the critical path and the slack of each activity, with optional PERT three-point estimates.
- **Break-even and make-or-buy** — Find the volume where revenue covers cost, or compare two options with different fixed and variable costs.
- **Earned value: cost and schedule performance** — Compare planned value, earned value and actual cost to get SPI, CPI and a forecast of the final cost and finish.

### Leadership & team
- **Situational leadership: choose your style** — Match your leadership style to a team member's competence and commitment on a specific task.
- **Team capacity and workload** — Compare the hours your team has with the hours your work requires, per person and overall.
- **Value of reusing knowledge (templates, playbooks, lessons)** — Estimate the hours and money saved when a team reuses a proven template or playbook instead of starting from scratch.
- **Change readiness (Kotter steps)** — Score how ready your team is for a change across the eight Kotter steps and see which gaps to close first.
- **KPI scorecard with traffic lights** — Turn a list of KPIs with targets and actuals into a one-page scorecard with weighted overall performance.

### Communication & influence
- **Story planner (StoryBrand seven parts)** — Build a clear message in seven parts, with your audience as the hero and you as the guide, and get a one-line statement you can say out loud.
- **Sticky idea checker (six principles)** — Score a message against the six principles from Made to Stick and see which one to fix first.
- **Pitch builder (four phases, 20 minutes)** — Plan a short pitch in four timed phases and build the "big idea" statement, following the structure in Pitch Anything.
- **Presentation and data-story planner** — Turn a before-and-after number into a headline people remember, then check the presentation against the course framework: hook, purpose, two to four points, summary and call to action.
- **Negotiation prep sheet (one sheet and offer ladder)** — Prepare a negotiation on one sheet and calculate a four-step offer ladder, following Never Split the Difference.
- **Influence map (stakeholders without authority)** — Map the people who can help or block a change, rank who to speak to first, and get an approach for each based on How to Win Friends and Influence People.

## Sources
Formulas and example structure follow the B.Tech Engineering Technology courseware (BITS WILP, Sem I–VII) and the engineering and machining library in the author's Drive. The communication tools follow the author's presentation-framework course documents and books in the Drive folder 12_Communication_Storytelling_and_Career. Each calculator lists its own source and basis. Default values are illustrative.

## Tests
`node tests.js` runs every calculator on its example values and checks results against hand calculations.
