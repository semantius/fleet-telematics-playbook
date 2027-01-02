---
name: fleet-telematics-playbook
description: >-
  Build a free Fleet Telematics module on Semantius. Also use for requests to
  build vehicle tracking, driver behavior or trip history systems, in any
  wording. Typical entities: Telematics Devices, Vehicle Positions, Vehicles,
  Trips, Drivers, Vehicle Assignments, Safety Events, Geofence Visits,
  Geofences, Vehicle Groups, Maintenance Schedules, Meter Readings, Service
  Records, Vehicle Faults, Inspection Defects, Vehicle Inspections, Fuel
  Purchases, Vendors, Video Clips. Agent-first system of record: entities,
  relationships, roles, permissions, rules and business logic, from a data
  model driven by metadata.
---

# Fleet Telematics Playbook

Build a Fleet Telematics module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Vehicle tracking. Keep each vehicle with its tracking device and see where
  it is and has been. Entities: Telematics Devices, Vehicle Positions,
  Vehicles. Enums: Device Type, Vehicle Type.
- Trip history. Review each trip with start, end, distance and driving time.
  Entities: Trips. Enums: Trip Purpose.
- Driver assignments. Record which driver had which vehicle, from when to
  when. Entities: Drivers, Vehicle Assignments, Vehicles.
- Safety events. Record speeding, harsh braking and other risky driving and
  review each event. Entities: Safety Events, Drivers, Vehicles. Enums: Safety
  Event Type.

**Common:**

- Geofences. Mark places on the map and record when vehicles arrive and
  leave. Entities: Geofence Visits, Geofences, Vehicle Positions, Vehicles.
  Enums: Geofence Type.
- Vehicle groups. Sort vehicles by branch, team or use, so that each manager
  works with the right ones. Entities: Vehicle Groups, Vehicles.
- Preventive maintenance. Plan service by miles, engine hours or date and
  see what is due. Entities: Maintenance Schedules, Meter Readings, Service
  Records, Vehicles. Enums: Service Type.
- Engine fault monitoring. Collect the fault codes a vehicle reports and
  decide what to do about each. Entities: Vehicle Faults, Vehicles.
- Vehicle inspections. Drivers record vehicle inspections and defects, and
  the repair of each defect is confirmed. Entities: Inspection Defects,
  Vehicle Inspections, Drivers, Vehicles. Enums: Inspection Type.
- Fuel purchases. Record each fuel purchase with vehicle, gallons and price.
  Entities: Fuel Purchases, Vehicles. Enums: Fuel Type.
- Service history. Record the service and repairs done on each vehicle, with
  date, mileage and cost. Entities: Service Records, Vendors. Enums: Service
  Type.
- Dash cam video. Keep the cameras in the vehicles and the video clips saved
  from them. Entities: Telematics Devices, Video Clips, Safety Events,
  Vehicles. Enums: Safety Event Type.

**Also available:**

- Accident register. Record accidents with driver, vehicle, place, injuries
  and damage. Entities: Accidents, Drivers, Vehicles.
- Idling control. Record when a vehicle stands with its engine running, and
  for how long. Entities: Idling Events, Vehicles.
- Driver coaching. Plan and record talks with drivers about their driving
  and what was agreed. Entities: Coaching Sessions, Drivers, Safety Events.
  Enums: Safety Event Type.
- Trailer and equipment tracking. Track trailers, generators and other
  equipment without a driver. Entities: Assets, Telematics Devices, Vehicle
  Positions. Enums: Asset Type, Device Type.
- Departments and home yards. Say which department uses a vehicle and at
  which company site it is kept. Entities: Departments, Locations.
- Inspection checklists. Set up what is checked on each kind of vehicle,
  once for everyone. Entities: Checklist Items, Inspection Checklists,
  Inspection Defects, Vehicle Inspections. Enums: Inspection Type, Vehicle
  Type.
- Route planning. Plan routes with stops for a driver and vehicle and
  compare them with what happened. Entities: Route Stops, Routes, Drivers,
  Vehicles.
