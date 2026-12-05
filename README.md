# Score fixtures for country-answer trivia

[Krillion Flag](https://krillionflag.org/) uses a separate ordered set of accepted countries for each clue. A public score test can use invented identifiers. Use one fixture for membership and another for the position within that set.

```js
import assert from 'node:assert/strict';

function fixtureScore(accepted, tiers, answer) {
  if (answer === null) return 0;
  const position = accepted.indexOf(answer);
  return position === -1 ? null : tiers[position];
}

assert.equal(fixtureScore(['A', 'B'], [10, 100], 'B'), 100);
assert.equal(fixtureScore(['B', 'C'], [10, 100], 'B'), 10);
assert.equal(fixtureScore(['A', 'B', 'C'], [10, 60, 100], 'B'), 60);
assert.equal(fixtureScore(['A', 'B'], [10, 100], null), 0);
assert.equal(fixtureScore(['A', 'B'], [10, 100], 'C'), null);
```

In this fixture, a null answer represents a finished round without a country and earns zero. A null score signals that the submitted identifier does not belong to the accepted set. Retain these as separate test cases when a player can retry an incorrect guess.

The project preview below shows the original welcome panel. The licensed photograph and third-party flag icons have been omitted.

![Krillion Flag welcome panel with project-original compass](cover.png)
