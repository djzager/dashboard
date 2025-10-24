<!-- c86e89c8-a9b7-4344-9691-d2346033c8eb 53fc9aff-c511-43e2-9341-dbb4220f1d95 -->
# Multi-Tenant Fire Dispatch Dashboard - Complete Implementation

## Overview

Create a new Convex-powered dashboard supporting multiple fire stations. Admins create stations and invite users. County-wide incidents are shared, and unit dispatch data is fetched per-incident with intelligent scheduling and decay patterns.

## Architecture

### Multi-Tenant Data Model

- **Shared**: County-wide incidents (from `/dispatches` with env token)
- **Per-Station**: Unit dispatches (from `/get-units-by-dispatches` with station token)
- **Auth**: Invite-based user registration (no self-registration)
- **Station Assignment**: Users pre-assigned to station via invite
- **Onboarding**: Users set station branding/name on first login
- **Configurable Filtering**: Station users configure view (all county vs station-only)
- **Per-Incident Scheduling**: Each incident independently scheduled with decay
- **Dynamic Involvement**: Detect added stations from unit_codes in API responses

### Incident Update Flow

1. **Cron (15s)**: Fetch county incidents → Schedule immediate unit check for new incidents
2. **Initial Check**: If no units, use env token and retry in 10s. If has units, schedule station-specific checks
3. **Station Updates**: Fetch with station token, detect new stations, apply decay (10s for 10min, then 1min)
4. **Auto-stop**: When incident closes, scheduling stops automatically

### API Efficiency

- Per incident: ~120 calls in first 10min + ~50/hour after
- Dynamic station detection prevents missing mutual aid responses
- No wasted calls on closed incidents

## Complete Implementation

### 1. Initialize Project

```bash
npx create-convex my-fire-dashboard
cd my-fire-dashboard
npm install convex-auth @auth/core react-router-dom
npm install -D @types/react-router-dom tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

### 2. Database Schema

**File: `convex/schema.ts`**

```typescript
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";
import { authTables } from "convex-auth/server";

export default defineSchema({
  ...authTables,
  
  stations: defineTable({
    stationNumber: v.string(),
    firstDueApiToken: v.string(),
    tokenExpiresAt: v.optional(v.number()),
    unitCodes: v.array(v.string()),
    
    // Customizable by station user
    displayName: v.optional(v.string()),
    logoUrl: v.optional(v.string()),
    primaryColor: v.optional(v.string()),
    secondaryColor: v.optional(v.string()),
    contactPhone: v.optional(v.string()),
    contactAddress: v.optional(v.string()),
    showAllCountyIncidents: v.optional(v.boolean()),
    
    createdAt: v.number(),
    customizedAt: v.optional(v.number()),
  })
    .index("by_station_number", ["stationNumber"]),
  
  userProfiles: defineTable({
    userId: v.id("users"),
    stationId: v.id("stations"),
    role: v.union(v.literal("user"), v.literal("station_admin")),
    inviteAcceptedAt: v.optional(v.number()),
    createdAt: v.number(),
  })
    .index("by_user", ["userId"])
    .index("by_station", ["stationId"]),
  
  invites: defineTable({
    email: v.string(),
    token: v.string(),
    stationId: v.id("stations"),
    role: v.string(),
    expiresAt: v.number(),
    acceptedAt: v.optional(v.number()),
    createdAt: v.number(),
  })
    .index("by_token", ["token"])
    .index("by_email", ["email"]),
  
  incidents: defineTable({
    dispatchId: v.number(),
    type: v.string(),
    message: v.optional(v.string()),
    place_name: v.optional(v.string()),
    address: v.string(),
    address2: v.optional(v.string()),
    city: v.string(),
    state_code: v.string(),
    latitude: v.number(),
    longitude: v.number(),
    unit_codes: v.array(v.string()),
    incident_type_code: v.string(),
    status_code: v.union(v.literal("open"), v.literal("closed")),
    created_at: v.string(),
    xref_id: v.string(),
    box_code: v.optional(v.string()),
    involvedStationIds: v.array(v.id("stations")),
    lastFetched: v.number(),
  })
    .index("by_dispatch_id", ["dispatchId"])
    .index("by_status", ["status_code"])
    .index("by_created_at", ["created_at"]),
  
  stationDispatches: defineTable({
    stationId: v.id("stations"),
    incidentId: v.id("incidents"),
    dispatchId: v.number(),
    status_code: v.string(),
    call_notes: v.optional(v.string()),
    units: v.array(v.object({
      id: v.number(),
      name: v.string(),
      email: v.string(),
      statuses: v.array(v.object({
        name: v.string(),
        status_code: v.string(),
        created_at: v.string(),
      })),
    })),
    updateCount: v.number(),
    lastUpdated: v.number(),
  })
    .index("by_station", ["stationId"])
    .index("by_incident", ["incidentId"])
    .index("by_station_and_incident", ["stationId", "incidentId"]),
});
```

### 3. Authentication

**File: `convex/auth.config.ts`**

```typescript
import { convexAuth } from "convex-auth";
import { Password } from "convex-auth/providers/Password";

export const { auth, signIn, signOut } = convexAuth({
  providers: [Password],
});
```

**File: `convex/auth.ts`**

```typescript
import { v } from "convex/values";
import { mutation, query } from "./_generated/server";
import { auth } from "./auth.config";

