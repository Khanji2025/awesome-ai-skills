### **PR Title**: `feat: Add Strict TypeScript Architect Skill`

### 📖 What is this?
Adds the `typescript_strict_architect` skill to the repository. This skill transforms the AI agent into an uncompromising TypeScript architect that writes enterprise-grade, strictly typed code and violently rejects lazy typing habits.

### 🤔 Why and When to Use This Skill
**When to use it**: 
- When prompting the AI to generate new TypeScript modules, React/Angular components, or Node.js services.
- When asking the AI to refactor legacy JavaScript or loosely-typed TypeScript files.
- When you are working in a codebase with `strict: true` enabled in your `tsconfig.json`.

**Why**: By default, LLMs often take shortcuts to get the code working quickly. They will use `any` when parsing JSON, ignore `strictNullChecks`, rely on implicit return types, and mutate data. This skill forces the AI to think about the data structures and interfaces *before* writing the implementation logic, resulting in bulletproof code.

### ✨ The Result
- Complete elimination of the `any` keyword.
- Explicit `readonly` properties preventing accidental state mutation.
- Strict runtime null handling and type guarding for dynamic data.
- Predictable, explicit return types on every single function.

---

### 🔄 Before and After: Complex App Example

**Scenario**: Fetching a nested user profile from an external API, transforming the data, and returning it to the frontend state manager.

#### ❌ BEFORE (Standard AI Output - No Skill)
*The AI takes the easy way out. It uses `any` for the fetch payload, mutates the original object, and relies on implicit return types.*

```typescript
// 🚩 Bad: Lazy typing, mutation, no error handling
export const fetchUserDashboard = async (userId: string) => {
  const response = await fetch(`/api/users/${userId}`);
  const data: any = await response.json(); // Using 'any' bypasses all type safety!
  
  if (data) {
    data.lastLogin = new Date().toISOString(); // Mutating source data
    return data; // Implicit Promise<any> return type
  }
  return null;
}
```

#### ✅ AFTER (With Strict TypeScript Architect Skill Active)
*The AI acts as an architect. It defines the `interface` contracts first, uses `unknown` with a custom Type Guard to safely parse the API response, ensures immutability via `readonly`, and explicitly types the Promise return.*

```typescript
// 1. Interfaces are defined first with readonly properties
export interface UserPreferences {
  readonly theme: 'light' | 'dark';
  readonly notificationsEnabled: boolean;
}

export interface UserDashboardData {
  readonly id: string;
  readonly username: string;
  readonly preferences?: UserPreferences; // Proper optional handling
  readonly lastLoginTimestamp: string;
}

// 2. Type guard created to handle external API data instead of using 'any'
const isDashboardData = (data: unknown): data is UserDashboardData => {
  return typeof data === 'object' && data !== null && 'id' in data && 'username' in data;
};

// 3. Explicit return type: Promise<UserDashboardData | null>
export const fetchUserDashboard = async (
  userId: string
): Promise<UserDashboardData | null> => {
  try {
    const response = await fetch(`/api/users/${userId}`);
    
    if (!response.ok) {
      return null; // Explicitly handling the failure state
    }

    const rawData: unknown = await response.json(); // Using unknown instead of any

    if (!isDashboardData(rawData)) {
      throw new Error("Invalid payload received from /api/users");
    }

    // 4. Returning a new object instead of mutating the source payload
    const updatedDashboard: UserDashboardData = {
      ...rawData,
      lastLoginTimestamp: new Date().toISOString(),
    };

    return updatedDashboard;
  } catch (error) {
    console.error("Failed to fetch user dashboard", error);
    return null;
  }
};
```