- Vehicle renewals. Keep registrations, insurance cards and permits of each
  vehicle with their expiration dates. Entities: Vehicle Renewals. Enums:
  Renewal Type.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Hours of service logs. Entities: Daily Logs, Drivers, Duty Status
  Changes, Hours of Service Violations, Log Edits, Unidentified Driving
  Records, Vehicles.
- Driving rules. Entities: Driving Rules, Safety Events.
- Fuel cards. Entities: Drivers, Fuel Cards, Fuel Purchases, Vehicles.
- Device installation history. Entities: Device Installations, Telematics
  Devices, Vehicles.
- Driver consents. Entities: Driver Consents, Drivers.
- Driver messages. Entities: Driver Messages, Drivers.
- Driver qualification files. Entities: Driver Documents, Drivers.
- Repair work orders. Entities: Vendors, Work Order Lines, Work Orders.
- Maintenance programs. Entities: Maintenance Program Services,
  Maintenance Programs, Maintenance Schedules, Meter Readings, Service
  Records.
- Vehicle readings. Entities: Vehicle Readings.
- Trip documents. Entities: Drivers, Trip Documents, Trips.
- Driver training. Entities: Drivers, Training Assignments, Training
  Courses.
- Driver forms. Entities: Drivers, Form Submissions, Form Templates.
- Fuel tax reporting. Entities: Fuel Purchases, Fuel Tax Returns,
  Jurisdictions, State Mileage Records, Trips, Vehicles.
- Roadside inspections. Entities: Drivers, Roadside Inspections, Roadside
  Violations.
- Trailer assignments. Entities: Assets, Trailer Assignments.
- Driver ID tags. Entities: Driver ID Tags, Drivers.
- Live tracking links. Entities: Tracking Links, Vehicle Positions,
  Vehicles.
- Route templates. Entities: Route Stops, Route Template Stops, Route
  Templates, Routes.
- Traffic violations. Entities: Drivers, Traffic Violations.
- Vehicle downtimes. Entities: Vehicle Downtimes.
- Vehicle expenses. Entities: Vehicle Expenses.
- Vehicle recalls. Entities: Vehicle Recalls.
- Warranties. Entities: Warranties.
- Emissions tests. Entities: Emissions Tests.
- Driver rewards. Entities: Driver Rewards, Drivers.
- Cargo temperature monitoring. Entities: Sensors, Temperature Readings,
  Vehicles.
- EV charging. Entities: Charging Sessions, Vehicles.
- Vehicle reservations. Entities: Vehicle Reservations.
- Fault code list. Entities: Fault Codes, Vehicle Faults.
- Manufacturer recalls. Entities: Recalls, Vehicle Recalls.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Transportation management (Vehicles)
- Field service management (Vehicles)
- Repair Shop and Parts Management (Vehicles, Vendors)
- Vehicle Lifecycle Management (Vehicles)
- Driver Qualification Management
- Insurance claims (Vehicles)
- Payroll and timekeeping
- Passenger transportation
- Fuel and vehicle accounting (Departments, Locations, Vehicles, Vendors)
- Human resources (Departments, Locations)
- Parts inventory

Similar products: Azuga, Geotab, Motive, Samsara, Verizon Connect, GPS
Insight.

**Notes (modeling facts the build applies):**

- Driver records the date of the written tracking notice and the date of the
  signed release for face scans (New Jersey tracking device law, Illinois
  biometric privacy law).
- A telematics device and a vehicle position belong to one vehicle, or to
  one asset when trailer and equipment tracking is built.

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Data from tracking devices (Telematics Devices, Trips, Vehicle
  Positions, Vehicles): Receive positions, trips and engine data from the
  devices in the vehicles all day.
- Log transfer to safety officials (Daily Logs, Duty Status Changes): Send
  a driver's electronic logs to the federal system when an inspector asks
  for them.
- Video upload from dash cams (Safety Events, Telematics Devices, Video
  Clips): Fetch a clip from the camera in the vehicle after an event or on
  request.