export const signIn = mutation(auth.signIn);
export const signOut = mutation(auth.signOut);

export const currentUser = query({
  args: {},
  returns: v.union(v.any(), v.null()),
  handler: async (ctx) => {
    return await auth.getUserIdentity(ctx);
  },
});
```

### 4. Invite System

**File: `convex/invites.ts`**

```typescript
import { v } from "convex/values";
import { mutation, query } from "./_generated/server";

function generateToken(): string {
  const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789';
  let token = '';
  for (let i = 0; i < 32; i++) {
    token += chars.charAt(Math.floor(Math.random() * chars.length));
  }
  return token;
}

export const createInvite = mutation({
  args: {
    email: v.string(),
    stationId: v.id("stations"),
    role: v.optional(v.union(v.literal("user"), v.literal("station_admin"))),
  },
  returns: v.object({
    inviteToken: v.string(),
    inviteUrl: v.string(),
  }),
  handler: async (ctx, args) => {
    const token = generateToken();
    const expiresAt = Date.now() + (7 * 24 * 60 * 60 * 1000);
    
    await ctx.db.insert("invites", {
      email: args.email,
      token: token,
      stationId: args.stationId,
      role: args.role || "user",
      expiresAt: expiresAt,
      createdAt: Date.now(),
    });
    
    const appUrl = process.env.APP_URL || "http://localhost:5173";
    
    return {
      inviteToken: token,
      inviteUrl: `${appUrl}/invite/${token}`,
    };
  },
});

export const getInvite = query({
  args: { token: v.string() },
  returns: v.union(v.object({
    email: v.string(),
    stationName: v.string(),
    stationNumber: v.string(),
    expired: v.boolean(),
  }), v.null()),
  handler: async (ctx, args) => {
    const invite = await ctx.db
      .query("invites")
      .withIndex("by_token", (q) => q.eq("token", args.token))
      .first();
    
    if (!invite || invite.acceptedAt) return null;
    
    const station = await ctx.db.get(invite.stationId);
    if (!station) return null;
    
    return {
      email: invite.email,
      stationName: station.displayName || `Station ${station.stationNumber}`,
      stationNumber: station.stationNumber,
      expired: invite.expiresAt < Date.now(),
    };
  },
});

export const acceptInvite = mutation({
  args: {
    token: v.string(),
    password: v.string(),
    displayName: v.string(),
    logoUrl: v.optional(v.string()),
    primaryColor: v.optional(v.string()),
  },
  returns: v.union(v.object({ success: v.boolean() }), v.null()),
  handler: async (ctx, args) => {
    const invite = await ctx.db
      .query("invites")
      .withIndex("by_token", (q) => q.eq("token", args.token))
      .first();
    
    if (!invite || invite.acceptedAt || invite.expiresAt < Date.now()) {
      return null;
    }
    
    // Create user with Password provider (this should integrate with convex-auth properly)
    // Note: You'll need to implement the actual user creation with convex-auth
    // For now, this is a placeholder showing the intent
    
    // Create user profile linked to station
    await ctx.db.insert("userProfiles", {
      userId: "" as any, // Will be actual userId from auth
      stationId: invite.stationId,
      role: invite.role as any,
      inviteAcceptedAt: Date.now(),
      createdAt: Date.now(),
    });
    
    // Update station customizations
    await ctx.db.patch(invite.stationId, {
      displayName: args.displayName,
      logoUrl: args.logoUrl,
      primaryColor: args.primaryColor,
      customizedAt: Date.now(),
    });
    
    // Mark invite as accepted
    await ctx.db.patch(invite._id, {
      acceptedAt: Date.now(),
    });
    
    return { success: true };
  },
});
```

### 5. Station Management

**File: `convex/stations.ts`**

```typescript
import { v } from "convex/values";
import { mutation, query } from "./_generated/server";
import { auth } from "./auth.config";

export const createStation = mutation({
  args: {
    stationNumber: v.string(),
    firstDueApiToken: v.string(),
    unitCodes: v.array(v.string()),
    tokenExpiresAt: v.optional(v.number()),
  },
  returns: v.id("stations"),
  handler: async (ctx, args) => {
    return await ctx.db.insert("stations", {
      stationNumber: args.stationNumber,
      firstDueApiToken: args.firstDueApiToken,
      unitCodes: args.unitCodes,
      tokenExpiresAt: args.tokenExpiresAt,
      createdAt: Date.now(),
    });
  },
});

export const myStation = query({
  args: {},
  returns: v.union(v.any(), v.null()),
  handler: async (ctx) => {
    const identity = await auth.getUserIdentity(ctx);
    if (!identity) return null;
    
    const userId = identity.subject;
    const profile = await ctx.db
      .query("userProfiles")
      .withIndex("by_user", (q) => q.eq("userId", userId as any))
      .first();
    
    if (!profile || !profile.stationId) return null;
    
    return await ctx.db.get(profile.stationId);
  },
});

