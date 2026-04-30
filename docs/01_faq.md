# 1. FAQ

## 1.1 What is Native Gantt?

Native Gantt is a Gantt-chart suite for Odoo 18. The core engine is `web_gantt_native`, a generic Gantt UI framework. Around it sits a set of small adapter modules that plug the engine into specific Odoo apps (Project, MRP, Leave, etc.).

## 1.2 Which modules are paid and which are free?

| Module | Price | License | Role |
|--------|------:|---------|------|
| `web_gantt_native` | **€299** | OPL-1 | Gantt engine — buy this once |
| `project_native` | Free | OPL-1 | Gantt view for Project |
| `project_native_exchange` | Free | OPL-1 | XML import/export for Project |
| `project_native_report_advance` | Free | OPL-1 | PDF report for Project Gantt |
| `mrp_gantt_native` | Free | OPL-1 | Gantt view for MRP / Manufacturing |
| `hr_holidays_gantt_native` | Free | OPL-1 | Gantt view for HR Leave |
| `web_widget_colorpicker` | Free | LGPL-3 | Color picker widget (dependency) |
| `web_widget_time_delta` | Free | LGPL-3 | Time-delta widget (dependency) |

You pay once for `web_gantt_native`. Everything else is free.

## 1.3 How do the modules fit together?

`web_gantt_native` is the engine. Adapter modules plug the engine into specific Odoo apps. Two small widget modules are pulled in as dependencies of `project_native`.

```mermaid
graph TD
    web["web_gantt_native<br/>(paid €299 — Gantt engine)"]
    cp["web_widget_colorpicker<br/>(free)"]
    td["web_widget_time_delta<br/>(free)"]
    proj["project_native<br/>(free — Project adapter)"]
    exch["project_native_exchange<br/>(free — XML import/export)"]
    rep["project_native_report_advance<br/>(free — PDF report)"]
    mrp["mrp_gantt_native<br/>(free — MRP adapter)"]
    hr["hr_holidays_gantt_native<br/>(free — Leave adapter)"]

    proj --> web
    proj --> cp
    proj --> td
    exch --> proj
    rep --> proj
    mrp --> web
    hr --> web

    classDef paid fill:#ffe9b3,stroke:#b07700,color:#333
    classDef free fill:#e8f4ff,stroke:#3b6fa8,color:#333
    class web paid
    class cp,td,proj,exch,rep,mrp,hr free
```

Reading the arrows: **A → B** means "A requires B installed first".

| Module | Direct dependencies (Native Gantt only) |
|--------|----------------------------------------|
| `project_native` | `web_gantt_native`, `web_widget_colorpicker`, `web_widget_time_delta` |
| `project_native_exchange` | `project_native` |
| `project_native_report_advance` | `project_native` |
| `mrp_gantt_native` | `web_gantt_native` |
| `hr_holidays_gantt_native` | `web_gantt_native` |

(Each module also depends on the corresponding stock Odoo module — `project`, `mrp`, `hr_holidays` — installed and configured normally.)

## 1.4 Can I install only the modules I need?

Yes. The minimum useful install for project management is:

- `web_gantt_native` (paid) +
- `project_native` (free) + its widget dependencies (free, auto-installed)

If later you also need:

- Gantt for **manufacturing** → install `mrp_gantt_native`
- Gantt for **leave / time-off** → install `hr_holidays_gantt_native`
- **XML import/export** of project plans → install `project_native_exchange`
- **PDF reports** of the Gantt → install `project_native_report_advance`

All adapters are downloaded from the Odoo App Store on demand, at no extra cost.

## 1.5 Do I need to purchase a new version when upgrading Odoo?

Yes. When you migrate to a new Odoo version, you purchase `web_gantt_native` for that version. The free adapter modules remain free.

## 1.6 How do I purchase?

Through the [Odoo App Store](https://apps.odoo.com/apps/modules/browse?author=Viktor+Vorobjov) — search for "Gantt Native" or browse modules by author Viktor Vorobjov.

## 1.7 Can I try Native Gantt before buying?

Yes. A live demo runs at [demo18.garage12.eu](https://demo18.garage12.eu) with all modules pre-installed and sample data.

!!! note "Screenshot needed — `01_demo_landing.png`"
    The live-demo landing or an opened Gantt with sample data — to give a first visual impression of the product before the user clicks through.

## 1.8 How do I get support?

Email **vostraga@gmail.com**. Include your Odoo version, the affected module, and steps to reproduce.

## 1.9 Licensing

- Gantt modules (`web_gantt_native`, `project_native`, all `*_gantt_native` adapters): **OPL-1** (Odoo Proprietary License — required for paid modules on the App Store).
- Widget dependencies (`web_widget_colorpicker`, `web_widget_time_delta`): **LGPL-3**.
