# Where household rules are hard-coded today

Ticket: "02 · Where are household rules hard-coded today?" (store id 8862e095).
Facts only, no recommendation on which become household preferences.
Method: read the repo's own files (`config/`, `app/`, `routes/`, `database/`, `resources/views/`, `DECISIONS.md`). Line numbers are from branch base `0373425`. "What it controls" names the feature that reads the value. The search was a keyword and constant sweep (`private const`, minute/ingredient/servings/slot/weekday terms), not a proof that nothing else exists.

Nothing in the database holds a household-level setting today. The only household-editable stores are `youtube_channels` (ChannelSettings page) and `brain_notes` (synced from the vault). Everything below is code, config or a prompt string.

## 1. Weeknight caps and whole-food bias (DECISIONS.md #6)

The rule "total time <= 30 min AND <= 10 ingredients, whole-food-leaning" is written out in prose in two scheduled-lane prompts and as a numeric constant in a third place. There is no shared value, so a change means editing each.

| Where | Current value | What it controls |
|---|---|---|
| `DECISIONS.md:9` (#6) | total time <= 30 min AND <= 10 ingredients, whole-food-leaning bias | The origin decision; docs only |
| `app/Discovery/AnthropicDriver.php:83-86` (scheduled brief) | "Total time (prep_minutes + cook_minutes) must be 30 minutes or less"; "10 ingredients or fewer"; "Whole-food-leaning: minimally processed ingredients over packaged or ultra-processed ones" | Claude recipe discovery (`recipes:discover`, AnthropicDriver lane) |
| `app/Actions/Discovery/ClassifyDiscoveredVideos.php:106-109` (scheduled criteria) | Same three bullets, used to score a video 0-100 | YouTube video pre-filter; the score orders survivors in `app/Discovery/YouTubeDriver.php:44` |
| `app/Discovery/AnthropicDriver.php:28` `LONG_RECIPE_MINUTES` | 30 | Builds the "recipes over 30 minutes total" rejection theme (`:200-203`) that is fed back into the discovery prompt. Comment says "matches DECISIONS.md #6" |
| `app/Discovery/AnthropicDriver.php:77-78` (request brief) | Caps explicitly removed: "NO time limit and NO ingredient limit"; whole-food kept as "where the dish allows it" | On-demand request lane (`discoverFor`) |
| `app/Actions/Discovery/ClassifyDiscoveredVideos.php:103` (request criteria) | Prose names the caps ("30 minutes, 10 ingredients") as NOT applying | Request-lane video scoring |

Other mentions, comment or doc only (no behavior): `config/mealboard.php:30-31`, `app/Models/RecipeRequest.php:14`, `app/Actions/Discovery/ClassifyDiscoveredVideos.php:31-38`, `app/Discovery/AnthropicDriver.php:46-48,59-63`, `app/Discovery/YouTubeDriver.php:36-38`.

Not enforced in code: `app/Discovery/CandidateValidator.php:33-37` only checks that `prep_minutes`, `cook_minutes` and `servings` are numeric. The caps live only in what the model is told; no code compares a returned candidate against 30 or 10. `app/Discovery/TheMealDbDriver.php:49-50` returns `prep_minutes`/`cook_minutes` of 0 ("unknown"), so that lane is not bound by the caps at all.

Two other places use 30 for unrelated reasons (not the cap): `app/Livewire/PlanBuilder.php:225` `limit(30)` (recipe picker result count) and the "30-minute gap" in the comment at `app/Actions/Planning/AutoFillWeek.php:42-46`.

## 2. Discovery cadence and volume (DECISIONS.md #1)

| Where | Current value | What it controls |
|---|---|---|
| `DECISIONS.md:5` (#1) | DAILY, 3 candidates per run | Origin decision |
| `config/mealboard.php:20` `cadence` | `'daily'` | Not read by any code: no `config('mealboard.cadence')` consumer exists (checked with `rg`); the schedule below is hard-coded separately |
| `routes/console.php:57-58` | `Schedule::command('recipes:discover')->dailyAt('05:30')` | Real cadence and time of day of discovery |
| `config/mealboard.php:22` `candidates_per_run` | `3` | Read at `app/Actions/Discovery/RunDiscovery.php:20`; passed to every driver as `$n` |
| `config/mealboard.php:55-59` `drivers` | AnthropicDriver, YouTubeDriver, TheMealDbDriver | Which sources run; each is asked for `candidates_per_run`, so a run can yield up to 3 per driver (comment `config/mealboard.php:14-17`) |
| `routes/console.php:47-48` | `brain:sync` `dailyAt('05:15')` | Pulls vault preference notes 15 min before discovery |
| `routes/console.php:65-66` | `meals:publish-today` `dailyAt('00:10')` | Nightly today.md refresh |
| `config/mealboard.php:38` `request_search_results` | `12` | YouTube hits fetched per on-demand request (`app/Actions/Discovery/RunRequest.php:88`) |
| `config/mealboard.php:40` `request_candidates_per_lane` | `3` | Cap per lane on a request (`RunRequest.php:97,118`) |
| `app/Livewire/RecipeRequester.php:51` | `limit(5)` | Recent requests listed on the request page |
| `app/Discovery/ClaudeCli.php:17-18` | `--model sonnet`, timeout 600 s | Model and timeout for every claude call (DECISIONS.md #2) |
| `app/Actions/Discovery/ExtractRecipeFromVideo.php:66` / `app/Actions/Discovery/SearchYouTube.php:42` | timeouts 120 s / 180 s | Transcript fetch / yt-dlp search |

Duplication: cadence is stated in `DECISIONS.md:5`, `config/mealboard.php:14,20`, `routes/console.php:54`, and enacted only at `routes/console.php:58`. Volume "3" appears as `candidates_per_run` and again as `request_candidates_per_lane`, configured separately.

## 3. Discovery tuning constants (taste and de-duplication)

| Where | Value | What it controls |
|---|---|---|
| `app/Discovery/AnthropicDriver.php:22` `REJECTION_THEME_MIN` | 2 | Rejected recipes needed before a theme is reported (DECISIONS.md #3) |
| `AnthropicDriver.php:25` `REJECTION_THEME_CAP` | 8 | Max rejection-theme lines in the prompt |
| `AnthropicDriver.php:31` `BRAIN_NOTES_CHAR_CAP` | 1500 | Max chars of synced vault notes in the prompt |
| `AnthropicDriver.php:151` | "skipped N% of logged opportunities, favor very fast <slot> recipes" | Prompt text generated from slot skip rates |
| `app/Actions/Discovery/ClassifyDiscoveredVideos.php:22` `HISTORY_CAP` | 20 | Past approve/reject verdicts shown to the video classifier |
| `ClassifyDiscoveredVideos.php:117` (prompt) | not_recipe = "kitchen tours, gear reviews, vlogs, restaurant visits, or multi-hour projects" | Video classification |
| `app/Discovery/NearDuplicateFilter.php:15` / `:18` | edit distance <= 3, similarity >= 85% | Near-duplicate title test against known and rejected titles |
| `config/mealboard.php:140-142` `brain_files` | `wiki/concepts/food-preferences.md` | The one vault note whose text becomes taste lines |
| `config/mealboard.php:138` `brain_repo` | `wge123/second-brain-vault` (env override) | Where those notes come from |
| `app/Actions/Planning/ComputeTasteProfile.php:18` `MIN_DATA_POINTS` | 2 | Data points for a cuisine/tag/ingredient/slot to count |
| `:21` `APPROVED_RATING` / `:24` `REJECTED_RATING` | 4.0 / 1.5 | Approve/reject mapped onto the 1-5 rating scale |
| `:27` `FAVORED_MIN_AVG` | 3.5 | Average needed to be "favored" |
| `:30` `TOP_LIMIT` / `:33` `INGREDIENT_LIMIT` | 5 / 8 | Caps on favored cuisines/tags, and ingredient lists |
| `:36` `HIGH_RATING` / `:39` `LOW_RATING` | 4 / 2 | Rating thresholds for liked and disliked meals |
| `:42` `DISPROPORTION_RATIO` | 2.0 | Rate ratio for favored/avoided ingredients |
| `:45` `SKIP_THRESHOLD` | 0.5 | Skip rate above which a slot is a "pattern" |

`ComputeTasteProfile` output is read by `AutoFillWeek` (boosts), `AnthropicDriver::tasteProfile` (prompt) and `app/Livewire/PlanBuilder.php:168-169` (breakfast-skip banner).

## 4. Default servings

| Where | Value | What it controls |
|---|---|---|
| `app/Discovery/TheMealDbDriver.php:51` | `'servings' => 4` | Servings stamped on every TheMealDB candidate (the API has none) |
| `app/Livewire/Concerns/InteractsWithRecipeForm.php:29` | `?int $servings = null` (no default); `:51` `required\|integer\|min:1` | Manual recipe form: the household must type it; minimum 1 |
| `database/migrations/2026_07_18_231552_create_recipes_table.php:21` | `unsignedSmallInteger('servings')`, no default | Column |
| `AnthropicDriver.php:107`, `ExtractRecipeFromVideo.php:148` | `"servings": integer` | Prompts ask the model to choose; no household size is given to the model |
| `database/seeders/RecipeSeeder.php` (lines 78, 98, 119, 140, 161, 183, 205, 227, 248, 269) | 2, 2, 2, 3, 4, 4, 4, 2, 2, 6 | Seed recipes' servings |
| `database/factories/RecipeFactory.php:31` | random 1-8 | Tests only |

There is no household-size value anywhere. `BuildShoppingList` never scales quantities by servings; it sums recipe quantities as written (unit families at `app/Actions/Planning/BuildShoppingList.php:23-27`). The comment at `app/Livewire/MealLogControls.php:19` calls the household "a two-person" one; `database/seeders/UserSeeder.php:12-20` seeds two members (Willem, Partner).

## 5. Meal types and slots

| Where | Value | What it controls |
|---|---|---|
| `app/Enums/MealType.php:7-10` | breakfast, lunch, dinner, any | Recipe classification; validated in `CandidateValidator.php:29`; `any` fits every slot |
| `app/Enums/MealSlot.php:7-9` | breakfast, lunch, dinner | Plan slots (no snack or dessert). Read by `AutoFillWeek.php:82,106`, `PlanBuilder.php:115,159`, `DailyCatchUp.php:23`, `Insights.php:47`, `PublishMealsMarkdown.php:99,123,142`, `Api/PlanController.php:41` |
| `AnthropicDriver.php:104`, `ExtractRecipeFromVideo.php:145` | `"breakfast" \| "lunch" \| "dinner" \| "any"` | Meal types the model may return (a string copy of the enum values in two prompts) |
| `app/Http/Controllers/Api/PlanController.php:20-24` `SLOT_TIMES` | breakfast 08:00-09:00, lunch 12:00-13:00, dinner 18:00-19:00 | iCal event times |
| `app/Actions/Planning/PublishMealsMarkdown.php:92` | header `\| Day \| Breakfast \| Lunch \| Dinner \|` | Vault markdown grid (string copy of the slots) |
| `resources/views/livewire/recipe-approval.blade.php:16`, `recipe-library.blade.php:65` | emoji per meal type | Display |
| `app/Livewire/RecipeCreate.php:32` | default meal type `any` | New-recipe form |

Slot-to-type matching (`meal_type == slot OR any`) is written separately at `AutoFillWeek.php:86-87`, `PlanBuilder.php:121-122` and `:222`.

## 6. Which days the plan covers

The plan is Mon-Fri; Saturday and Sunday are never planned. The rule is repeated, not centralized:

- `app/Actions/Planning/AutoFillWeek.php:21` `WEEKDAYS = 5`
- `app/Livewire/PlanBuilder.php:207` `range(0, 4)`; `:47` next plan starts on Monday (`startOfWeek(MONDAY)->addWeek()`); `:180` "the week" runs through Sunday for the can-complete check
- `app/Actions/Planning/PublishMealsMarkdown.php:96` `range(0, 4)`, `:163` `addDays(4)`, `:48` Monday week start
- `app/Http/Controllers/Api/PlanController.php:38` `range(0, 4)`
- `app/Mcp/McpServer.php:237` `range(0, 4)`
- `app/Models/MealPlan.php:75-76` Monday week start for staleness
- `app/Console/Commands/WalmartPushList.php:16` "a Monday"
- `app/Livewire/Insights.php:48` lists all seven weekdays for ate-rates

Timezone: `config/app.php:68` `'timezone' => 'UTC'`.

## 7. Planning (auto-fill) scoring

All in `app/Actions/Planning/AutoFillWeek.php`:

| Line | Constant | Value | Controls |
|---|---|---|---|
| 24 | `UNRATED_SCORE` | 2.5 | Score for never-rated recipes |
| 27 | `RECENT_PENALTY` | 2.0 | Penalty if planned in the prior window |
| 30 | `RECENT_DAYS` | 14 | Look-back window in days |
| 33 | `JITTER_MAX` | 0.25 | Random tie-break |
| 36 / 39 | `CUISINE_BOOST` / `TAG_BOOST` | 0.5 / 0.25 | Boost for favored cuisine / tag |
| 46 | `SKIP_MINUTES_PENALTY` | 0.02 per minute | Prefer quicker breakfasts when breakfasts are often skipped |
| 137-146 | no-repeat rule | least-used recipe first | Within-week repeat behavior |

## 8. Pantry staples and ingredient taxonomy

| Where | Value | What it controls |
|---|---|---|
| `database/migrations/2026_07_18_231553_create_ingredients_table.php:15` | `is_pantry_staple` boolean, default false | Per-ingredient flag (data, not a rule) |
| `app/Actions/Recipes/SyncRecipeIngredients.php:24` | new ingredients get category `Other`, staple `false` | Every ingredient created from a recipe form or discovery candidate starts as a non-staple |
| `database/seeders/RecipeSeeder.php` (e.g. `:87,108,129,147,171,172,194,216,234,257,279,280`) | Flag set per seed row: staple = salt, olive oil, soy sauce; not staple = honey, rolled oats, peanut butter, canned tomatoes, garam masala, rice, spaghetti | The only place a staple list is written down; it exists only as seed data |
| `resources/views/livewire/shopping-list.blade.php:28` + `app/Livewire/ShoppingList.php:22` | "Include pantry staples" toggle, default `false` (off) | Shopping list hides staples by default; per page-load, not persisted |
| `app/Actions/Planning/BuildShoppingList.php:48,60` | `$includeStaples = false` | Excludes staples from lines; `:70-97` also excludes them from `buy_list` |
| `app/Mcp/McpServer.php:327` | tool description: buy_list leaves out pantry staples | MCP `get_current_shopping_list` consumer behavior |
| `app/Enums/IngredientCategory.php:7-13` | produce, meat, dairy, pantry, frozen, bakery, other | Store-category grouping on the shopping list |
| `app/Enums/Unit.php:7-16` | g, kg, ml, l, tsp, tbsp, cup, oz, lb, count | Allowed units (metric and US mixed) |
| `BuildShoppingList.php:23-27` `FAMILIES` | spoon: tsp 1, tbsp 3, cup 48; mass g/kg; volume ml/l | Unit merging on the list |
| `app/Actions/Recipes/ParsePastedIngredients.php:14-26` `UNIT_ALIASES`, `:33` `PREP_WORDS` | alias maps | Pasted-ingredient parsing |
| `AnthropicDriver.php:114`, `ExtractRecipeFromVideo.php:155` | "Allowed ingredient units: g, kg, ml, l, tsp, tbsp, cup, oz, lb, count" | Prompt copy of the Unit enum (`app/Actions/Recipes/ParsePastedRecipeWithAi.php:97` builds it from a variable) |

Duplication: the unit list exists as the `Unit` enum, `UNIT_ALIASES`, and two hand-typed prompt strings.

## 9. Retailer and shopping

| Where | Value | What it controls |
|---|---|---|
| `app/Actions/Planning/BuildShoppingList.php:21` | `https://www.walmart.com/search?q=` | Search link on each list line |
| `app/Support/WalmartCartLink.php:19` | `affil.walmart.com/cart/addToCart?items=` | Cart link |
| `config/mealboard.php:134-136` | `chrome_profile`, `walmart_list_url` (env, required) | Walmart list push |
| `app/Walmart/ChromeListBrowser.php:25-31` | UI selectors and text | Walmart page driving |

## 10. Other hard-coded household facts

| Where | Value | What it controls |
|---|---|---|
| `database/seeders/UserSeeder.php:12-20` | Two accounts: Willem, Partner (`@example.com`) | Seeded household members |
| `config/mealboard.php:84` | `yt_python` default `/Users/willem/Developer/Personal/yt2md/venv/bin/python3` | Machine path (not a taste) |
| `config/mealboard.php:158` | `job_notify_fail` default under `/Users/willem/...` | Machine path (not a taste) |
| `app/Livewire/MealLogControls.php:58` | rating 1-5 | Rating scale (the 1-5 mapping in `ComputeTasteProfile.php:21,24,27` assumes it) |
| `app/Livewire/Insights.php:25` | `TOP_RECIPES_LIMIT = 10` | Top recipes shown |
| `DECISIONS.md` #9, `CandidateValidator.php:72-75`, migration `2026_07_21_150000_make_recipes_source_url_required.php` | Every recipe needs an http(s) source_url | Sourcing rule, enforced at form, validator and DB |
| `AnthropicDriver.php:116`, `:255-267` | Cited URL must not return 404/410; HEAD timeout 5 s | Hallucination guard |
| (none) | No YouTube channel seed; the channel list is a DB table edited at `app/Livewire/ChannelSettings.php` | Already household-editable (DECISIONS.md #5) |

## 11. Where the same rule is duplicated (summary)

- **Weeknight caps and whole-food bias:** `AnthropicDriver.php:83-86`, `ClassifyDiscoveredVideos.php:106-109`, the `30` constant at `AnthropicDriver.php:28`, plus "the caps do not apply" prose in two request-lane prompts (`AnthropicDriver.php:77`, `ClassifyDiscoveredVideos.php:103`). Five sites, no shared value.
- **Discovery cadence:** `config/mealboard.php:20` (unread) versus `routes/console.php:58` (actual).
- **Candidate volume:** `candidates_per_run` and `request_candidates_per_lane`, both `3`, set separately.
- **Meal types and slots:** enum values repeated as strings in two prompts, the markdown header, the iCal times and the view emoji maps.
- **Mon-Fri:** `WEEKDAYS`/`range(0, 4)` at five sites across planning, API, MCP and publishing.
- **Allowed units:** `Unit` enum, `UNIT_ALIASES`, two hand-typed prompt lists.
- **Slot/meal-type matching:** three separate `meal_type in (slot, any)` queries.
