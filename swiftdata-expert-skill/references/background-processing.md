# Background Processing & Cross-Context References

Processing large SwiftData datasets off the main thread while keeping navigable references to individual objects.

## The Problem

SwiftData's `ModelContext` and `@Model` objects are **not thread-safe**. You can't pass a `Transaction` object from a background `@ModelActor` to a SwiftUI view on the main thread. But real apps need to:

1. Fetch thousands of objects and aggregate them (slow — blocks the main thread)
2. Show summaries to the user (monthly totals, category breakdowns)
3. Let the user tap a summary to drill down to the actual objects and edit them

The naive approach — doing everything on the main thread with `@Query` — works for small datasets but freezes the UI when processing a year of transactions with category grouping.

## The Solution: PersistentIdentifier

`PersistentIdentifier` is the key. It is:
- **`Sendable`** — safe to pass between actors/threads
- **Stable** — survives saves, app relaunches, and context boundaries
- **Lightweight** — just an identifier, not the full object graph
- **Resolvable** — any `ModelContext` can resolve it back to a live object

```
┌─────────────────────┐         ┌─────────────────────┐
│  Background Actor   │         │   Main Thread / UI  │
│  (@ModelActor)      │         │                     │
│                     │         │                     │
│  1. Fetch all       │         │                     │
│  2. Process/group   │         │                     │
│  3. Build summaries │  ────►  │  4. Display summary │
│     with IDs        │ Sendable│  5. User taps row   │
│                     │ structs │  6. Resolve ID →    │
│                     │         │     live object      │
│                     │         │  7. Navigate & edit  │
└─────────────────────┘         └─────────────────────┘
```

## Architecture

### Step 1: Define Your @Model

```swift
@Model
final class Transaction {
    var title: String
    var amount: Double
    var category: String
    var date: Date
    var notes: String

    init(title: String, amount: Double, category: String, date: Date = .now, notes: String = "") {
        self.title = title
        self.amount = amount
        self.category = category
        self.date = date
        self.notes = notes
    }
}
```

### Step 2: Define Sendable Summary Types

These are plain Swift structs — no `@Model`, no context dependency. They carry `PersistentIdentifier` references instead of live objects.

```swift
import SwiftData

/// A single transaction's display data + its persistent ID for navigation
struct TransactionSummary: Identifiable, Sendable {
    let id: PersistentIdentifier  // The SwiftData object's stable ID
    let title: String
    let amount: Double
    let category: String
    let date: Date
}

/// Monthly aggregation with references to constituent transactions
struct MonthlySummary: Identifiable, Sendable {
    let id: String  // e.g. "2025-03"
    let monthLabel: String
    let total: Double
    let transactionCount: Int
    let byCategory: [CategorySummary]
    let transactionIDs: [PersistentIdentifier]  // All transactions in this month
}

struct CategorySummary: Identifiable, Sendable {
    let id: String  // category name
    let category: String
    let total: Double
    let count: Int
    let transactionIDs: [PersistentIdentifier]
}
```

**Key design choices:**
- Each summary holds `PersistentIdentifier` values, not `Transaction` objects
- All summary types are `Sendable` — safe to pass to the main thread
- `Identifiable` conformance uses meaningful IDs for SwiftUI diffing

### Step 3: Background Processing with @ModelActor

```swift
@ModelActor
actor TransactionProcessor {

    /// Fetch a year of transactions, group by month and category
    func buildYearlySummary(year: Int) throws -> [MonthlySummary] {
        let calendar = Calendar.current
        let startOfYear = calendar.date(from: DateComponents(year: year))!
        let startOfNextYear = calendar.date(from: DateComponents(year: year + 1))!

        // 1. Fetch all transactions for the year
        let descriptor = FetchDescriptor<Transaction>(
            predicate: #Predicate<Transaction> { tx in
                tx.date >= startOfYear && tx.date < startOfNextYear
            },
            sortBy: [SortDescriptor(\.date)]
        )
        let transactions = try modelContext.fetch(descriptor)

        // 2. Group by month
        let grouped = Dictionary(grouping: transactions) { tx in
            calendar.dateComponents([.year, .month], from: tx.date)
        }

        // 3. Build summaries with PersistentIdentifier references
        let formatter = DateFormatter()
        formatter.dateFormat = "MMMM yyyy"

        var monthlySummaries: [MonthlySummary] = []

        for (components, monthTransactions) in grouped {
            let monthDate = calendar.date(from: components)!
            let monthKey = "\(components.year!)-\(String(format: "%02d", components.month!))"

            // Group by category within this month
            let byCategory = Dictionary(grouping: monthTransactions) { $0.category }
            let categorySummaries = byCategory.map { category, txs in
                CategorySummary(
                    id: category,
                    category: category,
                    total: txs.reduce(0) { $0 + $1.amount },
                    count: txs.count,
                    transactionIDs: txs.map(\.persistentModelID)  // ← The key part
                )
            }
            .sorted { $0.total > $1.total }

            monthlySummaries.append(MonthlySummary(
                id: monthKey,
                monthLabel: formatter.string(from: monthDate),
                total: monthTransactions.reduce(0) { $0 + $1.amount },
                transactionCount: monthTransactions.count,
                byCategory: categorySummaries,
                transactionIDs: monthTransactions.map(\.persistentModelID)  // ← IDs, not objects
            ))
        }

        return monthlySummaries.sorted { $0.id < $1.id }
    }
}
```

