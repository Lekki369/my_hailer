# 001 · Organize Flutter by feature and responsibility

Accepted for the initial scaffold on 2026-12-01.

Give each capability its own directory under `lib/features/`. Within a feature, keep business vocabulary in `domain/`, adapters in `infrastructure/` and user-facing behavior in `presentation/`. This keeps a change to delivery tracking discoverable from one feature folder and makes framework dependencies visible during review.

```text
lib/features/delivery/
├── domain/
│   ├── entities/
│   ├── services/
│   └── value_objects/
├── infrastructure/
└── presentation/
    ├── providers/
    ├── routes/
    ├── screens/
    └── widgets/
```

A tracking route belongs with delivery presentation when it exposes a shipment to its participants. The public tracking feature owns the shareable customer-facing view. Place shared route composition and access checks under `lib/core/routing/`. A server-granted permission still needs enforcement at the API.

Use this tree to find an owner. Add specialized subfolders as a feature’s responsibilities grow. Put technical implementation plans in `docs/plans/`, accepted decisions here and verified changes in `docs/steps/`. Revisit the layout after the first working feature and link a successor decision if it changes.
