# meal-planner

A Claude skill that plans a week of meals and a clean grocery list from your dietary rules and what's in your fridge.

## What it does

- Saves your preferences once in `preferences.md`: diet goals, restrictions, allergies, likes and dislikes, budget, cooking time and servings.
- Asks what's in your fridge, freezer and pantry, and how many people you're feeding.
- Asks how many days in a row you're happy to eat the same meal, then picks the fewest recipes that fit and batch cooks them. Portions beyond day 3 are frozen.
- Plans 7 days of lunches and dinners using common, reusable ingredients.
- Optionally tracks macros: set targets from your stats and goal, and portions are sized to hit them.

## Output

- A plan table: day, meals, main ingredients, prep time (plus estimated macros if tracked)
- A batch cooking line: what to cook, total time, what to freeze
- One grocery list sorted by supermarket section, fridge items already subtracted and duplicates merged, with an estimated total compared to your budget (estimated from typical prices, not live store prices)

## Install

Copy this folder to `~/.claude/skills/meal-planner/`, then ask Claude for a meal plan, weekly menu, meal prep or grocery list.

## Files

- `SKILL.md`: the skill instructions
- `preferences.md`: your saved preferences (created on first run; keep your own private)
