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



---
# Group Management API

## 🔑 URL Parameters

| Parameter        | Description                                     |
|------------------|-------------------------------------------------|
| `:token`         | Your API key or access token                    |
| `:groupId`       | Roblox group ID                                 |
| `:action`        | The action to perform (see valid values below)  |
| `:additionalInfo`| Optional, used for specific actions             |

---

## 🧠 Supported Actions

| Action               | Description                                | `additionalInfo` Required? |
|----------------------|--------------------------------------------|-----------------------------|
| `shout`                      | Shouts message to group wall               | ✅ `shoutMessage`           |
| `deleteWallPost`             | Deletes a wall post                        | ✅ `postID`                 |
| `deleteWallPostByUser`       | Set user's rank to specific ID             | ✅ `userID`                 |

---

## 🔧 Example Usage

### Change Shout Message to hello
```http
GET /api/group-management/ABC123TOKEN/123456/shout/Hello




---
# API Statistics API

## 🔑 URL Parameters

| Parameter        | Description                                     |
|------------------|-------------------------------------------------|
| `:token`         | Your API key or access token                    |
| `:action`        | The action to perform (see valid values below)  |

---

## 🧠 Supported Actions

| Action               | Description                                | `additionalInfo` Required? |
|----------------------|--------------------------------------------|-----------------------------|
| `checkAPITokens`                      | Checks the remaining API Tokens of an API key               | ❌                          |

---

## 🔧 Example Usage

### Check remaining API Tokens
```http
GET /api/api-stats/ABCTOKEN123/checkAPITokens