**What happens here:**
- `@ModelActor` creates its own `ModelContext` on a background thread
- Fetch and aggregation happen entirely off the main thread
- `.persistentModelID` extracts the `Sendable` identifier from each `@Model` object
- The returned `[MonthlySummary]` is a pure value type — safe to send to the main thread

### Step 4: Resolve Identifiers on the Main Thread

When the user taps a transaction summary, resolve the `PersistentIdentifier` back to a live `@Model` object on the main context:

```swift
struct TransactionDetailView: View {
    @Environment(\.modelContext) private var modelContext
    let transactionID: PersistentIdentifier

    var body: some View {
        if let transaction = modelContext.model(for: transactionID) as? Transaction {
            TransactionEditor(transaction: transaction)
        } else {
            ContentUnavailableView(
                "Transaction Not Found",
                systemImage: "exclamationmark.triangle"
            )
        }
    }
}
```

### Step 5: Wire It Together in SwiftUI

```swift
@Observable
@MainActor
final class YearlyReportViewModel {
    var monthlySummaries: [MonthlySummary] = []
    var isLoading = false
    var selectedCategory: String?

    private let container: ModelContainer

    init(container: ModelContainer) {
        self.container = container
    }

    func loadYear(_ year: Int) async {
        isLoading = true
        defer { isLoading = false }

        let processor = TransactionProcessor(modelContainer: container)
        do {
            monthlySummaries = try await processor.buildYearlySummary(year: year)
        } catch {
            monthlySummaries = []
        }
    }

    /// Filter summaries by category (operates on already-fetched value types — fast)
    var filteredSummaries: [MonthlySummary] {
        guard let category = selectedCategory else { return monthlySummaries }
        return monthlySummaries.compactMap { month in
            let filtered = month.byCategory.filter { $0.category == category }
            guard !filtered.isEmpty else { return nil }
            return MonthlySummary(
                id: month.id,
                monthLabel: month.monthLabel,
                total: filtered.reduce(0) { $0 + $1.total },
                transactionCount: filtered.reduce(0) { $0 + $1.count },
                byCategory: filtered,
                transactionIDs: filtered.flatMap(\.transactionIDs)
            )
        }
    }
}

struct YearlyReportView: View {
    @State private var viewModel: YearlyReportViewModel
    @State private var selectedYear = Calendar.current.component(.year, from: .now)

    init(container: ModelContainer) {
        _viewModel = State(initialValue: YearlyReportViewModel(container: container))
    }

    var body: some View {
        NavigationStack {
            Group {
                if viewModel.isLoading {
                    ProgressView("Processing transactions…")
                } else {
                    List(viewModel.filteredSummaries) { month in
                        Section(month.monthLabel) {
                            ForEach(month.byCategory) { category in
                                NavigationLink(value: category) {
                                    HStack {
                                        Text(category.category)
                                        Spacer()
                                        Text(category.total, format: .currency(code: "USD"))
                                    }
                                }
                            }
                        }
                    }
                }
            }
            .navigationDestination(for: CategorySummary.self) { category in
                // Show individual transactions — resolved from IDs
                TransactionListView(transactionIDs: category.transactionIDs)
            }
            .task(id: selectedYear) {
                await viewModel.loadYear(selectedYear)
            }
        }
    }
}

struct TransactionListView: View {
    @Environment(\.modelContext) private var modelContext
    let transactionIDs: [PersistentIdentifier]

    /// Resolve IDs to live objects on the main context
    private var transactions: [Transaction] {
        transactionIDs.compactMap { id in
            modelContext.model(for: id) as? Transaction
        }
    }

    var body: some View {
        List(transactions) { transaction in
            NavigationLink {
                TransactionDetailView(transactionID: transaction.persistentModelID)
            } label: {
                HStack {
                    Text(transaction.title)
                    Spacer()
                    Text(transaction.amount, format: .currency(code: "USD"))
                }
            }
        }
    }
}
```

