## 2024-05-14 - React Performance Pattern for Real-time Data
**Learning:** When React components consume real-time datasets (like Supabase websockets), maintaining derived metrics in a separate `useState` (e.g. `setKpis`) synchronized via effects or manual updates causes unnecessary sequential re-renders and risks state desynchronization.
**Action:** Always compute derived metrics using `useMemo` dependent strictly on the primary dataset. This prevents redundant re-renders and ensures a single, synchronous source of truth without sacrificing readability.