export const updateStationPreferences = mutation({
  args: {
    displayName: v.optional(v.string()),
    logoUrl: v.optional(v.string()),
    primaryColor: v.optional(v.string()),
    showAllCountyIncidents: v.optional(v.boolean()),
  },
  returns: v.null(),
  handler: async (ctx, args) => {
    const identity = await auth.getUserIdentity(ctx);
    if (!identity) throw new Error("Not authenticated");
    
    const userId = identity.subject;
    const profile = await ctx.db
      .query("userProfiles")
      .withIndex("by_user", (q) => q.eq("userId", userId as any))
      .first();
    
    if (!profile || !profile.stationId) {
      throw new Error("No station assigned");
    }
    
    const updates: any = {};
    if (args.displayName !== undefined) updates.displayName = args.displayName;
    if (args.logoUrl !== undefined) updates.logoUrl = args.logoUrl;
    if (args.primaryColor !== undefined) updates.primaryColor = args.primaryColor;
    if (args.showAllCountyIncidents !== undefined) {
      updates.showAllCountyIncidents = args.showAllCountyIncidents;
    }
    
    if (Object.keys(updates).length > 0) {
      updates.customizedAt = Date.now();
      await ctx.db.patch(profile.stationId, updates);
    }
    
    return null;
  },
});
```

### 6. Incident Cron & Scheduling

**File: `convex/crons.ts`**

```typescript
import { cronJobs } from "convex/server";
import { internal } from "./_generated/api";

const crons = cronJobs();

crons.interval(
  "fetch county incidents",
  { seconds: 15 },
  internal.incidents.fetchCountyIncidents
);

export default crons;
```

**File: `convex/incidents.ts`** (Part 1 - Cron & Creation)

```typescript
import { v } from "convex/values";
import { internalAction, internalMutation, internalQuery, query } from "./_generated/server";
import { internal } from "./_generated/api";
import { auth } from "./auth.config";

export const fetchCountyIncidents = internalAction({
  args: {},
  returns: v.null(),
  handler: async (ctx) => {
    const latestTime = await ctx.runQuery(internal.incidents.getLatestIncidentTime);
    const since = latestTime || new Date(Date.now() - 24 * 60 * 60 * 1000).toISOString();
    
    const countyToken = process.env.FIRSTDUE_COUNTY_API_TOKEN;
    if (!countyToken) {
      console.error("FIRSTDUE_COUNTY_API_TOKEN not configured");
      return null;
    }
    
    const response = await fetch(
      `https://sizeup.firstduesizeup.com/fd-api/v1/dispatches?since=${encodeURIComponent(since)}`,
      { headers: { "X-FD-Token": countyToken } }
    );
    
    if (!response.ok) {
      console.error("Failed to fetch county incidents:", response.status);
      return null;
    }
    
    const dispatches = await response.json();
    const dispatchArray = Array.isArray(dispatches) ? dispatches : [];
    
    for (const dispatch of dispatchArray) {
      const incidentId = await ctx.runMutation(internal.incidents.createIncident, {
        dispatch: dispatch,
      });
      
      if (incidentId) {
        await ctx.scheduler.runAfter(0, internal.incidents.checkIncidentUnits, {
          incidentId: incidentId,
        });
      }
    }
    
    return null;
  },
});

export const createIncident = internalMutation({
  args: { dispatch: v.any() },
  returns: v.union(v.id("incidents"), v.null()),
  handler: async (ctx, args) => {
    const d = args.dispatch;
    
    const existing = await ctx.db
      .query("incidents")
      .withIndex("by_dispatch_id", (q) => q.eq("dispatchId", d.id))
      .first();
    
    if (existing) {
      await ctx.db.patch(existing._id, {
        status_code: d.status_code,
        unit_codes: d.unit_codes || [],
        lastFetched: Date.now(),
      });
      return null;
    }
    
    return await ctx.db.insert("incidents", {
      dispatchId: d.id,
      type: d.type,
      message: d.message,
      place_name: d.place_name,
      address: d.address,
      address2: d.address2,
      city: d.city,
      state_code: d.state_code,
      latitude: d.latitude,
      longitude: d.longitude,
      unit_codes: d.unit_codes || [],
      incident_type_code: d.incident_type_code,
      status_code: d.status_code,
      created_at: d.created_at,
      xref_id: d.xref_id,
      box_code: d.box_code,
      involvedStationIds: [],
      lastFetched: Date.now(),
    });
  },
});

export const getLatestIncidentTime = internalQuery({
  args: {},
  returns: v.union(v.string(), v.null()),
  handler: async (ctx) => {
    const latest = await ctx.db
      .query("incidents")
      .withIndex("by_created_at")
      .order("desc")
      .first();
    return latest?.created_at || null;
  },
});
```

**File: `convex/incidents.ts`** (Part 2 - Initial Unit Check)

```typescript
export const checkIncidentUnits = internalAction({
  args: { incidentId: v.id("incidents") },
  returns: v.null(),
  handler: async (ctx, args) => {
    const incident = await ctx.runQuery(internal.incidents.getIncident, {
      incidentId: args.incidentId,
    });
    
    if (!incident) return null;
    
    if (incident.unit_codes.length === 0) {
      const countyToken = process.env.FIRSTDUE_COUNTY_API_TOKEN;
      if (!countyToken) return null;
      
      const response = await fetch(
        `https://sizeup.firstduesizeup.com/fd-api/v1/get-units-by-dispatches?dispatch_id=${incident.dispatchId}`,
        { headers: { "X-FD-Token": countyToken } }
      );
      
      if (response.ok) {
        const data = await response.json();
        const unitData = Array.isArray(data) ? data[0] : null;
        
        if (unitData && unitData.unit_codes && unitData.unit_codes.length > 0) {
          const involvedStationIds = await ctx.runMutation(
            internal.incidents.updateIncidentWithUnits,
            {
              incidentId: args.incidentId,
              unit_codes: unitData.unit_codes,
            }
          );
          
          for (const stationId of involvedStationIds) {
            await ctx.scheduler.runAfter(0, internal.incidents.updateStationDispatch, {
              incidentId: args.incidentId,
              stationId: stationId,
              updateCount: 0,
            });
          }
        } else if (incident.status_code === "open") {
          await ctx.scheduler.runAfter(10 * 1000, internal.incidents.checkIncidentUnits, {
            incidentId: args.incidentId,
          });
        }
      }
    } else {
      const involvedStationIds = await ctx.runMutation(
        internal.incidents.calculateInvolvedStations,
        {
          incidentId: args.incidentId,
          unit_codes: incident.unit_codes,
        }
      );
      
      for (const stationId of involvedStationIds) {
        await ctx.scheduler.runAfter(0, internal.incidents.updateStationDispatch, {
          incidentId: args.incidentId,
          stationId: stationId,
          updateCount: 0,
        });
      }
    }
    
    return null;
  },
});

