# Relationships

Defining and managing one-to-one, one-to-many, and many-to-many relationships in SwiftData.

## Core Concept

SwiftData infers relationships from properties that reference other `@Model` types. Relationships are automatically managed, with support for inverse relationships, delete rules, and cascading behavior.

## One-to-One

```swift
@Model
final class User {
    var name: String
    var profile: Profile?  // Optional one-to-one

    init(name: String, profile: Profile? = nil) {
        self.name = name
        self.profile = profile
    }
}

@Model
final class Profile {
    var bio: String
    var user: User?  // Inverse relationship

    init(bio: String, user: User? = nil) {
        self.bio = bio
        self.user = user
    }
}
```

**Key points:**
- Use optional types for one-to-one relationships
- SwiftData automatically discovers inverses between two `@Model` types
- Setting one side updates the other automatically

```swift
let user = User(name: "Alice")
let profile = Profile(bio: "Developer")
user.profile = profile
// profile.user is now automatically set to user
```

## One-to-Many

```swift
@Model
final class Category {
    var name: String
    @Relationship var items: [Item]

    init(name: String, items: [Item] = []) {
        self.name = name
        self.items = items
    }
}

@Model
final class Item {
    var name: String
    var category: Category?  // The "one" side (inverse)

    init(name: String, category: Category? = nil) {
        self.name = name
        self.category = category
    }
}
```

**Usage:**

```swift
let category = Category(name: "Work")
let item = Item(name: "Write report")

// Either direction works:
category.items.append(item)
// OR
item.category = category
```

## Many-to-Many

```swift
@Model
final class Student {
    var name: String
    var courses: [Course]

    init(name: String, courses: [Course] = []) {
        self.name = name
        self.courses = courses
    }
}

@Model
final class Course {
    var title: String
    var students: [Student]

    init(title: String, students: [Student] = []) {
        self.title = title
        self.students = students
    }
}
```

SwiftData handles the join table internally. Both sides reference arrays.

```swift
let student = Student(name: "Alice")
let course = Course(title: "SwiftUI 101")
student.courses.append(course)
// course.students now includes student
```

## @Relationship Macro

The `@Relationship` macro customizes relationship behavior.

### Delete Rules

Control what happens to related objects when the parent is deleted.

```swift
@Model
final class Category {
    var name: String

    @Relationship(deleteRule: .cascade)
    var items: [Item]  // Deleting category deletes all items

    init(name: String, items: [Item] = []) {
        self.name = name
        self.items = items
    }
}
```

| Delete Rule | Behavior | Use When |
|-------------|----------|----------|
| `.nullify` (default) | Sets related object's reference to `nil` | Related objects can exist independently |
| `.cascade` | Deletes all related objects | Children have no meaning without parent |
| `.deny` | Prevents deletion if related objects exist | Must remove related objects first |
| `.noAction` | Does nothing (leaves orphans) | Rarely used — manual cleanup needed |

### Delete Rule Examples

```swift
// ✅ Cascade — Deleting a folder deletes all files inside
@Model final class Folder {
    var name: String
    @Relationship(deleteRule: .cascade) var files: [File]
    init(name: String, files: [File] = []) { self.name = name; self.files = files }
}

// ✅ Nullify — Deleting a tag just removes the reference
@Model final class Tag {
    var name: String
    @Relationship(deleteRule: .nullify) var items: [Item]
    init(name: String, items: [Item] = []) { self.name = name; self.items = items }
}

// ✅ Deny — Can't delete a department if it has employees
@Model final class Department {
    var name: String
    @Relationship(deleteRule: .deny) var employees: [Employee]
    init(name: String, employees: [Employee] = []) { self.name = name; self.employees = employees }
}
```

### Inverse Relationships

SwiftData auto-discovers inverses between two `@Model` types. When there are multiple relationships between the same types, specify the inverse explicitly:

```swift
@Model
final class Person {
    var name: String

    @Relationship(inverse: \Task.assignee)
    var assignedTasks: [Task]

    @Relationship(inverse: \Task.reviewer)
    var reviewingTasks: [Task]

    init(name: String, assignedTasks: [Task] = [], reviewingTasks: [Task] = []) {
        self.name = name
        self.assignedTasks = assignedTasks
        self.reviewingTasks = reviewingTasks
    }
}

@Model
final class Task {
    var title: String
    var assignee: Person?
    var reviewer: Person?

    init(title: String, assignee: Person? = nil, reviewer: Person? = nil) {
        self.title = title
        self.assignee = assignee
        self.reviewer = reviewer
    }
}
```

**When to specify `inverse` explicitly:**
- Multiple relationships between the same two model types
- When SwiftData can't infer which properties are inverses

