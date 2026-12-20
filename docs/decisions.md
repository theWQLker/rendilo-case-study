# More decisions

A few more, with the same structure as the README: problem, choice, why, trade-off.

## Set up first, create the account after

- **Problem:** asking a hairdresser for an e-mail and a password before they have seen anything loses most of them. Copying a draft business from an anonymous session to a new account afterwards is fragile.
- **Choice:** a professional starts as an anonymous auth user and sets up the business (preset, services, hours) right away. Giving an e-mail address sends a confirmation link; opening it, on any device, turns the same user into a permanent one. Nothing is copied. A draft has no public link: a business gets its slug only once the owner is permanent and has redeemed an invite code, and the schema forbids a published business with an anonymous owner.
- **Why:** the value comes before the form, and drafts can never leak to the public.
- **Trade-off:** abandoned drafts pile up. A job deletes unpublished drafts after 30 days without activity, and anonymous sign-ups are rate limited per address.

## Order never comes from a clock

- **Problem:** I first read the loyalty ledger by `created_at`. In Postgres that is when the writing transaction began, so a lock wait or a clock step can put a row before one it actually followed. I saw it happen in a local test run.
- **Choice:** the ledger is read by a sequence value taken at insert, and booking events by their identity column, both written under the booking's lock. Timestamps are for display only.
- **Why:** a balance computed in the wrong order can let a reward be redeemed twice.
- **Trade-off:** one more column, and the browser has to keep the recorded order rather than sort by time.

## The proxy is never the authorization check

- **Problem:** Next.js middleware (now "proxy") runs before every page, so it is tempting to put access control there. The framework's own documentation says it is for optimistic checks only.
- **Choice:** the proxy only refreshes the session cookie and redirects signed-out visitors. Every API request verifies the access token, then loads the membership row, and the tenant comes from the session, never from the request body. Row level security is the second wall behind that.
- **Why:** a check that can be skipped by calling the API directly is not a check.
- **Trade-off:** a little duplication between the redirect logic and the real checks. A test classifies every page so the redirect rules stay complete.

## Lookups before a tenant is known return ids only

- **Problem:** a public booking page arrives with a slug, not a tenant. Something has to resolve it before row level security can apply.
- **Choice:** a handful of security-definer functions (slug to tenant, user to membership, reservation token to booking) return ids only, never rows. Tables reached only through functions get RLS on and no grant at all.
- **Why:** the privileged surface stays tiny and easy to review.
- **Trade-off:** each new public entry point needs its own small function.

## Reservation links are derived, not stored

- **Problem:** the client's link to view or cancel a booking is a bearer secret. Storing it means a database leak hands out every link, and a retried booking must still return the same link.
- **Choice:** the token is an HMAC of the booking id with a server secret. Only its SHA-256 is stored. A retried booking derives the same token again.
- **Why:** no usable link sits in the database, and retries stay idempotent.
- **Trade-off:** rotating the server secret invalidates every link already sent.

## The demo and the real product share one codebase

- **Problem:** a public demo has to be open, instant and safe. The real product has to be strict.
- **Choice:** one mode switch per deployment. In demo mode the API answers 404 and no database variable is read; data lives in the browser. In server mode the demo seed, scenarios and simulated features are unreachable, and features that are off are hidden rather than shown as available. A test asserts each boundary.
- **Why:** visitors can try everything with no risk, and the real product never shows a fake feature.
- **Trade-off:** two paths through the store to keep in step, checked by tests on both sides.