export const updateIncidentWithUnits = internalMutation({
  args: {
    incidentId: v.id("incidents"),
    unit_codes: v.array(v.string()),
  },
  returns: v.array(v.id("stations")),
  handler: async (ctx, args) => {
    const stations = await ctx.db.query("stations").collect();
    const involvedStationIds = stations
      .filter((station) =>
        station.unitCodes.some((unitCode) => args.unit_codes.includes(unitCode))
      )
      .map((station) => station._id);
    
    await ctx.db.patch(args.incidentId, {
      unit_codes: args.unit_codes,
      involvedStationIds: involvedStationIds,
    });
    
    return involvedStationIds;
  },
});

export const calculateInvolvedStations = internalMutation({
  args: {
    incidentId: v.id("incidents"),
    unit_codes: v.array(v.string()),
  },
  returns: v.array(v.id("stations")),
  handler: async (ctx, args) => {
    const stations = await ctx.db.query("stations").collect();
    const involvedStationIds = stations
      .filter((station) =>
        station.unitCodes.some((unitCode) => args.unit_codes.includes(unitCode))
      )
      .map((station) => station._id);
    
    await ctx.db.patch(args.incidentId, {
      involvedStationIds: involvedStationIds,
    });
    
    return involvedStationIds;
  },
});

export const getIncident = internalQuery({
  args: { incidentId: v.id("incidents") },
  returns: v.union(v.any(), v.null()),
  handler: async (ctx, args) => {
    return await ctx.db.get(args.incidentId);
  },
});
```

**File: `convex/incidents.ts`** (Part 3 - Station Updates with Decay)

```typescript
export const updateStationDispatch = internalAction({
  args: {
    incidentId: v.id("incidents"),
    stationId: v.id("stations"),
    updateCount: v.number(),
  },
  returns: v.null(),
  handler: async (ctx, args) => {
    const station = await ctx.runQuery(internal.incidents.getStation, {
      stationId: args.stationId,
    });
    const incident = await ctx.runQuery(internal.incidents.getIncident, {
      incidentId: args.incidentId,
    });
    
    if (!station || !incident) return null;
    
    const response = await fetch(
      `https://sizeup.firstduesizeup.com/fd-api/v1/get-units-by-dispatches?dispatch_id=${incident.dispatchId}`,
      { headers: { "X-FD-Token": station.firstDueApiToken } }
    );
    
    if (!response.ok) {
      console.error(`Failed to fetch units for station ${station.stationNumber}:`, response.status);
      return null;
    }
    
    const data = await response.json();
    const unitData = Array.isArray(data) ? data[0] : null;
    
    if (!unitData) return null;
    
    const newInvolvedStations = await ctx.runMutation(
      internal.incidents.detectNewStations,
      {
        incidentId: args.incidentId,
        unit_codes: unitData.unit_codes || [],
      }
    );
    
    for (const newStationId of newInvolvedStations) {
      await ctx.scheduler.runAfter(0, internal.incidents.updateStationDispatch, {
        incidentId: args.incidentId,
        stationId: newStationId,
        updateCount: 0,
      });
    }
    
    await ctx.runMutation(internal.incidents.upsertStationDispatch, {
      stationId: args.stationId,
      incidentId: args.incidentId,
      dispatchId: incident.dispatchId,
      unitDispatch: unitData,
      updateCount: args.updateCount,
    });
    
    if (unitData.status_code === "open") {
      let nextDelay: number;
      if (args.updateCount < 60) {
        nextDelay = 10 * 1000;
      } else {
        nextDelay = 60 * 1000;
      }
      
      await ctx.scheduler.runAfter(nextDelay, internal.incidents.updateStationDispatch, {
        incidentId: args.incidentId,
        stationId: args.stationId,
        updateCount: args.updateCount + 1,
      });
    }
    
    return null;
  },
});

