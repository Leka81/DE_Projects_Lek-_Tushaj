"""
# Wavely Playlist Analytics Pipeline

An end-to-end Data Engineering pipeline using **PySpark** built on a **Medallion Architecture (Bronze -> Silver -> Gold)**. The pipeline ingests daily snapshots of music playlists, extracts track-level addition and removal activities over time, and executes rigorous data reconciliation quality checks.

## 🛠️ Architecture & Pipeline Design

```
  [ Raw JSONL Snapshots ] 
            │
            ▼
┌───────────────────────────────┐
│            BRONZE             │ ◄─── Raw ingestion with metadata (_source_file, _ingested_at)
└───────────┬───────────────────┘
            │
            ▼
┌───────────────────────────────┐
│            SILVER             │ ◄─── Flattened (exploded) playlist tracks
└─────┬───────────────────┬─────┘      Clean rows stored separately from Quarantine
      │                   │
      ▼                   ▼
┌───────────┐       ┌───────────┐
│   CLEAN   │       │QUARANTINE │
└─────┬─────┘       └───────────┘
            │
            ▼
┌───────────────────────────────┐
│             GOLD              │ ◄─── Analytical tables: playlist_daily_sizes & track_changes
└───────────────────────────────┘
```

### 📦 Layers Explained
1. **Bronze (`build_bronze`)**:
   - Ingests the raw playlist snapshot `.jsonl` files (nested schema).
   - Appends metadata columns `_source_file` and `_ingested_at` to trace data lineage.
   - Saves results as Parquet files.

2. **Silver (`build_silver`)**:
   - Flattens the array of structures `tracks` using PySpark's `explode`.
   - Standardizes schemas and casts data types (timestamps, dates).
   - Implements a **quarantine mechanism** where records missing critical identifiers (`snapshot_date`, `playlist_id`, or `track_id`) are safely routed to a separate quarantine directory.

3. **Gold (`build_gold`)**:
   - Calculates **Daily Sizes** of each playlist.
   - Derives daily track **Additions and Removals** by comparing consecutive snapshot days through sequential outer/left-anti joins.

---

## 🧪 Quality Assurance & Reconciliation
We implement three core PySpark assertions to ensure total pipeline accuracy:
1. **Silver Primary Key Uniqueness**: Confirms no duplicate `(snapshot_date, playlist_id, track_id)` tuples exist in clean Silver data.
2. **Playlist Sizes Non-negative**: Validates that no playlist ever contains a negative count of tracks.
3. **State Reconciliation Check**: Mathematically proves that the transition between any two consecutive days is 100% correct via:
   $$\text{Size}_{\text{today}} = \text{Size}_{\text{yesterday}} + \text{Added} - \text{Removed}$$

---

## 📊 Analytical Insights

### 1. Most Engaged Tracks
- **Most Added**: *Silent Lights* by David Guetta (16 additions) & *Broken Thunder* by Ludovico Einaudi (15 additions).
- **Most Removed**: *Velvet Garden* by Ludovico Einaudi (10 removals) & *Little Lights* by Billie Eilish (9 removals).

### 2. Music Trends & Collaborator Behavior
- **Public Playlists**: Dominated overwhelmingly by **Pop** (5,107 tracks), followed by **Rock** (3,222) and **Hip-Hop** (2,659).
- **Collaborator Behavior** (Tracks added by users other than the playlist owner): 
  - Pop remains top (141 tracks).
  - **Electronic** jumps up to the #2 spot (76 tracks), demonstrating a stronger collaborative appeal compared to traditional solo rock curation.
"""
