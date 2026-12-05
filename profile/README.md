### DphiLabs

Infrastructure you own for everyday AI agents.

We build local-first runtimes and compiled runbooks that run on your machine or your own Cloudflare account, keeping credentials and state inside your boundary without a shared vendor control plane.

#### Projects

- [Fiber](https://repo.dphilabs.com/fiber) (MIT): Local gateway and Python SDK sitting between AI agents and the tools or models they call. Enforces pre-flight approval, secret blocking, idempotent retries, and offline VCR replay. ([Docs](https://fiber.dphilabs.com))
- [Reflexor](https://repo.dphilabs.com/reflexor): Compiled runbooks for agents. Turns explored workflows into statically checked paths that repeat without runtime model routing. ([Overview](https://dphilabs.com/#reflexor))

```bash
brew tap dphilabs/fiber https://repo.dphilabs.com/fiber.git
brew install dphilabs/fiber/fiber
```

GitHub hosts our web pages ([dphilabs.com](https://dphilabs.com), [fiber.dphilabs.com](https://fiber.dphilabs.com)). Source repositories and releases live at `repo.dphilabs.com`.
