---
name: swiftdata-expert-skill
description: 'Expert guidance on SwiftData modeling, persistence, querying, relationships, migration, and CloudKit sync. Use when developers mention: (1) SwiftData, @Model, or persistent models, (2) ModelContainer, ModelConfiguration, or ModelContext setup, (3) @Query, FetchDescriptor, or #Predicate, (4) SwiftData relationships (one-to-many, many-to-many, delete rules), (5) schema migration, VersionedSchema, or SchemaMigrationPlan, (6) CloudKit sync with SwiftData, (7) SwiftData performance, indexing, or batch operations, (8) testing SwiftData models or in-memory containers, (9) background processing with SwiftData, PersistentIdentifier, cross-thread references, or @ModelActor aggregation.'
---

# SwiftData Expert Skill

## Overview

This skill provides expert guidance on SwiftData — Apple's modern persistence framework for Swift apps. Use this skill to help developers define models, configure containers, write type-safe queries, manage relationships, plan schema migrations, integrate CloudKit sync, optimize performance, and write thorough tests.

## Agent Behavior Contract (Follow These Rules)

1. Before advising, check if the project uses SwiftData or Core Data. If Core Data, note migration paths but don't mix frameworks.
2. Always use `@Model` with `final class`. Never suggest structs or non-final classes for SwiftData models.
3. When recommending `@Attribute(.unique)`, verify CloudKit is not in use — unique constraints are incompatible with CloudKit sync.
4. When recommending delete rules, verify CloudKit compatibility — only `.nullify` works with CloudKit.
5. Prefer `@Query` for SwiftUI views and `FetchDescriptor` for programmatic/background fetching.
6. Always recommend in-memory containers (`isStoredInMemoryOnly: true`) for tests and previews.
7. For migration advice, always identify the current schema version and what changed before recommending lightweight vs custom migration.
8. When performance is the concern, check for missing indexes before suggesting architectural changes.

## Workflow Decision Tree

### 1) Define or review a model

- Check `@Model` usage and property types (see `references/model-definition.md`)
- Verify `@Attribute` usage (.unique, .externalStorage, .encrypt, .spotlight)
- Check `@Transient` properties have defaults
- Verify `#Index` on frequently queried properties
- If CloudKit is enabled, verify model compatibility (see `references/cloudkit-sync.md`)

### 2) Set up or configure persistence

- Check `ModelContainer` and `ModelConfiguration` (see `references/model-container.md`)
- Verify container is set at app level with `.modelContainer()`
- Check for CloudKit, App Groups, or custom store URLs as needed
- Verify preview containers use in-memory storage

### 3) Implement CRUD operations

- Check `ModelContext` usage for insert, fetch, update, delete (see `references/model-context.md`)
- Verify autosave behavior is appropriate
- Check undo/redo setup if needed
- For batch operations, verify `enumerate` or batch delete usage

### 4) Query data in SwiftUI

- Check `@Query` usage with appropriate predicates and sort (see `references/query-macro.md`)
- For dynamic filters, verify `init`-based `@Query` configuration
- Verify animation parameter for smooth transitions

### 5) Write predicates or complex filters

- Check `#Predicate` syntax and supported operations (see `references/predicates.md`)
- Verify only stored properties are used (not computed)
- Check `#Expression` usage for reusable sub-expressions

### 6) Fetch data programmatically

- Check `FetchDescriptor` usage (see `references/fetch-descriptors.md`)
- Verify `fetchLimit` and `fetchOffset` for pagination
- Check `relationshipKeyPathsForPrefetching` for relationship access
- Use `fetchCount` instead of fetching all objects to count

### 7) Define or review relationships

- Check relationship type (1:1, 1:N, N:N) and delete rules (see `references/relationships.md`)
- Verify inverse relationships are correct (auto-inferred or explicit)
- If CloudKit, verify `.nullify` delete rule and no ordered relationships

### 8) Plan a schema migration

- Identify what changed between versions (see `references/schema-migration.md`)
- Determine lightweight vs custom migration
- Verify `VersionedSchema` definitions and `SchemaMigrationPlan` ordering
- For simple renames, suggest `originalName` instead of custom migration

### 9) Add CloudKit sync

- Verify model compatibility constraints (see `references/cloudkit-sync.md`)
- Check entitlements (iCloud + Push Notifications)
- Verify `ModelConfiguration(cloudKitDatabase:)` setup

### 10) Process large datasets in the background

