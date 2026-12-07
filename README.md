# SFR member logo wall and member galaxy

> **Retired on 7 December 2026.** The member list now lives on the SFR hub:
> https://hub.swissfoodresearch.ch/de/members/ (built from the same member records). The weekly job is
> switched off; both pages below stay online as last built until the old website is retired.

Two views of the members of Swiss Food Research:

- **Logo wall**: https://foodinnovation.github.io/member-logo-wall/ (code in `build/`)
- **Member galaxy** ("Our members"): https://foodinnovation.github.io/member-logo-wall/galaxy/ (code and design in `galaxy/`)

This repository holds only the build code. Both pages are built from SFR's member records on every run and published straight to GitHub Pages, so no member logo or member list is ever stored here, and a cancelled member disappears at the next run.

## How it works

A weekly GitHub Actions job pulls the active members and their logos, builds both pages, opens them in a headless browser to check tiles, logos, search, filters and frame resizing, and publishes them. If any check fails, nothing is published and the last good version stays online. Departments of one institution share a tile; natural persons are left out.

## Internal documentation

Schedule, settings, common fixes and the embed blocks live in the private repository `foodinnovation/sfr-hub-internal` (`docs/member-logo-wall.md`), for SFR staff.

Logos belong to the members and are shown only to document SFR membership.
