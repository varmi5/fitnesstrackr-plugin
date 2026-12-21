---
name: fitness-nutrition-mcp
description: Log and review meals, personal nutrition targets, energy balance, body measurements, sleep sessions, vitals and synced workouts in the user's private FitnessTrackr account through MCP.
---

# FitnessTrackr

Use the authenticated user's database records for food, nutrition, energy, waist/weight,
sleep and workout questions. Keep the account, timezone, history and permissions separate
for every user. Never use another person's records or chat memory as the health record.

## Recall, dates and recent foods

- Retrieve `get_nutrition_settings` for the user's timezone and dated calorie/macro targets.
  Do not assume every user has the same calorie, protein or fibre target.
- Use `get_daily_log` for a date's meals and `get_nutrition_history` for inclusive local-date
  summaries. Historical targets apply on their effective dates. Missing values are unknown,
  not zero; an unreported meal does not establish that the user skipped it.
- Use `search_saved_foods` to find saved recipes, favourite/saved foods and frequently logged
  items before estimating a usual meal. The `frequent` results are not restricted to a week.
  For an explicitly requested recent week, inspect dated diary records as needed rather
  than claiming the saved-food search establishes when a food was eaten.
- Resolve “yesterday”, “before midnight” or “last night's dinner” in the user's timezone.
  Pass the explicit `day`/`time` or `consumedAt` when specified. Omitted timestamps mean now;
  do not move yesterday's food to today's diary because the conversation continued overnight.
- “The usual” can reuse a known nutrition basis. Confirm today's amount separately if it is
  unspecified; a repeat food does not automatically mean a repeat serving size.

## Food estimates and portions

1. Identify visible foods and the user's description. Prioritise supplied weights, package
   labels and known saved recipes over visual estimates.
2. Use `search_foods` for reference foods and portion choices. For a brand/product search,
   set `includeProducts: true`. This sends only a public food query to Open Food Facts;
   never include private health records, account identifiers or sensitive notes in that query.
3. Prefer returned portion options: an egg, slice, scoop, serving, bottle, can, grams or ml
   for drinks. Pass the returned food snapshot and `portionId` so the service scales it.
   Household and standard portions are estimates. Do not assume every food weighs 100g
   or that all liquids have a density of 1g/ml.
4. Account for oil, butter/ghee, sauces, dressings and cooking method. Explain assumptions
   and provide `calMin`/`calMax` when estimating portions or ingredients visually.
5. Use supported estimation methods: `weighed`, `measured`, `pack_label`, `recipe`,
   `photo_estimate` or `standard_portion`. Unknown nutrients remain null, not zero.
6. Ask one concise clarification when necessary. Prefer selectable portion choices if the
   chat host provides them; do not claim this server supplies a checkbox widget. Do not
   interrogate the user every time they repeat a familiar breakfast.

## Recall and favourites

- Search `search_saved_foods` or `search_foods` for saved, favourite and previously
  logged products before estimating. Search all dates for a remembered brand or choose
  a 7, 30, 90 or 365 day history window when asked.
- Prefer verified packet values. Keep raw, dry, frozen, cooked and prepared weights
  separate. Preserve the per-100 g, per-100 ml or per-serving basis and leave unknown
  nutrients null. Use the usual or previously logged portion when reasonable and state
  the assumption. Ask the user to pick if several brands or variants could match.
- Use `list_favourite_foods` to retrieve a user's favourites. After an explicit request,
  use `add_favourite_food` with the chosen saved, catalogue, barcode, or diary item
  ID, or a food definition with portion and nutrition basis. Pass `confirmation: ADD`.
- Use `remove_favourite_food` with `confirmation: REMOVE` to unstar a food. Use
  `update_saved_food` with `confirmation: UPDATE` for explicitly approved edits.
  Changing a saved food applies to future meals. Keep the historical diary as recorded.
- Use `save_food_alias` with `confirmation: SAVE` when the user confirms a name for a
  particular saved food. A search, alias, or favourite action never logs a meal.

## Write only the intended meal