- Live map (Geofences, Vehicle Positions, Vehicles): Show the vehicles
  moving on a street map with their areas and routes.
- Fuel card import (Fuel Cards, Fuel Purchases): Take fuel purchases from
  the card company every day.
- Arrival and departure detection (Geofence Visits, Geofences, Vehicle
  Positions): Compare positions with the geofences and record each arrival
  and departure.
- Automatic trip detection (Trips, Vehicle Positions): Cut the stream of
  positions into trips with start, end and idle time.
- State mileage calculation (State Mileage Records, Vehicle Positions):
  Work out miles driven in each state from the positions.
- Posted speed limits (Safety Events, Vehicle Positions): Compare the
  speed of a vehicle with the posted limit of the road from map data.
- VIN lookup (Vehicles): Look up make, model and year from the vehicle
  identification number.
- Safety event detection (Safety Events): Recognize phone use, tailgating
  or a missing seat belt in the camera picture and record it as an event.
- Address lookup (Trips, Vehicle Positions): Turn coordinates into a
  street address through a map service.
- Route optimization (Route Stops, Routes): Work out the best order of the
  stops from distance and traffic.
- Emissions data to the state (Emissions Tests): Send engine data to
  California in place of a visit to a tester.
- Collision detection (Accidents, Safety Events): Recognize a crash from
  the sensors of the device or camera and record it at once.
- Driving record checks (Driver Documents, Drivers): Get a driver's record
  from the state licensing agency and watch it for changes.
- Recall lookup (Vehicles): Check the vehicles for open safety recalls
  with the maker or the federal database.
- Turn-by-turn directions (Route Stops, Routes): Guide the driver along
  the route on a phone or tablet, on roads that suit the vehicle.
- Data from vehicle makers (Vehicle Positions, Vehicles): Take data from
  the connection the manufacturer built into the vehicle, without an extra
  device.
- Fault and mileage exchange with maintenance software (Vehicle Faults):
  Send engine faults, defects and odometer readings to the maintenance
  system.
- Hours export to payroll (Drivers, Trips): Send driver hours to the
  payroll system each pay period.
- Load and arrival exchange with transportation software (Route Stops,
  Routes, Vehicle Positions): Take stops from the freight system and send
  back positions and arrival times.
- Repair invoice scanning (Service Records, Work Orders): Read a repair
  shop's invoice and fill in the service or work order from it.
- Remote engine lock (Telematics Devices, Vehicles): Send a command that
  keeps the engine of a stolen or misused vehicle from starting.

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `fleet-telematics` ("Fleet Telematics") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Hours of service logs, Driving rules, Fuel cards, Device installation
   history, Driver consents and 26 more. Just ask if you want to see the
   full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Geofences, Vehicle groups,
   Preventive maintenance, Engine fault monitoring, Vehicle inspections,
   Fuel purchases, Service history, Dash cam video), and apply any feature
   choices already named in the request. Also available features (Accident
   register, Idling control, Driver coaching, Trailer and equipment
   tracking, Departments and home yards, Inspection checklists, Route
   planning, Vehicle renewals) are included only when the request or
   questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features, each with what it does and the entities it
   holds, say "We recommend including all of these" and ask whether the user
   wants them all. The reply is "all", "none" or the features the user
   wants. After the answer, list the also available features the same way,
   without a recommendation, and ask "Do you want any of these too?" The
   reply is "none", "all" or the features the user wants. With one feature
   in a list, ask in the singular. An included feature brings all its
   entities and enums. A feature that is not included brings none of them.
   An entity that an included feature also has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Fleet Telematics" with slug `fleet-telematics`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.

   Before that response, write
   `fleet-telematics-automations-requirements.md` with the implementation
   notes whose entities are all in the module now, in the folder you work
   in, or hand it to the user as a file when there is none. Leave out every
   note with an entity that was not built. For each one: what has to happen,
   the entities it works with, how the work is done by hand until then, and
   what is to be decided (the tool, the connection, how often). Set nothing
   up and ask nothing. When no note is left, write no file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
