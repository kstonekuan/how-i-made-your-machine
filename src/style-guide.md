# How I Made Your Machine

_A guide to writing software for humans and agents: the story of how I made your machine._

> Install as an agent skill: `npx skills add kstonekuan/how-i-made-your-machine`

## Purpose

This guide lays out how we should write code for maintainability, type safety, and behavior-first testing across projects.
It sets strong defaults, with room for justified exceptions when the tradeoff is clear.

## Core Principles

- Make invalid states hard to represent.
- Model domain concepts explicitly instead of using ad-hoc primitives.
- Use the type system and compiler as first-line quality gates.
- Optimize for readable intent over clever implementation.
- Parse external input into domain types at system boundaries; trust refined types downstream.
- Keep decisions in pure functions that return values; perform I/O in a thin shell around them.
- Test business behavior rather than framework or library internals.

## Type Safety and Relying on the Compiler

Using a type-safe language is not enough on its own.
We have to be intentional about how we model data and behavior so the compiler and static analysis can do real work for us.
It is easy to write code that technically type-checks while still side-stepping most of those guarantees.

Rúnar Bjarnason puts it well in [Constraints Liberate, Liberties Constrain](https://www.youtube.com/watch?v=GqmsQeSzMdw).

Every freedom we give one part of a system is something another part may have to account for.
If a function can return any string, every caller has to consider what that string might be.
If it can only return three variants, every caller knows exactly what to expect.

By constraining what we can express, we gain freedom in how we reason about, compose, and change our code.

Here are some patterns that are useful to follow:

- Prefer domain types over raw strings and loosely typed containers.
- Use unions/enums/typed variants when valid values are finite.
- Favor exhaustive pattern matching where possible.
- Represent unknown external values explicitly (`Unknown*`) instead of falling back silently.
- Avoid weakening types (`any`, broad casts, untyped flows) unless unavoidable.
- Prefer functions that return refined types over void-returning validation that discards what it learns.
- Avoid duplicating the same fact across multiple fields or structures; keep one source of truth.

### Type Design Signals

- If the value set is finite, use a union/enum instead of `string`.
- If states are mutually exclusive, use one state union/enum instead of multiple booleans.
- If function inputs represent domain concepts, use those domain types directly.
- If a function validates a condition and returns void, it is probably discarding information — return a refined type instead.
- If the same value is stored in two places, one will eventually be wrong — derive it or pick a single owner.

### Example 1: Finite Value Set as Variants

<Tabs groupId="finite-values">
  <TabItem value="pseudocode" label="Pseudocode" default>

```text
Under-modeled:
  status: string

Better modeled:
  Status = "draft" | "published" | "archived"
  status: Status
```

  </TabItem>
  <TabItem value="typescript" label="TypeScript">

```ts
// Bad: unconstrained string allows invalid values.
const underModeledStatus: string = "draff";

// Good: finite union prevents invalid states.
type Status = "draft" | "published" | "archived";
const modeledStatus: Status = "draft";
```

  </TabItem>
  <TabItem value="rust" label="Rust">

```rust
// Bad: free-form string can carry invalid values.
let under_modeled_status = "draff";

// Good: enum constrains the value set.
enum Status {
    Draft,
    Published,
    Archived,
}

let modeled_status = Status::Draft;
let _ = (under_modeled_status, modeled_status);
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
# Bad: unconstrained string allows invalid values.
under_modeled_status: str = "draff"

# Good: StrEnum constrains valid values.
from enum import StrEnum

class Status(StrEnum):
    DRAFT = "draft"
    PUBLISHED = "published"
    ARCHIVED = "archived"

modeled_status: Status = Status.DRAFT
```

  </TabItem>
</Tabs>

### Example 2: Boolean Combinations to State Variants

<Tabs groupId="boolean-state">
  <TabItem value="pseudocode" label="Pseudocode" default>

```text
Under-modeled:
  is_draft: boolean
  is_published: boolean
  is_archived: boolean

Better modeled:
  ContentState = "draft" | "published" | "archived"
  content_state: ContentState
```

  </TabItem>
  <TabItem value="typescript" label="TypeScript">

```ts
// Bad: boolean combinations allow impossible states.
const isDraft = true;
const isPublished = true;
const isArchived = false;

// Good: one variant encodes one valid state.
type ContentState = "draft" | "published" | "archived";
const contentState: ContentState = "published";
void [isDraft, isPublished, isArchived];
```

  </TabItem>
  <TabItem value="rust" label="Rust">

```rust
// Bad: booleans can contradict each other.
struct UnderModeledContentState {
    is_draft: bool,
    is_published: bool,
    is_archived: bool,
}

// Good: enum enforces one state at a time.
enum ContentState {
    Draft,
    Published,
    Archived,
}

let under_modeled_content_state = UnderModeledContentState {
    is_draft: true,
    is_published: true,
    is_archived: false,
};
let modeled_content_state = ContentState::Published;
let _ = (
    under_modeled_content_state.is_draft,
    under_modeled_content_state.is_published,
    under_modeled_content_state.is_archived,
    modeled_content_state,
);
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
# Bad: booleans can represent impossible combinations.
is_draft = True
is_published = True
is_archived = False

# Good: Literal constrains to one valid state.
from typing import Literal

ContentState = Literal["draft", "published", "archived"]

content_state: ContentState = "published"
_ = (is_draft, is_published, is_archived, content_state)
```

  </TabItem>
</Tabs>

### Example 3: Functions Consume Domain Types

<Tabs groupId="function-inputs">
  <TabItem value="pseudocode" label="Pseudocode" default>

```text
Under-modeled:
  schedule_message(channel: string, is_immediate: boolean, is_scheduled: boolean)

Better modeled:
  Channel = "email" | "sms" | "push"
  DeliveryMode = "immediate" | "scheduled"
  schedule_message(channel: Channel, delivery_mode: DeliveryMode)
```

  </TabItem>
  <TabItem value="typescript" label="TypeScript">

```ts
// Bad: primitives hide domain intent and allow contradictions.
function scheduleMessageUnderModeled(
  channel: string,
  isImmediate: boolean,
  isScheduled: boolean,
): void {
  void [channel, isImmediate, isScheduled];
}

// Good: explicit domain types make valid states clear.
type Channel = "email" | "sms" | "push";
type DeliveryMode = "immediate" | "scheduled";

function scheduleMessage(channel: Channel, deliveryMode: DeliveryMode): void {
  void [channel, deliveryMode];
}
```

  </TabItem>
  <TabItem value="rust" label="Rust">

```rust
// Bad: primitives allow invalid channels and conflicting mode flags.
fn schedule_message_under_modeled(channel: &str, is_immediate: bool, is_scheduled: bool) {
    let _ = (channel, is_immediate, is_scheduled);
}

// Good: domain enums constrain function inputs.
enum Channel {
    Email,
    Sms,
    Push,
}

enum DeliveryMode {
    Immediate,
    Scheduled,
}

fn schedule_message(channel: Channel, delivery_mode: DeliveryMode) {
    let _ = (channel, delivery_mode);
}
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
# Bad: primitive inputs accept invalid values and contradictory flags.
def schedule_message_under_modeled(
    channel: str,
    is_immediate: bool,
    is_scheduled: bool,
) -> None:
    _ = (channel, is_immediate, is_scheduled)

# Good: domain literals constrain allowed values.
from typing import Literal

Channel = Literal["email", "sms", "push"]
DeliveryMode = Literal["immediate", "scheduled"]

def schedule_message(channel: Channel, delivery_mode: DeliveryMode) -> None:
    _ = (channel, delivery_mode)
```

  </TabItem>
</Tabs>

## Parse at Boundaries

Validation checks a condition and throws or returns nothing.
Parsing checks the same condition but returns a refined type that carries the proof forward.
When we validate and discard what we learned, every downstream function has to re-check or trust blindly.
Alexis King's [Parse, Don't Validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/) describes this well and clearly.