export const detectNewStations = internalMutation({
  args: {
    incidentId: v.id("incidents"),
    unit_codes: v.array(v.string()),
  },
  returns: v.array(v.id("stations")),
  handler: async (ctx, args) => {
    const incident = await ctx.db.get(args.incidentId);
    if (!incident) return [];
    
    const stations = await ctx.db.query("stations").collect();
    const newInvolvedStationIds = stations
      .filter((station) =>
        station.unitCodes.some((unitCode) => args.unit_codes.includes(unitCode))
      )
      .map((station) => station._id);
    
    const currentInvolvedIds = incident.involvedStationIds;
    const addedStations = newInvolvedStationIds.filter(
      (id) => !currentInvolvedIds.includes(id)
    );
    
    if (addedStations.length > 0) {
      await ctx.db.patch(args.incidentId, {
        involvedStationIds: [...currentInvolvedIds, ...addedStations],
      });
    }
    
    return addedStations;
  },
});

export const upsertStationDispatch = internalMutation({
  args: {
    stationId: v.id("stations"),
    incidentId: v.id("incidents"),
    dispatchId: v.number(),
    unitDispatch: v.any(),
    updateCount: v.number(),
  },
  returns: v.null(),
  handler: async (ctx, args) => {
    const existing = await ctx.db
      .query("stationDispatches")
      .withIndex("by_station_and_incident", (q) =>
        q.eq("stationId", args.stationId).eq("incidentId", args.incidentId)
      )
      .first();
    
    const data = {
      status_code: args.unitDispatch.status_code,
      call_notes: args.unitDispatch.call_notes,
      units: args.unitDispatch.units || [],
      updateCount: args.updateCount + 1,
      lastUpdated: Date.now(),
    };
    
    if (existing) {
      await ctx.db.patch(existing._id, data);
    } else {
      await ctx.db.insert("stationDispatches", {
        stationId: args.stationId,
        incidentId: args.incidentId,
        dispatchId: args.dispatchId,
        ...data,
      });
    }
    
    return null;
  },
});

export const getStation = internalQuery({
  args: { stationId: v.id("stations") },
  returns: v.union(v.any(), v.null()),
  handler: async (ctx, args) => {
    return await ctx.db.get(args.stationId);
  },
});
```

**File: `convex/incidents.ts`** (Part 4 - Public Queries)

```typescript
export const myIncidents = query({
  args: {},
  returns: v.array(v.any()),
  handler: async (ctx) => {
    const identity = await auth.getUserIdentity(ctx);
    if (!identity) return [];
    
    const userId = identity.subject;
    const profile = await ctx.db
      .query("userProfiles")
      .withIndex("by_user", (q) => q.eq("userId", userId as any))
      .first();
    
    if (!profile || !profile.stationId) return [];
    
    const station = await ctx.db.get(profile.stationId);
    if (!station) return [];
    
    const allIncidents = await ctx.db
      .query("incidents")
      .withIndex("by_created_at")
      .order("desc")
      .take(100);
    
    let relevantIncidents;
    if (station.showAllCountyIncidents) {
      relevantIncidents = allIncidents;
    } else {
      relevantIncidents = allIncidents.filter((incident) =>
        incident.involvedStationIds.includes(profile.stationId!)
      );
    }
    
    const enriched = await Promise.all(
      relevantIncidents.map(async (incident) => {
        const stationDispatch = await ctx.db
          .query("stationDispatches")
          .withIndex("by_station_and_incident", (q) =>
            q.eq("stationId", profile.stationId!).eq("incidentId", incident._id)
          )
          .first();
        
        return {
          ...incident,
          stationUnits: stationDispatch?.units || [],
          stationCallNotes: stationDispatch?.call_notes,
          stationStatus: stationDispatch?.status_code,
          isStationInvolved: incident.involvedStationIds.includes(profile.stationId!),
        };
      })
    );
    
    return enriched;
  },
});
```

### 7. Frontend - React Application

**File: `src/main.tsx`**

```typescript
import React from "react";
import ReactDOM from "react-dom/client";
import { ConvexProvider, ConvexReactClient } from "convex/react";
import { ConvexAuthProvider } from "convex-auth/react";
import App from "./App";
import "./index.css";

const convex = new ConvexReactClient(import.meta.env.VITE_CONVEX_URL as string);

ReactDOM.createRoot(document.getElementById("root")!).render(
  <React.StrictMode>
    <ConvexProvider client={convex}>
      <ConvexAuthProvider>
        <App />
      </ConvexAuthProvider>
    </ConvexProvider>
  </React.StrictMode>
);
```

**File: `src/App.tsx`**

```typescript
import { BrowserRouter, Routes, Route, Navigate } from "react-router-dom";
import { Authenticated, Unauthenticated } from "convex-auth/react";
import { useQuery } from "convex/react";
import { api } from "../convex/_generated/api";
import SignIn from "./components/SignIn";
import InviteAccept from "./components/InviteAccept";
import Dashboard from "./components/Dashboard";
import StationSettings from "./components/StationSettings";

function AppRoutes() {
  const station = useQuery(api.stations.myStation);
  
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/invite/:token" element={<InviteAccept />} />
        <Route
          path="/"
          element={
            <>
              <Unauthenticated>
                <SignIn />
              </Unauthenticated>
              <Authenticated>
                {station ? <Dashboard /> : <div>Loading...</div>}
              </Authenticated>
            </>
          }
        />
        <Route
          path="/settings"
          element={
            <Authenticated>
              <StationSettings />
            </Authenticated>
          }
        />
      </Routes>
    </BrowserRouter>
  );
}

export default function App() {
  return <AppRoutes />;
}
```

**File: `src/components/SignIn.tsx`**

```typescript
import { useAuthActions } from "convex-auth/react";
import { useState } from "react";

