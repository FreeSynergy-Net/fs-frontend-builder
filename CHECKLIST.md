# Checklist: fs-frontend-builder

Idea: the frontend builder = a program description (zero code: Forms + manifest + texts + icon names + sample data) over the layouts store of the forms kernel.

These are the open items for this repo.

- [ ] FB-5: program as data only: windows for the module list (installed and loadable, with the forms each delivers), the block palette (filtered by the compatibility check), the canvas (drop zones, dock and float), the wiring form, the check list, the preview, save and save-as, export. Waits for FB-2 (component swap), FB-3 (layouts contract) and LP-3.
- [ ] The label, icon and danger class of a bound command come from the command's own text and icon objects: a frontend can place a command but never rename it.
- [ ] Import shows every writing or destructive command the frontend binds and asks the person to accept that list once, in person, before first use (signed or unsigned alike); a later revision that adds such a binding asks again.
- [ ] Preview (FB-4, seat in the starter): the preview window shows sample data by default and never writes a record, sends anything or runs a workflow; a frontend built for others is previewed with sample data, not with other people's records.
- [ ] FB-6: export and import forms (TOML, the chain of `extends` resolved to names and versions, required modules and blocks with version ranges, licence object chosen by the author, default CC BY 4.0 as data).
- [ ] FB-7: AI-built drafts: an AI change is a new draft revision that the person accepts again in person; the AI never writes the accepted revision.
- [ ] Sample data: two small module sets with fixed records, no network.
- [ ] Release caller (package build) once FB-5 has content.

Prepared with the help of an AI assistant (Claude).
