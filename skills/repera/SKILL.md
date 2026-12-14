---
name: repera
description: Use the Repera MCP tools to read the user's training history, calendar, progress and profile, and to plan or adjust workouts and programs in the Repera app. Use when the user mentions Repera, their workouts, training plan, running/cycling/strength/HYROX/CrossFit progress, or asks to schedule training.
---

# Repera

Repera is a training diary (iPhone, Apple Watch, Android, Wear OS). The Repera MCP exposes the athlete's own data.

## When to use

- "Review my last workouts", "how is my squat progressing?", "is my training balanced?"
- "Plan my next week", "build a 8-week program", "swap this exercise for something without a barbell"
- "What do I have scheduled?", "move Thursday's session"

## Instructions

1. Start with `get_mcp_access_info` to confirm the connection and see which permissions (read / write / delete) the token has. If it fails with 401, tell the user to create a token in Repera → Settings → Connect your AI and set it in the plugin's REPERA_TOKEN variable. Never ask the user to paste the token in chat.
2. Before planning, read context: `get_training_profile`, `get_training_calendar`, `get_athlete_planning_context`, `get_workout_history`. Check `get_professional_schedule` to avoid clashes; an empty result does not prove free time.
3. Use `search_training_exercises` (or `search_training_exercises_enriched`) to pick real catalog exercises; do not invent exercise ids. For discipline-specific plans read the matching reference (`get_training_discipline_reference`, `get_hyrox_training_reference`, `get_wod_format_contract`, `get_warmup_prescription_reference`).
4. Create content with `create_training_plan`, `create_workout` or `create_training_program`. Plans are imported into Repera when the athlete opens the app or syncs.
5. To edit, fetch the existing item first (`get_ai_training_plans`, `get_training_programs`) and use its id and latest revision; never create duplicates.
6. Edits to completed workouts or custom exercises create a change request that the athlete must approve in the app; tell the user to open Repera to approve. Do not retry or work around it.
7. Write and delete tools only exist if the user granted those permissions. Do not ask to widen permissions unless the user wants the change.
8. Repera gives training guidance, not medical advice. Do not diagnose injuries; suggest a professional when relevant.
