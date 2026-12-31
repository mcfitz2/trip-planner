# Trip Planner

Planning a group trip together, then using that plan while on it.

## Language

### People

**Planner**:
A person with an account who can create and edit trips.
_Avoid_: Owner, admin, user

**Guest**:
A person who opens a trip by link, without an account.
_Avoid_: Viewer, attendee

**Traveler**:
A person going on a trip, whether or not they ever open the app.
_Avoid_: Attendee, member, participant

**Household**:
Travelers who share costs as one unit on a trip, such as a couple.
_Avoid_: Party, family

### Planning

**Stop**:
A place where the group spends one or more nights in a row. Every trip has at least one.
_Avoid_: Destination, leg, segment

**Idea**:
Something the group might do. It stays the same idea when it is scheduled, and can be scheduled more than once.
_Avoid_: Suggestion, thing to do

**Itinerary**:
What is actually scheduled on a trip, by day.
_Avoid_: Schedule, calendar, plan

**Slot**:
One of the six parts of a day: Breakfast, Morning, Lunch, Afternoon, Dinner or Evening.
_Avoid_: Block, period, AM/PM activities

**Entry**:
One item in the itinerary: an activity, meal, travel or lodging. It is for every traveler unless some are named.
_Avoid_: Event, item, activity (for the general case)

**Choice**:
An entry holding two or more ideas until a planner picks one.
_Avoid_: Poll, option, alternative

**What's left**:
Everything on a trip still to settle or do: undecided choices, unbooked entries, empty slots and unfinished to-dos.
_Avoid_: Dashboard, checklist

### Lists

**To-do**:
Something to get done for a trip, with an optional due date. An entry that needs booking is also a to-do until it is booked.
_Avoid_: Task, action item

**Packing item**:
Something to bring. It is either shared, so one traveler brings it for the group, or for everyone, so each traveler brings their own.
_Avoid_: Gear, supplies

**Grocery item**:
Something to buy for a trip's meals or for the group, with an amount written as free text.
_Avoid_: Shopping item, ingredient (that belongs to a recipe or meal)

**Claim**:
One traveler taking responsibility for a list item. An item has at most one claim.
_Avoid_: Assignment, sign-up

**Recipe**:
A dish's ingredients, servings and steps. A saved recipe can be reused on any trip; a trip's recipe is that trip's own copy.
_Avoid_: Meal (that is an entry, which can have several recipes)
