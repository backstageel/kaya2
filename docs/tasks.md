# Project Improvement Checklist

A logically ordered, actionable checklist to evolve this Laravel Bootstrap Starter Kit into the gatehouse/concierge management system reflected by the HTML templates under template/portaria (Dashboard, Visitantes, Entradas, Saídas, Correspondências, Ocorrências, Configurações).

1. [x] Define and document the product scope and domain terminology (portaria, visitantes, entradas/saídas, correspondências, ocorrências) in docs/architecture.md.
2. [ ] Choose the canonical UI direction (Bootstrap vs Tailwind) and remove unused stack to avoid duplication; align Vite, CSS, and Blade layouts accordingly.
3. [ ] Establish a layered architecture guideline (Controllers → Services → Repositories → Models; Form Requests; Policies; Resources/DTOs) in CONTRIBUTING.md.
4. [ ] Create a high-level module map (Visitors, Entries, Exits, Mail/Parcels, Incidents, Settings, Dashboard) with ownership and data flow diagrams in docs/architecture.md.
5. [ ] Decide on primary search engine (Meilisearch or Typesense) and remove/disable the other to reduce complexity; document rationale.
6. [ ] Decide on queue/backing message broker (database vs RabbitMQ); configure accordingly and remove unused choice from compose/.env.
7. [ ] Audit .env for duplicate/misleading keys (SCOUT_DRIVER appears twice); unify and comment defaults with environment-specific overrides.
8. [ ] Parameterize docker-compose with consistent .env variables (add RABBITMQ_* defaults if using RabbitMQ; remove service if not used).
9. [ ] Add Makefile or composer scripts for common tasks (setup, test, phpstan, pint, migrate, seed, queue, scout sync).
10. [ ] Enable Laravel Sail or document Docker workflow including Vite hot reload and service URLs.

11. [ ] Model the core domain entities and relationships:
    - [ ] Visitor (name, document ID, phone, company, photo, status)
    - [ ] Visit (purpose, host/resident, scheduled_at, checked_in_at, checked_out_at, pass/badge, notes)
    - [ ] Entry (timestamp, gate/porter, vehicle plate, visit link)
    - [ ] Exit (timestamp, gate/porter, visit link)
    - [ ] Correspondence (type, carrier, tracking, recipient, received_at, delivered_at, proof)
    - [ ] Occurrence/Incident (type, severity, description, attachments, reported_by, resolved_at)
    - [ ] User/Resident/Staff roles (RBAC)
    - [ ] Resident (links to User), Unit (block/apartment)
    - [ ] Amenity (common area), Reservation (requests/approvals)
    - [ ] FinancialCharge (quota/mensalidade), Payment (bank ref/M‑Pesa/e-wallet)
    - [ ] MaintenanceRequest (priority/status/assignee)
    - [ ] Document (policies/minutes), Announcement/Notice (comunicados)
12. [ ] Create database migrations for all entities with indexes and foreign keys.
13. [ ] Define Eloquent models with relationships, casts, accessors/mutators, enums where appropriate.
14. [ ] Add model factories and seeders (realistic sample data for local dev, including images via Faker).
15. [ ] Add database-level constraints (unique visitor document ID, composite indexes for frequent queries, soft deletes where needed).

16. [ ] Implement authentication flows using Breeze scaffolding (already present) and integrate Bootstrap styles consistently.
17. [ ] Implement role-based access control (Policies + Gates): Admin, Porter, Resident; restrict modules and actions accordingly.
18. [ ] Add Two-Factor Authentication (via Laravel Fortify or package) per README upcoming features; make it optional per environment.
19. [ ] Implement activity/audit logging (spatie/laravel-activitylog) for sensitive actions: check-in/out, parcel handover, incident changes.

20. [ ] Create RESTful controllers and routes for each module (web + API): Visitors, Visits, Entries, Exits, Correspondences, Occurrences, Settings.
21. [ ] Use dedicated Form Request classes for validation and authorization per endpoint.
22. [ ] Introduce Application Services for core use-cases (CheckInService, CheckOutService, ParcelReceiveService, IncidentReportService).
23. [ ] Implement Repository layer (or query services) for complex queries and search backing to keep controllers thin.
24. [ ] Add API Resources (JSON transformers) to decouple API shape from Eloquent.
25. [ ] Version API (e.g., /api/v1) and add Sanctum for token-based auth if exposing to external clients.
26. [ ] Generate API documentation (dedoc/scramble present) and publish at /docs with CI artifact.

