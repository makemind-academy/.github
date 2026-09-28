# Makemind Academy samples

Runnable samples for the lessons at [Makemind Academy](https://makemind-academy.web.app) and the articles at [makemind.dev](https://makemind.dev).

Each repository is one sample and stands on its own: clone it, run `bash verify.sh`, and it builds, runs and checks the claim in its README. Screens are drawn by [AppPlayer](https://appplayer.app), the same player a reader has. Samples depend only on published packages.

```bash
git clone https://github.com/makemind-academy/club_dues
cd club_dues
bash verify.sh
```

Requirements are in each sample's `tools/README.md` — AppPlayer with its debug MCP on, the Dart SDK, and a C compiler for the samples that simulate a device.

## Start here

| Sample | What it shows |
|---|---|
| [club_dues](https://github.com/makemind-academy/club_dues) | The smallest sample: one tap marks a member paid, the same tap undoes it |
| [first_screen](https://github.com/makemind-academy/first_screen) | The screen arrives from the server as a resource |
| [store_bundle](https://github.com/makemind-academy/store_bundle) | A folder of JSON is the app; the facts come from the server |
| [one_runtime_survey](https://github.com/makemind-academy/one_runtime_survey) | Every screen here is drawn by one runtime, the player's |

## Build an app

| Sample | What it shows |
|---|---|
| [course_ui](https://github.com/makemind-academy/course_ui) | Course: five screens, five files |
| [closing_desk](https://github.com/makemind-academy/closing_desk) | Tables, sheets, gantt, calendar, kanban and tree report edits; the document applies them |
| [line_report](https://github.com/makemind-academy/line_report) | Five kinds of chart on one screen, every value fed from state |
| [call_review](https://github.com/makemind-academy/call_review) | A media player with its built-in controls off and its own transport |
| [declared_behaviour](https://github.com/makemind-academy/declared_behaviour) | A page asks its host for a capability and prints only what came back |
| [guarded_register](https://github.com/makemind-academy/guarded_register) | One screen file for two roles; the server refuses what a role may not do |
| [two_shops](https://github.com/makemind-academy/two_shops) | One bundle, two shops; the shop lives in config, not in the app |

## Connect a server

| Sample | What it shows |
|---|---|
| [course_server](https://github.com/makemind-academy/course_server) | Course: your first MCP server in six steps |
| [course_client](https://github.com/makemind-academy/course_client) | Course: your first client, driven against the course server |
| [mcp_server_first](https://github.com/makemind-academy/mcp_server_first) | A notebook server over stdio, driven the way a host would |
| [served_screen](https://github.com/makemind-academy/served_screen) | The client ships no screen; swap it on the server and the next request draws the new one |
| [push_kitchen](https://github.com/makemind-academy/push_kitchen) | After subscribing, the screen never polls; the server says the queue moved |
| [waiting_line](https://github.com/makemind-academy/waiting_line) | One server, two screens that follow each other |
| [offline_orders](https://github.com/makemind-academy/offline_orders) | Kill the till; orders still arrive later, in order, once |
| [retry_backoff](https://github.com/makemind-academy/retry_backoff) | What retrying at once costs the receiver, compared with backing off |
| [booking_slots](https://github.com/makemind-academy/booking_slots) | Two people book one slot at once; only the safe handler tells the second |

## Agents and knowledge

| Sample | What it shows |
|---|---|
| [plant_assistant](https://github.com/makemind-academy/plant_assistant) | An assistant that answers by calling the plant's tools and shows the calls |
| [grading_tool](https://github.com/makemind-academy/grading_tool) | Every score carries the rubric line that produced it |
| [clinic_flow](https://github.com/makemind-academy/clinic_flow) | A routine tool with no judgement tool anywhere |
| [farm_log](https://github.com/makemind-academy/farm_log) | A figure computed from the records, stored nowhere |
| [inherited_notebook](https://github.com/makemind-academy/inherited_notebook) | Nothing is overwritten; corrections stay in the full book |

## Devices and boards

| Sample | What it shows |
|---|---|
| [board_over_serial](https://github.com/makemind-academy/board_over_serial) | Two real boards hand over their own screens (boards required) |
| [lcd_hmi](https://github.com/makemind-academy/lcd_hmi) | A C panel exposes tools; its screen is a definition |
| [bench_instruments](https://github.com/makemind-academy/bench_instruments) | Three SCPI instruments on one screen |
| [greenhouse_independent](https://github.com/makemind-academy/greenhouse_independent) | Swap the sensor model; the control code stays |
| [dashcam_boundary](https://github.com/makemind-academy/dashcam_boundary) | A camera that reports trips and settings, never footage |
| [taxi_dashboard](https://github.com/makemind-academy/taxi_dashboard) | Meter, vehicle bus and payment on one dashboard |
| [pos_kiosk_kds](https://github.com/makemind-academy/pos_kiosk_kds) | One server for kiosk, till and kitchen, with a card terminal the app never touches |

## Business apps

| Sample | What it shows |
|---|---|
| [scale_and_label](https://github.com/makemind-academy/scale_and_label) | The price is made in exactly one place |
| [pick_path](https://github.com/makemind-academy/pick_path) | The route in walking order; a short bin is recorded short |
| [deadline_board](https://github.com/makemind-academy/deadline_board) | Due dates computed from rules, none stored |
| [one_person_desk](https://github.com/makemind-academy/one_person_desk) | Every item carries its source and the ordering rule is printed |
| [shift_handover](https://github.com/makemind-academy/shift_handover) | Open items travel to the next shift unchanged |

## License

MIT — Makemind Ecosystem, Inc.
