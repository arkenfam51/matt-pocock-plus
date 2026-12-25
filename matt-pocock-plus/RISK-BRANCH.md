# The risk branch

A plan describes the day everything goes right. This branch covers the other days. An **incident** is one concrete way a feature goes wrong: who does what, or what fails, and who loses what.

It applies to every module of any kind of app. Finding incidents is your job. The user decides what to do about them.

## 1. Find

First list what this app holds that is worth taking, faking or breaking, and who could gain. It differs per app, and money is only one kind:

| Kind of app | Often worth abusing |
| --- | --- |
| Finance, cooperative | Balances, approvals, reversals, dormant accounts |
| Shop, point of sale, stock | Discounts, refunds, voided sales, stock counts, vouchers |
| Booking, marketplace | Fake bookings, no-shows, reviews, payment outside the app |
| Health, school, personnel | Private records, grades, attendance, leave, payroll |
| Community, content | Impersonation, harassment, spam, reports used as a weapon |
| Internal tool, automation | Bulk actions, exports, shared logins, a wrong run repeated at scale |

The table is a starting point. Build the list for the app at hand, also when its kind is missing here.

Then take every module in scope, one feature at a time, starting with those that touch the most valuable items. Include the supporting ones, where controls are often thinnest: accounts and roles, settings, import and export, reports, printing, and the operator's own admin tools. Walk each step of the ideal flow through every lens:

| Lens | Ask of each step |
| --- | --- |
| Insider | What could the person operating it gain by lying to the app? Acting without the customer's knowledge, recording less than was received, keeping cash, using an account nobody watches, changing a setting or price for a friend, two people colluding |
| Rights | Can someone approve their own request, act for another person, borrow a login, or keep access after leaving? |
| Outsider | Impersonation, forged documents, a stolen phone or password, reading another customer's data |
| Mistake | Wrong person, wrong amount, wrong date, entered twice, noticed only days later |
| Technical | Double click, two people at once, connection lost midway, power cut, service down, data lost |
| Circumstance | Death, dispute, a missing document, an absent approver, a customer without a phone, a changed rule, an early or partial payment |
| Outside the app | What happens in the real world that the app never sees, such as cash handed over the counter? |

### Research what really happens

Lenses give what you can imagine. Research gives what has happened to apps like this one. Search for this kind of app, its country and its technology, in the user's language as well as English. Cover each source type:

| Source type | Gives |
| --- | --- |
| Regulators, examiner guides, audit bodies, professional associations | Known schemes, warning signs, established controls. For fraud by staff in any industry: [ACFE Report to the Nations](https://www.acfe.com/report-to-the-nations) |
| Court rulings and news in the user's country | How it was done, how long it stayed hidden, how it came out |
| Security standards | [OWASP Top 10](https://top10.owasp.org/2025/), [OWASP Top 10 for Business Logic Abuse](https://nest.owasp.org/projects/top-10-for-business-logic-abuse), [OWASP on business logic](https://cheatsheetseries.owasp.org/cheatsheets/Business_Logic_Security_Cheat_Sheet.html) |
| Security notes and advisories of the framework, database and services in use | Holes that come with the technology |
| Failure reports, reviews and help pages of similar apps | Mistakes, outages and complaints users really have |

Open the source and read it before citing it. Prefer the original over an article about it. For each finding keep: what happened, to what kind of app, how it was discovered, the control that worked, and the link. Add the incidents the lenses missed, and use the findings as evidence when ranking.

Research again **during the interview**, whenever an answer adds a module, a role, a payment method, an outside service or a new control. Do it before the next round, so the questions already carry what you found.

When a search finds nothing useful on a module, say so. An incident without a source is marked as your own reasoning.

Done when every feature in scope has been through every lens, each lens produced an incident or a reason why it cannot happen there, and every source type has been searched.

## 2. Rank

Rate each incident low, medium or high on **likelihood** and on **harm** (money, safety, privacy, trust, law, and how hard it is to undo). Raise the likelihood of what research shows to be common in this kind of app. Say these are your estimates. What the user knows from their own business beats them, so ask once which of these has already happened there.

## 3. Propose

Every incident ends in one outcome:

- **Prevent**: the app makes it impossible, or needs a second person.
- **Detect**: it can happen, but someone finds out soon. Name who, through what, and how quickly.
- **Handle by hand**: a written procedure outside the app, with the person responsible.
- **Accept**: do nothing, with the reason.

Hold each proposal to these tests:

- **Independent**: the control works without the honesty of the person it guards against. A confirmation the teller can tick on the customer's behalf fails. A notice sent straight to the customer passes.
- **Affordable**: the honest majority pays for it on every transaction. Scale it to the amount at stake, for example only above a limit.
- **Staffed**: a small office may lack a second person. Then propose a compensating check, such as a daily review by someone who does not handle the money.
- **Has a fallback**: say what happens when the control itself cannot run (no phone, no signal, approver away) and make sure the fallback leaves a trace.
- **Honest**: say what still gets through.

## 4. Ask

High incidents become questions in the grilling rounds, a few per round, next to the feature they belong to. Tell each as a short story in the user's own terms, with the recommendation and a source link. An example from a savings cooperative:

> ❓ **Q3** - **Withdrawal without the member's knowledge**: A teller records a withdrawal from Bu Sari's savings and keeps the cash. The books balance, and Bu Sari finds out months later. How should this be handled?
>
> ➡️ Detect every withdrawal and prevent large ones: the member gets a message straight from the app for each withdrawal, and amounts above a limit need approval from someone other than the teller. Members without a phone sign the printed receipt, and the supervisor sees a daily list of those withdrawals. A small theft from a member who ignores messages can still get through.

List the remaining incidents in one compact table with a proposed outcome each, for the user to accept in one answer or object to by row.

An answer can create new incidents (an approver can collude, a message can fail). Run the lenses once over each new control.

Done when every incident has an outcome the user accepted.

## 5. Carry it into the build

- **Spec**: add a table under Implementation Decisions headed as the project's language would put "When things go wrong": incident, outcome, control, what still gets through. Prevented and detected incidents also become user stories, such as "As a member, I want to be told of every withdrawal, so that I notice one I did not make". Accepted ones go under Out of Scope with their reason, and manual procedures under Further Notes.
- **Tickets**: a control ships in the same ticket as the feature it protects, as an acceptance criterion that states the bad attempt and its result. When a control needs its own ticket, mark whether it must be done before real use.
- **Tests**: every prevented incident gets a test that attempts it and is refused, at the layer that enforces it, since hiding a button prevents nothing. Every detected one gets a test that the right person is told.
- **Features already built**: compare the accepted outcomes with the code. Each gap becomes a new ticket.