Parse external input at system boundaries — user input, API responses, config files, webhook payloads — then pass the refined type through the rest of the system.
Avoid scattering validation logic across business code (sometimes called "shotgun parsing"), where invalid input may be partially processed before being rejected.
Example 14 in Exceptions shows a real-world instance of this pattern for partner webhooks.

### Example 4: Return a Refined Type Instead of Void

<Tabs groupId="parse-not-validate">
  <TabItem value="pseudocode" label="Pseudocode" default>

```text
Validation (discards knowledge):
  validate_email(input: string) -> void     # throws on failure
  send_welcome(email: string)               # must trust caller or re-check

Parsing (preserves knowledge):
  parse_email(input: string) -> Email       # returns proof or error
  send_welcome(email: Email)                # type guarantees validity
```

  </TabItem>
  <TabItem value="typescript" label="TypeScript">

```ts
// Bad: validates but returns void — caller still holds a raw string.
function validateEmail(input: string): void {
  if (!input.includes("@")) {
    throw new Error("invalid email");
  }
}

function sendWelcomeUnderModeled(email: string): void {
  validateEmail(email);
  // email is still string — nothing prevents passing an unchecked value.
  void email;
}

// Good: parse once at the boundary, carry proof in the type.
type Email = string & { readonly __brand: "Email" };

function parseEmail(input: string): Email {
  if (!input.includes("@")) {
    throw new Error("invalid email");
  }
  return input as Email;
}

function sendWelcome(email: Email): void {
  // No re-validation needed — the type proves it was parsed.
  void email;
}
```

  </TabItem>
  <TabItem value="rust" label="Rust">

```rust
// Bad: validates but returns nothing — caller still holds a raw &str.
fn validate_email(input: &str) {
    if !input.contains('@') {
        panic!("invalid email");
    }
}

fn send_welcome_under_modeled(email: &str) {
    validate_email(email);
    // email is still &str — nothing prevents passing an unchecked value.
    let _ = email;
}

// Good: parse once at the boundary, carry proof in the type.
struct Email(String);

impl Email {
    fn parse(input: &str) -> Result<Self, String> {
        if !input.contains('@') {
            return Err(format!("invalid email: {input}"));
        }
        Ok(Self(input.to_owned()))
    }
}

fn send_welcome(email: &Email) {
    // No re-validation needed — the type proves it was parsed.
    let _ = email;
}

let _ = (send_welcome_under_modeled as fn(&str), send_welcome as fn(&Email));
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
# Bad: validates but returns None — caller still holds a raw str.
def validate_email(input: str) -> None:
    if "@" not in input:
        raise ValueError("invalid email")

def send_welcome_under_modeled(email: str) -> None:
    validate_email(email)
    # email is still str — nothing prevents passing an unchecked value.
    _ = email

# Good: parse once at the boundary, carry proof in the type.
from typing import NewType

Email = NewType("Email", str)

def parse_email(input: str) -> Email:
    if "@" not in input:
        raise ValueError("invalid email")
    return Email(input)

def send_welcome(email: Email) -> None:
    # No re-validation needed — the type proves it was parsed.
    _ = email
```

  </TabItem>
</Tabs>

### Example 5: Smart Constructors for Non-Structural Invariants

When an invariant cannot be captured by a union or enum — like a numeric range, a non-empty list, or a formatted string — use an opaque type with a constructing function that enforces the constraint.
Downstream code receives the refined type and never needs to re-validate.

<Tabs groupId="smart-constructors">
  <TabItem value="pseudocode" label="Pseudocode" default>

```text
Under-modeled:
  percentage: number               # caller must remember 0-100

Better modeled:
  Percentage = opaque(number)      # only created through constructor
  make_percentage(n: number) -> Percentage | error
```

  </TabItem>
  <TabItem value="typescript" label="TypeScript">

```ts
// Bad: raw number allows out-of-range values.
function applyDiscountUnderModeled(percentage: number): void {
  void percentage; // nothing prevents 150 or -3
}

// Good: branded type enforces range at construction.
type Percentage = number & { readonly __brand: "Percentage" };

function makePercentage(value: number): Percentage {
  if (value < 0 || value > 100) {
    throw new RangeError(`percentage out of range: ${value}`);
  }
  return value as Percentage;
}

function applyDiscount(percentage: Percentage): void {
  // Safe to use directly — construction guarantees 0-100.
  void percentage;
}
```

  </TabItem>
  <TabItem value="rust" label="Rust">

```rust
// Bad: raw f64 allows out-of-range values.
fn apply_discount_under_modeled(percentage: f64) {
    let _ = percentage; // nothing prevents 150.0 or -3.0
}

// Good: newtype with a constructor enforces the range.
struct Percentage(f64);

impl Percentage {
    fn new(value: f64) -> Result<Self, String> {
        if !(0.0..=100.0).contains(&value) {
            return Err(format!("percentage out of range: {value}"));
        }
        Ok(Self(value))
    }

    fn value(&self) -> f64 {
        self.0
    }
}

fn apply_discount(percentage: &Percentage) {
    // Safe to use directly — construction guarantees 0-100.
    let _ = percentage.value();
}

let _ = apply_discount_under_modeled;
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
# Bad: raw float allows out-of-range values.
def apply_discount_under_modeled(percentage: float) -> None:
    _ = percentage  # nothing prevents 150.0 or -3.0

# Good: NewType + constructor enforces the range.
from typing import NewType

Percentage = NewType("Percentage", float)

def make_percentage(value: float) -> Percentage:
    if not (0 <= value <= 100):
        raise ValueError(f"percentage out of range: {value}")
    return Percentage(value)

def apply_discount(percentage: Percentage) -> None:
    # Safe to use directly — construction guarantees 0-100.
    _ = percentage
```

  </TabItem>
