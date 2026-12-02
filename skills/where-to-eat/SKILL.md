---
name: where-to-eat
description: Suggest where to eat or drink in a city from the Do Try Visit connector's rankings. Use when someone asks where to eat, for a restaurant, café, bar or bakery, or what a city's food is like, in a city or in one of its neighbourhoods.
---

# Where to eat in a city

1. Call `top_places` with the city as the person named it and a `list`:
   - `try` when they ask about food and drink in general;
   - `restaurants`, `cafes`, `sweets` (sweet shops and bakeries) or `bars` when they name one;
   - add `area` when they name a neighbourhood, or the one they're staying in.

   Five places is the default; ask for up to ten when they want a longer list.

2. The answer says first when the city it chose was in doubt. If another covered city has that name
   and the person meant it, ask again with its country ("Granada, Nicaragua"). If the city isn't
   covered, offer the covered cities the answer names, or call `find_city` with the country.
3. For a cuisine ("ramen", "tapas"), list `restaurants` and keep the places whose `what` names that
   food. If none of them does, say so rather than stretching the list.
4. Give the places in the order the answer has them, each with what it is, its area and its reason
   when it has one, and its link. Link the whole list too.
5. When they want more on one place, call `place_details` for where it stands and what the city's
   guide says about it.

The answers carry no ratings, review counts, opening hours or addresses. Don't present any you know
from elsewhere as part of them, and suggest checking a place's hours on its page before going.
