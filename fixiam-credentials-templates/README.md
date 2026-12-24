# fixiam-credentials-templates

Branded emails and texts for **Fixiam Credentials**, sent by the shared platform services. Fixiam Credentials writes
and sends its own enrolment, result and credential messages from its own service; those are not here.

## What reads these

There is one folder per service, because platform-user-ms and platform-auth-ms both look for `reset-password.ejs` and
mean different emails by it.

### `templates/platform-user-ms`

| File | Sent when | Variables passed |
| --- | --- | --- |
| `welcome.ejs` | An account is created | `name`, `credentials` (a list of `{ label, value }`), `loginUrl`, `intro` *(not shown)* |
| `reset-password.ejs` | An administrator resets someone's password | `name`, `password`, `projectName` *(not shown)* |
| `welcome-admin-sms.ejs` | An account is created, as a text | `username`, `userType` *(neither shown)*, `password`, and `name` from some callers *(not shown)* |
| `welcome-operator-sms.ejs` | An operator account is created, as a text | `name`, `username`, `userType`, `password` *(none shown)* |
| `reset-password-sms.ejs` | An administrator resets someone's password, as a text | `name` *(not shown)*, `password` |

### `templates/platform-auth-ms`

| File | Sent when | Variables passed |
| --- | --- | --- |
| `account-locked.ejs` | Someone tries to sign in to a locked account | `name`, `unLockInterval` (minutes), `supportEmail` *(optional)* |
| `failed-login-attempt.ejs` | A wrong password, once the organisation's limit is reached | `name`, `date`, `browserName` |
| `reset-password.ejs` | **A password is about to expire.** It is not a reset, whatever its name says | `name`, `warningPeriodDays`, `workspaceAlias` *(not shown)* |
| `password-changed-sms.hbs` | Someone sets a new password and has a phone number, as a text | `{{name}}`, `{{support}}` *(neither shown)* |

### `templates/platform-otp-ms`

| File | Sent when | Variables passed |
| --- | --- | --- |
| `otp-email.ejs` | A code to sign in or to set a password | `otp`, `minutes`, `workspaceAlias` *(not shown)* |
| `otp-sms.ejs` | The same code, as a text | `otp`, `minutes` |

## Settings

Mount each service's `en` folder, then set these **on that service only**, never in a config map that all services
share: other platform services read `TEMPLATE_PATH` too and would look for their own files here.

| Service | Mount | Setting |
| --- | --- | --- |
| platform-user-ms | `templates/platform-user-ms/en` at `/app/fixiam-credentials-templates/en` | `TEMPLATE_PATH=/app/fixiam-credentials-templates` |
| platform-auth-ms | `templates/platform-auth-ms/en` at `/app/fixiam-credentials-templates/en` | `TEMPLATE_PATH=/app/fixiam-credentials-templates` and `PWD_CHANGE_TEMPLATE_PATH=/app/fixiam-credentials-templates/en/password-changed-sms.hbs` |
| platform-otp-ms | `templates/platform-otp-ms/en` at `/app/fixiam-credentials-templates/en` | `TEMPLATE_PATH=/app/fixiam-credentials-templates` |

**Files and settings go in together.** platform-user-ms falls back to its own copy when a file is missing.
platform-auth-ms and platform-otp-ms do not: with the setting on and a file missing, that message fails, sign-in codes
included. A missing `password-changed-sms.hbs` also makes saving a new password answer an error, after it was saved.

## Left out

- `group-admin-assignment.ejs`, `welcome-manager-sms.ejs`, `anip-signup.ejs` and `welcome-third-party-credentials.ejs`
  (platform-user-ms): Fixiam Credentials has no screen that uses groups, managers of sub-organisations, ANIP sign-up or
  third-party keys. If one is ever sent, the service uses its own copy.
- French. Every service falls back to `en` when `fr` is missing. The subject line, which the service writes, may still
  be in French for someone whose language is French.

## Why some variables are not shown

- **`intro`, `userType`**: role names such as "Manager", and an instruction to use a mobile app.
- **`username`, `workspaceAlias`**: the console signs people in by email address and refuses a username.
- `welcome.ejs` knows each row by its label, in English or French, and renames it to the console's own words. A label it
  does not know is shown as it came. If the platform renames "Temporary Password", check this file.
- `loginUrl` becomes a button only when it starts with `https://`, since the service's default is a `127.0.0.1` address.
  It comes from `API_BASE_URL` on platform-user-ms.

Codes go to holders as well as administrators, so the platform-otp-ms and platform-auth-ms files never say
"administrator" or "console".

## Images

The two logos are the ones the console already serves. The address is the `LOGOS` line at the top of each email, and is
per branch of this repository. **Change it when promoting.**

| Branch | Address |
| --- | --- |
| `snapshot-dev` | `https://fixcred-dev.seamfix.com.ng/assets/brand` |
| `snapshot`, `main` | set when these files are promoted |

It must serve `fixiam-logo-horizontal.png` and `fixiam-logo-horizontal-white.png`. With images off, the emails still read
in full.

## Conventions

- **Self-contained.** platform-auth-ms and platform-otp-ms call `ejs.render(text, data)` with no `filename`, so an
  include cannot be found. A change to the shared shell goes into all seven emails.
- **Tables and inline styles** draw the whole email. The `<style>` blocks only add dark mode and phone spacing.
- **PNG, never SVG.** Gmail and Outlook do not show SVG.
- **`<%= %>`, never `<%- %>`.** Names and browser names come from outside.
- **Texts** are plain text with no line break at the end, and fit one message (160 characters) with a normal password. The
  platform makes passwords only from characters that `<%= %>` leaves alone. A password goes last, with nothing after it.
- **The look** follows the emails Fixiam Credentials sends itself: `apps/backend/enrolment-ms/src/app/messages` in
  `fixiam-credentials-nx`.

## Checking a change

```bash
node -e "
const ejs=require('ejs'), fs=require('fs');
console.log(ejs.render(fs.readFileSync('templates/platform-otp-ms/en/otp-email.ejs','utf8'), { otp:'482913', minutes:5 }));
"
```

Render each file with its variables, with none of them, and with a name of `<script>alert(1)</script>`.
