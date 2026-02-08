# ModelContainer & ModelConfiguration

Setting up and configuring the SwiftData persistence stack.

## Core Concept

`ModelContainer` is the central object managing your SwiftData persistence. It holds the schema, storage configuration, and creates `ModelContext` instances. `ModelConfiguration` controls where and how data is stored.

## Basic Setup

### SwiftUI App Setup

```swift
import SwiftUI
import SwiftData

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

This automatically:
- Creates a `ModelContainer` for the `Item` schema
- Injects it into the SwiftUI environment
- Creates a default `ModelContext` available via `@Environment(\.modelContext)`

### Multiple Model Types

```swift
.modelContainer(for: [Item.self, Category.self, Tag.self])
```

**Note:** You only need to list root types. SwiftData automatically discovers related types through relationships.

```swift
// If Item has a relationship to Category, listing Item.self is enough
.modelContainer(for: Item.self)  // Category discovered via relationship
```

## ModelConfiguration

Fine-tune storage behavior with `ModelConfiguration`.

### Default (SQLite on Disk)

```swift
let config = ModelConfiguration(
    "MyStore",
    schema: Schema([Item.self]),
    isStoredInMemoryOnly: false
)
let container = try ModelContainer(for: Item.self, configurations: config)
```

### In-Memory Only

```swift
let config = ModelConfiguration(isStoredInMemoryOnly: true)
let container = try ModelContainer(for: Item.self, configurations: config)
```

Use for:
- Unit testing
- Previews
- Temporary/ephemeral data

### Custom File URL

```swift
let storeURL = URL.documentsDirectory.appending(path: "myapp.store")
let config = ModelConfiguration("MainStore", url: storeURL)
let container = try ModelContainer(for: Item.self, configurations: config)
```

### Read-Only Store

```swift
// Bundled database that ships with the app
let bundleURL = Bundle.main.url(forResource: "SeedData", withExtension: "store")!
let config = ModelConfiguration(url: bundleURL, allowsSave: false)
```

### CloudKit-Enabled Store

```swift
let config = ModelConfiguration(
    cloudKitDatabase: .automatic  // Syncs with CloudKit
)
let container = try ModelContainer(for: Item.self, configurations: config)
```

Options for `cloudKitDatabase`:
| Value | Behavior |
|-------|----------|
| `.automatic` | Uses the default CloudKit container from entitlements |
| `.private("iCloud.com.example.app")` | Specific private database |
| `.none` | No CloudKit sync |

### Group Container (App Groups)

```swift
let config = ModelConfiguration(
    groupContainer: .identifier("group.com.example.myapp")
)
let container = try ModelContainer(for: Item.self, configurations: config)
```

Use for sharing data between:
- Main app and widgets
- Main app and extensions (Share, Notification, etc.)

## Schema

`Schema` explicitly defines which model types participate in the container.

```swift
let schema = Schema([
    Item.self,
    Category.self,
    Tag.self
])

let config = ModelConfiguration("MainStore", schema: schema)
let container = try ModelContainer(for: schema, configurations: config)
```

### Versioned Schemas

For migration support, use `VersionedSchema`:

```swift
let schema = Schema(versionedSchema: SchemaV2.self)
```

See `schema-migration.md` for full migration details.

## SwiftUI Integration

### Scene-Level Container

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

### Custom Container with Error Handling

```swift
@main
struct MyApp: App {
    let container: ModelContainer

    init() {
        do {
            let config = ModelConfiguration(
                isStoredInMemoryOnly: false
            )
            container = try ModelContainer(
                for: Item.self, Category.self,
                configurations: config
            )
        } catch {
            fatalError("Failed to create ModelContainer: \(error)")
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

### Preview Containers

```swift
#Preview {
    ContentView()
        .modelContainer(for: Item.self, inMemory: true)
}
```

With sample data:

```swift
struct PreviewContainer {
    static var sample: ModelContainer {
        let container = try! ModelContainer(
            for: Item.self,
            configurations: ModelConfiguration(isStoredInMemoryOnly: true)
        )
        let context = container.mainContext

        for i in 1...5 {
            context.insert(Item(name: "Sample \(i)"))
        }

        return container
    }
}

#Preview {
    ContentView()
        .modelContainer(PreviewContainer.sample)
}
```

## Multiple Containers

Use multiple containers to separate concerns:

```swift
@main
struct MyApp: App {
    let userContainer: ModelContainer
    let cacheContainer: ModelContainer

    init() {
        userContainer = try! ModelContainer(for: User.self, Profile.self)

        let cacheConfig = ModelConfiguration(isStoredInMemoryOnly: true)
        cacheContainer = try! ModelContainer(
            for: CachedResponse.self,
            configurations: cacheConfig
        )
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
                .modelContainer(userContainer)
                .environment(\.cacheContainer, cacheContainer)
        }
    }
}
```

**Note:** Each view hierarchy can only have one `modelContainer` modifier. Use custom environment values for additional containers.

## Accessing the Container

### From SwiftUI Views

```swift
struct MyView: View {
    @Environment(\.modelContext) private var modelContext

    // Access container from context
    var container: ModelContainer {
        modelContext.container
    }
}
```

### From Non-SwiftUI Code

```swift
@ModelActor
actor DataManager {
    // modelContext and modelExecutor are auto-synthesized

    func processItems() throws {
        let items = try modelContext.fetch(FetchDescriptor<Item>())
        // ...
    }
}

// Create from container
let manager = DataManager(modelContainer: container)
```

## Common Patterns

### Container Factory

```swift
enum ContainerFactory {
    static func create(inMemory: Bool = false) throws -> ModelContainer {
        let config = ModelConfiguration(
            isStoredInMemoryOnly: inMemory
        )
        return try ModelContainer(
            for: Item.self, Category.self, Tag.self,
            configurations: config
        )
    }
}
```

### Debug/Release Configuration

```swift
#if DEBUG
let config = ModelConfiguration(isStoredInMemoryOnly: true)
#else
let config = ModelConfiguration(
    cloudKitDatabase: .automatic
)
#endif
```

## Best Practices

1. **Set up the container at the app level** — Use `.modelContainer()` on the `WindowGroup`
2. **Use in-memory containers for previews and tests** — Fast, isolated, disposable
3. **Handle container creation errors** — Use `do/catch` in production; `fatalError` is acceptable in early development
4. **List only root model types** — Related types are discovered automatically via relationships
5. **Use `ModelConfiguration` for CloudKit** — Don't manually configure Core Data + CloudKit
6. **Use App Groups for extensions** — Share data between app and widgets via `groupContainer`

## Anti-Patterns

```swift
// ❌ Creating a new container per view
struct BadView: View {
    var body: some View {
        Text("Hello")
            .modelContainer(for: Item.self)  // Don't nest containers unnecessarily
    }
}

// ❌ Passing ModelContext across actors without @ModelActor
func badBackgroundWork(context: ModelContext) async {
    // ModelContext is not Sendable — use @ModelActor instead
}

// ❌ Ignoring creation errors in production
let container = try! ModelContainer(for: Item.self)  // Crashes on failure
```
