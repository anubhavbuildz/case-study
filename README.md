# Zendrix Release Workflow
## 📦 Git Workflow Architecture – Monthly Release Strategy

I recommend using a **Git Flow based monthly release architecture**.

### 🔹 Branch Strategy

![Git Flow Architecture](./gitflow.png)

- **main**  
  Contains production-ready, stable code.

- **develop**  
  Holds integration changes for the upcoming release cycle.

- **feature/***  
  Used for developing new features. Each feature is developed in isolation and later merged into `develop`.

- **release/***  
  Created before the 25th of every month for final testing, bug fixing, and release preparation.

- **hotfix/***  
  Used for urgent fixes directly on production (`main`). These fixes are later merged back into both `main` and `develop`.

---

### 🔄 Workflow Process

```text
feature/* → develop → release/YYYY-MM → main
                           ↓
                       develop
