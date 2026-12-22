# Life Pipeline — Strategic Portfolio Management

<p align="center"><img src="assets/hero.png" alt="Life Pipeline branding" width="600" /></p>

Life Pipeline is a strategic portfolio management application designed to bring multiple ongoing initiatives into one actionable workspace.

Rather than forcing every project into a single workflow, it supports category-specific lifecycles, independent project status, explicit next actions and persistent project context.


![Life Pipeline portfolio board, fictional demonstration data](assets/portfolio-board.png)

*Fictional demonstration data · Portfolio board*

## The problem

Managing multiple initiatives across different domains requires more than a traditional task list. Projects have different lifecycles, dependencies, commitments and definitions of progress.

Life Pipeline was designed to centralize that information while preserving the distinct requirements of each initiative.

## Product capabilities

**Configurable project lifecycles**

Category-specific workflows allow different types of initiatives to progress through relevant stages within a unified portfolio.

**Actionable project management**

Project cards communicate current progress, operational status and the next meaningful action. Upcoming commitments provide visibility into approaching deadlines.

**Structured project workspaces**

Individual projects maintain goals, context, dependencies, milestones, resources, notes and historical activity.

**AI-assisted portfolio management**

An external AI assistant supports evidence-based portfolio updates, milestone reconciliation and ongoing maintenance within defined approval boundaries. Strategic decisions remain under owner control.


![Life Pipeline project workspace, fictional demonstration data](assets/project-detail.png)

*Fictional demonstration data · Structured project workspace*

## Engineering highlights

**Relational workflow architecture**

Projects retain stable identities, while lifecycle stages and operational status are modeled separately. Database-backed workflow configuration maintains relationships and historical context.

**Version-aware synchronization**

Optimistic concurrency controls, periodic synchronization and conflict handling help prevent stale updates from silently overwriting newer information.

**Data preservation**

Additive migrations and backward-compatible structured fields support product evolution without discarding existing project identities or historical records.

**Controlled access**

Owner-only authentication, database-level access controls and constrained assistant access support private portfolio management.

## Technology stack

- HTML5, CSS and JavaScript
- Supabase and PostgreSQL
- Supabase Auth
- Vercel
- GitHub

## Project status

Life Pipeline is an independent software project designed and developed through iterative product design, AI-assisted implementation and validation.

The application is actively used as a private strategic portfolio management workspace.

This repository showcases the product's design and engineering using fictional demonstration data. Application source code, operational records and private infrastructure remain private.

Developed by Koen Kirschner.

[GitHub profile](https://github.com/koenkirschner21-oss) · [LinkedIn](https://www.linkedin.com/in/koenkirschner)