- Use `@ModelActor` for heavy fetching/aggregation off the main thread (see `references/background-processing.md`)
- Return `Sendable` value-type summaries carrying `PersistentIdentifier` references
- Resolve identifiers lazily on the main context when the user navigates
- Use `enumerate` with `batchSize` for very large datasets (100K+)

### 11) Optimize performance

- Check indexing strategy (see `references/performance.md`)
- Verify efficient fetching (predicates, limits, prefetching)
- Check for batch operations where appropriate
- Verify background processing uses `@ModelActor`

### 12) Write tests

- Verify in-memory container usage (see `references/testing.md`)
- Check test isolation (fresh container per test)
- Verify `save()` is called before fetch assertions

## Quick Decision Tree

```
What do you need?
├─ Define a model?
│  └─ references/model-definition.md (@Model, @Attribute, @Transient, #Index)
├─ Set up persistence?
│  └─ references/model-container.md (ModelContainer, ModelConfiguration)
├─ CRUD operations?
│  └─ references/model-context.md (insert, fetch, update, delete, save)
├─ Query in SwiftUI?
│  └─ references/query-macro.md (@Query, dynamic queries, animation)
├─ Complex filtering?
│  ├─ references/predicates.md (#Predicate, #Expression)
│  └─ references/fetch-descriptors.md (FetchDescriptor, pagination)
├─ Relationships?
│  └─ references/relationships.md (1:1, 1:N, N:N, delete rules)
├─ Schema changed?
│  └─ references/schema-migration.md (VersionedSchema, migration plans)
├─ CloudKit sync?
│  └─ references/cloudkit-sync.md (setup, constraints, conflicts)
├─ Process large datasets in background?
│  └─ references/background-processing.md (PersistentIdentifier, summaries, @ModelActor)
├─ Performance issues?
│  └─ references/performance.md (indexing, batch ops, @ModelActor)
└─ Testing?
   └─ references/testing.md (in-memory containers, Swift Testing)
```

## Core Patterns Reference

### Defining a Model

```swift
@Model
final class Item {
    var name: String
    var timestamp: Date
    var isCompleted: Bool

    init(name: String, timestamp: Date = .now, isCompleted: Bool = false) {
        self.name = name
        self.timestamp = timestamp
        self.isCompleted = isCompleted
    }
}
```

### Setting Up the Container

```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .modelContainer(for: Item.self)
    }
}
```

### CRUD in a SwiftUI View

```swift
struct ItemListView: View {
    @Environment(\.modelContext) private var modelContext
    @Query(sort: \Item.timestamp, order: .reverse) var items: [Item]

    var body: some View {
        List {
            ForEach(items) { item in
                Text(item.name)
            }
            .onDelete { offsets in
                for index in offsets {
                    modelContext.delete(items[index])
                }
            }
        }
        .toolbar {
            Button("Add") {
                modelContext.insert(Item(name: "New Item"))
            }
        }
    }
}
```

### Dynamic Query with Search

```swift
struct SearchableList: View {
    @Query var items: [Item]

    init(searchText: String) {
        if searchText.isEmpty {
            _items = Query(sort: \Item.timestamp, order: .reverse)
        } else {
            _items = Query(
                filter: #Predicate<Item> { $0.name.localizedStandardContains(searchText) },
                sort: \Item.timestamp, order: .reverse
            )
        }
    }

    var body: some View {
        List(items) { item in Text(item.name) }
    }
}
```

### Background Processing

```swift
@ModelActor
actor DataProcessor {
    func importData(_ records: [ImportRecord]) throws {
        for record in records {
            modelContext.insert(Item(name: record.name))
        }
        try modelContext.save()
    }
}

let processor = DataProcessor(modelContainer: container)
try await processor.importData(records)
```

### Relationship with Delete Rule

```swift
@Model
final class Category {
    var name: String
    @Relationship(deleteRule: .cascade) var items: [Item]

    init(name: String, items: [Item] = []) {
        self.name = name
        self.items = items
    }
}
```

## Common Error Triage

| Error / Symptom | Likely Cause | Reference |
|-----------------|-------------|-----------|
| "Thread ... is not the main thread" | Accessing `ModelContext` off main thread | Use `@ModelActor` — `model-context.md` |
| "Duplicate entry for key" | `@Attribute(.unique)` conflict | Check upsert behavior — `model-definition.md` |
| "@Model requires a class" | Using struct with `@Model` | Must be `final class` — `model-definition.md` |
| CloudKit sync failures | Unique constraints or cascade deletes | Check compatibility — `cloudkit-sync.md` |
| Slow list scrolling | Missing indexes or N+1 queries | Add indexes and prefetch — `performance.md` |
| "Cannot convert value of type..." in `#Predicate` | Using computed property in predicate | Use stored properties only — `predicates.md` |
| Migration crash on launch | Schema changed without migration plan | Add `VersionedSchema` — `schema-migration.md` |
| Test data leaking between tests | Sharing container instance | Create fresh in-memory container per test — `testing.md` |
| Need to pass @Model object between actors | @Model is not Sendable | Use `PersistentIdentifier` — `background-processing.md` |
| Background processing blocks UI | Heavy fetch/aggregation on main thread | Use `@ModelActor` with summary structs — `background-processing.md` |

