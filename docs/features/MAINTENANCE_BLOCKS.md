# Maintenance Blocks

This manual explains maintenance blocks on the calendar.

## 1. What a Maintenance Block Is

A maintenance or wash block reserves a resource for maintenance-related downtime.

It prevents normal member booking during that period. Blocks remain visible on
the calendar with the aircraft name, but are excluded from Upcoming Schedule on
both web and mobile dashboards.

Blocks do not represent flights. They do not show an In Progress flight badge or
ask pilots to end a flight or enter aircraft hours.

## 2. Who Uses It

Maintenance-capable roles (typically owner/admin/operations) use maintenance blocks to protect maintenance windows.

## 3. Creating a Maintenance Block

1. Open `Calendar`.
2. Create an event for the target resource.
3. Choose event type `Maintenance` (or `Wash` when appropriate).
4. Set start/end times and save.

Existing scheduling permissions control who can edit a block. Include enough
detail for members and operations staff to understand the downtime.

The event editor waits for your organization and scheduling options to load,
including when opened directly or refreshed. If you switch organizations while
editing a draft, return to the calendar and start a new event in the selected
organization.

## 4. Overlap Behavior

If a maintenance block overlaps existing reservations, affected reservations can be cancelled and impacted members are notified.

## 5. Flight Operations and Reminders

Flight operations hours checks and automatic dispatch/reminder emails apply only
to reservations, trips, training, and check rides. Washes, maintenance, meetings,
and other non-flight events do not require hours updates. The preflight
previous-user warning checks the most recent preceding flight for the same
aircraft, skipping non-flight calendar blocks.

Maintenance blocks reserve downtime; maintenance reminders provide information
about work coming due without blocking reservations. See
[Maintenance Reminders](./MAINTENANCE_REMINDERS.md).

## 6. Best Practices

1. Create blocks as promptly as possible.
2. Include clear notes in the event description.
3. If Expense Management is enabled, record actual maintenance costs as expenses and keep maintenance item estimates current so resource forecasts stay useful.
4. Re-open resource availability promptly after maintenance completion.

## 7. Related Expense Planning

For maintenance cost estimates, fixed and variable expenses, entered expense reporting, and resource forecasts, see [Resource Expense Tracking](./RESOURCE_EXPENSE_TRACKING.md).

---

[Contact Ground Website](https://www.contactground.com)
