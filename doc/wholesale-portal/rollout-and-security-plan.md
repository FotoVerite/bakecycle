# Wholesale ordering portal — rollout, onboarding and access control

Working plan for the Bien Cuit wholesale team and for engineering. Drafted 19 Nov 2026 from
the Matt/Zack thread of 16–18 Nov. Everything here is a proposal; the open decisions are
listed at the end.

---

## 1. The one decision everything else hangs off

**An account is a company. A login is a person. A login is that person's work email address.**

Not one shared password per company. Not "the Smith St Cafe login". One row per human, keyed
to `dana@smithstcafe.com`.

This is the whole answer to the rogue-or-fired-employee problem, because it borrows the
customer's own offboarding process. When Smith St Cafe fires Dana, the first thing they do —
before they think about us — is disable her mailbox. If her way into our portal is a
single-use link sent to that mailbox, her access dies at the same moment, with nobody at Bien
Cuit having been told anything.

A shared company login inverts that: it survives every departure, it gets written on a sticky
note by the POS, and it cannot be revoked for one person without breaking it for everyone.
Every other control below is a backstop. This is the control.

---

## 2. What we are actually defending against

Matt's read is right: the surface is small. The portal is a separate area, its own login, no
path into the main app, and a customer can only change quantities on their own orders. There
is no payment flow, no file upload, no admin escalation path. A classic external attacker gets
very little even on a full compromise of one account.

So rank the risks by what they'd actually cost:

**1. A credential that outlives the relationship.** (High likelihood, medium cost.) The fired
employee, the departed manager, the agency that did their ordering for three months. Nobody
tells us. Addressed by §1, §5 and §6.

**2. Sabotage, not theft.** (Low likelihood, high cost.) The interesting attack here isn't
reading data — it's a disgruntled ex-employee setting the standing order to zero on a Tuesday
night, or to 10× on a Friday. **A malicious zero costs as much as a malicious 2,000** and most
limit schemes only look upward. Addressed by §4 and §7.

**3. Account takeover by redirecting mail.** (Low likelihood, high cost.) The standard move:
change the account's email to a personal address, then "forget" the password and reset into
it. Closed by not letting portal users change their own email at all (§4).

**4. The staff side.** (Low likelihood, highest cost — and not in the original thread.) A
phished or shared wholesale-team account can see and change *every* customer. That is a bigger
blast radius than any customer login, and it sits inside Bakecycle where the controls are ours
to get right. Worth naming now rather than after the pilot.

**5. Tenant scoping bugs.** (Low likelihood, high cost.) A missing `client_id` in a query
showing one customer another's orders. Addressed by §8.

Not on the list, deliberately: brute-force, credential stuffing and bot traffic. They're real
but they're solved by three lines of configuration (§8), not by planning.

---

## 3. Who can do what

| | Order for their own company | See their company's order history | See prices |
|---|---|---|---|
| **Point person** | yes | yes | no |
| **Wholesale team** (staff) | on behalf | yes, all accounts | yes |

**One login per account, for now.** A single named point person per client. Multiple users
per company is an additional feature, not a launch requirement, and deferring it removes the
whole question of who may add or remove a colleague — along with the risk that a disgruntled
manager locks out everyone else. The cost is named in §6.

**Nobody on the customer side can change their own email address.** It is set by the wholesale
team at onboarding and changed only by them. This single rule closes risk #3 completely.

**No prices in the portal at launch.** Nothing in the thread asks for them, wholesale pricing
is commercially sensitive, and leaving them out removes a whole category of exposure for free.
Quantities only. Invoicing stays where it is.

---

## 4. Limits, and the ones nobody thinks of

Per product, two upward thresholds — both already in the prototype:

- **Confirm above N.** The customer must re-read and confirm the number before submitting. This
  is the stray-keystroke guard: it catches 2000 typed where 200 was meant, which is the realistic
  version of Matt's "spam 2000 rolls", far more likely than malice.
- **Call us above M.** Submits, but lands in the staff queue and nobody bakes it until a human
  has spoken to the customer.

And two that aren't in the thread but should be:

- **Flag a large *decrease* too.** A standing order dropping by more than, say, 70% is as
  disruptive as a spike and is the actual shape of sabotage. Same queue, same phone call.
- **Email the point person on every submitted change,** whoever sent it. Not a digest — a
  message, immediately, naming the person and the change. This is the cheapest detection
  control available: a sabotaged order is visible to someone who cares within minutes, which
  matters far more than any limit, because it catches the attack nobody predicted.

