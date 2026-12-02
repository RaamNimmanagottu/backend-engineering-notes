# Building Data Dashboards with React.js, Redux & Recharts

For an IoT monitoring platform, I build dashboards that show device status and operational metrics at a glance. Here's the approach that keeps them fast and maintainable.

## 1. Think in reusable components

~~~jsx
function StatusBadge({ status }) {
  const colors = { online: "green", offline: "gray", fault: "red" };
  return <span className={"badge badge-" + colors[status]}>{status}</span>;
}

function DeviceCard({ device }) {
  return (
    <div className="card">
      <h4>{device.name}</h4>
      <StatusBadge status={device.status} />
      <small>Last seen: {new Date(device.lastSeen).toLocaleString()}</small>
    </div>
  );
}
~~~

Small, focused components are easy to test and reuse across screens.

## 2. Fetch data with a custom hook

~~~jsx
import { useEffect, useState } from "react";

export function useApi(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let cancelled = false;
    fetch(url)
      .then((res) => {
        if (!res.ok) throw new Error("Request failed: " + res.status);
        return res.json();
      })
      .then((json) => !cancelled && setData(json))
      .catch((err) => !cancelled && setError(err))
      .finally(() => !cancelled && setLoading(false));
    return () => { cancelled = true; };
  }, [url]);

  return { data, loading, error };
}
~~~

## 3. Use Redux for shared state

When many screens need the same data (selected site, filters, user), Redux Toolkit keeps it predictable.

~~~js
import { createSlice } from "@reduxjs/toolkit";

const filtersSlice = createSlice({
  name: "filters",
  initialState: { siteId: null, range: "24h" },
  reducers: {
    setSite: (state, action) => { state.siteId = action.payload; },
    setRange: (state, action) => { state.range = action.payload; },
  },
});

export const { setSite, setRange } = filtersSlice.actions;
export default filtersSlice.reducer;
~~~

> Rule of thumb: local UI state → useState; shared app state → Redux.

## 4. Visualize with Recharts

~~~jsx
import { LineChart, Line, XAxis, YAxis, Tooltip, ResponsiveContainer } from "recharts";

function UptimeChart({ points }) {
  return (
    <ResponsiveContainer width="100%" height={280}>
      <LineChart data={points}>
        <XAxis dataKey="time" />
        <YAxis unit="%" domain={[0, 100]} />
        <Tooltip />
        <Line type="monotone" dataKey="uptime" strokeWidth={2} dot={false} />
      </LineChart>
    </ResponsiveContainer>
  );
}
~~~

## 5. Dashboard design lessons

- **Status first** – operators scan, they don't read. Use color and position.
- **Aggregate on the backend** – send 100 chart points, not 100,000 raw events.
- **Show loading and empty states** – a blank chart looks like a bug.
- **Memoize expensive calculations** with useMemo.

---
*Part of my [Backend Engineering Notes](./README.md) series.*
