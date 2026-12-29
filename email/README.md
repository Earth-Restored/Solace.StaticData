# Email Templates

These templates are used by `Solace.WebPortal` when sending account emails. Edits take effect immediately without restarting the server, and modified templates are preserved across `solace update`.

## Files

- `subjects.json` — Email subjects (`ConfirmEmail`, `ResetPassword`, `ResetPasswordCode`)
- `confirm-email.html` / `confirm-email.txt` — Account email confirmation & email change confirmation
- `reset-password.html` / `reset-password.txt` — Password reset link
- `reset-password-code.html` / `reset-password-code.txt` — Password reset code

## Available Placeholders

- `{{ServerName}}` — Value of `Email:FromName` (defaults to `Solace`)
- `{{Link}}` — Confirmation or password reset URL (used in `confirm-email.*` and `reset-password.*`)
- `{{Code}}` — Password reset code (used in `reset-password-code.*`)
