# Mizan — team status

Long-lived facts only. Change in its own small commit when one of them changes.

- **Phase**: the BRD's planned scope (v1, v2, v3, Phase 4) is delivered, followed by owner
  additions: end-to-end encryption, the IQWealth dollar, shadcn/ui with light and dark, price
  history and the operator dashboard (all on `main` since d5099dc). The phone app (Expo, T-mobile-app,
  ADR mobile-1; T-flutter-app abandoned) is built through Phase 6 step 2 and runs on the iPhone
  simulator and the Android emulator; its store release waits on the owner (`docs/store/release-checklist.md`
  in MizanApp). Phone OCR is on hold. Clients are tracked in MizanApp (ADR split-1).
- **Repository**: github.com/Ri-dha/mizan (the clients are in github.com/Ri-dha/MizanApp). Branches: `main` (released) and
  `develop` (testing; task branches start here). Local checkout `Documents/Wallet/BackEnd/mizan`.
- **Tracker**: none yet; keys are slugs (see AGENTS.md).
- **Environments**: local development only. No production host has been deployed. Production is
  defined by the `prod` Compose profile and `docs/RUNBOOK.md`.
- **Schema**: Flyway V001–V033.
- **Integrations**: IQWealth (iraqsm.com) for the Baghdad and Central Bank dollar, free key,
  personal use only; Baghdad Bullion House prices (keyless, unofficial endpoint), gold-api.com,
  open.er-api.com, Frankfurter (world currencies), optional metals.dev, GoldAPI and Open Exchange Rates with keys; Web Push
  (VAPID); SeaweedFS (S3). No payment provider.
- **Conventions**: AGENTS.md and the gitignored CLAUDE.md. Commit only when asked; branch from
  `develop`, merge into `develop` to test, fast-forward `main` only when asked.
