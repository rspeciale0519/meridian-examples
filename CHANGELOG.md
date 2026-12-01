# Changelog

## Unreleased

- README: `https://workers.miodiollc.com` is a deprecated legacy address, not a permanent no-redirect host. Unpaid GET/HEAD `/v1/*` already 308 to `https://meridian.miodiollc.com`. Starting 10 Dec 2026 the old host is planned to 308 all `/v1/*` except OPTIONS, including paid POST. Use the live API. Do not follow redirects when paying.
