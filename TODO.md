# TODO - Email confirmation fix

## Step 1: Investigate current behavior
- Inspect Supabase auth/SMTP settings usage.
- Identify whether the wrong destination is due to email signup vs phone signup.

## Step 2: Update frontend sign-up logic
- Ensure email signup uses the real typed email.
- Ensure phone signup does not route email confirmation to a fabricated email unless intended.

## Step 3: Add/confirm confirmation email redirect
- Ensure `emailRedirectTo` points to the correct route (e.g. `/auth/callback`).

## Step 4: Test end-to-end
- Email signup: verify confirmation arrives.
- Phone signup: verify intended OTP/email flow.

