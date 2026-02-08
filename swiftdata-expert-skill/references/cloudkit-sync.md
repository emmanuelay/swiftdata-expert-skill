# CloudKit Sync

Integrating SwiftData with CloudKit for automatic cloud synchronization.

## Core Concept

SwiftData can automatically sync data across devices using CloudKit. When configured, changes made on one device propagate to all devices signed into the same iCloud account. SwiftData handles the sync engine internally via the underlying Core Data + CloudKit infrastructure.

## Setup Requirements

### 1. Enable CloudKit Capability

In Xcode:
1. Select your target → Signing & Capabilities
2. Add "iCloud" capability
3. Check "CloudKit"
4. Select or create a CloudKit container (e.g., `iCloud.com.example.myapp`)

### 2. Enable Push Notifications

CloudKit uses silent push notifications to trigger sync:
1. Add "Push Notifications" capability
2. Add "Background Modes" → "Remote notifications"

### 3. Configure ModelContainer

```swift
let config = ModelConfiguration(
    cloudKitDatabase: .automatic
)
let container = try ModelContainer(
    for: Item.self,
    configurations: config
)
```

### SwiftUI App Setup

```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .modelContainer(for: Item.self)
        // CloudKit sync is automatic if:
        // 1. iCloud + CloudKit capability is enabled
        // 2. Push Notifications capability is enabled
        // 3. User is signed into iCloud
    }
}
```

## CloudKit Database Options

| Configuration | Behavior |
|--------------|----------|
| `.automatic` | Uses the default CloudKit container from entitlements |
| `.private("iCloud.com.example.app")` | Specific private database |
| `.none` | Disables CloudKit sync |

```swift
// Explicit private database
let config = ModelConfiguration(
    cloudKitDatabase: .private("iCloud.com.example.myapp")
)

// Disable CloudKit for a specific store
let localConfig = ModelConfiguration(
    "LocalOnly",
    cloudKitDatabase: .none
)
```

## Model Constraints for CloudKit

CloudKit imposes specific requirements on your SwiftData models.

### Required: All Properties Must Be Optional or Have Defaults

CloudKit records arrive without all fields populated initially. Properties must handle this:

```swift
// ✅ CloudKit-compatible model
@Model
final class Item {
    var name: String           // Has default via init
    var timestamp: Date        // Has default via init
    var isCompleted: Bool      // Has default via init
    var notes: String?         // Optional

    init(name: String = "", timestamp: Date = .now, isCompleted: Bool = false) {
        self.name = name
        self.timestamp = timestamp
        self.isCompleted = isCompleted
    }
}
```

### @Attribute(.unique) Is Not Supported

CloudKit does not support unique constraints. Upsert behavior doesn't work with CloudKit sync.

```swift
// ❌ Not compatible with CloudKit
@Attribute(.unique) var email: String

// ✅ Handle uniqueness in application logic instead
var email: String
```

### Relationships: Nullify Only

CloudKit does not support `.cascade`, `.deny`, or `.noAction` delete rules. Only `.nullify` (the default) is supported.

```swift
// ✅ Works with CloudKit
@Relationship(deleteRule: .nullify) var items: [Item]

// ❌ Not supported with CloudKit
@Relationship(deleteRule: .cascade) var items: [Item]
```

### No Ordered Relationships

CloudKit doesn't preserve array ordering in relationships. If order matters, add an explicit sort property:

```swift
@Model
final class PlaylistEntry {
    var song: Song?
    var sortOrder: Int  // Explicit ordering

    init(song: Song? = nil, sortOrder: Int = 0) {
        self.song = song
        self.sortOrder = sortOrder
    }
}
```

## CloudKit Compatibility Checklist

| Requirement | Details |
|-------------|---------|
| Properties have defaults | All stored properties must have defaults or be optional |
| No `@Attribute(.unique)` | Unique constraints not supported |
| Delete rule `.nullify` only | Cascade, deny, noAction not supported |
| No ordered relationships | Use explicit sort properties |
| Codable types only | Custom types must be `Codable` |
| No `@Attribute(.encrypt)` | Encryption at the SwiftData level conflicts with CloudKit |

## Sync Behavior

### Automatic Sync

- Changes sync automatically when the device is online
- Sync happens in the background
- Conflict resolution uses "last writer wins" by default
- New records from other devices appear automatically

### Sync Timing

- **Immediate:** Changes push to CloudKit shortly after save
- **Pull:** New data arrives via silent push notifications
- **Catch-up:** On app launch, any missed changes are fetched

### Offline Support

- Changes are saved locally immediately
- When connectivity returns, changes sync automatically
- No special offline handling code needed

