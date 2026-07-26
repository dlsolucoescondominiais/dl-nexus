## 2024-07-26 - Derived State in Real-Time Dashboards
**Learning:** In React components consuming real-time data (e.g., Supabase websockets), manually synchronizing secondary derived state (like KPIs) via `useState` leads to redundant re-renders and potential state desync. It also creates multiple sources of truth.
**Action:** Use `useMemo` to calculate derived metrics dependent on the primary dataset instead of using a secondary `useState`. This establishes a single source of truth and prevents unnecessary re-renders when data updates.
