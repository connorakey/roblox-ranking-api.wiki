
# 📚 API Reference

The Roblox Ranking API splits the different actions into multiple sub APIs to improve readability of the code, and allow for future expansion

---

# Role Management API

## 🔑 URL Parameters

| Parameter         | Description                                     |
|------------------|-------------------------------------------------|
| `:token`         | Your API key or access token                    |
| `:groupId`       | Roblox group ID                                 |
| `:userId`        | Target user's Roblox user ID                    |
| `:action`        | The action to perform (see valid values below)  |
| `:additionalInfo`| Optional, used for specific actions             |

---

## 🧠 Supported Actions

| Action     | Description                         | `additionalInfo` Required? |
|------------|-------------------------------------|-----------------------------|
| `promote`  | Promote user one rank higher        | ❌                          |
| `demote`   | Demote user one rank lower          | ❌                          |
| `setRank`  | Set user's rank to specific ID      | ✅ `rankId`                |
| `exile`    | Remove user from the group          | ❌                          |

---

## 🔧 Example Usage

### Promote a user

```http
GET /api/role-management/ABC123TOKEN/123456/987654/promote
```

---

# Group Management API

## 🔑 URL Parameters

| Parameter         | Description                                     |
|------------------|-------------------------------------------------|
| `:token`         | Your API key or access token                    |
| `:groupId`       | Roblox group ID                                 |
| `:action`        | The action to perform (see valid values below)  |
| `:additionalInfo`| Optional, used for specific actions             |

---

## 🧠 Supported Actions

| Action                  | Description                                 | `additionalInfo` Required? |
|-------------------------|---------------------------------------------|-----------------------------|
| `shout`                 | Shouts message to group wall                | ✅ `shoutMessage`           |
| `deleteWallPost`        | Deletes a wall post                         | ✅ `postID`                 |
| `deleteWallPostByUser`  | Deletes all wall posts by a specific user   | ✅ `userID`                 |

---

## 🔧 Example Usage

### Change Shout Message to "Hello"

```http
GET /api/group-management/ABC123TOKEN/123456/shout/Hello
```

---

# API Statistics API

## 🔑 URL Parameters

| Parameter  | Description                                     |
|------------|-------------------------------------------------|
| `:token`   | Your API key or access token                    |
| `:action`  | The action to perform (see valid values below)  |

---

## 🧠 Supported Actions

| Action            | Description                                      | `additionalInfo` Required? |
|-------------------|--------------------------------------------------|-----------------------------|
| `checkAPITokens`  | Checks the remaining API tokens of an API key    | ❌                          |

---

## 🔧 Example Usage

### Check remaining API Tokens

```http
GET /api/api-stats/ABCTOKEN123/checkAPITokens
```
