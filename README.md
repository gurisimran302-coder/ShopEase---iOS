# ShopEase iOS 🛍️

ShopEase is a modern e-commerce iOS application built with Swift and UIKit. The project focuses on exploring core and advanced Swift concepts through practical implementation while following industry-standard architecture, design patterns, and development best practices.

The application will initially be developed using UIKit and later rebuilt using SwiftUI, reusing the underlying business logic and architecture.

## 🎯 Project Objectives

- Strengthen core and advanced Swift programming concepts.
- Build a scalable and maintainable iOS application.
- Implement modern iOS development practices.
- Explore architectural and design patterns.
- Understand memory management, multithreading, and Swift concurrency.
- Implement reusable, testable, and loosely coupled components.
- Explore UIKit and SwiftUI interoperability.

## 📱 Planned Features

- Product listing and categories
- Product details
- Product search, sorting, and filtering
- Shopping cart
- Favourites and wishlist
- User authentication
- User profile
- Order history
- Pagination
- Image caching
- Offline support
- Loading and error handling

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Swift | Programming language |
| UIKit | User interface |
| SwiftUI | Future UI implementation |
| MVVM | Application architecture |
| URLSession | Networking |
| Codable | JSON encoding and decoding |
| Swift Concurrency | Asynchronous programming |
| Combine | Reactive programming |
| Core Data | Local persistence |
| Keychain | Secure storage |
| XCTest | Unit testing |
| Swift Testing | Modern unit testing |
| Instruments | Performance and memory profiling |

## 📚 Swift Concepts

### Swift Fundamentals

- Variables and constants
- Data types and type inference
- Optionals and optional chaining
- Functions and parameter labels
- Collections and tuples
- Control flow
- Stored and computed properties
- Property observers

### Object-Oriented Programming

- Structures and classes
- Enumerations
- Value and reference types
- Initializers and deinitializers
- Inheritance
- Encapsulation
- Abstraction
- Polymorphism
- Access control

### Advanced Swift

- Protocol-oriented programming
- Protocols and extensions
- Generics and associated types
- Opaque and existential types
- Closures and capture lists
- Escaping and non-escaping closures
- Higher-order functions
- Automatic Reference Counting (ARC)
- Strong, weak, and unowned references
- Retain cycles
- Copy-on-write
- Property wrappers
- Error handling
- Result builders

### Multithreading and Concurrency

- Grand Central Dispatch (GCD)
- Operation and OperationQueue
- Async/await
- Task and TaskGroup
- Structured and unstructured concurrency
- Actors and MainActor
- Sendable
- Task cancellation
- Race conditions and deadlocks
- Thread safety

## 🏗️ Architecture and Design Patterns

The project will gradually evolve towards MVVM and Clean Architecture while exploring the following principles and patterns:

- SOLID principles
- Dependency injection
- Protocol-oriented programming
- Repository pattern
- Coordinator pattern
- Delegate pattern
- Observer pattern
- Factory pattern
- Singleton pattern
- Strategy pattern

## 🌐 API

The application uses DummyJSON as a mock backend for product data, authentication, and shopping cart functionality.

API Documentation: https://dummyjson.com/docs

Base URL: `https://dummyjson.com`

## 📂 Planned Project Structure

```
ShopEase/
├── Application/
├── Core/
│   ├── Networking/
│   ├── Storage/
│   ├── Extensions/
│   └── Utilities/
├── Domain/
│   ├── Entities/
│   ├── UseCases/
│   └── Repositories/
├── Data/
│   ├── DTOs/
│   └── Repositories/
├── Presentation/
│   ├── Home/
│   ├── Products/
│   ├── Cart/
│   ├── Favourites/
│   └── Profile/
├── Resources/
└── ShopEaseTests/
```

## 🚀 Development Roadmap

- [ ] Project setup and Swift fundamentals
- [ ] Data modelling and object-oriented programming
- [ ] Advanced Swift concepts
- [ ] Programmatic UIKit and Auto Layout
- [ ] Networking layer
- [ ] Product listing and details
- [ ] MVVM architecture
- [ ] Swift concurrency
- [ ] Search, filtering, and pagination
- [ ] Image loading and caching
- [ ] Shopping cart and favourites
- [ ] Authentication and secure storage
- [ ] Local persistence and offline support
- [ ] Unit testing and mocking
- [ ] Memory management and performance optimization
- [ ] SwiftUI implementation

## ⚙️ Requirements

- Xcode 16.0 or later
- Swift 6 toolchain
- iOS 17.0 or later

## 📌 Project Status

🚧 Under active development.

This project is being developed incrementally, with each implementation focusing on specific Swift and iOS development concepts, practical use cases, and best practices.

## 👨‍💻 Author

**Gursimran Singh**

iOS Developer | Swift | UIKit | SwiftUI

---

*Learn. Build. Refactor. Improve.*
