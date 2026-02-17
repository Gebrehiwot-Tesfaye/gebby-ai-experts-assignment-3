# Bug Analysis and Fix Explanation

## What was the bug?

The bug was in OAuth2 token expiration logic in `app/http_client.py`. The code only checked for token expiration when `oauth2_token` was an `OAuth2Token` instance, but ignored expiration for dictionary tokens.

## Why did it happen?

The condition `isinstance(self.oauth2_token, OAuth2Token) and self.oauth2_token.expired` only evaluated the `expired` property for `OAuth2Token` objects. When `oauth2_token` was a dictionary (which is a valid type according to the type hints `Union[OAuth2Token, Dict[str, Any], None]`), the expiration check was skipped entirely, causing expired dict tokens to be treated as valid.

## Why does your fix solve it?

The fix adds a separate check for dictionary tokens that have an `expires_at` key. It compares the current timestamp with the `expires_at` value using the same logic as `OAuth2Token.expired`. This ensures both token types are properly evaluated for expiration before making API requests.

**Specific changes made:**

- Modified the token refresh logic in `app/http_client.py` lines 30-41
- Added dict token expiration check: `int(time.time()) >= self.oauth2_token["expires_at"]`
- Maintained minimal, focused changes without refactoring unrelated code

## What's one realistic case your tests still don't cover?

The tests don't cover the case where a dictionary token is missing the `expires_at` key or has an invalid/non-numeric `expires_at` value. In such cases, the current fix would treat the token as valid (no refresh), which might not be the desired behavior.

## Task 4 Implementation Details

**Bug Identified:** OAuth2 token expiration logic only checked `OAuth2Token` instances, ignored dict tokens
**Tests that reproduce bug:** `test_api_request_refreshes_when_token_is_dict` and `test_api_request_refreshes_when_dict_token_is_expired`
**Minimal fix applied:** Added dict token expiration check in `app/http_client.py` lines 34-36
**Changes minimal and reviewable:** Only modified token refresh logic, no refactoring of unrelated code
