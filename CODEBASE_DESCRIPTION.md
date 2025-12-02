# Firebase Framework Tools - Complete Codebase Description

## Repository Overview

This repository (`firebase-framework-tools`) contains the code for **Firebase App Hosting adapters** that enable configuration-free build and deploy support for web frameworks. The primary purpose is to transform framework-specific configurations into an **App Hosting output bundle** specification that Firebase App Hosting can use to configure and deploy applications.

### Supported Frameworks
- **Next.js 13+** (via `@apphosting/adapter-nextjs`)
- **Angular 17.2+** (via `@apphosting/adapter-angular`)

---

## Repository Structure

```
firebase-framework-tools/
├── packages/              # Core packages (monorepo workspace)
│   ├── @apphosting/       # App Hosting adapter packages
│   ├── firebase-frameworks/  # Framework integration library
│   └── create-next-on-firebase/  # Legacy CLI tool
├── starters/              # Starter templates for frameworks
├── scripts/               # Build and test scripts
└── docs/                  # Documentation

```

---

## Core Packages (`packages/`)

### 1. `@apphosting/common`

**Purpose:** Shared library code used by all App Hosting framework adapters.

**Key Components:**

- **Output Bundle Schema** (`src/index.ts`):
  - Defines the TypeScript interfaces for the App Hosting output bundle specification
  - Core interface: `OutputBundleConfig` containing:
    - `version`: Currently "v1"
    - `runConfig`: Configuration for Cloud Run service (CPU, memory, concurrency, instances)
    - `metadata`: Adapter and framework version information
    - `outputFiles`: Optional configuration for server files and static assets

- **Build Utilities:**
  - `runBuild()`: Executes build commands in spawned child processes
  - `getBuildOptions()`: Derives build options from environment variables (supports monorepos)
  - `updateOrCreateGitignore()`: Helper for managing `.gitignore` files

- **Interfaces Defined:**
  - `RunConfig`: Server runtime configuration (CPU, memory, concurrency, min/max instances)
  - `EnvVarConfig`: Environment variable configuration with availability scope
  - `BuildOptions`: Build command configuration
  - `OutputFiles`: Server app file inclusion configuration

**Usage:** Imported by adapter packages to ensure consistent output bundle generation across frameworks.

---

### 2. `@apphosting/adapter-nextjs`

**Purpose:** Adapter for Next.js applications to deploy on Firebase App Hosting.

**Version:** 14.0.18

**Key Components:**

- **Build Script** (`src/bin/build.ts`):
  - Main entry point: `apphosting-adapter-nextjs-build`
  - **Build Process:**
    1. Sets Next.js to standalone mode (`NEXT_PRIVATE_STANDALONE=true`)
    2. Loads and validates user's `next.config.[js|mjs|ts]`
    3. Temporarily overrides Next.js config for App Hosting optimization
    4. Runs the Next.js build command
    5. Processes route manifests and middleware
    6. Generates `.apphosting/bundle.yaml` output bundle
    7. Restores original config files

- **Create Script** (`src/bin/create.ts`):
  - Entry point: `apphosting-adapter-nextjs-create`
  - Sets up Next.js project configuration for App Hosting

- **Utils** (`src/utils.ts`):
  - `loadConfig()`: Loads Next.js configuration using Next.js's config loader
  - `loadRouteManifest()`: Reads Next.js route manifest from build output
  - `loadMiddlewareManifest()`: Reads middleware manifest
  - `populateOutputBundleOptions()`: Determines paths for output bundle artifacts
  - `generateBuildOutput()`: Creates the `.apphosting/bundle.yaml` file

- **Overrides** (`src/overrides.ts`):
  - Temporarily modifies Next.js config for App Hosting compatibility
  - Ensures standalone output mode
  - Adds route overrides for Firebase integration

- **E2E Tests** (`e2e/`):
  - Tests for app builds, config overrides, and middleware handling