**Decided 19 Nov: no email on sign-in.** Notifications are for changes, not logins. A message
every time someone opens the portal is noise, and noise is exactly how the change notification
above stops being read. The earlier suggestion to notify on sign-in and reset requests is
dropped; rate limiting and the quarterly review cover that ground without the inbox cost.

**Set once, not per account.** Both thresholds are multiples of the standing quantity — confirm
above 2×, call above 5×, flag decreases over 70%. Expressed as multiples they scale to each
product by themselves, so there is nothing to configure when an account is created and nothing
to revisit when a product is added. Tune the three numbers after the pilot; they are guesses,
but they are three guesses rather than three per account.

---

## 5. Onboarding a customer — the runbook

Owned by the wholesale team. No self-signup exists anywhere in the product, so an account
exists only because someone here made it.

**Before you touch the portal**
1. The customer is already a Bakecycle client with a current standing order. The portal attaches
   to a client; it never creates one.
2. Agree on the call who the **point person** is: one person, named, with authority to order.
3. Get their **work** email address. Not `info@`, not a personal Gmail, not a shared mailbox.
   Say this plainly on the call; it is the single most important thing the customer has to
   agree to, and with one login per account there is no fallback if they get it wrong.

**In the portal**
4. Attach the account.
5. Check the derived list. Whatever is on their standing order is already available, delivery
   days included. Nothing to tick — and nothing that is not on it appears for them.
6. Optionally add **occasional extras**: things they don't buy weekly but might ask for. Leave
   it empty if unsure; it is one click to add later.
7. Add the point person.
8. Send a single-use setup link. **Never set a password for a customer and never send one.**
   If they ask, that is the moment to explain why.

**After**
9. 15-minute walkthrough call with the point person — sheet, cutoff, the two order kinds,
   what to do when something isn't listed. Record it once and reuse it.
10. Send the FAQ (§10) and put the date of the first quarterly review (§6) in the calendar.
11. Watch their first two submissions by hand before trusting the queue.

Target: five minutes of staff time per account, plus the call. The form is a client, a name and an email; everything else comes from the standing order.

---

## 6. Offboarding — the control that actually matters

**When we're told.** One click, same day. Deactivation must end any session already open, not
just block the next sign-in. The customer gets a confirmation; the point person gets a copy.
The user's past orders stay attributed to them — never delete the person, deactivate them.

**When we're not told.** This is the real case, and it needs a control that doesn't depend on
anyone remembering:

> **Quarterly access review.** Every three months the point person confirms, in one click,
> that they are still the right contact. An account that hasn't replied by the due date has
> its login **paused** until someone does.

**The weakness, named.** With one login per account, this asks the point person to confirm
themselves — weaker than asking a manager about their staff, which is what the review will
become once multiple users exist. So the signal to act on is not the missing reply, it is the
**bounce**: a departed point person's mailbox is normally disabled by their employer, so the
review email fails to deliver. Treat an undeliverable review as an immediate pause, not as an
unanswered one. Until multi-user access ships, that bounce and the wholesale team's weekly
contact with these customers are the detection, and both should be stated as such rather than
assumed.

Pausing is not deleting; it reverses the moment they confirm. Make the email boring and make
the confirm one click, because a review that takes effort gets rubber-stamped and stops being a
control. This single mechanism catches the departure nobody mentioned, which is precisely the
thing Matt flagged and the thing no amount of password policy will touch.

Three months is a starting point. If a pilot customer turns over staff faster, shorten it for
them.

---

## 7. Rollout

**Phase 1 — pilot, temporary orders only.** Three to five accounts, picked for a named,
responsive point person rather than for order volume. Temporary orders only: they affect one
date and nothing persists, so the worst case is one bad delivery. Prices off. Every submission
reviewed by hand for the first two weeks.

*Gate to phase 2:* four consecutive weeks with no order needing manual correction after
submission; every pilot contact has completed one access review; the wholesale team reports
less time spent on ordering than before, not more.

**Phase 2 — standing orders, behind the queue.** Standing changes never auto-apply. They land in
the approval queue and a human accepts or rejects with a reason. This is the risk gradient that
makes standing orders safe to ship: the customer gets self-service, we keep the final write.

*Gate to phase 3:* the queue is being cleared the same day, consistently; rejection reasons are
mostly "customer meant something else", not "system got it wrong".

