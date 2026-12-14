# Repera for Grok Bot / Cursor

Official connector for [Repera](https://repera.app), the training diary for iPhone, Apple Watch, Android and Wear OS (strength, running, cycling, HYROX, CrossFit and 50+ activities).

Connect your assistant to your own Repera account to:

- review your workout history, progress per exercise and muscle balance;
- check your training calendar, profile and programs;
- ask for plans and programs that are created in Repera and imported the next time you open the app or sync;
- (opt-in) edit or archive planned workouts.

Repera does not share Apple Health, sleep or location data with the assistant.

## Install

1. Install the plugin from the marketplace (Customize → Plugins → Repera).
2. In the Repera app open **Settings → Connect your AI** (or go to <https://repera.app/ai/>), sign in and create an access token. It starts with `rep_ai_` and is shown only once.
3. Paste it into the plugin's **REPERA_TOKEN** variable (Plugins → Configure). Never paste it in a chat.
4. Ask: “Review my last workouts” or “Plan my next week”.

You can choose the permissions when you create the token: `training:read` (always), and the optional `training:write` and `training:delete`. Write/delete tools only work if you granted them. You can revoke access at any time in Repera → Settings → Connect your AI.

## Server

- URL: `https://uvzgujlrqohreoucirms.supabase.co/functions/v1/repera-mcp` (also reachable as `https://repera.app/mcp`, which redirects to it)
- Transport: streamable HTTP
- Auth: `Authorization: Bearer <token>` (personal access token). The server also supports OAuth 2.1 (Supabase Auth, PKCE) for clients with a registered client id.

## Tools (43)

| Tool | Title | Type |
| --- | --- | --- |
| `get_mcp_access_info` | Check Repera connection | read |
| `get_hyrox_training_reference` | HYROX training reference | read |
| `get_wod_format_contract` | WOD format rules | read |
| `get_workout_history` | Workout history | read |
| `analyze_muscle_balance` | Analyze muscle balance | read |
| `get_exercise_progress` | Exercise progress | read |
| `search_training_exercises` | Search exercises | read |
| `get_ai_training_plans` | View AI plans | read |
| `create_workout` | Create workout | write |
| `create_training_plan` | Create training plan | write |
| `get_training_profile` | Training profile | read |
| `set_training_preferences` | Save training preferences | write |
| `get_training_calendar` | Training calendar | read |
| `get_training_analysis` | Training analysis | read |
| `get_exercise_performance` | Exercise performance | read |
| `get_exercise_alternatives` | Exercise alternatives | read |
| `find_equipment_alternatives` | Equipment-based alternatives | read |
| `search_training_exercises_enriched` | Search exercises with extended data | read |
| `get_training_programs` | View training programs | read |
| `create_training_program` | Create training program | write |
| `review_training_program` | Review training program | read |
| `adjust_training_program` | Adjust training program | write |
| `get_training_discipline_reference` | Discipline reference | read |
| `get_warmup_prescription_reference` | Warm-up reference | read |
| `get_athlete_planning_context` | Athlete planning context | read |
| `update_ai_training_plan` | Edit AI plan | write |
| `update_scheduled_workout` | Edit scheduled workout | write |
| `archive_ai_training_plan` | Archive AI plan | write |
| `delete_scheduled_workout` | Remove scheduled workout | write |
| `restore_ai_training_plan` | Restore AI plan | write |
| `update_training_program` | Update program | write |
| `archive_training_program` | Archive program | write |
| `restore_training_program` | Restore program | write |
| `get_professional_schedule` | Classes and sessions at your centers | read |
| `get_custom_exercises` | View custom exercises | read |
| `get_athlete_change_requests` | View change requests | read |
| `update_local_scheduled_workout` | Edit manual scheduled workout | write |
| `delete_local_scheduled_workout` | Remove manual workout | write |
| `update_workout` | Request completed workout edit | write |
| `delete_workout` | Request completed workout deletion | write |
| `create_custom_exercise` | Propose custom exercise | write |
| `update_custom_exercise` | Propose custom exercise edit | write |
| `delete_custom_exercise` | Propose custom exercise deletion | write |

Edits to already completed workouts and custom exercises are never applied silently: they create a request that the athlete approves in the Repera app.

## Privacy and terms

- Privacy policy: <https://repera.app/privacy-en>
- Terms: <https://repera.app/terms>
- Support: <https://repera.app/soporte>

Every query is scoped server-side to the authenticated athlete; the plugin stores no secrets (only the `${REPERA_TOKEN}` placeholder).

## License

MIT © 2026 Ramón Moya Romero
