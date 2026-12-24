# Set Cover Blitz: Minimum Subsets in Least CPU

Exact minimum set cover in pure Python (standard library only, no network).
Each instance is solved with integer bitmasks: dominated subsets are dropped,
elements are renumbered so the rarest carries the highest bit, a packing plus
capacity lower bound and a greedy/beam upper bound bracket the answer, and an
iterative-deepening depth-first search with a packing bound and failed-state
memoisation proves the minimum (or reports -1 when an element is in no subset).

![make.fun](https://make.fun/badge/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499.svg)
![rank](https://make.fun/badge/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499/huttey/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499/rank.svg)
![reward](https://make.fun/badge/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499/huttey/u-bryanphan-set-cover-blitz-minimum-subsets-in-least-bce0e499/reward.svg)

Referral: https://make.fun/r/rsq9xkyh