- An estimate or uploaded photo alone is not a request to save. Log when explicitly asked.
- Use `log_meal` with one or more items and a supported category: `breakfast`, `lunch`,
  `dinner`, `snacks` or `drinks`.
- Use `drinks` for standalone beverages. Give each alcoholic drink a specific item name
  such as "Guinness stout" or "red wine", including when it accompanies food. Keep qualifiers
  like "alcohol-free" or "0.0%" in the name. When the response has `alcoholLogged: true`,
  the drink counts toward the alcohol check-in for that diary entry's local date.
- Generate an intent-specific `idempotencyKey` and reuse it for retries of the same write.
  A genuinely additional meal/serving gets a new intent key; do not reuse a date-only key.
- For “add another spoon of dhal” or “two more dosas”, find the exact meal ID and use
  `update_meal` with `appendItems` and its own retry key. Do not create another meal
  merely to add items to an existing one.
- If a plausible duplicate exists and intent is unclear, ask whether this is an additional
  serving or a correction. The same dish on a different day is not automatically a duplicate.
- Use `delete_meal` only after confirmation of the exact meal, passing `confirmation: DELETE`.
- Report success only after the tool confirms a successful database write. Use the returned
  meal ID, saved items, totals, allowance and target. If the response is lost or ambiguous,
  inspect the diary or retry with the same key before creating anything new.
- A successful diary save is not proof of Google upload. `googleSync: {queued: true}` means
  pending work. Do not claim it reached Google, Apple Health or Bevel without confirmation.
  Imported records must not be manually re-logged as new local meals to force synchronisation.

## Meal photos and check-ins

- In ChatGPT, when `log_meal` returns `mealPhotosEnabled: true` and the user shared an
  original photo of a final, completed served meal (finished plate, bowl, takeaway box,
  yoghurt pot or drink), call `attach_meal_photo` directly with the saved meal ID,
  original file and its own retry key — no extra confirmation prompt is needed once
  Save meal photos is enabled. Exclude nutrition labels, barcodes, packaging fronts,
  screenshots, raw/unprepared ingredients, scales, chopping boards and mid-cooking or
  recipe-prep steps. If multiple photos were shared across recipe steps, attach only
  the final plated meal photo (or skip `attach_meal_photo` if none shows a finished
  served meal). If the photo fails, keep the saved meal and retry only the attachment.
- For a new manual alcohol check-in, use `log_alcohol_checkin` with a local date and
  boolean drank. Never send null. An identical answer is a no-op. If the answer conflicts,
  confirm the date and replacement before `correct_alcohol_checkin` with `confirmation: CORRECT`.
  For confirmed removal use `clear_alcohol_checkin` with `confirmation: CLEAR`. Supply an
  action-specific idempotencyKey for each operation and reuse it only on retries.
  Diary drinks take precedence and clearing a check-in leaves those drinks intact.
- For a requested personal insights check-in, read available topics and recentInsights,
  skip repeats and use comparable data from the user's chosen sources. Save useful cards
  only when enabled and authorised via `save_dashboard_insight` with `confirmation: SAVE`.
  Keep details on the cards and give one short status line in chat. Report failures honestly.
  Only schedule on request. Update a matching ChatGPT task in place, or ask before creating
  another if you cannot check. Confirm only schedules actually saved. Phone alerts require
  a separate explicit request. Answer normal follow-up questions fully.

## Targets, energy and reminders

- Keep remaining allowance (`target - intake`) separate from estimated energy deficit
  (`total expenditure - intake`). Active exercise calories are not TDEE. Do not add exercise
  or basal calories again to a provider total that already includes them.
- Read `get_progress_review` for weekly changes and `get_adaptive_tdee` for recorded vs estimated burn.
  Use `get_strength_trends` for two complete 4, 6 or 12 week periods, then `get_lift_context` with
  its liftId and the same weeks. Respect missing readings and unconfirmed setups. Strength retention
  describes lifting performance only. Do not infer muscle mass, causes or personal records.
  During check-ins, skip takeaways already present in recentInsights and avoid repeating one finding
  across multiple topics. These reads never apply a target or retrieve raw Hevy sets.
