# Worked Example: Filtering Menu Redesign

A full multi-turn walkthrough of the Spec Orchestrator skill applied to a
realistic loose feature idea against a sample property-listings codebase.

Use this as a demonstration artifact, an onboarding reference for new team
members, or a reference when tuning the skill itself.

---

## Setup

**Codebase brief (excerpt)** available at `docs/codebase_brief.md`:

```
## What This System Does
A Danish property listings marketplace. Users browse, filter, and save
property listings. Listings are ingested from broker feeds nightly.

## Module Details

### listings_search
What it does: Query listings based on user-applied filters.
Key files: app/listings_search/query.py, app/listings_search/filters.py
Touches: listings, saved_searches, broker_feed modules
Risk level: HIGH — core user flow, 60% of traffic

### saved_searches
What it does: Let users save filter combinations and get notifications
when new listings match.
Touches: listings_search, notifications, users
Risk level: MEDIUM

### broker_feed
What it does: Nightly ingestion of listings from broker partners.
Touches: listings, normalization pipeline
Risk level: HIGH — data integrity

## High Risk Areas
- listings_search: most complex query layer, already has performance
  issues on combined filters (see issue #412).
- broker_feed: schema drift from partner feeds.

## Recent Significant Changes
- 2026-03-14 PR #789: added "energy rating" filter to listings_search.
- 2026-02-28 PR #771: migrated saved_searches from JSON blobs to
  structured columns. Historical data migrated; some edge rows still
  carry `legacy_format=true`.
```

**Knowledge base (excerpt)** at `docs/knowledge/roadmap.md`:

```
## Q2 2026 priorities
1. Improve mobile experience on listings browse flow
2. Increase saved-searches activation (currently 12% of MAUs)
3. Broker self-service dashboard (separate track)
```

---

## Turn 1 — The loose idea

**User:**

> Product and the director want to redesign the filter menu on the
> listings page. They want it cleaner, maybe collapsible, and they want
> users to be able to combine more filters than today. Can you help me
> shape this into something the devs can pick up?

**Agent (orientation + named dimensions):**

I've read the codebase brief and the Q2 roadmap. Before I start probing,
let me reflect back what I think you're after: a redesign of the listings
filter UI with a cleaner layout (possibly collapsible sections), and
expanded logic for applying multiple filters together.

Two things I want to flag before we go deeper:

