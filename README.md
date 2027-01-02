# Mechvane: Bolted connection

> **Source code, tests and issues:** [mechvane/mechvane, folder `plugins/bolted`](https://github.com/mechvane/mechvane/tree/main/plugins/bolted). This repository only holds the SolidCraft Workshop listing and the released package. Want to help or found a bug? Please [open an issue there](https://github.com/mechvane/mechvane/issues).

**For you and your agent, on the same model.** A complete bolted connection in one step, from the ribbon or as one tool call.

Pick a face, a sketch point or a round edge: the plugin drills every part on the axis, takes screw, washers and nut from SolidCraft's parts library, seats them and joins them. One undo takes it all back.

![Six M8 screws on a bolt circle, placed in one step](images/cover.png)

## What it does for you

- **Screw length from the stack:** it measures what the screw clamps and picks the next standard length.
- **Through or tapped:** with washer and nut, or into a tapped blind hole with the thread engagement your material needs.
- **Bolt circles:** one pick on the round edge, then number of screws and diameter.
- **M3 to M12,** socket head cap screws (ISO 4762) or countersunk screws (ISO 10642), with or without a counterbore.
- **It looks first:** a screw that would hit another part, leave too little wall or find no even seat is refused with the reason, and your design stays as it was. Tight spots come back as warnings.

![The nuts on the other side](images/nuts.png)

## In the window

1. Go to the **Model** tab, group **Plugins**, and choose **Mechvane: Bolted connection**.
2. Pick the place, choose the size and run it.

## With your AI agent

SolidCraft's assistant and other AI agents call the same entry as a tool, with the same options and the same checks.

- **One call instead of many:** holes, screw, washers, nut and joints together, so no step is forgotten.
- **Clear answers:** it reports the chosen screw and any warnings, or refuses with the reason, so your agent can correct the call.
- **Easy to take back:** what your agent placed comes off with one undo.

Try: *Bolt these two flanges together with six M8 screws on a 120 mm circle.*

## Good to know

- It works on the parts in the open design. The connection does not follow when you move a hole later: undo and place it again.
- It does not replace a strength calculation such as VDI 2230.
- No network and no file access. Needs SolidCraft 0.69 or newer; tested with 0.80.

## Part of Mechvane

Mechvane is the open mechanical engineering layer for SolidCraft: design checks with sources, joints that survive part changes, collision and tolerance checks for assemblies, keyways, a drawing check and a knowledge catalog ([also as a plugin](https://workshop.solidcraft.io/plugin/nilsgollub/mechvane-knowledge)), for you and your agent. The full package is free: [mechvane.dev](https://mechvane.dev/).

License: MIT OR Apache-2.0, at your option. The Workshop shows Apache-2.0.