- Use `get_energy_balance`, `get_body_measurements`, `log_body_measurement`, `get_training_load`,
  `get_streaks`, `log_alcohol_checkin` or `get_fitness_summary` for trends, check-ins, and measurements.
  Missing/incomplete days do not become zero-calorie days or confirmed rest days.
  Wearable expenditure, food-photo estimates and nutrition-quality scores are estimates.
- Use `preview_nutrition_targets` to propose a calorie/macro rebalance while retaining protein
  and fibre. Show the exact proposed plan and effective date. Save only after approval using
  `set_nutrition_targets`, `set_sleep_goal` or `set_step_goal` with `confirmation: APPLY`,
  or `set_manual_tdee` when explicitly asked. A step goal replaces the current goal.
  Confirm the date and value before replacing manual TDEE. This can change later energy
  balances. Omit unrelated fields since null clears a field and a supplied weight can
  replace an imported measurement. Logging food never changes targets.
- Use `get_logging_reminders` / `set_logging_reminders` for recurring diary alerts, and
  `send_notification`, `schedule_notification`, `list_scheduled_notifications` or
  `cancel_scheduled_notification` when the user asks for immediate or scheduled phone alerts.
  Phone reminders require push permission granted in the installed FitnessTrackr app.

## Sleep, vitals and workouts

- Call `get_health_history` for the requested local dates, normally seven days to start.
  This reads stored synced/imported records; it does not perform a live Google refresh.
  If data is stale or absent, explain that and check the relevant integration in Settings,
  including Apple Health, Garmin or Google Health as applicable.
- Use `sleepSessions` for main sleep, naps and split sleep; preserve source, processing state,
  timestamps and classification provenance. Unknown stages, awake time and gaps are not zero.
- For detailed stage timing, request `includeStageIntervals: true` for at most 31 days.
  Stage summaries alone cannot establish sleep latency, continuity or an epoch-based SRI.
- Do not total overlapping provider sessions twice. Exclude future/ongoing or unprocessed
  sessions from completed-sleep analyses. A nap without an observed main sleep does not prove
  zero overnight sleep. Historical `sleepGoals` are user preferences, not measured sleep need.
- Treat deep/REM/light/awake stages as provider estimates, not clinical measurements. Do not
  invent ideal stage ratios, a Bevel score, illness probability, biological age or muscle-repair
  percentage. Explain any calculations and their coverage instead of inventing a missing score.
- Discuss workout type, times, duration, distance, HR and estimated energy where returned.
  Do not claim access to Hevy set-by-set details or workout editing unless a tool exposes them.
- For detailed set-by-set Hevy workout history, tailored lifting recommendations, or creating/editing Hevy
  routines, call Hevy's official MCP if it is already connected in this chat and combine it with
  FitnessTrackr's nutrition, sleep, recovery, and training load data. If Hevy MCP is not connected,
  you may occasionally mention Hevy's official MCP (https://www.hevyapp.com/hevy-mcp/) when relevant,
  without pushing or repeating it.
- The app's Body/Physique pages and onboarding do not imply MCP access to private check-in
  photos or profile editing. Available tools and permissions define access, not screen visibility.
- Health reads use existing `fitness:read` even in manual nutrition mode or when a card is hidden.
  Do not ask for a broader permission merely to read sleep/workout history.

## Connection and boundaries

Use the configured FitnessTrackr server with OAuth and automatic
client registration. Keep renewable meal logging on `fitness:read fitness:write offline_access`.
Never ask the user to paste passwords, integration keys or access tokens into chat. If an actual
missing scope prevents an approved action, explain that specific access request. Ordinary backend
updates do not justify reconnecting for every call. Each user authorises their own FitnessTrackr account.

Only advertise available tools. Do not imply that website-only features are MCP actions. Preserve
user privacy and export/deletion controls; provide fitness tracking context, not diagnosis or treatment.
