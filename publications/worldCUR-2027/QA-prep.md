# WorldCUR 2027: Likely Questions and Answer Outlines

Smoke and Strife: Wind-Instrumented Fire Exposure and Social Conflict in Indonesia. All answers are drawn from `paper/main.pdf`. Section, table and backup-slide references are given for each.

## 1. Why did you choose this topic?
- Indonesia has fires and haze every year: a salient, high-frequency shock that affects daily life (§1).
- Theory doesn't say which way it should go. Pollution raises individual aggression, but haze may keep people indoors and pull police and military into fire response (§1).
- *Personal reason: in your own words (not in the paper).*

## 2. Isn't the wind just picking up seasons or regional trends?
- Next month's upwind fire does not predict this month's conflict (p = 0.985).
- Fire from a district at least 500 km away has no effect (+0.002, p = 0.80).
- Year-month fixed effects absorb national shocks.
- Province × calendar-month fixed effects leave the result significant, although the instrument is weak in that specification (F = 10.5).
- See backup B1 and §5.8.

## 3. Couldn't drought cause both fires and conflict?
- Controlling for local rainfall and temperature leaves the reduced form unchanged: −0.026 (p = 0.002) (§5.8, Appendix C.6).
- Limit: with province × year-month fixed effects the instrument has almost no power (F = 1.9), so that check neither confirms nor rules out regional shocks.

## 4. Why is the effect zero across all districts?
- 82.9% of district-months have no events.
- In proportional terms the effect is about −1% per log point regardless of conflict history, with no detectable difference across districts.
- It is only measurable in counts where conflict is common (§5.9).
- The Poisson control function and the fully instrumented lag do find small negative average effects (§5.8).

## 5. Isn't this just less reporting during haze?
- Fatal events, the hardest to miss, fall about 5% per log point (p = 0.007).
- Imprecisely recorded events do not fall (p = 0.96).
- Events from national sources fall by a similar proportion to all events.
- Limit: reporting bias cannot be fully ruled out without media-coverage data (§5.6, §6).

## 6. Is this just the Papua insurgency?
- Papua: 15 of the 85 conflict-active districts, 17% of events, 62% of state-force events.
- Without Papua: −0.020 (p = 0.041; Anderson–Rubin p = 0.081), so smaller.
- Protests still fall with other-province fire (−1.7%, p = 0.002).
- State-force events fall 10.0% (p = 0.006), mainly with same-province fire.
- See backup B2 and §5.8.

## 7. How do you know security forces are sent to fires?
- Presidential instructions (2015, 2020) direct the military (TNI) and police (Polri) to fight fires and patrol.
- Under the 2020 instruction, governors command the task forces, and the military commander and police chief are deputy commanders (§5.6).
- Limit: deployments are not observed directly. The channel is inferred from which events fall, and the same- vs other-province difference for state forces is not significant (p = 0.88).
- Next step: deployment records from BNPB and the provincial task forces (§7).

## 8. Did you measure pollution directly?
- Modeled PM2.5 (MERRA-2): upwind fire strongly predicts it (F = 41.1 for all districts, 25.7 for conflict-active ones). 10% more PM2.5 means about 8.4% fewer events (Anderson–Rubin p = 0.004).
- Satellite aerosols (MODIS MAIAC) do not respond detectably (F = 4.2). Two possible reasons:
  - only 24% of pixel-days are valid, and thick smoke is often flagged as cloud;
  - MERRA-2 builds its fire emissions from satellite fire detections.
- Treated as suggestive, not confirmed. See backup B3 and §5.10.

## 9. Why the 30% cutoff? Isn't that cherry-picking?
- The cutoffs were not chosen in advance; all four are reported.
- The estimate grows at each one: −0.020 (5%), −0.028 (10%), −0.077 (20%), −0.187 (30%).
- Grouping districts by conflict in 2015–2017, with no cutoff at all, shows the same pattern: the largest effect is in the 41 districts with six or more conflict months (−0.040, p = 0.037).
- See backup B4, §5.3 and §5.9.

## 10. Pollution studies find more crime. Why less conflict here? Why does it matter?
- The crime studies measure individual acts that need no coordination.
- ACLED events are collective or organized: protests by crowds, and violence against civilians mostly by security forces and armed groups.
- Pollution can raise individual aggression while reducing organized contention, if fire response stretches the security forces (§6).
- Haze is an acute, short shock, unlike the slow income shocks in most climate-conflict work (§6).

## Also on the guide's list: limitations and next steps
- **Limits:**
  - measurable only where conflict is common;
  - Papua contributes to the result;
  - deployments are not observed;
  - pollution is modeled (§6).
- **Next:**
  - deployment records;
  - daily pollution and conflict data;
  - a continuous ENSO index;
  - other countries such as Brazil (§7).
