# Model Definition

Defining persistent models with SwiftData using `@Model`, attributes, and indexes.

## Core Concept

SwiftData uses the `@Model` macro to turn Swift classes into persistent models. The macro automatically generates conformance to `PersistentModel` and `Observable`, enabling both storage and SwiftUI integration.

## @Model Basics

```swift
import SwiftData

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

**Key rules:**
- Must be a `class` (not struct or enum)
- All stored properties are persisted by default
- The class is automatically `Observable` (no need for `@Observable`)
- Requires an explicit `init` (no synthesized memberwise init)
- Use `final` to prevent subclassing issues

### Supported Property Types

| Type Category | Examples |
|---------------|----------|
| Primitives | `Int`, `Double`, `Bool`, `String`, `Date`, `UUID` |
| Data | `Data` |
| Enums | Raw-value enums (`Codable` conformance required) |
| Collections | `[String]`, `[Int]`, `Set<String>` |
| Optionals | `String?`, `Date?`, `Int?` |
| Codable structs | Custom `Codable` types stored as transformable |
| Relationships | Other `@Model` classes (see `relationships.md`) |

### Codable Enum Properties

```swift
// ✅ Enum with raw value — works out of the box
enum Priority: String, Codable {
    case low, medium, high
}

@Model
final class Task {
    var title: String
    var priority: Priority  // Stored as raw value

    init(title: String, priority: Priority = .medium) {
        self.title = title
        self.priority = priority
    }
}
```

### Codable Struct Properties

```swift
// ✅ Codable struct stored as transformable data
struct Address: Codable {
    var street: String
    var city: String
    var zipCode: String
}

@Model
final class Contact {
    var name: String
    var address: Address  // Stored as encoded data

    init(name: String, address: Address) {
        self.name = name
        self.address = address
    }
}
```

## @Attribute

Customize how properties are stored and behave.

### .unique

Enforces uniqueness at the storage level. Performs an upsert on conflict.

```swift
@Model
final class User {
    @Attribute(.unique) var email: String
    var displayName: String

    init(email: String, displayName: String) {
        self.email = email
        self.displayName = displayName
    }
}

// Inserting a User with an existing email updates the existing record
```

**Supported types for `.unique`:** `String`, `Int`, `UUID`, and other hashable primitives.

### .externalStorage

Store large data (images, files) outside the main database.

```swift
@Model
final class Photo {
    var title: String
    @Attribute(.externalStorage) var imageData: Data

    init(title: String, imageData: Data) {
        self.title = title
        self.imageData = imageData
    }
}
```

### .encrypt

Encrypt sensitive data at rest (requires appropriate entitlements for CloudKit).

```swift
@Model
final class SecureNote {
    var title: String
    @Attribute(.encrypt) var content: String

    init(title: String, content: String) {
        self.title = title
        self.content = content
    }
}
```

### .spotlight

Make a property searchable via Spotlight.

```swift
@Model
final class Article {
    @Attribute(.spotlight) var title: String
    @Attribute(.spotlight) var summary: String
    var body: String

    init(title: String, summary: String, body: String) {
        self.title = title
        self.summary = summary
        self.body = body
    }
}
```

### Combining Attributes

```swift
@Attribute(.unique, .spotlight) var identifier: String
@Attribute(.externalStorage, .encrypt) var sensitiveDocument: Data
```

### .preserveValueOnDeletion

Preserve the property value in the persistent history after the model is deleted. Useful for syncing deletions.

```swift
@Model
final class SyncedItem {
    @Attribute(.preserveValueOnDeletion) var remoteID: String
    var name: String

    init(remoteID: String, name: String) {
        self.remoteID = remoteID
        self.name = name
    }
}
```

## @Transient

Exclude properties from persistence. Transient properties must have a default value.

```swift
@Model
final class Download {
    var url: String
    var fileName: String

    @Transient var progress: Double = 0.0      // Not persisted
    @Transient var isDownloading: Bool = false  // Not persisted