</Tabs>

## Modeling Recoverable Outcomes vs Errors

Not every failure is an error.
Some failures are expected outcomes the caller branches on — "user not found", "row already exists", "rate-limited, retry later".
Others are genuinely exceptional, and the only sensible response is to log them at a top-level handler and bail.

Model the two cases differently:

- **Recoverable outcomes** belong in the success type as variants the caller pattern-matches on. They are part of the function's contract, and the type system should force every caller to handle each case.
- **Errors** are unrecoverable propagation. They flow through the failure channel toward a single top-level handler that logs and exits. Callers don't branch on them — they propagate. An opaque, contextual error type (`anyhow::Error` in Rust, a plain `Error`/`Exception` elsewhere) is enough; the type system shouldn't push callers to enumerate variants they will never branch on.

This keeps "make invalid states unrepresentable" honest: the *recoverable* state space gets explicit variants, while the *error* channel stays an opaque escape hatch.
A typed error enum (e.g. `thiserror`) is only worth introducing when a downstream caller genuinely needs to discriminate failure modes — and even then, prefer moving the discriminating cases to the success side first.

### Example 6: Outcome Variants on the Success Side

<Tabs groupId="outcomes-vs-errors">
  <TabItem value="pseudocode" label="Pseudocode" default>

```text
Conflated:
  fetch_user(id) -> Result<User, FetchUserError>
                                       NotFound | Stale | Database | Network
  caller must triage which error variants are recoverable

Separated:
  fetch_user(id) -> Result<UserLookup, OpaqueError>
                              Found(User) | NotFound | Stale
  caller pattern-matches on UserLookup; OpaqueError just propagates
```

  </TabItem>
  <TabItem value="typescript" label="TypeScript">

```ts
interface User {
  id: string;
  name: string;
}

// Bad: every recoverable case stuffed into the error channel.
// Callers must triage which thrown shapes to handle and which to rethrow.
class FetchUserError extends Error {
  constructor(
    readonly kind: "NotFound" | "Stale" | "Database" | "Network",
    message: string,
  ) {
    super(message);
  }
}

async function fetchUserUnderModeled(id: string): Promise<User> {
  throw new FetchUserError("NotFound", `no user with id ${id}`);
}

// Good: recoverable cases as a discriminated union on the success side.
// Real errors are thrown and propagate to the top-level handler.
type UserLookup =
  | { kind: "Found"; user: User }
  | { kind: "NotFound" }
  | { kind: "Stale" };

async function fetchUser(id: string): Promise<UserLookup> {
  // Database/network failures are thrown, not returned — the caller
  // branches on UserLookup and lets exceptions propagate.
  void id;
  return { kind: "NotFound" };
}

async function handleRequest(id: string): Promise<string> {
  const lookup = await fetchUser(id);
  switch (lookup.kind) {
    case "Found":
      return `welcome, ${lookup.user.name}`;
    case "NotFound":
      return "no such user";
    case "Stale":
      return "please refresh";
  }
}

void (fetchUserUnderModeled as (id: string) => Promise<User>);
void handleRequest;
```

  </TabItem>
  <TabItem value="rust" label="Rust">

```rust
struct UserId(String);
struct User {
    name: String,
}

// Bad: recoverable cases mixed into the error type. Callers must remember
// which variants are bubble-up vs handle-here, and the signature suggests
// they're equally important.
enum FetchUserError {
    NotFound,
    Stale,
    Database(String),
    Network(String),
}

fn fetch_user_under_modeled(id: &UserId) -> Result<User, FetchUserError> {
    let _ = id;
    Err(FetchUserError::NotFound)
}

// Good: recoverable outcomes are variants on the success side.
// Real errors flow through anyhow to the top-level handler.
enum UserLookup {
    Found(User),
    NotFound,
    Stale,
}

fn fetch_user(id: &UserId) -> anyhow::Result<UserLookup> {
    // Database/network failures use `?` and propagate as anyhow::Error.
    let _ = id;
    Ok(UserLookup::NotFound)
}

fn handle_request(id: &UserId) -> anyhow::Result<String> {
    Ok(match fetch_user(id)? {
        UserLookup::Found(user) => format!("welcome, {}", user.name),
        UserLookup::NotFound => "no such user".to_owned(),
        UserLookup::Stale => "please refresh".to_owned(),
    })
}

let _ = (
    fetch_user_under_modeled as fn(&UserId) -> Result<User, FetchUserError>,
    handle_request as fn(&UserId) -> anyhow::Result<String>,
);
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class User:
    id: str
    name: str

# Bad: every recoverable case stuffed into a single exception type.
# Callers must remember which `kind` values to handle vs re-raise.
class FetchUserError(Exception):
    def __init__(self, kind: str, message: str) -> None:
        super().__init__(message)
        self.kind = kind

def fetch_user_under_modeled(id: str) -> User:
    raise FetchUserError("NotFound", f"no user with id {id}")

# Good: recoverable cases as a tagged union on the success side.
# Real errors are raised and propagate to the top-level handler.
@dataclass(frozen=True)
class UserFound:
    user: User

@dataclass(frozen=True)
class UserNotFound:
    pass

@dataclass(frozen=True)
class UserStale:
    pass

UserLookup = UserFound | UserNotFound | UserStale

def fetch_user(id: str) -> UserLookup:
    # Database/network failures are raised, not returned — the caller
    # pattern-matches on UserLookup and lets exceptions propagate.
    _ = id
    return UserNotFound()

def handle_request(id: str) -> str:
    match fetch_user(id):
        case UserFound(user):
            return f"welcome, {user.name}"
        case UserNotFound():
            return "no such user"
        case UserStale():
            return "please refresh"

_ = (fetch_user_under_modeled, handle_request)
```

  </TabItem>
</Tabs>

## Functional Core, Imperative Shell

Parsing at boundaries governs how data comes in. This governs how effects go out.

Keep decisions in pure functions that take values and return values.
Push I/O — database, network, clock, filesystem — into a thin shell that gathers inputs, calls the core, and carries out what it returns.