**Dependencies:**
- `@apphosting/common`: For output bundle schema and utilities
- `fs-extra`, `yaml`: For file operations and YAML generation
- Peer: `next` (Next.js framework)

---

### 3. `@apphosting/adapter-angular`

**Purpose:** Adapter for Angular 17.2+ applications to deploy on Firebase App Hosting.

**Version:** 17.2.17

**Key Components:**

- **Build Script** (`src/bin/build.ts`):
  - Entry point: `apphosting-adapter-angular-build`
  - Builds Angular application and generates output bundle

- **Create Script** (`src/bin/create.ts`):
  - Entry point: `apphosting-adapter-angular-create`
  - Sets up Angular project for App Hosting

- **Simple Server** (`src/simple-server/`):
  - Bundled server implementation (`bundled_server.mjs`)
  - Server wrapper (`server.mjs`)
  - Rollup configuration for bundling

- **Utils** (`src/utils.ts`):
  - Angular-specific build and configuration utilities

- **E2E Tests** (`e2e/`):
  - Tests for SPA, SSG, and SSR Angular applications
  - Common test utilities

**Dependencies:**
- `@apphosting/common`: For output bundle schema
- `firebase-functions`: For server-side functionality
- `fs-extra`, `yaml`, `zod`: For file operations, YAML, and validation
- Peers: `@angular-devkit/architect`, `@angular-devkit/core`

---

### 4. `@apphosting/build`

**Purpose:** Local build tool for testing adapter builds outside of Cloud Build.

**Version:** 0.1.7

**Key Components:**

- **Local Build CLI** (`src/bin/localbuild.ts`):
  - Entry point: `apphosting-local-build`
  - Command-line tool to build projects locally using adapters
  - Supports framework selection via `--framework` option

**Use Case:** Developers can test adapter builds locally before deploying to Firebase.

**Dependencies:**
- `@apphosting/common`: Build utilities
- `commander`: CLI framework
- `colorette`: Terminal colors

---

### 5. `@apphosting/create`

**Purpose:** CLI tool to bootstrap new projects with Firebase App Hosting starter templates.

**Version:** 0.4.0

**Key Components:**

- **Create CLI** (`src/bin/create.ts`):
  - Entry point: `create`
  - Interactive CLI that:
    1. Prompts user to select framework (Angular or Next.js)
    2. Shows available starter templates with descriptions
    3. Asks for directory name
    4. Downloads template from GitHub using `giget`
    5. Installs dependencies using selected package manager (npm/yarn/pnpm)

- **Available Starters:**
  - **Angular:** basic, ai-chatbot, ai-text-editor, dashboard, ecommerce, image-gallery, kanban
  - **Next.js:** basic, shopify-ecommerce, firebase-ecommerce

**Dependencies:**
- `giget`: Template downloading
- `@inquirer/prompts`: Interactive prompts
- `ora`: Loading spinners
- `commander`: CLI framework

---

### 6. `@apphosting/discover`

**Purpose:** Framework detection tool that analyzes a codebase to identify which framework and adapter to use.

**Version:** 0.1.0

**Key Components:**

- **Discover CLI** (`src/bin/discover.ts`):
  - Entry point: `discover`
  - Analyzes project directory for:
    - Framework type (Next.js, Angular, etc.)
    - Framework version
    - Build configuration
  - Can use GitHub API (with token) for remote analysis
  - Outputs JSON with discovered framework information

**Use Case:** Firebase CLI or CI/CD pipelines use this to automatically detect framework and configure builds.

**Dependencies:**
- `@npmcli/arborist`: Package dependency analysis
- `@yarnpkg/lockfile`: Yarn lockfile parsing
- `toml`, `yaml`: Config file parsing

---

### 7. `firebase-frameworks`

**Purpose:** Runtime integration library that provides Firebase-aware framework servers for Cloud Functions and App Hosting.

**Version:** 0.11.8

**Key Components:**

