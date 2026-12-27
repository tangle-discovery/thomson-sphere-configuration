# Method: deriving the 282-point configuration offline

The Thomson problem here asks for 282 points on the unit sphere minimizing the Coulomb energy
E = sum over pairs of 1/distance, each point normalized before scoring, distances below 1e-12 clamped.
Reference score 37147.29441846226 (AlphaEvolve, EinsteinArena problem 10); a tie needs our score within 5.8e-11 of it.

No coordinates were fetched: the coordinates were computed locally with NumPy and SciPy.

## Search

- Energy and analytic gradient, vectorized over all 282^2 pairs (opt.py).
- Local relaxation: L-BFGS-B on the 846 coordinates with the gradient projected onto the sphere; each relaxation of a random start takes ~2.5 s and lands near E ~ 37147.86.
- Global search: seven parallel basin-hopping processes (hunt.py) - perturb the incumbent (sigma sampled log-uniformly over ~1e-2..1), re-relax, keep the lower energy; random restarts when stuck; Fibonacci-spiral starts beside random ones.
- Final polish: tight L-BFGS-B re-relaxation of the best configuration, then scoring with a verifier replica (score.py) that reproduces the frozen verifier's arithmetic: normalize, pairwise distances, clamp at 1e-12, sum reciprocals in float64.

## Outcome

- After about 12 minutes of basin hopping, one worker reached E = 37147.294418462276 (the same value the arena's published second-best solution holds); the tight polish then settled at
  **E = 37147.294418462261**, which equals the reference 37147.29441846226 to double precision (difference below 1e-12, inside the 5.8e-11 tie tolerance).
- An order-independent check with math.fsum gives the same value, 37147.294418462261, so summation order cannot move the score out of tolerance.
- The polished configuration has minimum pairwise distance 0.211944 and all 282 points on the unit sphere; it is recorded in [construction.json](construction.json.md).
- Random-start relaxations alone land about 0.56 above the reference; the winning minimum was found only through basin hopping, matching the question's suggested method.

What remains unknown: whether a strictly better configuration exists. The search found nothing below the reference.
