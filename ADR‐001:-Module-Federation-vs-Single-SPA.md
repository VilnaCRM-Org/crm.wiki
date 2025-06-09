# Module Federation vs Single SPA
* Status: Approved
* Deciders: [@kravalg](https://github.com/kravalg)
* Date: 2025-06-09

**Technical Story**: We are planning to modularize the CRM front-end to support independent team workflows and better scalability. This ADR evaluates two approaches — Module Federation and Single-SPA — to guide the architectural choice.

## Context and Problem Statement
We are in the process of transitioning the CRM front-end to a microfrontend-based architecture to improve modularity, scalability, and team autonomy. Currently, we're evaluating two leading approaches — Module Federation and Single-SPA — and need to decide which one aligns better with our architectural and operational goals.

## Decision Drivers
- Need for independent development and deployment of front-end modules by different teams.
- Seamless integration of multiple front-end applications with minimal overhead.
- Performance (initial load time, runtime efficiency).
- Developer experience and ease of onboarding.
- Compatibility with existing tech stack (React-based, Webpack, etc.).
- Maintainability and long-term scalability.
- Flexibility in sharing components or state between modules.
- Integration with existing CI/CD and deployment infrastructure.

## Considered Options:

1. **Module Federation (Webpack 5):**
   A built-in Webpack feature that allows multiple separately built and deployed bundles to be combined into a single application at runtime. Ideal for sharing code and modules across independently deployed applications.

2. **Single-SPA:**
   A microfrontend framework that enables multiple frontend applications (written in different frameworks if needed) to coexist and be composed into one single-page application. It acts as a runtime orchestrator for different apps.

## Decision Outcome:

Chosen option: **"Module Federation"**, because it enables dynamic code sharing between independently deployed front-end modules with minimal runtime overhead. It integrates smoothly with our existing Webpack-based setup and requires less boilerplate compared to Single-SPA. It also simplifies deployment by allowing teams to release modules independently, without the need for a central orchestrator.

## Positive Consequences:

- Enables independent development and deployment of microfrontends by different teams.
- Reduces duplication of shared components and libraries.
- Minimal changes required to integrate with existing Webpack-based build system.
- Improved performance due to native browser module loading (when configured correctly).
- Encourages better separation of concerns between domains.


## Negative Consequences:

- Requires careful version management to avoid runtime conflicts between shared dependencies.
- Not fully framework-agnostic (mostly Webpack-specific).
- Slightly steeper learning curve around dynamic module loading and remote configuration.
- Requires coordination for setting up remote entry points and shared modules.


## Pros and Cons of the Options

### Module Federation 
Webpack 5 feature allowing runtime loading and sharing of modules between builds

**Good**:
- Integrates well with existing Webpack setup.
- Enables code sharing and dynamic loading without a central router.
- Supports independent deployment and versioning of modules.
- No runtime orchestrator required.

**Bad**:
- Dependency/version mismatches can cause runtime errors.
- Slightly harder to debug remote modules.
- Requires coordination of build-time and runtime configurations.

---

### Single-SPA
Microfrontend framework that orchestrates multiple front-end apps at runtime

**Good**:
- Framework-agnostic: can mix React, Vue, Angular, etc.
- Clear runtime lifecycle and control over routing.
- Well-documented and battle-tested.

**Bad**:
- Adds extra runtime layer and orchestration logic.
- Requires central configuration and complex routing setup.
- Harder to optimize performance due to multiple bundles loading in parallel.
- More boilerplate required for lifecycle and integration.


## Links:
- [Module Federation (official site)](https://module-federation.io/)
- [Webpack Module Federation documentation](https://webpack.js.org/concepts/module-federation/)
- [Single Page App (SPA) concept in React Router](https://reactrouter.com/how-to/spa)
- [Single-SPA documentation](https://single-spa.js.org/docs/getting-started-overview/)

### Articles & Videos
- [Module Federation vs Single-SPA – Medium](https://blog.bitsrc.io/module-federation-vs-single-spa-47da53b67ed0)
- [Micro Frontends with Module Federation and React – Jack Herrington (YouTube)](https://www.youtube.com/watch?v=-LNcpralkjM)
- [Micro Frontends article by Martin Fowler](https://martinfowler.com/articles/micro-frontends.html)

### GitHub
- [Module Federation GitHub Examples](https://github.com/module-federation/module-federation-examples)