- The core never performs I/O. It returns a value describing what should happen, ideally a variant the shell matches exhaustively.
- Pass the current time, random values, and loaded records into the core as arguments instead of fetching them inside it.
- The shell has few branches of its own: load, ask the core, perform the result.

The core can then be tested with plain values and no mocks, and the shell is simple enough that a few integration tests cover it.

For the full walkthrough, watch Gary Bernhardt's [Functional Core, Imperative Shell](https://www.destroyallsoftware.com/screencasts/catalog/functional-core-imperative-shell).

### Example 7: Decide in the Core, Act in the Shell

<Tabs groupId="functional-core-imperative-shell">
  <TabItem value="pseudocode" label="Pseudocode" default>

```text
Interleaved:
  renew_subscription(id):
    subscription = database.load(id)
    if expired(subscription, clock.now()): payment.charge(...)
    else if expiring_soon(...): email.send_reminder(...)
  every branch needs a fake database, clock, payment provider, and mailer to test

Separated:
  decide_renewal(subscription, now) -> Charge(amount) | SendReminder | NoAction   // pure
  renew_subscription(id):                                                         // shell
    decision = decide_renewal(database.load(id), clock.now())
    match decision and perform the one effect it names
```

  </TabItem>
  <TabItem value="typescript" label="TypeScript">

```ts
interface Subscription {
  customerId: string;
  priceInCents: number;
  expiresAt: Date;
  autoRenews: boolean;
}

declare function loadSubscription(subscriptionId: string): Promise<Subscription>;
declare function chargeCustomer(customerId: string, amountInCents: number): Promise<void>;
declare function sendRenewalReminder(customerId: string): Promise<void>;

const REMINDER_WINDOW_IN_MILLISECONDS = 7 * 24 * 60 * 60 * 1000;

// Bad: decisions and effects are interleaved. Testing any branch needs a
// fake database, clock, payment provider, and mailer.
async function renewSubscriptionUnderModeled(subscriptionId: string): Promise<void> {
  const subscription = await loadSubscription(subscriptionId);
  const millisecondsUntilExpiry = subscription.expiresAt.getTime() - Date.now();
  if (subscription.autoRenews && millisecondsUntilExpiry <= 0) {
    await chargeCustomer(subscription.customerId, subscription.priceInCents);
  } else if (!subscription.autoRenews && millisecondsUntilExpiry <= REMINDER_WINDOW_IN_MILLISECONDS) {
    await sendRenewalReminder(subscription.customerId);
  }
}

// Good: the core is pure — values in, a decision out.
type RenewalDecision =
  | { kind: "Charge"; amountInCents: number }
  | { kind: "SendReminder" }
  | { kind: "NoAction" };

function decideRenewal(subscription: Subscription, now: Date): RenewalDecision {
  const millisecondsUntilExpiry = subscription.expiresAt.getTime() - now.getTime();
  if (subscription.autoRenews && millisecondsUntilExpiry <= 0) {
    return { kind: "Charge", amountInCents: subscription.priceInCents };
  }
  if (!subscription.autoRenews && millisecondsUntilExpiry <= REMINDER_WINDOW_IN_MILLISECONDS) {
    return { kind: "SendReminder" };
  }
  return { kind: "NoAction" };
}

// The shell gathers inputs, asks the core, and performs the effect it names.
async function renewSubscription(subscriptionId: string): Promise<void> {
  const subscription = await loadSubscription(subscriptionId);
  const decision = decideRenewal(subscription, new Date());
  switch (decision.kind) {
    case "Charge":
      return chargeCustomer(subscription.customerId, decision.amountInCents);
    case "SendReminder":
      return sendRenewalReminder(subscription.customerId);
    case "NoAction":
      return;
  }
}

void renewSubscriptionUnderModeled;
void renewSubscription;
```

  </TabItem>
  <TabItem value="rust" label="Rust">

```rust
use std::time::{Duration, SystemTime};

struct Subscription {
    customer_id: String,
    price_in_cents: u64,
    expires_at: SystemTime,
    auto_renews: bool,
}

const REMINDER_WINDOW: Duration = Duration::from_secs(7 * 24 * 60 * 60);

fn load_subscription(_subscription_id: &str) -> anyhow::Result<Subscription> {
    anyhow::bail!("not implemented")
}

fn charge_customer(_customer_id: &str, _amount_in_cents: u64) -> anyhow::Result<()> {
    Ok(())
}

fn send_renewal_reminder(_customer_id: &str) -> anyhow::Result<()> {
    Ok(())
}

// Bad: decisions and effects are interleaved. Testing any branch needs a
// fake database, clock, payment provider, and mailer.
fn renew_subscription_under_modeled(subscription_id: &str) -> anyhow::Result<()> {
    let subscription = load_subscription(subscription_id)?;
    let time_until_expiry = subscription
        .expires_at
        .duration_since(SystemTime::now())
        .unwrap_or(Duration::ZERO);
    if subscription.auto_renews && time_until_expiry.is_zero() {
        charge_customer(&subscription.customer_id, subscription.price_in_cents)?;
    } else if !subscription.auto_renews && time_until_expiry <= REMINDER_WINDOW {
        send_renewal_reminder(&subscription.customer_id)?;
    }
    Ok(())
}

// Good: the core is pure — values in, a decision out.
enum RenewalDecision {
    Charge { amount_in_cents: u64 },
    SendReminder,
    NoAction,
}

fn decide_renewal(subscription: &Subscription, now: SystemTime) -> RenewalDecision {
    // duration_since fails once the expiry is in the past; treat that as zero time left.
    let time_until_expiry = subscription
        .expires_at
        .duration_since(now)
        .unwrap_or(Duration::ZERO);
    if subscription.auto_renews && time_until_expiry.is_zero() {
        RenewalDecision::Charge { amount_in_cents: subscription.price_in_cents }
    } else if !subscription.auto_renews && time_until_expiry <= REMINDER_WINDOW {
        RenewalDecision::SendReminder
    } else {
        RenewalDecision::NoAction
    }
}

// The shell gathers inputs, asks the core, and performs the effect it names.
fn renew_subscription(subscription_id: &str) -> anyhow::Result<()> {
    let subscription = load_subscription(subscription_id)?;
    match decide_renewal(&subscription, SystemTime::now()) {
        RenewalDecision::Charge { amount_in_cents } => {
            charge_customer(&subscription.customer_id, amount_in_cents)
        }
        RenewalDecision::SendReminder => send_renewal_reminder(&subscription.customer_id),
        RenewalDecision::NoAction => Ok(()),
    }
}

let _ = (
    renew_subscription_under_modeled as fn(&str) -> anyhow::Result<()>,
    renew_subscription as fn(&str) -> anyhow::Result<()>,
);
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
from dataclasses import dataclass
from datetime import datetime, timedelta

@dataclass(frozen=True)
class Subscription:
    customer_id: str
    price_in_cents: int
    expires_at: datetime
    auto_renews: bool

REMINDER_WINDOW = timedelta(days=7)

def load_subscription(subscription_id: str) -> Subscription:
    raise NotImplementedError(subscription_id)

def charge_customer(customer_id: str, amount_in_cents: int) -> None:
    _ = (customer_id, amount_in_cents)

def send_renewal_reminder(customer_id: str) -> None:
    _ = customer_id

# Bad: decisions and effects are interleaved. Testing any branch needs a
# fake database, clock, payment provider, and mailer.
def renew_subscription_under_modeled(subscription_id: str) -> None:
    subscription = load_subscription(subscription_id)
    time_until_expiry = subscription.expires_at - datetime.now()
    if subscription.auto_renews and time_until_expiry <= timedelta(0):
        charge_customer(subscription.customer_id, subscription.price_in_cents)
    elif not subscription.auto_renews and time_until_expiry <= REMINDER_WINDOW:
        send_renewal_reminder(subscription.customer_id)

# Good: the core is pure — values in, a decision out.
@dataclass(frozen=True)
class Charge:
    amount_in_cents: int

@dataclass(frozen=True)
class SendReminder:
    pass

@dataclass(frozen=True)
class NoAction:
    pass

RenewalDecision = Charge | SendReminder | NoAction

def decide_renewal(subscription: Subscription, now: datetime) -> RenewalDecision:
    time_until_expiry = subscription.expires_at - now
    if subscription.auto_renews and time_until_expiry <= timedelta(0):
        return Charge(subscription.price_in_cents)
    if not subscription.auto_renews and time_until_expiry <= REMINDER_WINDOW:
        return SendReminder()
    return NoAction()

# The shell gathers inputs, asks the core, and performs the effect it names.
def renew_subscription(subscription_id: str) -> None:
    subscription = load_subscription(subscription_id)
    match decide_renewal(subscription, datetime.now()):
        case Charge(amount_in_cents):
            charge_customer(subscription.customer_id, amount_in_cents)
        case SendReminder():
            send_renewal_reminder(subscription.customer_id)
        case NoAction():
            pass

_ = (renew_subscription_under_modeled, renew_subscription)
```

  </TabItem>
