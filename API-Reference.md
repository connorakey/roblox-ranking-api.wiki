# 📚 API Reference

The Roblox Ranking API uses a single dynamic endpoint for all role-related actions:


---
# Role Management API

## 🔑 URL Parameters

| Parameter        | Description                                     |
|------------------|-------------------------------------------------|
| `:token`         | Your API key or access token                    |
| `:groupId`       | Roblox group ID                                 |
| `:userId`        | Target user's Roblox user ID                    |
| `:action`        | The action to perform (see valid values below)  |
| `:additionalInfo`| Optional, used for specific actions             |

---

## 🧠 Supported Actions

| Action               | Description                                | `additionalInfo` Required? |
|----------------------|--------------------------------------------|-----------------------------|
| `promote`            | Promote user one rank higher               | ❌                          |
| `demote`             | Demote user one rank lower                 | ❌                          |
| `setRank`            | Set user's rank to specific ID             | ✅ `rankId`                |
| `exile`              | Remove user from the group                 | ❌                          |

---

## 🔧 Example Usage

### Promote a user
```http
GET /api/role-management/ABC123TOKEN/123456/987654/promote

GET /api/role-management/ABC123TOKEN/123456/987654/promote

# 🏘️ Group Management (Group-wide)

GET /api/group-management/:token/:groupId/:action/[:additionalInfo]


---

## Parameters

| Param            | Description                                           |
|------------------|-------------------------------------------------------|
| `:token`         | Your API key or user token                            |
| `:groupId`       | The target Roblox group ID                            |
| `:action`        | One of `shout`, `deleteWallPost`, `deleteWallPostByUser` |
| `:additionalInfo`| Required for `shout` (message) and `deleteWallPost` (postId) |

---

## Actions

| Action                 | Description                             | `:additionalInfo` Required? |
|------------------------|-----------------------------------------|------------------------------|
| `shout`                | Post a shout to the group               | ✅ `message` (URL-encoded)   |
| `deleteWallPost`       | Delete a wall post by post ID           | ✅ `postId`                  |
| `deleteWallPostByUser` | Delete most recent post by a user       | ❌ (handled automatically)   |

---

## Example Usage

GET /api/group-management/ABC123/123456/shout/Hello%20everyone!
GET /api/group-management/ABC123/123456/deleteWallPost/9999
GET /api/group-management/ABC123/123456/deleteWallPostByUser


---

## ✅ Response Format

### Success
```json
{
  "success": true,
  "message": "Action completed successfully."
}

Failure

{
  "success": false,
  "message": "Invalid parameters or failed action.",
  "error": {
    "name": "ErrorType",
    "message": "Detailed message"
  }
}