## How PersistentIdentifier Works

| Property | Value |
|----------|-------|
| Type | `PersistentIdentifier` (struct) |
| Sendable | ✅ Yes — safe across threads |
| Codable | ✅ Yes — can be serialized |
| Hashable | ✅ Yes — can be used in Sets, Dictionary keys |
| Stable | ✅ Survives saves, app restarts |
| Access | `model.persistentModelID` |
| Resolution | `modelContext.model(for: id) as? MyModel` |

### Getting the ID

```swift
let transaction = Transaction(title: "Coffee", amount: 4.50, category: "Food")
modelContext.insert(transaction)
try modelContext.save()

let id: PersistentIdentifier = transaction.persistentModelID
```

### Resolving the ID

```swift
// On ANY ModelContext connected to the same container
if let resolved = modelContext.model(for: id) as? Transaction {
    print(resolved.title)  // "Coffee"
}
```

### Passing IDs Across Boundaries

```swift
// ✅ PersistentIdentifier is Sendable — passes freely between actors
@ModelActor
actor Processor {
    func getIDs() throws -> [PersistentIdentifier] {
        let items = try modelContext.fetch(FetchDescriptor<Transaction>())
        return items.map(\.persistentModelID)  // Safe to return
    }
}

// ❌ @Model objects are NOT Sendable
@ModelActor
actor BadProcessor {
    func getItems() throws -> [Transaction] {
        return try modelContext.fetch(FetchDescriptor<Transaction>())
        // ⚠️ Returning @Model objects across actor boundary is unsafe
    }
}
```

## Alternative: Enumerate for Memory Efficiency

For very large datasets (100K+ transactions), avoid loading everything at once:

```swift
@ModelActor
actor EfficientProcessor {
    func buildSummary(year: Int) throws -> [MonthlySummary] {
        let calendar = Calendar.current
        let startOfYear = calendar.date(from: DateComponents(year: year))!
        let startOfNextYear = calendar.date(from: DateComponents(year: year + 1))!

        // Accumulate into a dictionary without holding all objects in memory
        var monthlyData: [String: (total: Double, count: Int, ids: [PersistentIdentifier],
                                    categories: [String: (Double, Int, [PersistentIdentifier])])] = [:]

        let descriptor = FetchDescriptor<Transaction>(
            predicate: #Predicate<Transaction> { tx in
                tx.date >= startOfYear && tx.date < startOfNextYear
            },
            sortBy: [SortDescriptor(\.date)]
        )

        try modelContext.enumerate(descriptor, batchSize: 500) { tx in
            let components = calendar.dateComponents([.year, .month], from: tx.date)
            let key = "\(components.year!)-\(String(format: "%02d", components.month!))"
            let id = tx.persistentModelID

            var entry = monthlyData[key] ?? (0, 0, [], [:])
            entry.total += tx.amount
            entry.count += 1
            entry.ids.append(id)

            var catEntry = entry.categories[tx.category] ?? (0, 0, [])
            catEntry.0 += tx.amount
            catEntry.1 += 1
            catEntry.2.append(id)
            entry.categories[tx.category] = catEntry

            monthlyData[key] = entry
        }

        // Convert to summary structs
        return monthlyData.map { key, data in
            let categories = data.categories.map { cat, vals in
                CategorySummary(id: cat, category: cat, total: vals.0, count: vals.1, transactionIDs: vals.2)
            }.sorted { $0.total > $1.total }

            return MonthlySummary(
                id: key, monthLabel: key, total: data.total,
                transactionCount: data.count, byCategory: categories,
                transactionIDs: data.ids
            )
        }.sorted { $0.id < $1.id }
    }
}
```

## Pattern: Lazy Resolution for Large ID Sets

When a category has thousands of transactions, don't resolve all IDs at once. Paginate:

