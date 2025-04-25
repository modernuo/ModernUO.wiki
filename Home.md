# Welcome to the ModernUO Wiki

This wiki will guide you through setting up, configuring, and migrating to ModernUO. Whether you are just getting started or are migrating from other emulators like [RunUO](https://github.com/runuo/runuo) or [ServUO](https://github.com/ServUO/ServUO), you will find everything you need here.

## 📖 Table of Contents

- [Getting Started](./Getting-Started)
- [Installation](./Installation)
- [Configuration](./Configuration)
- [Migrating From RunUO](./Migrating-From-RunUO)
- [Development Guide](./Development-Guide)
- [Scripting Basics](./Scripting-Basics)
- [Contributing](./Contributing)
- [FAQ](./FAQ)

---

## About ModernUO

ModernUO is designed with high performance, new technology, and robust tooling in mind to reimagine the Ultima Online emulator experience for the next generation of server administrators and developers.

ModernUO is ideal for developers who want to:

- Improve their software engineering skills
- Build and operate a successful, growing game server
- Work with modern C# and .NET technologies
- Contribute to an active, forward-looking community

### Key Features

- **Cross Platform**: Runs on Windows, Linux, or macOS
- **Highly Configurable**: Considerable number of configuration options that do not require code changes.
- **Improved Networking**: Supports modern networking including ipv6 and basic DoS mitigation

Key systems have been rewritten from the ground up for maximum performance and scalability, including:

- **Networking**: Networking now uses OS level polling with little to no memory spiking.
- **World Saves**: World Saves are now done in parallel using all threads and written to disk in the background.
- **Gumps**: A new gump API was added to build gumps considerably faster and allocates little to no memory.
- **Serialization**: A new opt-in [serialization code generator](https://github.com/modernuo/SerializationGenerator) added to cut down on the boiler plate and complexity.
- **Map and Container Searching**: Searching through the map and containers is considerably faster and allocates little to no memory.

---

## Support and Contribution

We are a community-driven project!  
If you find a bug, have a feature request, or want to contribute code or documentation, check out:

- [Contributing](./Contributing)
- [Issues](https://github.com/modernuo/ModernUO/issues)

For questions or discussion, join us in the [ModernUO Discord](https://muo.gg/discord).

---

# 🛠 Next Steps

👉 Head over to **[Getting Started](./Getting-Started)** to set up your first ModernUO server!