**When it's automatic:**
- Single relationship between two model types
- The inverse is obvious (one `Category?` on `Item`, one `[Item]` on `Category`)

### Minimum and Maximum Count

```swift
@Relationship(minimumModelCount: 1)
var items: [Item]  // Must have at least 1 item

@Relationship(maximumModelCount: 5)
var tags: [Tag]  // Maximum 5 tags
```

### originalName (For Migration)

Preserve the database column name when renaming a property:

```swift
@Relationship(originalName: "tasks")
var items: [Item]  // Property renamed from "tasks" to "items"
```

## Working with Relationships

### Adding Related Objects

```swift
// Method 1: Append to collection
category.items.append(newItem)

// Method 2: Set the inverse
newItem.category = category

// Method 3: Insert into context (relationship set in init)
let item = Item(name: "New", category: category)
modelContext.insert(item)
```

### Removing Relationships

```swift
// Remove from collection (doesn't delete the object)
category.items.removeAll { $0.name == "Old" }

// Set inverse to nil
item.category = nil

// Delete the related object (respects delete rules)
modelContext.delete(item)
```

### Querying Across Relationships

```swift
// Fetch items in a specific category
let categoryName = "Work"
let descriptor = FetchDescriptor<Item>(
    predicate: #Predicate { $0.category?.name == categoryName }
)
let workItems = try modelContext.fetch(descriptor)

// Fetch categories with items
let descriptor = FetchDescriptor<Category>(
    predicate: #Predicate { !$0.items.isEmpty }
)
let nonEmpty = try modelContext.fetch(descriptor)
```

## Common Patterns

### Parent-Child Hierarchy

```swift
@Model
final class Folder {
    var name: String
    var parent: Folder?

    @Relationship(deleteRule: .cascade, inverse: \Folder.parent)
    var subfolders: [Folder]

    @Relationship(deleteRule: .cascade)
    var files: [File]

    init(name: String, parent: Folder? = nil) {
        self.name = name
        self.parent = parent
        self.subfolders = []
        self.files = []
    }
}
```

### Tagging System

```swift
@Model
final class Article {
    var title: String
    var tags: [Tag]

    init(title: String, tags: [Tag] = []) {
        self.title = title
        self.tags = tags
    }
}

@Model
final class Tag {
    @Attribute(.unique) var name: String
    var articles: [Article]

    init(name: String, articles: [Article] = []) {
        self.name = name
        self.articles = articles
    }
}
```

### Ordered Relationships

SwiftData arrays maintain insertion order. For explicit ordering:

```swift
@Model
final class Playlist {
    var name: String
    @Relationship(deleteRule: .nullify)
    var songs: [Song]  // Order is preserved

    init(name: String, songs: [Song] = []) {
        self.name = name
        self.songs = songs
    }
}
```

## Decision Tree: Choosing a Delete Rule

```
Deleting a parent — what happens to children?
├─ Children can't exist without parent?
│  └─ Use .cascade (e.g., Folder → Files)
├─ Children should survive independently?
│  └─ Use .nullify (e.g., Category → Items)
├─ Deletion should be prevented?
│  └─ Use .deny (e.g., Department → Employees)
└─ Manual cleanup?
   └─ Use .noAction (rare — avoid if possible)
```

## Best Practices

1. **Let SwiftData infer inverses** — Only specify `inverse:` when there are multiple relationships between the same types
2. **Use `.cascade` for owned children** — Files in a folder, comments on a post
3. **Use `.nullify` for optional associations** — Tags, categories
4. **Use `.deny` for integrity constraints** — Prevent accidental data loss
5. **Avoid `.noAction`** — It creates orphaned data that's hard to clean up
6. **Initialize arrays with `[]`** — Always default to-many relationships to empty arrays
7. **Prefetch relationships you'll access** — Use `relationshipKeyPathsForPrefetching` on `FetchDescriptor`

## Anti-Patterns

```swift
// ❌ Non-optional to-many without default
@Model final class BadCategory {
    var items: [Item]  // Must have default = []
    init() { }  // items is undefined
}

// ❌ Forgetting inverse when ambiguous
@Model final class BadPerson {
    var createdTasks: [Task]    // Which inverse?
    var assignedTasks: [Task]   // Ambiguous — specify inverse
}

// ❌ Using .noAction and forgetting cleanup
@Relationship(deleteRule: .noAction) var items: [Item]
// Deleting parent leaves orphaned items with dangling references

// ❌ Circular cascade deletes
@Model final class A {
    @Relationship(deleteRule: .cascade) var b: B?
}
@Model final class B {
    @Relationship(deleteRule: .cascade) var a: A?
}
// Deleting either causes infinite cascade — use .nullify on one side
```