export default function SignIn() {
  const { signIn } = useAuthActions();
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState<string | null>(null);
  
  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setError(null);
    try {
      await signIn("password", { email, password, flow: "signIn" });
    } catch (err) {
      setError("Invalid email or password");
    }
  };
  
  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-100">
      <div className="bg-white p-8 rounded-lg shadow-md w-96">
        <h1 className="text-2xl font-bold mb-6">Fire Dispatch Dashboard</h1>
        {error && (
          <div className="bg-red-100 border border-red-400 text-red-700 px-4 py-3 rounded mb-4">
            {error}
          </div>
        )}
        <form onSubmit={handleSubmit} className="space-y-4">
          <div>
            <label className="block text-sm font-medium mb-1">Email</label>
            <input
              type="email"
              value={email}
              onChange={(e) => setEmail(e.target.value)}
              className="w-full p-2 border rounded"
              required
            />
          </div>
          <div>
            <label className="block text-sm font-medium mb-1">Password</label>
            <input
              type="password"
              value={password}
              onChange={(e) => setPassword(e.target.value)}
              className="w-full p-2 border rounded"
              required
            />
          </div>
          <button
            type="submit"
            className="w-full bg-red-600 text-white p-2 rounded font-semibold hover:bg-red-700"
          >
            Sign In
          </button>
        </form>
      </div>
    </div>
  );
}
```

**File: `src/components/InviteAccept.tsx`**

```typescript
import { useParams, useNavigate } from "react-router-dom";
import { useQuery, useMutation } from "convex/react";
import { api } from "../../convex/_generated/api";
import { useState } from "react";

export default function InviteAccept() {
  const { token } = useParams<{ token: string }>();
  const navigate = useNavigate();
  const invite = useQuery(api.invites.getInvite, { token: token! });
  const acceptInvite = useMutation(api.invites.acceptInvite);
  
  const [password, setPassword] = useState("");
  const [displayName, setDisplayName] = useState("");
  const [logoUrl, setLogoUrl] = useState("");
  const [primaryColor, setPrimaryColor] = useState("#EF4444");
  const [loading, setLoading] = useState(false);
  
  const handleAccept = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    try {
      const result = await acceptInvite({
        token: token!,
        password,
        displayName,
        logoUrl: logoUrl || undefined,
        primaryColor,
      });
      
      if (result) {
        navigate("/");
      }
    } catch (error) {
      console.error("Failed to accept invite:", error);
    } finally {
      setLoading(false);
    }
  };
  
  if (!invite) {
    return (
      <div className="min-h-screen flex items-center justify-center bg-gray-100">
        <div className="text-center">
          <h1 className="text-2xl font-bold text-gray-800 mb-2">Invalid Invite</h1>
          <p className="text-gray-600">This invite link is invalid or has expired.</p>
        </div>
      </div>
    );
  }
  
  if (invite.expired) {
    return (
      <div className="min-h-screen flex items-center justify-center bg-gray-100">
        <div className="text-center">
          <h1 className="text-2xl font-bold text-gray-800 mb-2">Invite Expired</h1>
          <p className="text-gray-600">This invite has expired. Please request a new one.</p>
        </div>
      </div>
    );
  }
  
  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-100 p-4">
      <div className="bg-white rounded-lg shadow-lg w-full max-w-md p-8">
        <h1 className="text-2xl font-bold mb-2">
          Welcome to Station {invite.stationNumber}!
        </h1>
        <p className="text-gray-600 mb-6">
          You've been invited to join as {invite.email}
        </p>
        
        <form onSubmit={handleAccept} className="space-y-4">
          <div>
            <label className="block text-sm font-medium mb-1">Set Password</label>
            <input
              type="password"
              value={password}
              onChange={(e) => setPassword(e.target.value)}
              className="w-full p-2 border rounded"
              placeholder="Choose a secure password"
              required
              minLength={8}
            />
          </div>
          
          <div>
            <label className="block text-sm font-medium mb-1">
              Station Display Name
            </label>
            <input
              type="text"
              value={displayName}
              onChange={(e) => setDisplayName(e.target.value)}
              className="w-full p-2 border rounded"
              placeholder="e.g., Reva Volunteer Fire & Rescue 16"
              required
            />
          </div>
          
          <div>
            <label className="block text-sm font-medium mb-1">
              Logo URL (optional)
            </label>
            <input
              type="url"
              value={logoUrl}
              onChange={(e) => setLogoUrl(e.target.value)}
              className="w-full p-2 border rounded"
              placeholder="https://example.com/logo.png"
            />
          </div>
          
          <div>
            <label className="block text-sm font-medium mb-1">
              Primary Color
            </label>
            <input
              type="color"
              value={primaryColor}
              onChange={(e) => setPrimaryColor(e.target.value)}
              className="w-full h-10 p-1 border rounded cursor-pointer"
            />
          </div>
          
          <button
            type="submit"
            disabled={loading || !password || !displayName}
            className="w-full bg-red-600 text-white p-3 rounded font-semibold hover:bg-red-700 disabled:bg-gray-400 disabled:cursor-not-allowed"
          >
            {loading ? "Setting up..." : "Complete Setup & Access Dashboard"}
          </button>
        </form>
      </div>
    </div>
  );
}
```

**File: `src/components/Dashboard.tsx`**

```typescript
import { useQuery, useMutation } from "convex/react";
import { api } from "../../convex/_generated/api";
import { Link } from "react-router-dom";
import { useAuthActions } from "convex-auth/react";
import IncidentCard from "./IncidentCard";

