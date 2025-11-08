# 🧱 System Architecture

The app follows a modular React Native structure.

```mermaid
graph TD
A[App] --> B[AuthContext]
A --> C[Supabase]
A --> D[ExerciseDB API]
A --> E[Llama 3 API]
A --> F[AsyncStorage]
A --> G[Expo Notifications]
A --> H[User Interface / Screens]
```
## Directory Snapshot
app/
├── _layout.tsx
├── index.tsx
├── (auth)/
├── (main)/
├── contexts/
├── services/
├── hooks/
├── types/
├── constants/
├── utils/
└── assets/
