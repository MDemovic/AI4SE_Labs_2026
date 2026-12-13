# Dragon Rider repository guidance

Dragon Rider is a Java 8 Maven project for enabling and disabling behavior at runtime. The parent POM manages dependency versions, the reactor, and shared plugins. The .java-version file records the expected JDK.

- [Core](dragon-rider-core/AGENTS.md) owns feature evaluation, typed properties, audit, caching, authorization contracts, and the default stores. The dragon-rider-store-* modules plug other backends into those contracts.
- [Rune Ward](dragon-rider-rune-ward/AGENTS.md), [Spring Security](dragon-rider-security-spring/AGENTS.md), and [Oracle Brew](dragon-rider-strategy-oracle-brew/AGENTS.md) integrate Spring wiring, Spring Security, and Drools respectively.
- [Web console](dragon-rider-web/AGENTS.md), [REST API](dragon-rider-webapi/AGENTS.md), [Jersey runtime](dragon-rider-webapi-gryphon-codex/AGENTS.md), [command line](dragon-rider-herald-hall/AGENTS.md), and [JMX](dragon-rider-citadel-watch/AGENTS.md) expose or manage features through different interfaces.
- [JSON support](dragon-rider-utils-json/AGENTS.md) supplies model conversion. [Test support](dragon-rider-test/AGENTS.md) supplies shared tests and fixtures. [Root source assets](src/AGENTS.md) hold license templates.

Use the nearest module POM for backend dependencies and test setup. Follow the local AGENTS.md files through the source and test trees for package ownership and fixture locations.
