# cmp-product-tickets

[![Maven Central](https://img.shields.io/maven-central/v/io.github.mobilebytelabs/cmp-product-tickets?label=Latest&color=blue)](https://central.sonatype.com/artifact/io.github.mobilebytelabs/cmp-product-tickets)

In-app feedback + support ticket system backed by **Supabase** — drop-in Compose UI included.

## Install

```kotlin
val kmptoolkit = "LATEST"  // see Maven Central badge above
implementation("io.github.mobilebytelabs:cmp-product-tickets:$kmptoolkit")
```

## Initialize

```kotlin
import com.mobilebytelabs.producttickets.config.ProductTicketsConfig
import com.mobilebytelabs.producttickets.di.productTicketsModule

// Once at app start
ProductTicketsConfig.init(
    supabaseUrl = "https://your-project.supabase.co",
    supabaseAnonKey = "your-anon-key",
    userId = currentUserId,  // optional — unlocks "My Tickets" + Contact Support
)

// Koin DI
startKoin { modules(productTicketsModule) }
```

## Navigation (Compose)

```kotlin
productTicketsDestination(
    onBackClick = { navController.popBackStack() },
    onNavigateToCreateTicket = { type -> navController.navigateToCreateTicket(type) },
    onNavigateToTicketDetail = { id -> navController.navigateToTicketDetail(id) },
)
createTicketDestination(onBackClick = { navController.popBackStack() })
ticketDetailDestination(onBackClick = { navController.popBackStack() })
```

## Supabase schema

23-column `product_tickets` table — see [docs/user-tickets/SETUP.md](https://github.com/MobileByteLabs/KmpToolkit/blob/development/docs/user-tickets/SETUP.md) for the canonical DDL + RLS policies + RPC functions (`toggle_vote`, `add_comment`).

## Platforms

Android · iOS · macOS · JVM Desktop. Not targeted on JS / wasmJs / Linux / mingw / tvOS / watchOS (Supabase Compose-MP integration is mobile-first).
