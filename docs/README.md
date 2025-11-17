# Decky Loader Documentation

Comprehensive documentation for developing plugins for Decky Loader on the Steam Deck.

## Documentation Index

### Getting Started

1. **[Overview](overview.md)**
   - What is Decky Loader?
   - Key concepts
   - Who this documentation is for
   - Technology stack

### Core Documentation

2. **[Architecture](architecture.md)**
   - System overview
   - Frontend architecture
   - Backend architecture
   - Plugin system
   - Communication layer
   - UI injection mechanism
   - Security model

3. **[Plugin Development](plugin_development.md)**
   - Prerequisites
   - Plugin structure
   - Getting started
   - Plugin configuration
   - Frontend development
   - Backend development
   - Plugin APIs
   - Testing and debugging
   - Best practices

4. **[UI Guide](ui_guide.md)**
   - UI architecture
   - Decky UI components
   - Layout components
   - Input components
   - Navigation
   - Modals and dialogs
   - Icons and assets
   - Styling and theming
   - Advanced patterns

5. **[Backend Integration](backend_integration.md)**
   - Backend basics
   - Plugin class structure
   - Lifecycle methods
   - Calling backend methods
   - Events and communication
   - Environment variables
   - File system operations
   - Running shell commands
   - Async programming
   - Error handling
   - Advanced patterns

6. **[Lifecycle](lifecycle.md)**
   - Lifecycle overview
   - Plugin discovery
   - Plugin loading
   - Plugin execution
   - Plugin reloading
   - Plugin unloading
   - Plugin updates
   - Plugin uninstallation
   - Error handling

7. **[Capabilities and Limitations](capabilities_and_limitations.md)**
   - What plugins CAN do
   - What plugins CANNOT do
   - Security boundaries
   - Performance considerations
   - Platform differences

### Practical Guides

8. **[Example Plugins](example_plugins.md)**
   - Hello World
   - Frontend-only plugin
   - Backend-only plugin
   - Full-stack plugin with settings
   - Real-time monitoring plugin
   - System control plugin
   - API integration plugin

9. **[Build and Distribution](build_and_distribution.md)**
   - Build process
   - Local testing
   - Packaging for distribution
   - Publishing to plugin store
   - Versioning
   - CI/CD with GitHub Actions
   - Distribution checklist

### Reference

10. **[Glossary](glossary.md)**
    - Common terms and definitions
    - Acronyms
    - File extensions
    - Directory structure
    - Common patterns

## Quick Start

**New to Decky plugin development?**

1. Start with [Overview](overview.md) to understand what Decky is
2. Read [Architecture](architecture.md) to understand how it works
3. Follow [Plugin Development](plugin_development.md) to create your first plugin
4. Use [Example Plugins](example_plugins.md) as reference implementations

**Already familiar with Decky?**

- **UI Development**: See [UI Guide](ui_guide.md)
- **Backend Development**: See [Backend Integration](backend_integration.md)
- **Publishing**: See [Build and Distribution](build_and_distribution.md)
- **Reference**: See [Glossary](glossary.md)

## External Resources

- **Decky Loader Repository**: [github.com/SteamDeckHomebrew/decky-loader](https://github.com/SteamDeckHomebrew/decky-loader)
- **Plugin Template**: [github.com/SteamDeckHomebrew/decky-plugin-template](https://github.com/SteamDeckHomebrew/decky-plugin-template)
- **Plugin Database**: [github.com/SteamDeckHomebrew/decky-plugin-database](https://github.com/SteamDeckHomebrew/decky-plugin-database)
- **Community Discord**: [deckbrew.xyz/discord](https://deckbrew.xyz/discord)

## Contributing

Found an error or want to improve the documentation? Contributions are welcome!

1. Fork the repository
2. Make your changes
3. Submit a pull request

## Version

This documentation covers Decky Loader API Version 1.

Last updated: 2024

## License

This documentation is part of the Decky Loader project and is licensed under GPL-2.0.