27. [ ] Integrate the template UI under a unified Blade layout:
    - [ ] Convert template/portaria/*.html into Blade views (resources/views/portaria/*).
    - [ ] Extract shared partials (sidebar, mobile navbar, header) into components under resources/views/components.
    - [ ] Replace hard-coded user and links with dynamic Blade code and route() helpers.
    - [ ] Hook Bootstrap assets via Vite (resources/css/template.scss, resources/js/app.js) and remove Tailwind if not used.
28. [ ] Implement responsive dashboard with KPIs: Today’s entries/exits, active visits, pending parcels, open incidents.
29. [ ] Add CRUD UIs: Visitors, Correspondences, Occurrences with searchable, paginated tables.
30. [ ] Add check-in/check-out flows with barcode/QR input (optional), badge printing, and photo capture (Media Library or simple uploads).
31. [ ] Add notifications (email and in-app) for parcel received and incident updates; use queued mail and database notifications.

32. [ ] Configure Search (Scout): index Visitors, Correspondences, and Incidents; map searchable fields and filters.
33. [ ] Add command(s) to sync and warm the search indexes; document in README.
34. [ ] Implement type-safe filters and sorting at repository/service layer; validate user-supplied filters to prevent abuse.

35. [ ] Configure Caching strategy (cache heavy dashboard aggregates; use tags; invalidate on writes); choose cache store (redis) in .env.
36. [ ] Set Queue workers (Horizon if using Redis, or Supervisor if using RabbitMQ) and add monitoring dashboard.
37. [ ] Implement rate-limiting for sensitive endpoints (login, search, public APIs) via Route::middleware('throttle:...').

38. [ ] Add comprehensive test suite:
    - [ ] Unit tests for Services and Policies.
    - [ ] Feature tests for auth, RBAC, CRUD, and critical flows (check-in/out, parcel delivery, incident reporting).
    - [ ] API tests with Sanctum.
    - [ ] Browser tests with Laravel Dusk for key UIs (optional but recommended).
39. [ ] Seed test data and add test helpers/factories for easier test authoring.
40. [ ] Add GitHub Actions (or similar) CI to run tests, Pint, PHPStan, and build front-end.

41. [ ] Add code quality tooling: PHPStan/Psalm, Larastan config at level 6+; fix reported issues incrementally.
42. [ ] Enforce coding standards with Laravel Pint; add pre-commit hook (husky or simple bash) to run pint and phpstan.
43. [ ] Add Rector for safe refactoring rules (optional).

44. [ ] Internationalization: enable pt-BR translations for validation/auth/labels; externalize hardcoded Portuguese strings to lang files.
45. [ ] Accessibility: ensure color contrast, focus states, ARIA labels in converted Blade templates.
46. [ ] Error handling UX: global error pages (403/404/500), validation error display patterns.

47. [ ] Security hardening:
    - [ ] Ensure CSRF tokens in all forms; verify SameSite/Lax cookies.
    - [ ] Validate and sanitize file uploads; restrict mime/size; store outside public with temporary signed URLs.
    - [ ] Add content security policy (CSP) headers and configure allowed origins for Vite/Bootstrap CDN if used.
    - [ ] Review authorization on every controller action and policy test coverage.

48. [ ] Performance:
    - [ ] Add database indexes for frequent filters (dates, recipient, visitor doc ID).
    - [ ] Avoid N+1 queries (use with() in repositories and resources).
    - [ ] Defer non-critical jobs to queue; optimize image sizes with intervention/image or spatie/image.

49. [ ] Observability:
    - [ ] Configure logging channels and levels per environment; send to stdout in Docker.
    - [ ] Integrate Laravel Telescope in local and restrict in production.
    - [ ] Add health checks endpoints for Docker services (DB, Redis, Search) and wire to compose healthchecks.

50. [ ] Documentation:
    - [ ] Update README with setup, run, and module overview aligned with chosen stack.
    - [ ] Add docs/USER_GUIDE.md with typical workflows (register visitor, check-in, hand over parcel, report incident).
    - [ ] Add docs/OPERATIONS.md with backup/restore, queue worker ops, search reindexing.

51. [ ] Clean-up:
    - [ ] Remove unused packages and assets (e.g., Tailwind if using Bootstrap exclusively).
    - [ ] Remove duplicate configs and consolidate environment variables.
    - [ ] Ensure composer.json/autoload and app Providers are minimal and purposeful.

52. [ ] Release plan:
    - [ ] Define MVP scope and milestones; map checklist items to milestones.
    - [ ] Tag v0.1.0 when MVP modules (Visitors, Check-in/out, Correspondence) are functional with tests.
