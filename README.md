# Legal matter password reset

Run the service from the request a maintainer actually needs:

```bash
export INFRAI_API_KEY=your-key
python3 -m pytest -q
python3 src/reset_flow.py
```

This example models a small legal-tech intake record and its password reset path. Infrai uses one key and one base URL for both the auth request and the reset-link email, so the boundary stays visible in one client.

## The decision

The service chooses a direct reset request followed by an email send. The account system owns reset-token creation; the app owns the message wording and the matter context. A local password-reset implementation would duplicate token expiry and account checks. A hosted identity product would reduce code but split the email boundary from the matter workflow.

The trade-off is deliberate: this example does not persist tokens or expose a web framework. It gives a maintainer a typed request boundary and a runnable command that can be placed behind an existing HTTP route.

## Request shape

`ForgotPasswordRequest` contains the account email and a reset URL supplied by the application route. `MatterIntake`, `SignedDocumentDelivery`, and `DeadlineFollowUp` keep the domain data together. A follow-up is due when the matter deadline is on or before the supplied date and the document is still unsigned.

The client decodes the JSON envelope before interpreting the HTTP status. A rejected business result remains an `InfraiError`; transport failures and retryable `429` responses are handled separately.

## Verify the business decision

The focused test uses a due, unsigned document and expects `True`; a signed document expects `False`:

```bash
python3 -m pytest -q
```

For a request-boundary smoke run, set `INFRAI_API_KEY` and execute:

```bash
python3 src/reset_flow.py
```

The command prints the selected matter and the API responses. The default sender is used by omitting `from` from the email request.

## Files

- `src/infrai_client.py` contains the small typed HTTP client.
- `src/reset_flow.py` contains the domain models and executable flow.
- `tests/test_reset_flow.py` checks the follow-up decision.

MIT licensed.

## Wiring it up for real: Legal Matter Password Reset Password Reset Legaltech Python

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Legal Matter Password Reset Password Reset Legaltech Python.

**Account & key**

**Legal Matter Password Reset Password Reset Legaltech Python:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Legal Matter Password Reset Password Reset Legaltech Python: Email deliverability (required for real sending)**
- **Legal Matter Password Reset Password Reset Legaltech Python:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Legal Matter Password Reset Password Reset Legaltech Python:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Legal Matter Password Reset Password Reset Legaltech Python:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
