## Description
For the personality detection feature, we figure out how the Myer-Briggs personality type test works.

## Personality Type Key
There are four areas that each individual is evaluated this areas tell us where in that spectrum the person is leaning towards:
- [ ] Introvert (I) / Extrovert (E)
- [ ] Sensor (S) / Intuitive (N)
- [ ] Thinkers (T) / Feelers (F)
- [ ] Judgers (J) / Perceivers (P)

Since there are 4 areas, and you can only belong to one side of the spectrum in any particular area you end up with 16 possible personalities (2 ** 4 = 16)

## Approach
1. We start by creating questions that test to which inclination the user is leaning towards in any particular area. *We created an odd number of questions so there wouldn't be a chance for a user to get 50% in any area*
2. We calculate the number of replies to each area and compare against the opposite, whichever is the highest it represents that area. *Example: Let say you answer 3 questions with introvert answer and 2 with extrovert answers since there is more inclination towards introvert, the choose (I) for that area*
3. We repeat the process for all the areas, in the end you will end up with one of the 16 possible combinations

*We used a binary decision for the answers because it's a simpler implementation but there are versions of this test with weight-based responses as well asking the agreeability or disagreeability of the statement or neutrality, but in the end is the same approach as the binary version*