## Multiple Stores

You can mix local-only and CloudKit-synced stores:

```swift
@main
struct MyApp: App {
    let container: ModelContainer

    init() {
        // Synced store
        let cloudConfig = ModelConfiguration(
            "CloudStore",
            schema: Schema([Item.self, Category.self]),
            cloudKitDatabase: .automatic
        )

        // Local-only store (e.g., cache, settings)
        let localConfig = ModelConfiguration(
            "LocalStore",
            schema: Schema([UserSettings.self]),
            cloudKitDatabase: .none
        )

        container = try! ModelContainer(
            for: Item.self, Category.self, UserSettings.self,
            configurations: cloudConfig, localConfig
        )
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .modelContainer(container)
    }
}
```

## Handling Sync Conflicts

SwiftData (via Core Data) uses "last writer wins" for conflicts. For most apps, this is sufficient. If you need custom conflict resolution:

```swift
// Monitor for remote changes using NotificationCenter
import CoreData

NotificationCenter.default.addObserver(
    forName: NSPersistentCloudKitContainer.eventChangedNotification,
    object: nil,
    queue: .main
) { notification in
    if let event = notification.userInfo?[
        NSPersistentCloudKitContainer.eventNotificationKey
    ] as? NSPersistentCloudKitContainer.Event {
        // Handle sync events
        if event.endDate != nil {
            // Sync operation completed
        }
    }
}
```

## Testing CloudKit Sync

### Development Environment

1. Use the CloudKit Dashboard to inspect records
2. Test with multiple simulators or devices
3. Use the CloudKit development environment (automatic in debug)

### In-Memory Testing (No CloudKit)

```swift
// For unit tests — disable CloudKit
let config = ModelConfiguration(
    isStoredInMemoryOnly: true,
    cloudKitDatabase: .none
)
let container = try ModelContainer(for: Item.self, configurations: config)
```

## Common Patterns

### CloudKit-Ready Model Template

```swift
@Model
final class SyncableItem {
    var title: String
    var content: String
    var createdAt: Date
    var modifiedAt: Date
    var isDeleted: Bool  // Soft delete for sync consistency

    // Relationships use .nullify (default)
    var category: Category?
    var tags: [Tag]

    init(
        title: String = "",
        content: String = "",
        createdAt: Date = .now,
        modifiedAt: Date = .now,
        isDeleted: Bool = false,
        category: Category? = nil,
        tags: [Tag] = []
    ) {
        self.title = title
        self.content = content
        self.createdAt = createdAt
        self.modifiedAt = modifiedAt
        self.isDeleted = isDeleted
        self.category = category
        self.tags = tags
    }
}
```

### Soft Delete Pattern

Since synced deletes can be tricky, some apps prefer soft deletion:

```swift
// Mark as deleted instead of actually deleting
item.isDeleted = true
item.modifiedAt = .now

// Filter out "deleted" items in queries
@Query(filter: #Predicate<Item> { !$0.isDeleted })
var activeItems: [Item]

// Periodically clean up old soft-deleted items
func purgeOldDeletedItems() throws {
    let cutoff = Date.now.addingTimeInterval(-30 * 86400)
    try modelContext.delete(
        model: Item.self,
        where: #Predicate { $0.isDeleted && $0.modifiedAt < cutoff }
    )
}
```

## Best Practices

1. **Design models for CloudKit from the start** — Retrofitting is harder
2. **Use optional properties or defaults for everything** — CloudKit records arrive partially populated
3. **Avoid `@Attribute(.unique)`** — Handle uniqueness in app logic
4. **Use `.nullify` delete rule only** — It's the only CloudKit-compatible rule
5. **Add explicit sort properties** — Don't rely on relationship ordering
6. **Test with multiple devices early** — Sync bugs are easier to find early
7. **Use soft deletes for important data** — Prevents accidental permanent data loss during sync

## Anti-Patterns

```swift
// ❌ Using unique constraints with CloudKit
@Attribute(.unique) var email: String  // Will cause sync failures

// ❌ Cascade delete with CloudKit
@Relationship(deleteRule: .cascade) var items: [Item]  // Not supported

// ❌ Relying on relationship ordering
@Relationship var orderedSteps: [Step]  // Order not preserved in CloudKit

// ❌ Non-optional properties without defaults
@Model final class BadModel {
    var requiredField: String  // No default — fails when CloudKit record arrives
    init(requiredField: String) { self.requiredField = requiredField }
}

// ❌ Assuming instant sync
item.name = "Updated"
// Don't assume other devices see this immediately

// ✅ Design for eventual consistency
// UI should handle the possibility of stale or missing data
```
