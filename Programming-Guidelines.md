# 🎮 Unity Project Programming Guidelines

## 📋 General Guidelines
1. **📝 Follow Naming Conventions**:
    - Use `PascalCase` for class names (e.g., `PlayerController`).
    - Use `camelCase` for variables and method names (e.g., `playerHealth`, `MovePlayer()`).
    - Prefix private fields with an underscore (e.g., `_playerSpeed`).

2. **🎯 Keep Scripts Focused**:
    - Each script should have a single responsibility. Avoid combining unrelated functionality in one script.

3. **💬 Comment Your Code**:
    - Add comments to explain the purpose of classes, methods, and complex logic.
    - Use `///` for XML documentation on public methods and properties.

4. **🔍 Use Meaningful Names**:
    - Avoid generic names like `temp`, `data`, or `obj`. Use descriptive names that explain the purpose of the variable or method.

5. **📂 Organize Your Project**:
    - Use folders to group related assets (e.g., `Scripts`, `Prefabs`, `Scenes`, `Materials`).
    - Keep scripts in the `Scripts` folder and subfolders for specific categories (e.g., `Player`, `Enemies`).

---

## 🛠️ Unity-Specific Guidelines
1. **🚫 Avoid Hardcoding Values**:
    - Use `public` or `[SerializeField] private` fields for configurable values (e.g., player speed, health).
    - This allows you to adjust values in the Unity Inspector.

2. **📦 Use Prefabs**:
    - Create prefabs for reusable objects (e.g., enemies, projectiles).
    - Modify the prefab to apply changes across all instances.

3. **🔗 Separate Logic from Unity Components**:
    - Avoid putting all logic in `MonoBehaviour` scripts. Use plain C# classes for non-Unity-specific logic.

4. **📣 Use Events for Communication**:
    - Use Unity's `UnityEvent` or C# events to decouple scripts and avoid direct dependencies.

5. **⚡ Optimize Update Methods**:
    - Avoid using `Update()` unnecessarily. Use `InvokeRepeating()`, coroutines, or events when possible.

---

## 🤝 Collaboration Guidelines
1. **🌐 Version Control**:
    - Use Git for version control. Commit changes frequently with clear commit messages.

2. **👀 Code Reviews**:
    - Review each other's code to ensure quality and consistency.

3. **📖 Document Features**:
    - Maintain a simple document explaining how major systems work for easier onboarding.

4. **✅ Keep It Simple**:
    - Avoid over-engineering. Use simple solutions that are easy to understand and maintain.

---

By following these guidelines, the project will remain clean, maintainable, and beginner-friendly! 🚀