</Tabs>

## Single Source of Truth for Behavior

When the same operation is exposed through more than one entry point — a single-target endpoint and a bulk endpoint, an internal API and a CLI wrapper, a UI button and a background job — write the operation once and have the other entry points wrap it.

The risk isn't repetition for its own sake. It's that the two paths share a contract today and silently drift tomorrow. A new validation, a new audit hook, a new lock acquisition — added to one path, forgotten on the other. Both paths still type-check, so the compiler won't catch the divergence.

Pick one path as the shared operation. Have it own validation, locking, mutation, and persistence, and return domain values rather than transport-shaped responses so non-HTTP callers (tests, jobs, scripts) can use it directly. The other entry points become thin wrappers that adapt arguments and shape responses.

**Treat one item as a special case of many.** When a one-item batch preserves the single-item contract, pass a one-element collection to the shared operation and adapt its result. If the calls differ in validation, side effects, or failure behavior, share only the steps with the same contract.

For bulk operations, decide the atomicity model deliberately and let the return type carry it:

- **Atomic** — succeed entirely or fail with a failed-index. Returns something like `Result<(), { failedAt: number, reason: ... }>`.
- **Tolerant** — return applied and missing lists, letting the caller act on partial success. Returns something like `{ applied: T[], missing: { item: T, reason: ... }[] }`.

### Example 8: Bulk Owns the Operation

<Tabs groupId="single-source-behavior">
  <TabItem value="pseudocode" label="Pseudocode" default>

```text
Drift-prone:
  add_user(group, user)       # validates cap, locks, persists
  add_users(group, users)     # validates cap, locks, persists — independently

Single source of truth:
  add_users(group, users)     # owns validation, locking, persistence
  add_user(group, user) = add_users(group, [user])
```

  </TabItem>
  <TabItem value="typescript" label="TypeScript">

```ts
type GroupId = string & { readonly __brand: "GroupId" };
type UserId = string & { readonly __brand: "UserId" };

declare function validateMembershipCap(group: GroupId, addCount: number): Promise<void>;
declare function withGroupLock<T>(group: GroupId, fn: () => Promise<T>): Promise<T>;
declare function persistMembership(group: GroupId, users: UserId[]): Promise<void>;

// Bad: two entry points implement the same operation independently.
// A rule added to one path (audit log, rate cap, new invariant) silently
// skips the other.
async function addUserUnderModeled(group: GroupId, user: UserId): Promise<void> {
  await validateMembershipCap(group, 1);
  await withGroupLock(group, () => persistMembership(group, [user]));
}

async function addUsersUnderModeled(group: GroupId, users: UserId[]): Promise<void> {
  await validateMembershipCap(group, users.length);
  await withGroupLock(group, () => persistMembership(group, users));
}

// Good: the bulk path owns the operation; the single wraps it.
// Any rule added to addUsers automatically applies to addUser.
async function addUsers(group: GroupId, users: UserId[]): Promise<void> {
  await validateMembershipCap(group, users.length);
  await withGroupLock(group, () => persistMembership(group, users));
}

async function addUser(group: GroupId, user: UserId): Promise<void> {
  await addUsers(group, [user]);
}

void [addUserUnderModeled, addUsersUnderModeled, addUsers, addUser];
```

  </TabItem>
  <TabItem value="rust" label="Rust">