**Phase 3 — general availability.** Onboard in batches of five. Auto-apply standing changes
within limits, keeping the queue for anything flagged.

Zack's instinct in the thread — pilot on temp orders, don't roll out without standing orders —
is exactly this shape. The only thing added is that standing orders can ship *reviewed* well
before they ship *automatic*.

---

## 8. Engineering checklist

Rails 8 / Devise / Pundit, as the app already is.

- **A separate Devise model and scope** for portal users (`PortalUser` or similar), not the
  staff `User` with a flag. Separate warden scope, separate session, separate views. A flag on
  the existing model is one bad `if` away from a customer reaching an internal page.
- **Deactivation ends live sessions.** Devise checks `active_for_authentication?` on each
  request (the `activatable` hook), so returning false there logs the user straight out — worth
  confirming with a request spec rather than taking on trust, since the whole offboarding story
  rests on it.
- **Passwordless by default.** A signed, single-use, 15-minute link to the stored work email.
  Either a small hand-rolled token on `Rails.application.message_verifier` or an off-the-shelf
  Devise passwordless gem. It removes password reuse, removes the reset flow as an attack
  surface, and removes Zack's "what happens when they lose a password" question entirely. Keep
  `recoverable` only if we decide to offer passwords at all.
- **Email is immutable to the user.** No self-service change, no "confirm new email" flow on the
  customer side. Staff-only, and the change is logged and notified to both addresses.
- **Throttle sign-in and link requests** with `rack-attack`, by IP and by email address, plus
  Devise `lockable`. Three lines of config; closes the brute-force question.
- **Idle timeout** via Devise `timeoutable`. Short — 30 minutes — because a tablet on a bakery
  counter is a shared device. "Remember me" off.
- **Scope in one place.** Every portal query goes through a single scoped entry point keyed on
  the signed-in user's client, enforced by a Pundit policy, not re-derived per controller. The
  app's existing multi-tenant lesson applies: a missing scope is a real bug even when it isn't a
  performance one.
- **Audit every write.** PaperTrail is already on `OrderItem`. Portal submissions must be
  attributed to the named portal user and survive that user's deactivation. Note the existing
  `yaml_column_permitted_classes` gotcha before trusting an empty `object_changes`.
- **Staff-side hygiene** (risk #4): named staff accounts only, no shared wholesale login, MFA on
  the staff side if anywhere, and the staff view of a customer account logged like any other
  write.
- **The escape-hatch text and the FAQ are editable records,** not strings in a template. Zack
  asked for this explicitly — a menu change shouldn't need a deploy.

No customer-side MFA at launch. For bread ordering it buys little against the risks above and
costs adoption; §1 and §6 do the work it would do.

---

## 9. What the customer sees when something goes wrong

- **Past the cutoff:** the date isn't offered, and the notice names the next one. It is not an
  error — the customer did nothing wrong.
- **A closure:** purple, labelled "Closed", never red.
- **Over a limit:** amber, in the row, before submit — never a rejection afterwards.
- **A rejected standing change:** an email with the reason, written by the person who rejected
  it. A rejection is never silent.
- **Anything we don't handle:** one sentence, bottom of the sheet, pointing at
  `wholesale@biencuit.com`.

---

## 10. What the team needs before the pilot

- A named point person for `wholesale@biencuit.com` and a stated response time. The whole
  escape-hatch design assumes someone answers. A customer emailing at 1:55 pm about a 2:00 pm
  cutoff needs to know whether that works.
- The FAQ, owned by the wholesale team, editable in the app. Starting set is in the prototype's
  Help page.
- A script for the onboarding call, including the work-email rule and why.
- A decision on who clears the approval queue, and by when each day.

---

## 11. Open decisions

1. **Passwords or links only?** Recommendation: links only. Needs Zack's read on whether
   customers will accept it.
2. **Prices in the portal?** Recommendation: no, not at launch.
3. **Review cadence** — quarterly proposed. Monthly for high-turnover accounts?
4. **Who are the pilot three?** Needs a name, not a profile.
5. **Decrease flagging threshold** — 70% is a guess and should be checked against real order
   history before it goes in.
6. **Does the point person get every change email, or a daily digest?** Recommendation: every
   change, because the detection value is in the immediacy.
7. **When does multi-user access land?** Deferred past launch by decision, 19 Nov. It is the
   thing that makes the quarterly review work properly, so it should not drift far.
