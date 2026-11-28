---
name: "test-conventions"
description: >
  Load when reviewing Python test files under tests/,
  files named test_*.py or *_test.py, or importing pytest.
---

# Test Conventions

## Rules

- [LOW] Test names must describe the behavior being tested.
- [MEDIUM] Use fixtures for reusable test setup.
- [MEDIUM] Tests must be independent and isolated.
- [MEDIUM] Mock external network and database dependencies.
- [MEDIUM] Use temporary directories for filesystem operations.
- [MEDIUM] Do not rely on test execution order or shared state.

## Compliant example

```python
def test_user_login_returns_token(mock_auth_service):
    assert mock_auth_service.login() == "token"
```

## Non-compliant example

```python
def test1():
    response = requests.get("https://example.com")
    assert response.status_code == 200
```