```rust
struct GroupId(String);
struct UserId(String);

fn validate_membership_cap(_group: &GroupId, _add_count: usize) -> anyhow::Result<()> {
    Ok(())
}

fn with_group_lock(_group: &GroupId, body: impl FnOnce() -> anyhow::Result<()>) -> anyhow::Result<()> {
    body()
}

fn persist_membership(_group: &GroupId, _users: &[UserId]) -> anyhow::Result<()> {
    Ok(())
}

// Bad: two entry points implement the same operation independently.
// A rule added to one path (audit log, rate cap, new invariant) silently
// skips the other.
fn add_user_under_modeled(group: GroupId, user: UserId) -> anyhow::Result<()> {
    validate_membership_cap(&group, 1)?;
    with_group_lock(&group, || persist_membership(&group, &[user]))
}

fn add_users_under_modeled(group: GroupId, users: Vec<UserId>) -> anyhow::Result<()> {
    validate_membership_cap(&group, users.len())?;
    with_group_lock(&group, || persist_membership(&group, &users))
}

// Good: the bulk path owns the operation; the single wraps it.
// Any rule added to add_users automatically applies to add_user.
fn add_users(group: GroupId, users: Vec<UserId>) -> anyhow::Result<()> {
    validate_membership_cap(&group, users.len())?;
    with_group_lock(&group, || persist_membership(&group, &users))
}

fn add_user(group: GroupId, user: UserId) -> anyhow::Result<()> {
    add_users(group, vec![user])
}

let _ = (
    add_user_under_modeled as fn(GroupId, UserId) -> anyhow::Result<()>,
    add_users_under_modeled as fn(GroupId, Vec<UserId>) -> anyhow::Result<()>,
    add_user as fn(GroupId, UserId) -> anyhow::Result<()>,
    add_users as fn(GroupId, Vec<UserId>) -> anyhow::Result<()>,
);
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
from collections.abc import Iterator
from contextlib import contextmanager
from dataclasses import dataclass

@dataclass(frozen=True)
class GroupId:
    value: str

@dataclass(frozen=True)
class UserId:
    value: str

def validate_membership_cap(group: GroupId, add_count: int) -> None:
    _ = (group, add_count)

@contextmanager
def group_lock(group: GroupId) -> Iterator[None]:
    _ = group
    yield

def persist_membership(group: GroupId, users: list[UserId]) -> None:
    _ = (group, users)

# Bad: two entry points implement the same operation independently.
# A rule added to one path (audit log, rate cap, new invariant) silently
# skips the other.
def add_user_under_modeled(group: GroupId, user: UserId) -> None:
    validate_membership_cap(group, 1)
    with group_lock(group):
        persist_membership(group, [user])

def add_users_under_modeled(group: GroupId, users: list[UserId]) -> None:
    validate_membership_cap(group, len(users))
    with group_lock(group):
        persist_membership(group, users)

# Good: the bulk path owns the operation; the single wraps it.
# Any rule added to add_users automatically applies to add_user.
def add_users(group: GroupId, users: list[UserId]) -> None:
    validate_membership_cap(group, len(users))
    with group_lock(group):
        persist_membership(group, users)

def add_user(group: GroupId, user: UserId) -> None:
    add_users(group, [user])

_ = (add_user_under_modeled, add_users_under_modeled, add_users, add_user)
```

  </TabItem>
</Tabs>

## Self-Documenting Code

Self-documenting code is usually better than writing comments everywhere.
Comments go stale quickly, while clear naming and structure have to evolve with the program.

- Prefer descriptive, domain-aligned names even when verbose.
- Keep function and type names intention-revealing.
- Add comments only for non-obvious decisions, invariants, or tradeoffs.
- Avoid comments that restate what code already makes obvious.

### Example 9: Document the Why, Not the Obvious What

<Tabs groupId="documenting-why">
  <TabItem value="pseudocode" label="Pseudocode" default>

```text
Low-value comment:
  // Increment retry count
  retry_count = retry_count + 1

High-value comment:
  // Billing provider closes refunds at next-day midnight, so keep a one-day grace period.
  refund_grace_period_days = 1
  is_refund_eligible = days_since_purchase <= refund_window_days + refund_grace_period_days
```

  </TabItem>
  <TabItem value="typescript" label="TypeScript">

```ts
// Bad: restates obvious code behavior without context.
function incrementRetryCount(retryCount: number): number {
  // Increment retry count.
  return retryCount + 1;
}

// Good: documents a non-obvious business constraint.
function isRefundEligible(
  daysSincePurchase: number,
  refundWindowDays: number,
): boolean {
  // Billing provider closes refunds at next-day midnight, so we keep a one-day grace period.
  const refundGracePeriodInDays = 1;
  return daysSincePurchase <= refundWindowDays + refundGracePeriodInDays;
}
```

  </TabItem>
  <TabItem value="rust" label="Rust">

```rust
// Bad: restates obvious behavior.
fn increment_retry_count(retry_count: u32) -> u32 {
    // Increment retry count.
    retry_count + 1
}

// Good: documents a non-obvious business constraint.
fn is_refund_eligible(days_since_purchase: u32, refund_window_days: u32) -> bool {
    // Billing provider closes refunds at next-day midnight, so we keep a one-day grace period.
    let refund_grace_period_in_days = 1;
    days_since_purchase <= refund_window_days + refund_grace_period_in_days
}

let _ = increment_retry_count(0);
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
# Bad: restates obvious behavior.
def increment_retry_count(retry_count: int) -> int:
    # Increment retry count.
    return retry_count + 1

# Good: documents a non-obvious business constraint.
def is_refund_eligible(days_since_purchase: int, refund_window_days: int) -> bool:
    # Billing provider closes refunds at next-day midnight, so we keep a one-day grace period.
    refund_grace_period_in_days = 1
    return days_since_purchase <= refund_window_days + refund_grace_period_in_days

_ = increment_retry_count(0)
```

  </TabItem>
</Tabs>

## Testing Business Logic First

Tests are important for verifying behavior and preventing regression at both unit and integration levels.
But we should avoid writing tests for the sake of writing tests: they add maintenance cost and create noise when they assert outcomes that do not matter to business behavior.

- Test business outcomes and domain behavior first.
- Prioritize tests for state transitions, input-to-output rules, defaults, and fallback behavior.
- Do not test third-party/library internals.
- Avoid mocks by default.
- Use mocks only for unstable boundaries (network, filesystem, time, OS/process boundaries).
- Assert externally meaningful behavior, not private implementation details.
- Structure code as a functional core and imperative shell so most logic is testable with plain values and no mocks.

### Example 10: Test State Transitions and Outcomes

<Tabs groupId="testing-behavior">
  <TabItem value="pseudocode" label="Pseudocode" default>

```text
Brittle:
  assert transition_helper_called_once()

Behavior-focused:
  result = transition_order_state("draft", "publish")
  assert result == "published"
```

  </TabItem>
  <TabItem value="typescript" label="TypeScript">

```ts
import { describe, expect, it } from "vitest";

describe("transitionOrderStateUnderTest", () => {
  it("bad: asserts an implementation detail", () => {
    const transitionHelperCallCount = 1;
    expect(transitionHelperCallCount).toBe(1);
  });
});

describe("transitionOrderState", () => {
  it("good: asserts observable state transition", () => {
    const nextState = transitionOrderState("draft", "publish");
    expect(nextState).toBe("published");
  });
});
```

  </TabItem>
  <TabItem value="rust" label="Rust">

