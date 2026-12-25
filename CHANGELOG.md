# Changelog

## 1.0.1 - 2026-12-25

- Security: require the order to belong to the current customer, or a guest order to present a valid posted order key, before using its stored recurring token.
- Security: validate the offer total is numeric, finite and positive before creating the CHIP payment.
- Security: store the CHIP client id under a non-secret user-meta key and remove the legacy secret-derived meta key.
- Changed: guard missing/array offer names and invalid order objects.

## 1.0.0

- Initial release.