- **Framework Handlers** (`src/`):
  - Framework-specific server implementations:
    - `next.js/`: Next.js server handler
    - `angular/`: Angular SSR handler
    - `nuxt/`, `nuxt3/`: Nuxt.js handlers
    - `astro/`: Astro handler
    - `sveltekit/`: SvelteKit handler
    - `express/`: Express.js handler

- **Firebase-Aware Wrappers**:
  - Each framework has a `firebase-aware.ts` version
  - Provides Firebase SDK integration
  - Handles Firebase Authentication, Hosting rewrites, etc.

- **Main Entry** (`src/index.ts`):
  - Dynamically imports framework handler based on environment
  - Detects if Firebase JS SDK is being used
  - Returns appropriate handler function

- **Utilities** (`src/utils.ts`):
  - Framework detection
  - Request/response transformation
  - Firebase SDK detection

**Use Case:** Used in Firebase Cloud Functions and App Hosting runtime to serve framework applications with Firebase integration.

**Supported Frameworks:** Next.js, Angular, Nuxt, Nuxt3, Astro, SvelteKit, Express

---

### 8. `create-next-on-firebase`

**Purpose:** Legacy CLI tool for initializing Next.js projects on Firebase (deprecated in favor of `@apphosting/create`).

**Version:** 0.2.2

**Note:** This appears to be a legacy package, superseded by the more comprehensive `@apphosting/create` package.

---

## Starter Templates (`starters/`)

### Next.js Starters

#### 1. `nextjs/basic`
- **Purpose:** Minimal Next.js template demonstrating SSG, SSR, and ISR
- **Features:**
  - Server-side rendering examples
  - Static site generation
  - Incremental static regeneration (time-based and on-demand)
  - Streaming SSR
- **Configuration:** `apphosting.yaml` for App Hosting deployment

#### 2. `nextjs/firebase-ecommerce`
- **Purpose:** Full e-commerce application
- **Features:**
  - Firebase Data Connect integration
  - Firebase Authentication
  - Gemini AI integration
  - Stripe payment integration
  - Tailwind CSS styling

#### 3. `nextjs/shopify-ecommerce`
- **Purpose:** Headless Shopify e-commerce template
- **Features:**
  - Shopify Storefront API integration
  - Firebase Data Connect
  - Firebase Authentication
  - Gemini AI integration

### Angular Starters

#### 1. `angular/basic`
- **Purpose:** Basic Angular application template
- **Features:** Demonstrates SSR, SSG, and routing
- **Configuration:** `apphosting.yaml`, `routes.txt`, `server.ts`

#### 2. `angular/ai-chatbot`
- **Purpose:** Multi-chat AI chatbot application
- **Features:** Gemini AI integration, multiple chat support

#### 3. `angular/ai-text-editor`
- **Purpose:** AI-powered text editor
- **Features:** Text enhancement tools, basic formatting, Gemini integration

#### 4. `angular/dashboard`
- **Purpose:** Dashboard with visualization widgets
- **Features:** Configurable widgets, multiple data sources

#### 5. `angular/ecommerce`
- **Purpose:** E-commerce application
- **Features:** Landing page, product listings, product details, shopping cart

#### 6. `angular/image-gallery`
- **Purpose:** Optimized image gallery
- **Features:** Image previews, optimized loading

#### 7. `angular/kanban`
- **Purpose:** Kanban board application
- **Features:** Drag-and-drop cards, board UI

---

## Build System

### Root Package Configuration

- **Monorepo Manager:** Lerna (independent versioning)
- **Package Manager:** npm workspaces
- **Build Scripts:**
  - `npm run build`: Builds all packages
  - `npm run build:watch`: Watch mode for development
  - `npm run test`: Runs tests
  - `npm run publish`: Publishes packages

### Build Process (`scripts/build.js`)

1. Uses Lerna to build packages in dependency order
2. Each package has its own build script (typically `tsc` compilation)
3. Binaries are made executable after build

---

## App Hosting Output Bundle Specification

