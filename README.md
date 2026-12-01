# Classification: Ranking Is Not Calibration

## Objective

I wanted to show that a model can rank loans well by risk and still give default probabilities that are wrong, and to measure and fix that gap.

## Methodology

- Simulated 8,000 loans from a default model I specified, so the true default probabilities were known.
- Fitted a logistic regression and a random forest, and compared them on AUC and on the range of their predicted probabilities.
- Grew the random forest again on a balanced sample, then compared its average predicted default rate with the true default rate.
- Fitted Platt scaling on held-out rows to recalibrate the balanced forest, then compared Brier score and AUC on the evaluation rows before and after.
- Priced the miscalibration by treating a missed default as costing 8 times as much as a false alarm, and worked out the cost per 1,000 decisions.
- Wrote my own expected calibration error (ECE) function and applied it to the forest before and after Platt scaling.
- Built a module that reports discrimination and calibration as separate results, so a good AUC can't hide bad probabilities.

## Key Findings

- **The two models ranked loans about equally well.** The logistic regression had an AUC of 0.8389 and the random forest 0.8232. But the forest's predicted probabilities never went above 0.735, so its scores did not work as probabilities.
- **Balancing the sample made the probabilities worse but not the ranking.** The balanced forest had an AUC of 0.8249, but its mean predicted default rate was 38.8% when the true rate was 13.3%.
- **Platt scaling fixed the probabilities and kept the ranking.** On the evaluation rows the Brier score fell from 0.1710 to 0.0930, and AUC did not change.
- **Bad calibration costs money.** With a missed default costing 8 times a false alarm, decisions based on the miscalibrated probabilities cost 791.7 per 1,000 decisions, against 508.3 once the probabilities were calibrated.
- **ECE shows the same problem.** My expected calibration error was 0.2613 for the raw forest and 0.0242 after Platt scaling.
- **The main lesson:** AUC only measures ranking. It says nothing about whether a predicted 20% means 20%. I now check discrimination and calibration separately, and the module I shipped reports both.

