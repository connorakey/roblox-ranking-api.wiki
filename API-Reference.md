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
| `deleteWallPostByUser` | Delete most recent post by user          | ❌                          |
| `deleteWallPost`     | Delete wall post by ID                     | ✅ `postId`                |
| `shout`              | Post a shout message to the group          | ✅ `message` (URL-encoded) |

---

## 🔧 Example Usage

### Promote a user
```http
GET /api/role-management/ABC123TOKEN/123456/987654/promote