1. **The UI change and the logic change are actually two separate
   features.** A cleaner collapsible menu is a front-end change. "Combine
   more filters than today" is a backend query change that touches
   `listings_search` — which the brief flags as HIGH risk with known
   performance issues on combined filters (issue #412). Worth deciding up
   front whether we're shipping one, the other, or both together.

2. **This almost certainly collides with saved_searches.** Recent PR #771
   restructured saved searches around the current filter schema. Adding
   new filter combinations means either migrating saved searches again or
   defining a compatibility rule. This is the kind of thing that looks
   invisible in the idea but can double the implementation scope.

Three areas I expect the most hidden complexity:

- **Query performance on new filter combinations** (given issue #412)
- **Saved-searches compatibility** (given the recent schema migration)
- **The roadmap lists "increase saved-searches activation" as a Q2
  priority** — this feature could help or hurt that, worth aligning on

Before I drill into specifics, can you tell me: is this one ticket
covering UI + logic, or are we splitting? And do you have any specific
"combinations" in mind, or is it more of an open-ended "let users do more"?

---

## Turn 2 — User clarifies

**User:**

> Good catches. Let's split — this ticket is the UI redesign + supporting
> the existing filter combinations we already allow, just with a cleaner
> layout. Any expansion of *which* filters can be combined is a separate
> follow-up. On the direction: product wants the filter menu to collapse
> on mobile (it eats too much screen now) and they want a clearer visual
> hierarchy on desktop.

**Agent (probe cluster 1 — observable outcome + falsifiability):**

Good. That narrows it cleanly. Scope is now: redesigned filter UI,
existing filter logic preserved, no new combinations added.

Let me make sure we have a falsifiable observable outcome before going
further. A few questions on that:

1. On mobile, "eats too much screen" — is the target something like "the
   filter menu is collapsed by default and takes no vertical space when
   collapsed"? Or is there a specific measurement (% of viewport, number
   of rows)?
2. On desktop, "clearer visual hierarchy" is hard to test. Is there a
   design mockup I should reference, or a specific behavioral target
   (e.g. "filter groups are visually distinguishable without reading
   labels")?
3. When a user applies filters today, the URL updates so results are
   shareable. Does that still work the same way after the redesign?

---

## Turn 3 — User answers

**User:**

> 1. Yes, collapsed by default on mobile, expandable on tap. Filter count
> badge shown next to the collapse button so users see how many are
> applied.
> 2. Design has a Figma mockup; I'll attach it. The visual hierarchy is
> subjective but the key behavioral target is that filter *groups* (e.g.
> price, location, property type) are separated visually.
> 3. Yes, URL sharing must keep working.

**Agent (probe cluster 2 — edge cases + cross-feature):**

Great. URL sharing staying intact is a pretty important constraint — it
connects directly to saved_searches and to the "shareable links" flow.
Let me probe edge cases and cross-feature interactions in one cluster:

1. **Mobile collapsed state**: when a user arrives on a shared URL that
   has filters applied, should the menu be collapsed (with badge showing
   the count) or expanded (so they see what filters are on)? Arguments
   both ways.

2. **Filter count badge**: the brief shows `energy rating` was added
   recently (PR #789). If the user has an energy rating filter applied
   from a saved search, does it count toward the badge? (Sounds trivial,
   but there's a risk here — if saved searches carry `legacy_format=true`
   as the brief notes, the count logic has to handle that.)

3. **Zero results**: with the new cleaner layout, when a user's filter
   combination returns zero listings, where is the "no matches" state
   shown — inline under the filters, or replacing the results list? Does
   the filter menu stay open, collapsed, or does it auto-expand so users
   can loosen their filters?

4. **Saved searches**: when a user has a saved search and lands on its
   results, the current UI shows filters applied. Does the new menu show
   the same (expanded, filters visible) or does it follow the default
   collapsed-on-mobile pattern? This matters for the Q2 saved-searches
   activation goal — if we hide the applied filters behind a collapse on
   mobile, engagement with saved searches could drop.

5. **Legacy saved searches** (the `legacy_format=true` rows): does the
   new UI need to render filters correctly for those rows, or is there
   already a normalization step that handles them before they hit the
   filter UI? I can't tell from the brief alone.

---

## Turn 4 — User answers

**User:**

> 1. Shared URL with filters — expanded on desktop, collapsed on mobile
> with the badge showing the count. Actually wait, on mobile if the filter
> is producing a weird result set the user needs to SEE the filters, so
> let's expand on mobile too if filters are applied via shared URL.
> 2. Good point. Yes it should count. Need to check with backend whether
> legacy_format rows can report their filter count reliably.
> 3. Zero results: replace results list with a "no matches" state, the
> filter menu stays as it was (not auto-expanded). Add a "clear filters"
> button in the empty state.
> 4. Saved searches: same rule as #1 — expanded on mobile if filters are
> applied.
> 5. I don't know — I need to check with the backend team.

**Agent (probe cluster 3 — blast radius + non-functional):**

The "expand on mobile when filters are applied via shared URL or saved
search" is actually a meaningful design rule — it changes the mental
model from "collapsed by default on mobile" to "collapsed by default on
mobile only when no filters are active". That's worth stating clearly in
the spec.

Two items you flagged as needing backend confirmation I'll capture as
open questions so they don't get lost.

Now let me cover blast radius and a few non-functional areas:

1. **Blast radius check**: Based on the brief, this touches
   `listings_search` (to keep URL sharing working), saved_searches
   (to render filters correctly when viewing a saved search), and the
   front-end filter components. Does product intend this to ship as a
   single release, or can we split front-end and the saved-searches
   integration into separate deploys? (Matters for rollout risk.)

2. **Rollout**: Given the brief flags listings_search as HIGH risk and
   60% of traffic, I'd recommend feature-flagging this. Can the new UI
   ship behind a flag, tested with internal users first, then rolled out
   gradually? If yes, what's the flag name convention at EJD?

3. **Analytics**: The Q2 goal is increasing saved-searches activation.
   Should we add analytics on this release to measure whether the new
   filter UI affects saved-searches conversion? Specifically:
   - filter open/collapse events (mobile)
   - filter-to-save conversion rate before/after

4. **Accessibility**: collapsible sections have known pitfalls with
   keyboard navigation and screen readers. Is this a hard requirement to
   maintain WCAG compliance (or similar)? If so, we need explicit
   acceptance criteria for keyboard traversal.

5. **Performance**: if the filter menu re-fetches any data when expanding
   on mobile (e.g. filter option counts), that's a new request on tap.
   Current behavior probably doesn't do that — is the expectation that
   the new UI has no additional network calls beyond what the current
   filter has?

---

## Turn 5 — User answers

**User:**

> 1. Single release. Front-end and saved-searches rendering are tightly
> coupled here so splitting would mean a broken intermediate state.
> 2. Yes flag it. Naming convention is `feature.<name>_v2`, so
> `feature.filter_menu_v2`. Internal users first, then 10% / 50% / 100%
> rollout over two weeks.
> 3. Yes, add analytics. Both events.
> 4. WCAG AA is required. Must support keyboard navigation.
> 5. No additional network calls on expand — data should already be in
> the client.

**Agent (probe cluster 4 — out of scope + terminate):**

Good, I have enough to draft the spec. Before I do, let me confirm the
out-of-scope list — this is usually where scope creep enters during
implementation.

Confirm these are OUT of scope for this ticket:

- Any new filter combinations (you said earlier — splitting to follow-up)
- Broker self-service dashboard (separate roadmap track)
- Changes to the filter *options* themselves (values shown in dropdowns)
- Migration of any data, including legacy_format saved searches
- Backend query optimization for issue #412
- Desktop-only behavior changes other than visual hierarchy

Anything I should move in or out of that list?

---

## Turn 6 — User confirms

**User:**

> Move "changes to filter options" slightly — we ARE removing the
> "floorplan type" filter since analytics shows nobody uses it. That's
> in scope. Everything else is correctly out of scope.

**Agent (emits final spec):**

Acknowledged — removing `floorplan_type` filter is in scope. That
actually touches the data layer (saved searches with floorplan_type set
will need to ignore the field or we need to clean them up), so I'll add
an acceptance criterion and an open question on that. Here's the spec:

---

# Filter Menu Redesign (v2)

**Status:** DRAFT — produced 2026-04-21 via Spec Orchestrator
**Source idea:** Product and the director want a cleaner, collapsible
filter menu on the listings page with better visual hierarchy on desktop
and less vertical space usage on mobile.

## Plain-language summary

We're rebuilding the filter menu on the listings page so that on phones
it takes up much less space by default, and on desktop the different
groups of filters (price, location, property type, etc.) are more
clearly separated. When someone arrives at the page with filters already
applied — for example from a saved search or a shared link — the menu
opens up so they can see what filters are on. We are also removing the
"floorplan type" filter, since the data shows nobody uses it. The way
filters actually work (what they do to the results) is not changing.

## User flow(s)

**Primary flow — browsing on mobile without pre-applied filters:**

1. User opens the listings page on their phone.
2. The filter menu is collapsed. The user sees a filter button with a
   badge showing "0" (no filters applied) and the full list of listings
   below it.
3. User taps the filter button. The menu expands, showing filter groups
   (price, location, property type, etc.).
4. User applies filters. The badge updates to show the number of active
   filters. The listings update.
5. User taps the collapse control. The menu collapses. The results and
   the active filter count remain.

**Variant — arriving via shared URL or saved search on mobile:**

1. User opens a link shared by a colleague, or opens one of their saved
   searches.
2. The filter menu opens expanded, so the user immediately sees which
   filters are on and why the result set looks the way it does.
3. From here the flow is identical to the primary flow from step 4.

**Variant — zero results:**

1. User applies a filter combination that returns no listings.
2. The results area shows a "No matches" message with a "Clear filters"
   button.
3. The filter menu remains in whatever state it was in (expanded or
   collapsed) — it does not auto-expand.
4. Tapping "Clear filters" resets filters and restores the unfiltered
   listings.

**Desktop flow:**

Unchanged in structure. The visual layout is updated so filter groups
are clearly separated per the attached Figma mockup. The menu is not
collapsible on desktop.

**Alignment with existing flows:**

- Saved searches continue to work exactly as they do today. The only
  change users will notice is that when they open a saved search on
  mobile, the filter menu starts expanded rather than collapsed.
- URL sharing continues to work identically. A link with filters applied
  still applies them on load.
- Browsing listings without filters works the same on desktop. On
  mobile, the filter menu takes less vertical space by default.
- The broker feed and any admin flows are not affected — this is a
  user-facing UI change on the listings page only.

## Context and motivation

The current filter menu on mobile occupies too much vertical space,
hurting the core browse experience (60% of traffic). A cleaner layout
also supports the Q2 goal of increasing saved-searches activation by
making applied filters more legible. The `floorplan_type` filter is
being removed based on analytics showing negligible use.

## Acceptance criteria

1. On mobile viewports (<768px), the filter menu is collapsed by default
   when no filters are active, showing a count badge of 0.
2. On mobile, when the user navigates to a URL with filters pre-applied
   (including via saved search), the filter menu is rendered expanded.
3. On mobile, tapping the collapse/expand control toggles the menu
   visibility with no additional network requests.
4. The count badge accurately reflects the number of filters currently
   applied, including filters inherited from saved searches.
5. On desktop, filter groups (price, location, property type, etc.) are
   visually distinguished from each other per the attached Figma mockup.
6. URL-based filter sharing continues to work identically to the current
   behavior: applying filters updates the URL, loading a URL with filters
   applies them.
7. The `floorplan_type` filter is no longer shown in the UI on mobile or
   desktop.
8. When a user loads a saved search that contains `floorplan_type`, the
   filter is silently ignored (not shown, not counted in the badge).
9. When a filter combination produces zero listings, the results area
   shows a "No matches" state with a "Clear filters" button; the filter
   menu retains its current expanded/collapsed state (no auto-expand).
10. The filter menu maintains WCAG AA compliance, including full keyboard
    navigation and screen-reader compatible collapse/expand controls.
11. The feature is guarded by the `feature.filter_menu_v2` flag; when
    disabled, the current UI is rendered unchanged.

## Edge cases and boundary conditions

- **Zero results**: Results area replaced with "No matches" state, filter
  menu state unchanged, "Clear filters" CTA provided.
- **Legacy-format saved searches** (`legacy_format=true`): Filter count
  must work for these. If the format cannot report reliably, badge shows
  actual count from rendered filters, not from raw saved-search row.
  *(See open question 1.)*
- **Shared URL with filters on mobile**: Menu is rendered expanded on
  load, not collapsed.
- **Removed floorplan_type in saved search**: Silently ignored, not shown
  in the count, does not affect query execution.
- **Accessibility**: Collapse/expand controls must have correct ARIA
  attributes and be reachable via keyboard.

## Blast radius

**Code:**
- `app/components/FilterMenu/*` — primary changes, new collapsible layout
- `app/listings_search/filters.py` — minor: stop accepting
  `floorplan_type` as a filter parameter (backend-side removal)
- `app/saved_searches/render.py` — must handle saved searches that
  contain `floorplan_type` and not surface it
- URL routing layer — unchanged, existing behavior must be preserved

**Data:**
- No migrations in this ticket (legacy format handling is ignore-on-read
  only).
- Existing saved searches with `floorplan_type` remain in the DB
  unchanged; not migrated in this scope.

**Existing features:**
- Saved searches: rendering must silently drop `floorplan_type`. Saving
  new searches will not include it (since UI no longer exposes it).
- Shared URLs: must continue to work, including URLs that contain
  `floorplan_type` — the parameter is ignored server-side.

## Non-functional requirements

- **Performance**: No new network requests on expand/collapse. Filter
  data already present in the client.
- **Rollout**: Behind feature flag `feature.filter_menu_v2`. Rollout plan:
  internal users → 10% → 50% → 100% over two weeks.
- **Analytics**: Track filter open/collapse events (mobile) and
  filter-to-save conversion rate. Event names TBD with analytics team.
- **Accessibility**: WCAG AA compliance including keyboard traversal and
  screen reader support.

## Out of scope

- New filter combinations not currently supported (separate follow-up)
- Broker self-service dashboard (separate roadmap track)
- Changes to filter values shown in dropdowns (other than removing
  floorplan_type)
- Data migration of existing saved searches or listings
- Backend query optimization for issue #412
- Desktop layout changes other than visual hierarchy per Figma

## Open questions for the product owner / backend team

1. **Legacy-format saved searches and filter count**: Can
   `legacy_format=true` saved_searches rows report their applied filter
   count reliably? If not, the count badge reads from rendered filters
   (post-normalization) rather than the raw row. Backend team to
   confirm.
2. **Analytics event naming**: Align with analytics team on event names
   and properties for the filter open/collapse events and the
   filter-to-save conversion measurement.
3. **Cleanup of floorplan_type in saved searches**: Do we leave the
   field in existing saved_searches rows as dead data, or schedule a
   cleanup migration as a separate ticket? Recommendation: leave for
   now, follow-up ticket if it causes drift issues.

## Suggested test scenarios

- **Happy path (mobile, no filters)**: Menu collapses by default, badge
  shows 0, tap expands, tap collapses.
- **Happy path (mobile, filters via URL)**: Menu renders expanded, badge
  shows correct count.
- **Happy path (desktop)**: Filter groups visually distinguished per
  Figma.
- **Shared URL**: URL with filters applies them and renders expanded on
  mobile, regardless of default.
- **Saved search (legacy format)**: Filter count renders correctly,
  `floorplan_type` is silently ignored.
- **Zero results**: "No matches" state shown, "Clear filters" button
  works, filter menu state preserved.
- **Flag off**: Current UI rendered unchanged, no new behavior visible.
- **Keyboard navigation**: All filter controls reachable via tab, collapse
  control toggles via Enter/Space.
- **Screen reader**: Collapse state and badge count announced correctly.
- **Performance**: No network requests triggered by collapse/expand.
- **Flag rollout**: Internal users see new UI, public users see old UI
  until rollout progresses.

## Assumptions made during spec

These are things the orchestrator inferred from the codebase brief and
the conversation. Developers should sanity-check them in joint review:

1. The filter UI is rendered client-side and already has all filter data
   loaded in the client on initial page load (so collapse/expand does
   not require a network call). If the current implementation lazy-loads
   filter options, AC #3 and the performance NFR need revising.
2. `saved_searches/render.py` is the module that hydrates saved search
   rows into filter state for the UI. The spec assumes this is the
   single point where `floorplan_type` can be dropped on read. If the
   hydration happens elsewhere (or in multiple places), the blast radius
   widens.
3. Saved searches with `legacy_format=true` go through a normalization
   step before reaching the filter UI. If they do not, open question 1
   may become a hard blocker rather than a confirmation.
4. The existing URL-sharing behavior does not need to be rewritten — the
   redesign only changes presentation layer. If the URL parsing happens
   inside the current FilterMenu component (not in a router layer), the
   scope is larger than this spec assumes.
5. The Figma mockup is authoritative on desktop visual hierarchy, so the
   spec does not enumerate every visual-separation requirement.

---

## Notes on the walkthrough

What went well in this session:

- The cross-feature collision between the filter redesign and
  saved_searches surfaced in turn 1 before any detailed questions — that
  came directly from the codebase brief.
- Product's initial "let users combine more filters" was correctly split
  into a separate follow-up in turn 2 rather than silently absorbed.
  This is the splitting-check behavior in action — the skill applied the
  "standalone value" and "single-outcome" tests in the orientation move
  and flagged the mixed scope before any detailed probing, saving the
  session from becoming a spec for two features at once.
- The mobile collapsed-vs-expanded rule shifted partway through turn 4
  (from "always collapsed" to "expanded when filters active") — the
  skill accommodated the change and made the rule explicit in the spec.
- Out-of-scope was explicit and specific, including a late in-scope
  addition (`floorplan_type` removal) surfaced one acceptance criterion
  and one edge case that would have been missed.

Where a less rigorous session would have failed:

- Without the codebase brief, the `saved_searches` collision would have
  been invisible and the spec would have missed AC #8 entirely.
- Without probe 4 (blast radius), the backend changes to
  `listings_search/filters.py` and `saved_searches/render.py` would have
  been discovered only during implementation.
- Without probe 6 (non-functional), rollout plan, feature flag,
  analytics, and WCAG would all have been missed — items that
  individually can derail a release.
