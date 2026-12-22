# 3. Accounts

## In short

People sign up with an emailed six-digit code or with Google, and log in with their **username or email** plus a password. Each account gets a matching profile, created by the database the moment the account exists.

Everything that happens before someone is signed in (log in, sign up, reset a password, start Google sign-in) goes through **server functions with rate limits**. Repeated guessing slows down and gets logged, and the answers are written so they don't reveal whether an account exists.

## Follow one action: signing up

```mermaid
sequenceDiagram
  participant B as Browser
  participant W as Worker
  participant A as Supabase Auth
  participant DB as Postgres
  B->>W: my email
  W->>W: rate limit
  W->>A: create the account, send a code
  A->>DB: new account
  DB->>DB: trigger: create an empty profile
  A-->>B: email with a 6-digit code
  B->>A: the code
  A-->>B: signed in
  B->>A: set a password
  B->>DB: username, name and photo
```

Asking for the code first means nobody sets a password or picks a username for an email they don't own. The profile already exists by the time the person fills it in, so the rest of the app never meets an account without one.

## Follow one action: logging in with a username

```mermaid
sequenceDiagram
  participant B as Browser
  participant W as Worker
  participant DB as Postgres
  participant A as Supabase Auth
  B->>W: username and password
  W->>DB: too many recent attempts?
  W->>DB: which account has this username?
  W->>A: check the password
  alt wrong
    W->>DB: count the failure
    W-->>B: one general error, or "try again later"
  else right
    W->>DB: clear the counters
    W-->>B: session
  end
```

Auth only understands email addresses, so something has to turn a username into an account. Doing that in the browser would let anyone test which usernames exist and collect emails. Doing it on the server means a wrong username and a wrong password look the same from outside.

## Slowing down guessing

Log in, sign up, resending a code, password reset and Google sign-in each have their own budget, and too many tries bring growing waits. Sign-in events go to an audit log that only server code can read, and admins can review it inside the app.

## Google sign-in and password reset

Google sign-in is checked against its own limit first, then hands over to Google and comes back signed in. New people are sent to pick a username. Password reset gives the same answer whether or not the email has an account.

## Admins and verified badges

Being an admin is a role stored in the database, and the security rules check it there. Hiding a button isn't what protects admin features. Admins can give people verified badges from inside the app. A separate dashboard for moderation has its own sign-in and talks to its own edge function.

## Deleting an account

The person confirms with their password or an emailed code, and the account is removed from the server side.

## Lessons

- **Same answer, every time.** "No account with that email" is a gift to anyone collecting addresses.
- **Limit before you look.** The rate limit runs first, so a locked-out attacker learns nothing.
- **Codes beat links on phones.** A code works even when the email opens on another device or in another browser.
