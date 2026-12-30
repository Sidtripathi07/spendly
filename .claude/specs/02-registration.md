# Spec: Registration

## Overview
Make the existing "Create your account" page work. `GET /register` already renders a form that posts to `/register`, but the route only accepts GET, so submitting it returns a 405. This step adds the POST handling: validate the input, hash the password, store the new user in the `users` table, and send the visitor to the sign-in page with a confirmation message. It is the first feature to write user data through the Step 01 data layer, and it comes before login, logout and the profile page because those need real accounts. Registering does not sign the user in; sessions belong to Step 03.

## Depends on
- Step 01: Database setup (`users` table, `get_db()`, `init_db()`)

## Routes
- `GET /register` - show the registration form (already exists, behaviour unchanged) - public
- `POST /register` - validate input and create the account - public

`POST /register` outcomes:

| Case | Response |
| --- | --- |
| Valid input | Create user, flash a success message, 302 redirect to `/login` |
| Invalid input | Re-render the form with an error, status 400 |
| Email already registered | Re-render the form with an error, status 409 |

## Database changes
No database changes. The `users` table in `database/db.py` already has `name`, `email` (UNIQUE, NOT NULL), `password_hash` and `created_at` (defaults to `datetime('now')`).

## Templates
- **Create:** none
- **Modify:**
  - `templates/register.html`
    - Refill `name` and `email` after an error; never refill the password
    - Add `minlength="8"` to the password input
    - Use `url_for('register')` for the form action
  - `templates/login.html`
    - Show flashed success messages above the form

## Files to change
- `app.py` - accept POST on `/register`, add validation, set `app.secret_key` (needed by `flash`)
- `database/db.py` - add a `create_user(name, email, password)` helper that hashes the password, inserts the row and returns the new id
- `templates/register.html` - as above
- `templates/login.html` - as above
- `static/css/style.css` - add an `.auth-success` style alongside `.auth-error`

## Files to create
None.

## New dependencies
No new dependencies.

## Rules for implementation
- No SQLAlchemy or ORMs
- Parameterised queries only
- Passwords hashed with werkzeug (`generate_password_hash`)
- Use CSS variables - never hardcode hex values (`--accent` and `--accent-light` suit the success message)
- All templates extend `base.html`
- Validate on the server even though the form has HTML validation:
  - Name: required after trimming whitespace
  - Email: trimmed and lowercased before storing; must have text on both sides of a single `@`, a dot in the domain, and no spaces
  - Password: at least 8 characters; do not trim it
- Show one error at a time through the template's existing `error` variable
- Detect duplicate emails by catching `sqlite3.IntegrityError` from the insert, so two simultaneous requests cannot cause a 500
- Close every database connection in a `finally` block, as `db.py` already does
- Never log, flash or re-render the password
- Read the secret key from the `SECRET_KEY` environment variable, with a fallback clearly marked as development only
- Do not implement login, logout or sessions for signed-in users; those are Step 03

## Definition of done
Run `python app.py` and use http://localhost:5001. Browser validation blocks some bad input, so check the server-side cases with `curl` or by removing the HTML attributes in dev tools.

- [ ] `GET /register` still shows the form
- [ ] Submitting a valid name, email and password redirects to `/login`, which shows a success message
- [ ] Reloading `/login` clears the success message
- [ ] The new row in `users` has the right name, a lowercase email, a `created_at` value and a hashed password
- [ ] Registering `demo@spendly.com` shows an "already registered" error with status 409 and adds no row
- [ ] Registering `DEMO@Spendly.com` is rejected as the same email
- [ ] A name containing only spaces is rejected with status 400
- [ ] A malformed email such as `abc` is rejected with status 400
- [ ] A 7-character password is rejected with status 400, and an 8-character one is accepted
- [ ] A POST with missing fields returns 400, not a 500
- [ ] After an error, name and email are still filled in and the password is empty
- [ ] A name such as `<b>Test</b>` appears as plain text when the form is re-rendered
- [ ] The landing and sign-in pages still load without errors
