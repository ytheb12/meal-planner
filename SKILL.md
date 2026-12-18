---
name: meal-planner
description: Plans a week of meals and a clean no duplicate grocery list from my dietary rules and what's in the fridge. Use when I ask for meal prep, meal plan, weekly menu, or grocery list.
---

# Meal Planner

1. Read `preferences.md` (diet goals, dietary restrictions such as no beef, no pork, vegetarian or halal, allergies, likes such as curry, pasta or ramen, dislikes, budget, cooking time, meal variety). If `preferences.md` does not exist, make one and ask for these details and save them. For meal variety ask: "Do you want a different meal every day, or are you happy to eat the same meal for several days?" If the same meal, ask how many days in a row. If they want both high variety and low cooking time, ask which matters more.
   Also ask: "Do you want to track macros?" If yes and no macro targets are saved, ask for weight, height, age, sex, activity level and goal. Estimate daily calories with Mifflin-St Jeor, adjust for the goal (15-25% deficit for fat loss), set protein at 1.6-2.2 g/kg, and save the targets in `preferences.md`. On later runs ask if their weight has changed. Never set calories below a safe minimum; suggest a doctor or dietitian for extreme goals.
2. Ask what is currently in the fridge, freezer and pantry, and the number of people being served for the next 7 days, if I have not given the details. Ask it as a plain question: do not mention staples or assumptions already saved in `preferences.md` (for example "I'll assume rice and spices"). Just use them silently when planning.
3. Plan 7 days of lunch and dinners using the meal variety preference: pick the fewest distinct recipes that fit it and batch cook them. Base the recipes on their likes where they fit the diet and restrictions. Cooked food keeps 3-4 days in the fridge, so freeze portions beyond day 3. Avoid single use ingredient recipes (for example miso paste), use common ingredients which can be easily found and reuse them across meals to avoid waste.
4. Output:

- A table: day | meals | main ingredients | prep time
- If macros are tracked: per-serve calories, protein, carbs and fat in the table, labelled as estimates from typical ingredient values, plus a daily total against their target. Size portions to hit the target.
- A batch cooking line: what to cook, total time, and which portions to freeze
- A grocery list grouped by the standard supermarket sections (meat & seafood, dairy & eggs, fruit & veg, frozen, canned & pantry, bakery, other), with fridge items already subtracted and duplicates merged. End with an estimated total, and say it is an estimate from typical prices, not live store prices, and compare it to their budget.

5. Keep quantities realistic for the number of people being served.
