# Sanitized Security Review Sample

**Note:** This is a fictional report for demonstration purposes. All names, endpoints, and code snippets are strictly fictional and do not represent any real-world entity.

## 1. Executive Summary
- **Target Name:** Acme Protocol (Fictional)
- **Review Date:** 2023-10-27
- **Reviewer:** SecurityResearcher01
- **Scope:** Acme Protocol Core API (`v1/orders`)
- **Summary of Findings:** 1 High-severity finding related to Broken Object Level Authorization (BOLA).

## 2. Findings Overview
| ID | Title | Severity | Status |
|----|-------|----------|--------|
| ACME-01 | Unauthorized Access to Order Details via IDOR | High | Open |

## 3. Detailed Findings

### [ACME-01]: Unauthorized Access to Order Details via IDOR

#### Severity
**High**

#### Description
The `GET /v1/orders/{order_id}` endpoint fails to verify if the authenticated user has permission to view the requested `order_id`. An attacker can iterate through order IDs to view sensitive order information of other users, including shipping addresses and item lists.

#### Impact
Unauthorized disclosure of Sensitive Personally Identifiable Information (SPII) and order history for all users on the platform.

#### Affected Component(s)
- **File/Path:** `src/api/orders.py`
- **Function/Endpoint:** `GET /v1/orders/{order_id}`

#### Reproduction Steps
1. Log in as `User A` and note an `order_id` (e.g., `5501`).
2. Log in as `User B` (the attacker).
3. As `User B`, send a GET request to `/v1/orders/5501`.
4. Observe that `User B` receives the full order details for `User A`.

#### Proof of Concept (PoC)
```bash
# Attacker (User B) accessing User A's order
curl -X GET https://api.acme-protocol.test/v1/orders/5501 \
     -H "Authorization: Bearer [User_B_Token]"
```

#### Remediation Guidance
Implement a check to ensure that the `owner_id` associated with the `order_id` matches the `user_id` from the authenticated session.

```python
# Recommended Fix in src/api/orders.py
def get_order(order_id, current_user):
    order = db.query(Order).filter(Order.id == order_id).first()
    if not order:
        return {"error": "Order not found"}, 404

    if order.owner_id != current_user.id:
        return {"error": "Unauthorized"}, 403

    return order, 200
```
