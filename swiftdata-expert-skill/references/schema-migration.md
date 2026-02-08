# Schema Migration

Versioned schemas and migration plans for evolving your data model.

## Core Concept

When you change your SwiftData models (add/remove properties, rename fields, change types), existing data in the persistent store must be migrated. SwiftData provides `VersionedSchema` and `SchemaMigrationPlan` for managing these changes.

## When Migration is Needed

| Change | Migration Required? |
|--------|-------------------|
| Add property with default value | Lightweight (automatic) |
| Remove property | Lightweight (automatic) |
| Rename property | Custom migration (or `originalName`) |
| Change property type | Custom migration |
| Add new model | Lightweight (automatic) |
| Remove model | Lightweight (automatic) |
| Add relationship | Lightweight (automatic) |
| Change delete rule | Lightweight (automatic) |
| Add `@Attribute(.unique)` | Custom migration |

## Lightweight Migration

SwiftData handles many simple changes automatically without any migration code:

```swift
// Version 1
@Model final class Item {
    var name: String
    init(name: String) { self.name = name }
}

// Version 2 — Adding a property with default
@Model final class Item {
    var name: String
    var isCompleted: Bool  // New — has default in init
    init(name: String, isCompleted: Bool = false) {
        self.name = name
        self.isCompleted = isCompleted
    }
}
// ✅ No migration code needed — SwiftData handles it
```

## Using originalName for Renames

For simple property renames, use `@Attribute(originalName:)` instead of a full migration:

```swift
// Property was "title" in previous schema
@Model final class Item {
    @Attribute(originalName: "title")
    var name: String  // Renamed from "title" to "name"

    init(name: String) { self.name = name }
}
```

Similarly for relationships:

```swift
@Relationship(originalName: "tasks")
var items: [Item]  // Renamed from "tasks" to "items"
```

## VersionedSchema

Define explicit schema versions when you need custom migration logic.

### Step 1: Define Schema Versions

```swift
enum SchemaV1: VersionedSchema {
    static var versionIdentifier: Schema.Version = Schema.Version(1, 0, 0)

    static var models: [any PersistentModel.Type] {
        [Item.self]
    }

    @Model
    final class Item {
        var name: String
        var timestamp: Date

        init(name: String, timestamp: Date = .now) {
            self.name = name
            self.timestamp = timestamp
        }
    }
}

enum SchemaV2: VersionedSchema {
    static var versionIdentifier: Schema.Version = Schema.Version(2, 0, 0)

    static var models: [any PersistentModel.Type] {
        [Item.self]
    }

    @Model
    final class Item {
        var name: String
        var timestamp: Date
        var priority: Int  // New property

        init(name: String, timestamp: Date = .now, priority: Int = 0) {
            self.name = name
            self.timestamp = timestamp
            self.priority = priority
        }
    }
}
```

### Step 2: Create Migration Plan

```swift
enum ItemMigrationPlan: SchemaMigrationPlan {
    static var schemas: [any VersionedSchema.Type] {
        [SchemaV1.self, SchemaV2.self]
    }

    static var stages: [MigrationStage] {
        [migrateV1toV2]
    }

    static let migrateV1toV2 = MigrationStage.lightweight(
        fromVersion: SchemaV1.self,
        toVersion: SchemaV2.self
    )
}
```

### Step 3: Configure the Container

```swift
@main
struct MyApp: App {
    let container: ModelContainer

    init() {
        do {
            container = try ModelContainer(
                for: SchemaV2.Item.self,
                migrationPlan: ItemMigrationPlan.self
            )
        } catch {
            fatalError("Failed to create container: \(error)")
        }
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .modelContainer(container)
    }
}
```

## Custom Migration

For changes that SwiftData can't handle automatically (type changes, data transformations):

```swift
enum SchemaV3: VersionedSchema {
    static var versionIdentifier: Schema.Version = Schema.Version(3, 0, 0)

    static var models: [any PersistentModel.Type] {
        [Item.self]
    }

    @Model
    final class Item {
        var name: String
        var timestamp: Date
        var priorityLevel: String  // Changed from Int to String

        init(name: String, timestamp: Date = .now, priorityLevel: String = "medium") {
            self.name = name
            self.timestamp = timestamp
            self.priorityLevel = priorityLevel
        }
    }
}

enum ItemMigrationPlan: SchemaMigrationPlan {
    static var schemas: [any VersionedSchema.Type] {
        [SchemaV1.self, SchemaV2.self, SchemaV3.self]
    }

    static var stages: [MigrationStage] {
        [migrateV1toV2, migrateV2toV3]
    }

    static let migrateV1toV2 = MigrationStage.lightweight(
        fromVersion: SchemaV1.self,
        toVersion: SchemaV2.self
    )

    static let migrateV2toV3 = MigrationStage.custom(
        fromVersion: SchemaV2.self,
        toVersion: SchemaV3.self,
        willMigrate: { context in
            // Pre-migration: transform data before schema change
            let items = try context.fetch(FetchDescriptor<SchemaV2.Item>())
            for item in items {
                // Convert Int priority to String
                // (This runs before the schema is updated)
            }
            try context.save()
        },
        didMigrate: { context in
            // Post-migration: clean up after schema change
            // (This runs after the schema is updated)
        }
    )
}
```

### willMigrate vs didMigrate