```swift
struct PaginatedTransactionList: View {
    @Environment(\.modelContext) private var modelContext
    let allIDs: [PersistentIdentifier]

    @State private var visibleCount = 50

    private var visibleTransactions: [Transaction] {
        allIDs.prefix(visibleCount).compactMap { id in
            modelContext.model(for: id) as? Transaction
        }
    }

    var body: some View {
        List {
            ForEach(visibleTransactions) { tx in
                Text(tx.title)
            }
            if visibleCount < allIDs.count {
                Button("Load More (\(allIDs.count - visibleCount) remaining)") {
                    visibleCount += 50
                }
            }
        }
    }
}
```

## Decision Tree

```
Need to process SwiftData objects off the main thread?
├─ Processing results shown in UI?
│  ├─ User needs to navigate to individual objects?
│  │  └─ Use PersistentIdentifier in summary structs
│  │     ├─ Small dataset (<1K)? → Fetch all, map to summaries
│  │     └─ Large dataset (>1K)? → Use enumerate with batchSize
│  └─ Display-only (no drill-down)?
│     └─ Return plain value-type summaries (no IDs needed)
├─ Processing results saved back to store?
│  └─ Use @ModelActor, modify objects directly, save()
└─ Just need to pass a reference between views?
   └─ Pass PersistentIdentifier, resolve in destination view
```

## Testing This Pattern

```swift
import SwiftData
import Testing

@Test func yearlySummaryGroupsByMonth() async throws {
    let config = ModelConfiguration(isStoredInMemoryOnly: true)
    let container = try ModelContainer(for: Transaction.self, configurations: config)
    let context = container.mainContext

    // Seed test data: 2 months, 2 categories
    context.insert(Transaction(title: "Coffee", amount: 5, category: "Food",
                               date: date(2025, 1, 15)))
    context.insert(Transaction(title: "Lunch", amount: 15, category: "Food",
                               date: date(2025, 1, 20)))
    context.insert(Transaction(title: "Bus", amount: 3, category: "Transport",
                               date: date(2025, 2, 10)))
    try context.save()

    let processor = TransactionProcessor(modelContainer: container)
    let summaries = try await processor.buildYearlySummary(year: 2025)

    #expect(summaries.count == 2)
    #expect(summaries[0].id == "2025-01")
    #expect(summaries[0].total == 20)
    #expect(summaries[0].byCategory.count == 1)  // Only "Food" in Jan
    #expect(summaries[1].id == "2025-02")
    #expect(summaries[1].transactionIDs.count == 1)

    // Verify IDs resolve on main context
    let firstTxID = summaries[0].transactionIDs[0]
    let resolved = context.model(for: firstTxID) as? Transaction
    #expect(resolved != nil)
    #expect(resolved?.category == "Food")
}

func date(_ year: Int, _ month: Int, _ day: Int) -> Date {
    Calendar.current.date(from: DateComponents(year: year, month: month, day: day))!
}
```

## Best Practices

1. **Never pass `@Model` objects across actor boundaries** — Use `PersistentIdentifier` instead
2. **Build `Sendable` summary structs** — Carry only the data the UI needs + identifiers
3. **Resolve identifiers lazily on the main context** — Only when the user navigates
4. **Use `enumerate` for very large datasets** — Keeps memory bounded during processing
5. **Do category filtering on the summary structs** — Once processed, filtering value types is instant
6. **Paginate ID resolution** — Don't resolve 10K identifiers at once in the view
7. **Handle missing objects gracefully** — Objects may be deleted between processing and resolution
8. **Use `.task(id:)` to trigger reprocessing** — Cancels previous work when parameters change

## Anti-Patterns

```swift
// ❌ Returning @Model objects from a background actor
@ModelActor actor Bad {
    func getTransactions() throws -> [Transaction] {
        try modelContext.fetch(FetchDescriptor<Transaction>())
        // Transaction is not Sendable — unsafe across actor boundary
    }
}

// ❌ Passing ModelContext to a background thread
Task.detached {
    let items = try modelContext.fetch(...)  // ModelContext is not Sendable
}

// ❌ Storing @Model objects in @Observable view model
@Observable class Bad {
    var transactions: [Transaction] = []  // Tied to a specific context
    // If background actor fetched these, they're invalid here
}

// ❌ Resolving all identifiers eagerly
let allTransactions = allIDs.map { modelContext.model(for: $0) as! Transaction }
// Loads everything into memory — defeats the purpose

// ✅ Resolve on demand, paginate, handle nil
let page = ids.prefix(50).compactMap { modelContext.model(for: $0) as? Transaction }
```