    init(url: String, fileName: String) {
        self.url = url
        self.fileName = fileName
    }
}
```

**Rules for `@Transient`:**
- Must have a default value (value is lost between app launches)
- Still participates in `Observable` tracking (UI updates work)
- Cannot be used in `#Predicate` or `SortDescriptor`

## #Index

Add database indexes to speed up queries on specific properties.

```swift
@Model
final class LogEntry {
    var message: String
    var level: String
    var timestamp: Date
    var source: String

    init(message: String, level: String, timestamp: Date = .now, source: String) {
        self.message = message
        self.level = level
        self.timestamp = timestamp
        self.source = source
    }
}

// ✅ Single-property index
extension LogEntry {
    static let indexes: [[IndexColumn<LogEntry>]] = [
        [.init(\.timestamp)]
    ]
}
```

### Compound Indexes

For queries that filter or sort on multiple properties:

```swift
@Model
final class Product {
    var name: String
    var category: String
    var price: Double
    var isAvailable: Bool

    init(name: String, category: String, price: Double, isAvailable: Bool = true) {
        self.name = name
        self.category = category
        self.price = price
        self.isAvailable = isAvailable
    }
}

// Index on (category, price) for queries like "products in category X sorted by price"
extension Product {
    static let indexes: [[IndexColumn<Product>]] = [
        [.init(\.category), .init(\.price)]
    ]
}
```

## Computed Properties

Computed properties are not persisted and work normally.

```swift
@Model
final class Person {
    var firstName: String
    var lastName: String
    var birthDate: Date

    // ✅ Computed — not stored
    var fullName: String {
        "\(firstName) \(lastName)"
    }

    var age: Int {
        Calendar.current.dateComponents([.year], from: birthDate, to: .now).year ?? 0
    }

    init(firstName: String, lastName: String, birthDate: Date) {
        self.firstName = firstName
        self.lastName = lastName
        self.birthDate = birthDate
    }
}
```

**Note:** Computed properties cannot be used in `#Predicate` or `SortDescriptor` — only stored properties can.

## Common Patterns

### Model with Defaults

```swift
@Model
final class Note {
    var title: String
    var content: String
    var createdAt: Date
    var updatedAt: Date
    var isPinned: Bool

    init(
        title: String = "",
        content: String = "",
        createdAt: Date = .now,
        updatedAt: Date = .now,
        isPinned: Bool = false
    ) {
        self.title = title
        self.content = content
        self.createdAt = createdAt
        self.updatedAt = updatedAt
        self.isPinned = isPinned
    }
}
```

### Model with Validation Logic

```swift
@Model
final class Account {
    @Attribute(.unique) var username: String
    var email: String
    var role: Role

    enum Role: String, Codable {
        case admin, editor, viewer
    }

    var isAdmin: Bool { role == .admin }

    init(username: String, email: String, role: Role = .viewer) {
        self.username = username
        self.email = email
        self.role = role
    }
}
```

## Best Practices

1. **Always use `final`** — Prevents subclassing pitfalls with the macro
2. **Provide explicit initializers** — `@Model` does not synthesize memberwise inits
3. **Use `@Transient` for derived/temporary state** — Keeps the database lean
4. **Use `@Attribute(.unique)` for natural keys** — Email, username, remote ID
5. **Use `@Attribute(.externalStorage)` for large blobs** — Images, PDFs, audio
6. **Add indexes for frequently queried properties** — Especially for sort and filter columns
7. **Keep models focused** — One responsibility per model; use relationships for related data

## Anti-Patterns

```swift
// ❌ Struct — @Model requires a class
@Model
struct BadItem { ... }

// ❌ Missing init
@Model
final class BadItem2 {
    var name: String  // Error: no memberwise init
}

// ❌ @Transient without default
@Model
final class BadItem3 {
    @Transient var temp: Int  // Error: needs default value
}

// ❌ Non-Codable enum
enum Status { case active, inactive }  // Not Codable
@Model
final class BadItem4 {
    var status: Status  // Error: can't persist
}

// ❌ Using @Observable with @Model (redundant)
@Observable  // Unnecessary — @Model already provides Observable
@Model
final class BadItem5 { ... }
```