| Callback | Schema State | Use For |
|----------|-------------|---------|
| `willMigrate` | Old schema is active | Reading/transforming data in old format |
| `didMigrate` | New schema is active | Setting defaults, cleanup, validation |

## Multi-Step Migration

SwiftData applies migrations sequentially. If a user is on V1 and the current app version uses V4, all intermediate migrations run in order:

```swift
enum MigrationPlan: SchemaMigrationPlan {
    static var schemas: [any VersionedSchema.Type] {
        [SchemaV1.self, SchemaV2.self, SchemaV3.self, SchemaV4.self]
    }

    static var stages: [MigrationStage] {
        [
            migrateV1toV2,  // Runs first
            migrateV2toV3,  // Runs second
            migrateV3toV4   // Runs last
        ]
    }
}
```

## Adding a New Model

```swift
// V1: Only Item
enum SchemaV1: VersionedSchema {
    static var models: [any PersistentModel.Type] { [Item.self] }
    // ...
}

// V2: Added Category
enum SchemaV2: VersionedSchema {
    static var models: [any PersistentModel.Type] { [Item.self, Category.self] }

    @Model final class Item { /* ... */ }
    @Model final class Category { /* ... */ }
}

// Lightweight migration — just add it
static let migrateV1toV2 = MigrationStage.lightweight(
    fromVersion: SchemaV1.self,
    toVersion: SchemaV2.self
)
```

## Common Patterns

### Rename Property with Data Preservation

```swift
// If the property was "title" and is now "name"
// Simplest approach — use originalName:
@Attribute(originalName: "title") var name: String

// If you need more control, use custom migration:
static let migrateV1toV2 = MigrationStage.custom(
    fromVersion: SchemaV1.self,
    toVersion: SchemaV2.self,
    willMigrate: nil,
    didMigrate: { context in
        // Data is preserved via originalName or schema mapping
    }
)
```

### Add Unique Constraint to Existing Data

```swift
// V2 adds @Attribute(.unique) to email
// Must ensure existing data has no duplicates first
static let migrateV1toV2 = MigrationStage.custom(
    fromVersion: SchemaV1.self,
    toVersion: SchemaV2.self,
    willMigrate: { context in
        // Deduplicate before adding unique constraint
        let users = try context.fetch(FetchDescriptor<SchemaV1.User>())
        var seen: Set<String> = []
        for user in users {
            if seen.contains(user.email) {
                context.delete(user)
            } else {
                seen.insert(user.email)
            }
        }
        try context.save()
    },
    didMigrate: nil
)
```

### Split a Property

```swift
// V1: fullName: String
// V2: firstName: String, lastName: String
static let migrateV1toV2 = MigrationStage.custom(
    fromVersion: SchemaV1.self,
    toVersion: SchemaV2.self,
    willMigrate: nil,
    didMigrate: { context in
        let people = try context.fetch(FetchDescriptor<SchemaV2.Person>())
        for person in people {
            // fullName was mapped and is still accessible via originalName
            let parts = person.firstName.split(separator: " ")
            if parts.count >= 2 {
                person.firstName = String(parts[0])
                person.lastName = parts.dropFirst().joined(separator: " ")
            }
        }
        try context.save()
    }
)
```

## Decision Tree: Choosing Migration Strategy

```
What changed in your model?
├─ Added property with default value?
│  └─ Lightweight migration (automatic)
├─ Removed a property?
│  └─ Lightweight migration (automatic)
├─ Renamed a property?
│  ├─ Simple rename? → Use @Attribute(originalName:)
│  └─ Complex rename? → Custom migration
├─ Changed property type?
│  └─ Custom migration (willMigrate to transform data)
├─ Added unique constraint?
│  └─ Custom migration (willMigrate to deduplicate)
├─ Added a new model?
│  └─ Lightweight migration (automatic)
└─ Structural redesign?
   └─ Custom migration with careful data mapping
```

## Best Practices

1. **Start with `VersionedSchema` early** — It's easier to add migration support from the beginning
2. **Use `originalName` for simple renames** — Avoids the complexity of custom migrations
3. **Test migrations with real data** — Use copies of production databases during development
4. **Keep custom migrations simple** — Complex data transformations are error-prone
5. **Always provide `willMigrate` or `didMigrate`** — Don't leave both `nil` in a custom stage
6. **Back up user data before migration** — Especially for custom migrations in production
7. **List schemas in chronological order** — `schemas` array must be ordered oldest → newest
8. **List stages in order** — `stages` array must match schema version transitions

## Anti-Patterns

```swift
// ❌ Schemas out of order
static var schemas: [any VersionedSchema.Type] {
    [SchemaV3.self, SchemaV1.self, SchemaV2.self]  // Must be in order
}

// ❌ Skipping versions in stages
static var stages: [MigrationStage] {
    [migrateV1toV3]  // Can't skip V2 if it existed
}

// ❌ Modifying the old VersionedSchema definition after shipping
enum SchemaV1: VersionedSchema {
    // NEVER change this after users have data in this schema
    // Changes here corrupt existing databases
}

// ❌ Using lightweight migration for type changes
// Int → String requires custom migration, not lightweight
static let migrate = MigrationStage.lightweight(...)  // Will fail at runtime

// ✅ Plan for migration from the start
// Keep old schemas as immutable historical records
// Test each migration step independently
```