export default function Dashboard() {
  const station = useQuery(api.stations.myStation);
  const incidents = useQuery(api.incidents.myIncidents);
  const updatePrefs = useMutation(api.stations.updateStationPreferences);
  const { signOut } = useAuthActions();
  
  if (!station) {
    return <div className="min-h-screen flex items-center justify-center">Loading...</div>;
  }
  
  const openIncidents = incidents?.filter((i) => i.status_code === "open") || [];
  const closedIncidents = incidents?.filter((i) => i.status_code === "closed") || [];
  
  const toggleCountyView = async () => {
    await updatePrefs({
      showAllCountyIncidents: !station.showAllCountyIncidents,
    });
  };
  
  return (
    <div className="min-h-screen bg-gray-100">
      <header
        className="bg-white shadow-md"
        style={{
          borderLeftColor: station.primaryColor || "#EF4444",
          borderLeftWidth: "8px",
        }}
      >
        <div className="max-w-7xl mx-auto px-6 py-4">
          <div className="flex items-center justify-between">
            <div className="flex items-center gap-4">
              {station.logoUrl && (
                <img
                  src={station.logoUrl}
                  alt="Station Logo"
                  className="w-16 h-16 object-contain"
                />
              )}
              <div>
                <h1 className="text-2xl font-bold text-gray-900">
                  {station.displayName || `Station ${station.stationNumber}`}
                </h1>
                <p className="text-gray-600">
                  Station {station.stationNumber} • Monitoring:{" "}
                  {station.unitCodes.join(", ")}
                </p>
              </div>
            </div>
            <div className="flex items-center gap-4">
              <Link
                to="/settings"
                className="text-gray-600 hover:text-gray-900"
              >
                Settings
              </Link>
              <button
                onClick={() => signOut()}
                className="text-gray-600 hover:text-gray-900"
              >
                Sign Out
              </button>
            </div>
          </div>
        </div>
      </header>
      
      <main className="max-w-7xl mx-auto px-6 py-6 space-y-6">
        <div className="flex items-center justify-between">
          <h2 className="text-xl font-bold text-gray-900">
            Active Dispatches ({openIncidents.length})
          </h2>
          <button
            onClick={toggleCountyView}
            className="px-4 py-2 bg-white border rounded-lg text-sm hover:bg-gray-50"
          >
            {station.showAllCountyIncidents
              ? "Show Station Only"
              : "Show All County"}
          </button>
        </div>
        
        <div className="space-y-4">
          {openIncidents.length === 0 ? (
            <div className="bg-white rounded-lg shadow p-8 text-center text-gray-500">
              No active dispatches
            </div>
          ) : (
            openIncidents.map((incident) => (
              <IncidentCard
                key={incident._id}
                incident={incident}
                stationColor={station.primaryColor}
              />
            ))
          )}
        </div>
        
        {closedIncidents.length > 0 && (
          <>
            <h2 className="text-xl font-bold text-gray-900 mt-8">
              Recently Closed ({closedIncidents.length})
            </h2>
            <div className="space-y-4">
              {closedIncidents.map((incident) => (
                <IncidentCard
                  key={incident._id}
                  incident={incident}
                  stationColor={station.primaryColor}
                />
              ))}
            </div>
          </>
        )}
      </main>
    </div>
  );
}
```

**File: `src/components/IncidentCard.tsx`**

```typescript
interface IncidentCardProps {
  incident: any;
  stationColor?: string;
}

export default function IncidentCard({ incident, stationColor }: IncidentCardProps) {
  const isOpen = incident.status_code === "open";
  const borderColor = stationColor || "#EF4444";
  
  return (
    <div
      className={`bg-white rounded-lg shadow p-6 ${
        isOpen ? "border-l-4" : "opacity-75"
      }`}
      style={isOpen ? { borderLeftColor: borderColor } : {}}
    >
      <div className="flex justify-between items-start mb-4">
        <div>
          <h3 className="text-xl font-bold text-gray-900">{incident.type}</h3>
          <p className="text-gray-600">
            {incident.address}, {incident.city}
          </p>
          {incident.place_name && (
            <p className="text-sm text-gray-500">{incident.place_name}</p>
          )}
        </div>
        <span
          className={`px-3 py-1 rounded-full text-sm font-semibold ${
            isOpen
              ? "bg-red-100 text-red-800"
              : "bg-gray-100 text-gray-800"
          }`}
        >
          {isOpen ? "Active" : "Closed"}
        </span>
      </div>
      
      <div className="grid grid-cols-2 gap-4 text-sm">
        <div>
          <span className="font-semibold">Units:</span>{" "}
          {incident.unit_codes.join(", ")}
        </div>
        {incident.box_code && (
          <div>
            <span className="font-semibold">Box:</span> {incident.box_code}
          </div>
        )}
      </div>
      
      {incident.stationCallNotes && (
        <div className="mt-4 p-3 bg-gray-50 rounded text-sm">
          <p className="font-semibold mb-1">Call Notes:</p>
          <p className="whitespace-pre-wrap">{incident.stationCallNotes}</p>
        </div>
      )}
      
      {incident.stationUnits && incident.stationUnits.length > 0 && (
        <div className="mt-4">
          <p className="font-semibold text-sm mb-2">Responders:</p>
          <div className="space-y-2">
            {incident.stationUnits.map((unit: any) => {
              const latestStatus = unit.statuses[unit.statuses.length - 1];
              return (
                <div
                  key={unit.id}
                  className="flex items-center justify-between bg-gray-50 p-2 rounded"
                >
                  <span className="font-medium">{unit.name}</span>
                  {latestStatus && (
                    <span
                      className={`text-xs px-2 py-1 rounded ${
                        latestStatus.status_code === "on_scene"
                          ? "bg-green-100 text-green-800"
                          : "bg-blue-100 text-blue-800"
                      }`}
                    >
                      {latestStatus.name}
                    </span>
                  )}
                </div>
              );
            })}
          </div>
        </div>
      )}
    </div>
  );
}
```

**File: `src/components/StationSettings.tsx`**

```typescript
import { useQuery, useMutation } from "convex/react";
import { api } from "../../convex/_generated/api";
import { useState } from "react";
import { Link } from "react-router-dom";