### Core Concept

The output bundle is a file-based specification that allows frameworks to configure App Hosting deployments. It consists of a single file:

```
.apphosting/bundle.yaml
```

### Bundle Structure

```yaml
version: v1
runConfig:
  runCommand: "node dist/index.js"
  environmentVariables:
    - variable: VAR_NAME
      value: "value"
      availability: ["RUNTIME"]
  concurrency: 80
  cpu: 2
  memoryMiB: 512
  minInstances: 0
  maxInstances: 14

outputFiles:
  serverApp:
    include:
      - dist
      - .output

metadata:
  adapterPackageName: "@apphosting/adapter-nextjs"
  adapterVersion: "14.0.18"
  framework: "nextjs"
  frameworkVersion: "14.0.0"
```

### Key Fields

- **runConfig:** Cloud Run service configuration
  - `runCommand`: Server start command
  - `environmentVariables`: Runtime environment variables
  - Resource limits (CPU, memory, concurrency, instances)

- **outputFiles:** Optimization for deployment
  - `serverApp.include`: Directories/files to include in server container

- **metadata:** Framework and adapter identification
  - Used for tracking and compatibility checks

---

## Framework Integration Flow

### 1. Discovery Phase
- `@apphosting/discover` analyzes the codebase
- Identifies framework type and version
- Determines which adapter to use

### 2. Build Phase
- Framework adapter is invoked during Cloud Build
- Adapter:
  - Loads framework configuration
  - Runs framework build command
  - Processes build artifacts
  - Generates `.apphosting/bundle.yaml`

### 3. Deployment Phase
- App Hosting reads `bundle.yaml`
- Configures Cloud Run service based on `runConfig`
- Deploys application with optimized files
- Uses `firebase-frameworks` runtime for serving

---

## Development Workflow

### Local Development

1. **Clone and Setup:**
   ```bash
   git clone <repo>
   npm install
   ```

2. **Build Packages:**
   ```bash
   npm run build
   ```

3. **Test Adapters:**
   ```bash
   cd packages/@apphosting/adapter-nextjs
   npm test
   ```

4. **Local Build Testing:**
   ```bash
   apphosting-local-build <project-path> --framework nextjs
   ```

### Testing

- **Unit Tests:** Each package has unit tests (Mocha + ts-mocha)
- **E2E Tests:** Functional tests in `e2e/` directories
- **Test Scripts:** Run with `npm test` in each package

---

## Key Technologies

- **TypeScript:** All packages written in TypeScript
- **Lerna:** Monorepo management
- **npm workspaces:** Package linking
- **Commander.js:** CLI tooling
- **YAML:** Output bundle configuration
- **Next.js:** Framework integration
- **Angular:** Framework integration
- **Cloud Run:** Deployment target (via App Hosting)

---

## Package Distribution

Packages are published to npm under the `@apphosting` scope:
- `@apphosting/adapter-nextjs`
- `@apphosting/adapter-angular`
- `@apphosting/common`
- `@apphosting/build`
- `@apphosting/create`
- `@apphosting/discover`

And standalone packages:
- `firebase-frameworks`
- `create-next-on-firebase`

---

## Documentation

Additional documentation in `docs/` directory:
- `docs/nextjs/README.md`: Next.js integration guide
- `docs/angular/README.md`: Angular integration guide
- Framework-specific deployment guides

---

## Summary

This repository provides a complete toolchain for deploying modern web frameworks (Next.js, Angular) to Firebase App Hosting:

1. **Discovery:** Automatically detect frameworks in codebases
2. **Adaptation:** Transform framework builds into App Hosting-compatible bundles
3. **Runtime:** Provide Firebase-integrated server handlers
4. **Templates:** Offer starter projects for quick setup
5. **Tooling:** CLI tools for local development and testing

The architecture is modular, with each adapter package handling framework-specific logic while sharing common utilities through `@apphosting/common`. This design allows for easy addition of new framework adapters in the future.