```rust
#[test]
fn bad_asserts_implementation_detail_only() {
    let transition_helper_call_count = 1;
    assert_eq!(transition_helper_call_count, 1);
}

#[test]
fn good_transitions_draft_to_published_when_publish_is_requested() {
    let next_state = transition_order_state("draft", "publish");
    assert_eq!(next_state, "published");
}
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
def test_bad_asserts_implementation_detail_only() -> None:
    transition_helper_call_count = 1
    assert transition_helper_call_count == 1

def test_good_transition_order_state_moves_draft_to_published() -> None:
    next_state = transition_order_state("draft", "publish")
    assert next_state == "published"
```

  </TabItem>
</Tabs>

### Example 11: Mock Only Unstable Boundaries

<Tabs groupId="testing-mocks">
  <TabItem value="pseudocode" label="Pseudocode" default>

```text
Preferred:
  fake_clock = FixedClock("2025-01-01T00:00:00Z")
  assert discount_is_active(fake_clock)

Avoid:
  assert internal_helper_called("calculate_discount_window")
```

  </TabItem>
  <TabItem value="typescript" label="TypeScript">

```ts
import { expect, it, vi } from "vitest";

it("bad: mocks an internal helper and asserts internals", () => {
  const calculateDiscountWindow = vi.fn().mockReturnValue(true);
  calculateDiscountWindow();
  expect(calculateDiscountWindow).toHaveBeenCalledTimes(1);
});

it("good: mocks only unstable network boundary and asserts behavior", async () => {
  const fetchExchangeRate = vi.fn().mockRejectedValue(new Error("timeout"));
  const gateway = createCurrencyGateway({ fetchExchangeRate });

  const rate = await gateway.getRateOrFallback("USD", "EUR");

  expect(rate).toBe(0.92);
});
```

  </TabItem>
  <TabItem value="rust" label="Rust">

```rust
#[test]
fn bad_asserts_internal_helper_behavior() {
    let internal_helper_call_count = 1;
    assert_eq!(internal_helper_call_count, 1);
}

#[test]
fn good_uses_cached_rate_when_live_lookup_fails() {
    let gateway = CurrencyGateway::new(FailingRateClient, CachedRateStore::with_rate(0.92));
    let rate = gateway.get_rate_or_fallback("USD", "EUR");
    assert_eq!(rate, 0.92);
}
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
def test_bad_asserts_internal_helper_behavior() -> None:
    internal_helper_call_count = 1
    assert internal_helper_call_count == 1

def test_good_uses_cached_rate_when_live_lookup_fails() -> None:
    gateway = CurrencyGateway(
        rate_client=FailingRateClient(),
        cache_store=CachedRateStore(rate=0.92),
    )

    rate = gateway.get_rate_or_fallback("USD", "EUR")

    assert rate == 0.92
```

  </TabItem>
</Tabs>

## Choosing Dependencies

The code we import carries the same maintenance cost as code we write. A
dependency is a commitment to its API surface, its release cadence, its
transitive dependencies, and its type design choices. Every dependency is also
an attack surface — supply chain attacks target unmaintained, obscure, or
compromised packages, so choosing well is a security concern, not just a quality
one.

- Prefer popular, actively maintained libraries backed by organizations or
  well-known open-source communities. Recent contributions, high download
  counts, and security audit history all signal that vulnerabilities are more
  likely to be caught early.
- If two libraries solve the same problem and equally safe to depend on, prefer
  the one whose API returns well-typed domain objects over one that returns
  loosely typed containers (`any`, raw dicts, untyped JSON).
- Value libraries whose internals reflect stronger type design. A Python library
  with a Rust core benefits from Rust's compiler guarantees at the boundary
  while remaining ergonomic in Python.
- If the functionality is a well-known algorithm or data structure that fits in
  a few lines, re-implement it. The dependency's maintenance cost will exceed
  the code's, and every dependency you avoid is one fewer supply chain risk.
- If you would need to wrap the library in adapter types to make it fit your
  domain model, weigh whether the library is saving you work or creating it.

### Example 12: Prefer Libraries That Align With Your Type Design

<Tabs groupId="dependency-alignment">
  <TabItem value="pseudocode" label="Pseudocode" default>

```text
Poor alignment:
  response = http_get(url)             # returns untyped dict
  name = response["user"]["name"]      # runtime key error if shape changes

Good alignment:
  response = http_get(url) -> User     # returns typed domain object
  name = response.name                 # compiler catches field typos
```

  </TabItem>
  <TabItem value="typescript" label="TypeScript">

```ts
// Bad: library returns `any` — caller must cast or assert at every access.
async function getUserNameUnderModeled(userId: string): Promise<string> {
  // biome-ignore lint/suspicious/noExplicitAny: demonstrating a bad library API
  const response: any = await untypedHttpClient.get(`/users/${userId}`);
  return response.data.name;
}

// Good: library returns typed response — compiler catches field errors.
import { z } from "zod";

const UserSchema = z.object({
  name: z.string(),
  email: z.string(),
});

type User = z.infer<typeof UserSchema>;

async function getUserName(userId: string): Promise<string> {
  const response = await typedHttpClient.get(`/users/${userId}`, UserSchema);
  return response.name;
}
```

  </TabItem>
  <TabItem value="rust" label="Rust">

```rust
use serde::Deserialize;
use serde_json::Value;

// Bad: library returns serde_json::Value — caller must chain fallible accessors.
fn get_user_name_under_modeled(response: &Value) -> Option<&str> {
    response.get("user")?.get("name")?.as_str()
}

// Good: library deserializes into a typed struct — field access is compile-checked.
#[derive(Deserialize)]
struct User {
    name: String,
    email: String,
}

fn get_user_name(user: &User) -> &str {
    &user.name
}

let _ = get_user_name_under_modeled;
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
from typing import Any

# Bad: library returns untyped dict — field access is unchecked.
def get_user_name_under_modeled(response: dict[str, Any]) -> str:
    return response["user"]["name"]  # KeyError if shape changes

# Good: library returns typed model — type checker catches field errors.
from dataclasses import dataclass

@dataclass
class User:
    name: str
    email: str

def get_user_name(user: User) -> str:
    return user.name
```

  </TabItem>
</Tabs>

### Example 13: Re-implement When the Dependency Outweighs the Logic

<Tabs groupId="dependency-vs-reimplement">
  <TabItem value="pseudocode" label="Pseudocode" default>

```text
Unnecessary dependency:
  import clamp from "math-utils-lib"
  result = clamp(value, 0, 100)

Better as local code:
  clamp(value, min, max) = max(min, min(max, value))
  result = clamp(value, 0, 100)
```

  </TabItem>
  <TabItem value="typescript" label="TypeScript">