export default function StationSettings() {
  const station = useQuery(api.stations.myStation);
  const updatePrefs = useMutation(api.stations.updateStationPreferences);
  
  const [displayName, setDisplayName] = useState(station?.displayName || "");
  const [logoUrl, setLogoUrl] = useState(station?.logoUrl || "");
  const [primaryColor, setPrimaryColor] = useState(station?.primaryColor || "#EF4444");
  const [saving, setSaving] = useState(false);
  
  if (!station) return <div>Loading...</div>;
  
  const handleSave = async (e: React.FormEvent) => {
    e.preventDefault();
    setSaving(true);
    try {
      await updatePrefs({
        displayName,
        logoUrl: logoUrl || undefined,
        primaryColor,
      });
    } finally {
      setSaving(false);
    }
  };
  
  return (
    <div className="min-h-screen bg-gray-100">
      <header className="bg-white shadow">
        <div className="max-w-4xl mx-auto px-6 py-4 flex items-center justify-between">
          <h1 className="text-2xl font-bold">Station Settings</h1>
          <Link to="/" className="text-gray-600 hover:text-gray-900">
            Back to Dashboard
          </Link>
        </div>
      </header>
      
      <main className="max-w-4xl mx-auto px-6 py-8">
        <form onSubmit={handleSave} className="bg-white rounded-lg shadow p-6 space-y-6">
          <div>
            <label className="block text-sm font-medium mb-2">
              Station Display Name
            </label>
            <input
              type="text"
              value={displayName}
              onChange={(e) => setDisplayName(e.target.value)}
              className="w-full p-3 border rounded"
              placeholder="e.g., Reva Volunteer Fire & Rescue 16"
            />
          </div>
          
          <div>
            <label className="block text-sm font-medium mb-2">
              Logo URL
            </label>
            <input
              type="url"
              value={logoUrl}
              onChange={(e) => setLogoUrl(e.target.value)}
              className="w-full p-3 border rounded"
              placeholder="https://example.com/logo.png"
            />
          </div>
          
          <div>
            <label className="block text-sm font-medium mb-2">
              Primary Color
            </label>
            <input
              type="color"
              value={primaryColor}
              onChange={(e) => setPrimaryColor(e.target.value)}
              className="w-full h-12 p-2 border rounded cursor-pointer"
            />
          </div>
          
          <div className="pt-4">
            <button
              type="submit"
              disabled={saving}
              className="w-full bg-red-600 text-white p-3 rounded font-semibold hover:bg-red-700 disabled:bg-gray-400"
            >
              {saving ? "Saving..." : "Save Changes"}
            </button>
          </div>
        </form>
      </main>
    </div>
  );
}
```

### 8. Environment Variables

**File: `.env.local`**

```
CONVEX_DEPLOYMENT=dev:xxx
VITE_CONVEX_URL=https://xxx.convex.cloud
APP_URL=http://localhost:5173
FIRSTDUE_COUNTY_API_TOKEN=your_county_token_here
```

### 9. Tailwind Configuration

**File: `tailwind.config.js`**

```javascript
/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

**File: `src/index.css`**

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

## Key Benefits

- ✅ **Per-incident scheduling**: Each incident independently managed
- ✅ **Automatic decay**: 10s for 10min, then 1min intervals
- ✅ **Dynamic station detection**: New stations automatically added
- ✅ **Efficient**: Stops polling closed incidents immediately
- ✅ **Real-time**: Convex pushes updates instantly
- ✅ **Configurable**: Toggle county-wide vs station-only view
- ✅ **Professional**: Full invite system with station branding

### To-dos

- [ ] Initialize new Convex project with convex start and install dependencies
- [ ] Set up Convex Auth with password provider and invite system
- [ ] Create schema with stations, incidents, stationDispatches with decay tracking
- [ ] Implement 15s cron to fetch county incidents and schedule initial checks
- [ ] Implement checkIncidentUnits for incidents without units (env token)
- [ ] Implement updateStationDispatch with decay pattern and dynamic station detection
- [ ] Create myIncidents query with configurable filtering (all county vs station-only)
- [ ] Build invite acceptance UI with station customization
- [ ] Build React dashboard with incident filtering toggle
- [ ] Test per-incident scheduling, decay pattern, and dynamic station detection