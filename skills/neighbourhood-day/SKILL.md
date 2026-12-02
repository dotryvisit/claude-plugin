---
name: neighbourhood-day
description: Plan a day, a morning or an afternoon in one neighbourhood of a city with the Do Try Visit connector. Use when someone asks what to do in a neighbourhood or district, wants a walking plan around one area, or says where they're staying and asks what's nearby.
---

# Plan a day in a neighbourhood

1. Call `neighbourhood` with the city and the area as the person named them. If the area isn't found,
   the answer names the city's busiest areas: offer those, or the one that sounds closest.
2. Read the guide's `note` on the area first, when there is one: it says what the area is like.
3. Build the day from its places, in the order each section gives them:
   - a sight or two for the morning (visit);
   - somewhere to eat at midday (try);
   - something to do in the afternoon (do);
   - a café or a bar to end with.

   For more of one kind in the area, call `top_places` with that `list` and the `area`.

4. For a place where timing matters, call `place_details`: its "before you go" notes say how long a
   visit takes and when to go, where the guide covers it.
5. Link each place, and the area's page.

The answers carry no opening hours or addresses: give times of day loosely ("morning", "after
lunch") and suggest checking hours on each place's page.