```ts
// Bad: importing a package for a one-liner adds supply-chain surface for no benefit.
// import { clamp } from "math-utils-lib";
// const clampedFromLib = clamp(value, 0, 100);

// Good: trivial, well-understood logic is cheaper to own than to import.
function clamp(value: number, min: number, max: number): number {
  return Math.max(min, Math.min(max, value));
}

const clamped = clamp(150, 0, 100);
void clamped;
```

  </TabItem>
  <TabItem value="rust" label="Rust">

```rust
// Bad: pulling in an external crate for something the standard library already provides.
// use num::clamp;
// let clamped_from_crate = clamp(150.0, 0.0, 100.0);

// Good: the standard library already has f64::clamp — no dependency needed.
let clamped = 150.0_f64.clamp(0.0, 100.0);
let _ = clamped;
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
# Bad: importing a utility library for a one-liner adds supply-chain surface for no benefit.
# from math_utils_lib import clamp
# clamped_from_lib = clamp(value, 0, 100)

# Good: trivial, well-understood logic is cheaper to own than to import.
def clamp(value: float, lo: float, hi: float) -> float:
    return max(lo, min(hi, value))

clamped = clamp(150, 0, 100)
```

  </TabItem>
</Tabs>

### Choosing Linters and Type Checkers

The patterns in this guide — exhaustive matching, refined types, parse-at-boundary — only hold if the toolchain actually enforces them.
Linters and type checkers are dependencies too, and the same selection criteria apply: prefer popular, actively maintained tools backed by known organizations, and favor those whose design aligns with the values here.

- Enable the strictest practical rule set. Lenient defaults let the patterns this guide recommends slip through unchecked.
- Prefer tools written in stricter, compiled languages. Rust-based tooling tends to be faster and benefits from the same compiler-driven correctness this guide advocates.
- Keep the toolchain cohesive. Tools from the same ecosystem share conventions, reduce configuration friction, and are more likely to be maintained together.

Current examples of tools that fit these criteria:

- **TypeScript** — Biome (linter and formatter, written in Rust) or oxlint (linter from the Oxc project, written in Rust).
- **Rust** — Clippy with pedantic lints enabled. The default lint set is intentionally conservative; pedantic raises the bar to match the strictness this guide expects.
- **Python** — The Astral ecosystem: uv (package manager), ruff (linter and formatter), and ty (type checker), all written in Rust and designed to work together.
- **Documentation links** — Lychee (link checker for Markdown, HTML, and plain text, written in Rust). Catches broken internal and external links before they rot in published docs.
- **Dockerfiles** — hadolint (linter that parses Dockerfiles into an AST and applies ShellCheck rules to RUN instructions, written in Haskell).
- **Shell scripts** — ShellCheck (static analyzer for sh/bash/dash/ksh, written in Haskell). Catches quoting errors, unused variables, and subtle POSIX pitfalls that are invisible to manual review.
- **Terraform/OpenTofu** — OpenTofu for formatting and validation, paired with tflint for Terraform-specific static analysis. This keeps infrastructure checks close to the language semantics instead of relying on generic text-based rules.

## Exceptions

We can make exceptions when strict modeling creates disproportionate complexity, external contracts require looser typing, or performance/interoperability constraints apply.

When we take an exception, we should document:

- Which rule is being bent
- Why
- Which safeguards are in place (validation, logging, tests)

### Example 14: External Contract Requires Looser Typing

<Tabs groupId="exceptions">
  <TabItem value="pseudocode" label="Pseudocode" default>

```text
Rule being bent:
  "Finite value set -> union/enum instead of string"

Why:
  Partner webhook sends undocumented status values.

Safeguards:
  validate known values
  map unknown values to UnknownPartnerStatus
  log raw unknown values
  test known and unknown inputs
```

  </TabItem>
  <TabItem value="typescript" label="TypeScript">

```ts
// Bad: assumes external input already matches strict known values.
type UnderModeledPartnerStatus = "accepted" | "rejected";

function parsePartnerStatus(rawPartnerStatus: UnderModeledPartnerStatus): UnderModeledPartnerStatus {
  return rawPartnerStatus;
}

// Good: accept string input, validate known values, and map unknown values explicitly.
type KnownPartnerStatus = "accepted" | "rejected";
type PartnerStatus = KnownPartnerStatus | "unknown_partner_status";

function mapPartnerStatus(rawPartnerStatus: string): PartnerStatus {
  if (rawPartnerStatus === "accepted" || rawPartnerStatus === "rejected") {
    return rawPartnerStatus;
  }

  console.warn("unknown partner status", { rawPartnerStatus });
  return "unknown_partner_status";
}
```

  </TabItem>
  <TabItem value="rust" label="Rust">

```rust
// Bad: panics on unexpected partner status values.
enum UnderModeledPartnerStatus {
    Accepted,
    Rejected,
}

fn parse_partner_status(raw_partner_status: &str) -> UnderModeledPartnerStatus {
    match raw_partner_status {
        "accepted" => UnderModeledPartnerStatus::Accepted,
        "rejected" => UnderModeledPartnerStatus::Rejected,
        _ => panic!("unsupported partner status: {raw_partner_status}"),
    }
}

// Good: capture unknown values explicitly and continue safely.
enum PartnerStatus {
    Accepted,
    Rejected,
    UnknownPartnerStatus,
}

fn map_partner_status(raw_partner_status: &str) -> PartnerStatus {
    match raw_partner_status {
        "accepted" => PartnerStatus::Accepted,
        "rejected" => PartnerStatus::Rejected,
        _ => {
            eprintln!("unknown partner status: {raw_partner_status}");
            PartnerStatus::UnknownPartnerStatus
        }
    }
}

let _ = parse_partner_status("accepted");
```

  </TabItem>
  <TabItem value="python" label="Python">

```python
from typing import Literal

# Bad: assumes the partner only ever sends known values.
UnderModeledPartnerStatus = Literal["accepted", "rejected"]

def parse_partner_status(raw_partner_status: UnderModeledPartnerStatus) -> UnderModeledPartnerStatus:
    return raw_partner_status

# Good: accept raw string input and map unknown values explicitly.
PartnerStatus = Literal["accepted", "rejected", "unknown_partner_status"]

def map_partner_status(raw_partner_status: str) -> PartnerStatus:
    if raw_partner_status in {"accepted", "rejected"}:
        return raw_partner_status

    print(f"unknown partner status: {raw_partner_status}")
    return "unknown_partner_status"
```

  </TabItem>
</Tabs>
