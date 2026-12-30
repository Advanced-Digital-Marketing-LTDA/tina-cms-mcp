# Agent rules

## Tests

Test core mechanics, not scenarios. Test each mechanic in isolation with invariants (rules that always hold) and metamorphic properties (change one input, check the direction of the result) over generated inputs. Never assert on one named scenario, date, seed or exact outcome. Every test must fail when its mechanic is broken.