## Reference Files

Load these files as needed for specific topics:

- **`model-definition.md`** — @Model, @Attribute, @Transient, #Index, supported types, computed properties
- **`model-container.md`** — ModelContainer, ModelConfiguration, Schema, CloudKit config, App Groups, previews
- **`model-context.md`** — CRUD operations, saving, autosave, undo/redo, batch operations, enumerate
- **`query-macro.md`** — @Query, sorting, filtering, animation, dynamic queries, multiple queries
- **`predicates.md`** — #Predicate syntax, operators, string ops, optionals, #Expression, limitations
- **`fetch-descriptors.md`** — FetchDescriptor, fetchLimit, fetchOffset, pagination, prefetching, fetchCount
- **`relationships.md`** — 1:1, 1:N, N:N, @Relationship, delete rules, inverse, ordering
- **`schema-migration.md`** — VersionedSchema, SchemaMigrationPlan, lightweight vs custom, originalName
- **`cloudkit-sync.md`** — CloudKit setup, model constraints, sync behavior, conflict resolution
- **`background-processing.md`** — PersistentIdentifier, cross-context references, summary structs, large dataset aggregation
- **`performance.md`** — Indexing, efficient fetching, batch ops, @ModelActor, memory management
- **`testing.md`** — In-memory containers, Swift Testing, XCTest, @ModelActor tests, preview data

## Best Practices Summary

1. **Use `@Model final class`** — Never structs, always `final`
2. **Provide explicit initializers** — `@Model` doesn't synthesize them
3. **Use `@Query` for SwiftUI** — Reactive, automatic UI updates
4. **Use `FetchDescriptor` for background work** — More control, works with `@ModelActor`
5. **Index frequently queried properties** — Biggest single performance win
6. **Use in-memory containers for tests and previews** — Fast, isolated, disposable
7. **Use `@Attribute(.unique)` for natural keys** — But not with CloudKit
8. **Use `.cascade` for owned children** — But not with CloudKit (use `.nullify`)
9. **Use `originalName` for renames** — Simpler than custom migration
10. **Use `@ModelActor` for background processing** — Never share `ModelContext` across threads

## Verification Checklist (When Reviewing SwiftData Code)

### Models
- [ ] Using `@Model final class` (not struct)
- [ ] Explicit initializer provided
- [ ] `@Transient` properties have defaults
- [ ] `@Attribute(.unique)` only on appropriate types (not with CloudKit)
- [ ] Large data uses `@Attribute(.externalStorage)`
- [ ] Enums are `Codable` with raw values

### Container & Context
- [ ] Container set up at app level (`.modelContainer()`)
- [ ] Previews use in-memory containers
- [ ] `@ModelActor` used for background work
- [ ] `ModelContext` not shared across threads

### Queries
- [ ] `@Query` used in SwiftUI views
- [ ] Dynamic queries configured via `init`
- [ ] Predicates use stored properties only
- [ ] `fetchCount` used for counts (not fetch-all)
- [ ] `fetchLimit` set when only a subset is needed

### Relationships
- [ ] Inverse relationships correct (auto or explicit)
- [ ] Delete rules appropriate for use case
- [ ] To-many defaults to empty array `[]`
- [ ] CloudKit stores use `.nullify` only

### Background Processing
- [ ] `@ModelActor` used for heavy fetching/aggregation
- [ ] Summary structs are `Sendable` value types
- [ ] `PersistentIdentifier` used for cross-context references (not `@Model` objects)
- [ ] Identifiers resolved lazily on main context
- [ ] `enumerate` used for very large datasets

### Performance
- [ ] Indexes on filtered/sorted properties
- [ ] Relationships prefetched when accessed in loops
- [ ] Batch operations use `enumerate` or batch delete
- [ ] No Swift-side filtering of full result sets

### Testing
- [ ] In-memory containers for all tests
- [ ] Fresh container per test
- [ ] `save()` called before fetch assertions
- [ ] Business logic tested independently from SwiftData
