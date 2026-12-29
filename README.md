# **Zig Project Starter**

A minimal starter template for Zig projects, including a build script, source structure, testing, and documentation generation.

## **Requirements**

\- Zig 0.17.1 or later

## **Quick Start**

```bash
git clone https://github.com/muhammad-fiaz/zig-project-starter.git
cd zig-project-starter
zig build
```

## **Build Commands**

| Command          | Description                |
| ---------------- | -------------------------- |
| `zig build`      | Build the project          |
| `zig build test` | Run unit tests             |
| `zig build docs` | Generate API documentation |
| `zig fmt .`      | Format source files        |

## **Project Structure**

```plaintext
zig-project-starter/
├── src/
│   └── root.zig
├── build.zig
├── build.zig.zon
├── .gitignore
├── LICENSE
└── README.md
```

## **Build Options**

```bash
zig build -Doptimize=ReleaseFast
zig build -Doptimize=ReleaseSafe
zig build -Doptimize=ReleaseSmall
```

## **Documentation**

Generate API documentation:

```bash
zig build docs
```

Documentation is generated in `zig-out/docs/`.

## **Dependencies**

Fetch and register a dependency:

```bash
zig fetch --save https://github.com/owner/zig-package.git
```

Import the dependency through `build.zig` and use its registered module name in your source code.

## **License**

MIT