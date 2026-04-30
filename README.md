# Angular in 7 Days — A Code-First Learning Plan

A hands-on, project-driven learning plan for an experienced developer (9.5+ yrs) who is new to Angular. You will **not** read pages of theory. You will **generate code, inspect it, break it, and rebuild it** — using Copilot as your pair, and the Angular CLI as your scaffolder.

> **Angular version target:** Latest stable (v19+, standalone APIs, signals, new control flow `@if` / `@for` / `@switch`, `inject()` DI, functional guards/interceptors).

---

## 1. Project Overview

You will build **TaskFlow** — a moderately complex **Team Task Manager / Mini Admin Panel**.

Why TaskFlow? It naturally forces you through every major Angular concept without feeling contrived.

### Features built over 7 days

- **Auth** (login/logout, JWT-style token, route guards, HTTP interceptor)
- **Dashboard** with KPI cards, charts-lite (just numbers + bars via CSS)
- **Projects** list (CRUD)
- **Tasks** per project (CRUD, filtering, sorting, drag-to-reorder optional)
- **Users** admin section (lazy-loaded feature module)
- **Reactive forms** for task create/edit with validation
- **Template-driven forms** for quick filters
- **Search + debounce** via RxJS
- **Global state** for current user + selected project (signals + a service)
- **Pipes** for date formatting, status badges, truncation
- **Directives** for highlight-on-hover, role-based visibility
- **Lazy-loaded** Admin area
- **OnPush + signals** performance pass
- **Unit tests** for a service, a pipe, and a component

### Mock backend

Use [`json-server`](https://github.com/typicode/json-server) on `http://localhost:3000` with a `db.json` containing `users`, `projects`, `tasks`. No real backend required.

---

## 2. Prerequisites

Install once:

```bash
node -v          # >= 20.x
npm -v           # >= 10.x
npm i -g @angular/cli
npm i -g json-server
```

Verify:

```bash
ng version
```

Editor: VS Code + extensions → **Angular Language Service**, **ESLint**, **GitHub Copilot**, **GitHub Copilot Chat**.

---

## 3. The 7-Day Learning Plan

> **Daily rhythm (≈ 2–4 hrs):**
> 1. Read the day’s **Concepts** (5 min).
> 2. Run the **Copilot prompt** to scaffold.
> 3. Do the **Hands-On Tasks**.
> 4. Do the **Exploration Tasks** — this is where real learning happens.
> 5. Do the **Modification Challenges**.
> 6. Verify the **Checkpoint**.

---

### Day 1: Bootstrap, Standalone Components, Templates & Bindings

**Concepts to Learn**
- Angular CLI workflow (`ng new`, `ng serve`, `ng generate`)
- Standalone components (no NgModule)
- Component metadata (`@Component`, `selector`, `template`, `styleUrls`)
- Interpolation, property binding `[ ]`, event binding `( )`, two-way `[( )]`
- New control flow: `@if`, `@for`, `@switch`
- `signal()` basics
- `bootstrapApplication` in `main.ts`

**What Copilot Should Generate**
> *Prompt:*
> “Scaffold a new Angular standalone app called **taskflow** using the latest Angular CLI with routing and SCSS. Then create a standalone `HomeComponent` at `src/app/features/home/home.component.ts` that uses signals and the new `@if` / `@for` control flow to display a hard-coded list of 3 projects with a counter button that increments a signal.”

**Hands-On Tasks**
1. `ng new taskflow --standalone --routing --style=scss --strict` → `cd taskflow` → `ng serve`.
2. `ng g c features/home --standalone`.
3. In `HomeComponent`, declare `count = signal(0)` and a `projects = signal([...])`.
4. Render projects with `@for (p of projects(); track p.id) { ... }`.
5. Add a button: `<button (click)="count.set(count() + 1)">+1</button>`.
6. Show count with `{{ count() }}`.
7. Wire `HomeComponent` into `app.routes.ts` at path `''`.

**Exploration Tasks** (open the file, answer in comments)
- Open [main.ts](taskflow/src/main.ts). What does `bootstrapApplication(AppComponent, appConfig)` do that the old `platformBrowserDynamic().bootstrapModule()` used to do?
- Open [app.config.ts](taskflow/src/app/app.config.ts). What are `providers` here? What is `provideRouter`?
- In `home.component.ts`, why is `imports: [...]` on the component itself (not a module)?
- Replace `@for` with `*ngFor` — does it work? Why or why not (since v17+)?
- Remove `track p.id` from `@for`. What error appears? Why is `track` mandatory?
- Change `count = signal(0)` to `count = 0`. Update template to `{{ count }}`. Click button — does it update? Why does signal-based work without `ChangeDetectorRef`?

**Modification Challenges**
- Add a computed signal `doubled = computed(() => count() * 2)` and render it.
- Add an `effect(() => console.log('count is', count()))` in the constructor and observe console behavior.
- Make the project list filterable: add an `<input [(ngModel)]="query">` (you’ll need `FormsModule` in `imports`) and a `filtered = computed(...)`.

**Checkpoint Outcome**
- App runs on `http://localhost:4200`.
- You can articulate: standalone components, signals vs plain props, why `track` exists.

---

### Day 2: Component Composition, Inputs/Outputs, Services & DI

**Concepts to Learn**
- Component decomposition (smart vs dumb components)
- `input()` and `output()` signal-based APIs (new) **and** `@Input` / `@Output` (legacy — know both)
- `providedIn: 'root'` services
- `inject()` function vs constructor injection
- ContentProjection with `<ng-content>`

**What Copilot Should Generate**
> *Prompt:*
> “In the existing **taskflow** Angular app, create a `Project` model interface, a `ProjectService` (providedIn root) that holds a signal-based in-memory list of projects with `add`, `remove`, `update` methods. Then create a presentational `ProjectCardComponent` (standalone, OnPush) that takes a `project` input via the new `input()` API and emits a `delete` output. Wire it into `HomeComponent` to render the list from `ProjectService`.”

**Hands-On Tasks**
1. `ng g interface core/models/project`.
2. `ng g s core/services/project`.
3. `ng g c features/projects/project-card --standalone --change-detection=OnPush`.
4. Replace the hard-coded array in `HomeComponent` with `projectService.projects()` (signal getter).
5. Add a “New Project” input + button that calls `projectService.add(...)`.
6. Add `<ng-content>` inside `ProjectCardComponent` for an action slot.

**Exploration Tasks**
- In the service, swap `providedIn: 'root'` → remove it and add `providers: [ProjectService]` on `HomeComponent`. What changes? Get the same instance from another component? Why/why not?
- Replace constructor `private projectService: ProjectService` with `private projectService = inject(ProjectService)`. What’s the practical difference?
- Use `input.required<Project>()` — what happens at compile time if you forget to pass it from the parent?
- Add `console.log` in `ProjectCardComponent` constructor. With OnPush, when does it re-render? Mutate the array vs replace it (`signal.update(arr => [...arr, x])` vs `arr.push(x)`).

**Modification Challenges**
- Convert `ProjectCardComponent` to use **legacy** `@Input()` and `@Output()`. Confirm both styles work.
- Add a `<ng-content select="[actions]">` slot, project a `<button actions>Edit</button>` from parent.
- Make `ProjectService.add` reject duplicate project names — surface an error via a returned `Result<T>` type.

**Checkpoint Outcome**
- A working list with add/delete, driven entirely by a service.
- You can explain DI scoping and the difference between `input()` and `@Input`.

---

### Day 3: Routing, Lazy Loading, Route Params & Resolvers

**Concepts to Learn**
- `provideRouter`, `Routes`, `RouterOutlet`, `routerLink`, `routerLinkActive`
- Child routes & nested outlets
- Lazy loading with `loadComponent` / `loadChildren`
- Route params (`:id`) and `withComponentInputBinding()`
- Functional `CanActivate` guard
- Resolvers (briefly)

**What Copilot Should Generate**
> *Prompt:*
> “Extend **taskflow** with these routes: `/login`, `/dashboard` (default), `/projects`, `/projects/:id`, and a lazy-loaded `/admin` feature. Use standalone components, `loadComponent` for `/projects/:id`, and `loadChildren` for `/admin` pointing to `admin.routes.ts`. Enable `withComponentInputBinding()` so the `:id` param is bound directly to a component `input()`. Add a functional `authGuard` that blocks `/admin` unless `localStorage.getItem('token')` exists.”

**Hands-On Tasks**
1. Generate components: `login`, `dashboard`, `projects-list`, `project-detail`, `admin/admin-shell`, `admin/users-list`.
2. Configure `app.routes.ts` with the routes above.
3. In `project-detail.component.ts`, declare `id = input<string>()` and resolve the project from the service.
4. Add a top nav with `routerLink` + `routerLinkActive="active"`.
5. Create `core/guards/auth.guard.ts` as a functional guard (`CanActivateFn`).
6. Add a fake login button on `/login` that sets `localStorage.token = 'abc'` and navigates to `/dashboard`.

**Exploration Tasks**
- Open the network tab. Navigate to `/admin`. Notice the **separate JS chunk** loaded only on first visit. Why?
- Remove `withComponentInputBinding()` from `provideRouter`. How would you read `:id` instead? (`ActivatedRoute.paramMap`)
- In `auth.guard.ts`, return a `UrlTree` instead of `false` to redirect. Compare UX.
- Add a child route `/projects/:id/tasks` rendering inside a nested `<router-outlet>`. Where does the nested outlet live?

**Modification Challenges**
- Add a resolver that pre-fetches a project (mock async via `of(...).pipe(delay(300))`) before activating `/projects/:id`. Notice routing waits.
- Add `data: { roles: ['admin'] }` to `/admin` and read it inside the guard via `route.data`.
- Add `canMatch` instead of `canActivate` on `/admin` and observe the difference (lazy chunk isn’t even downloaded when blocked).

**Checkpoint Outcome**
- Multi-page app with nav, lazy `/admin`, guarded routes, and param-bound detail view.

---

### Day 4: HTTP, RxJS, Interceptors & Error Handling

**Concepts to Learn**
- `provideHttpClient(withInterceptors([...]))`
- `HttpClient` GET/POST/PUT/DELETE
- RxJS essentials: `Observable`, `map`, `switchMap`, `catchError`, `tap`, `debounceTime`, `distinctUntilChanged`
- `toSignal()` / `toObservable()` interop
- Functional HTTP interceptors (auth header, error logging)
- Async pipe `| async`

**What Copilot Should Generate**
> *Prompt:*
> “Set up a `json-server` mock backend in **taskflow** with `db.json` containing `users`, `projects`, `tasks`. Refactor `ProjectService` and create a `TaskService` to use `HttpClient` against `http://localhost:3000`. Register `provideHttpClient(withInterceptors([authInterceptor, errorInterceptor]))`. Implement `authInterceptor` to attach `Authorization: Bearer <token>` from localStorage, and `errorInterceptor` to log + rethrow errors. In `ProjectsListComponent`, add a search box that filters tasks via `switchMap` + `debounceTime(300)`.”

**Hands-On Tasks**
1. Create `db.json` with seed data. Add npm script `"api": "json-server --watch db.json --port 3000"`.
2. Run `npm run api` in a second terminal alongside `ng serve`.
3. Refactor services to return `Observable<Project[]>`; expose them as signals via `toSignal(...)`.
4. Implement both interceptors as `HttpInterceptorFn`.
5. Build a search input wired through a `Subject<string>` → `debounceTime` → `switchMap` → HTTP call.

**Exploration Tasks**
- Open DevTools → Network. With `switchMap`, type fast. How many requests stay in-flight? Replace with `mergeMap` — what changes?
- Remove `debounceTime` — observe request storm.
- In `errorInterceptor`, throw a fake 401 (modify URL). Catch it and redirect to `/login`. Where is the cleanest place — interceptor or component?
- `toSignal(http$, { initialValue: [] })` — what happens if you forget `initialValue`?

**Modification Challenges**
- Add optimistic UI: when adding a task, push to local signal first, rollback on HTTP error.
- Add a retry: `.pipe(retry({ count: 2, delay: 500 }))` on GET `/tasks`.
- Replace one observable chain with `firstValueFrom(...)` and `async/await`. Compare readability.

**Checkpoint Outcome**
- Real network calls, interceptors stamping every request, debounced search working.
- You can explain `switchMap` vs `mergeMap` vs `concatMap` in one sentence.

---

### Day 5: Forms (Reactive + Template), Validation, Pipes & Directives

**Concepts to Learn**
- `ReactiveFormsModule`: `FormGroup`, `FormControl`, `FormArray`, `FormBuilder`
- Built-in + custom synchronous validators
- Custom **async** validator (e.g., unique task title)
- `FormsModule` for quick template-driven forms
- Custom pipe (pure vs impure)
- Custom attribute directive
- Custom structural directive (mini `*appIfRole`)

**What Copilot Should Generate**
> *Prompt:*
> “In **taskflow**, build a `TaskFormComponent` using Reactive Forms with fields: `title` (required, min 3), `description` (optional), `status` (enum select), `dueDate` (required, must be future), `tags` (FormArray of strings). Add an async validator that checks task title uniqueness against the `/tasks` API. Also add: a `TruncatePipe` (pure), a `StatusBadgePipe`, a `HighlightOnHoverDirective` (attribute), and a `IfRoleDirective` (structural) that hides content unless `currentUser.role` matches.”

**Hands-On Tasks**
1. `ng g c features/tasks/task-form --standalone`.
2. Build the form with `FormBuilder` + `nonNullable` controls.
3. Implement custom sync validator `futureDateValidator`.
4. Implement async validator `uniqueTitleValidator` returning `Observable<ValidationErrors | null>`.
5. `ng g pipe shared/pipes/truncate` and `status-badge`.
6. `ng g directive shared/directives/highlight-on-hover` and `if-role`.
7. Use them in the task list and form.

**Exploration Tasks**
- In the form, log `form.valueChanges` and `form.statusChanges`. Type fast — when does `PENDING` appear?
- Mark the truncate pipe as `pure: false`. Add `console.log` in `transform`. How often is it called? Why does pure performance matter?
- Inspect your structural directive: how does `TemplateRef` + `ViewContainerRef` actually render content? Remove `viewContainer.clear()` — what bug appears?
- Compare template-driven form (`ngModel`) vs reactive: which one exposes the model synchronously?

**Modification Challenges**
- Add cross-field validator: if `status === 'done'`, `dueDate` is not required.
- Use `FormArray` to add/remove tags dynamically with “+ add tag” buttons.
- Convert `HighlightOnHoverDirective` to accept an `@Input('appHighlight') color` (hostBinding `style.backgroundColor`).
- Disable submit while async validation is `PENDING`.

**Checkpoint Outcome**
- Fully validated, dynamic task form. Reusable pipes/directives across the app.

---

### Day 6: State Management, Signals Deep Dive, Performance

**Concepts to Learn**
- Lightweight state via **signals + service** (no NgRx needed yet)
- `computed`, `effect`, `signal.update`, `signal.set`
- `OnPush` change detection — what triggers it
- `trackBy` / `track` reasoning
- Standalone `@defer` blocks for deferred loading
- `provideExperimentalZonelessChangeDetection()` (optional)
- DevTools: Angular DevTools profiler

**What Copilot Should Generate**
> *Prompt:*
> “Refactor **taskflow** to introduce an `AppStateService` exposing read-only signals: `currentUser`, `selectedProjectId`, `theme`. Replace prop drilling. Convert all feature components to `ChangeDetectionStrategy.OnPush`. Wrap the heavy `UsersListComponent` in a `@defer (on viewport)` block with `@placeholder` and `@loading`. Add a `ThemeToggleComponent` that flips a signal and uses `effect()` to persist to localStorage.”

**Hands-On Tasks**
1. `ng g s core/state/app-state`.
2. Inside, expose **public read-only** signals (`readonly currentUser = this._user.asReadonly()`).
3. Convert components to OnPush.
4. Wrap a chunk of UI in `@defer (on viewport) { ... } @placeholder { ... }`.
5. Add Angular DevTools, open the **Profiler**, record a session of clicking around.

**Exploration Tasks**
- In Profiler, find which component re-renders most. Why? Fix it with `computed` or `track`.
- Remove `OnPush` from one component. Compare flame chart depth.
- Inside an `effect()`, call `signal.set(...)`. What happens? (Hint: `allowSignalWrites` flag.)
- Trigger `@defer` with `on interaction` instead of `on viewport`. Compare bundle behavior.

**Modification Challenges**
- Add a `tasksByStatus = computed(...)` that groups tasks. Confirm it only recomputes when inputs change (log inside).
- Add a `@defer (when condition())` block tied to a user action.
- Try `provideExperimentalZonelessChangeDetection()` and remove all `zone.js` imports — does the signal-based UI still work? What breaks (e.g., `setTimeout`-based UI updates)?

**Checkpoint Outcome**
- A measurably faster app. You can read a profiler flame chart and explain OnPush triggers.

---

### Day 7: Testing, Build, Deploy & Polish

**Concepts to Learn**
- Karma/Jasmine basics (or Jest if you swap it in)
- `TestBed.configureTestingModule` for a standalone component
- `HttpTestingController` for service tests
- Pipe tests (pure functions = trivial)
- `ng build` production output, source maps, budgets
- Environments (`environments.ts`)
- Deploy preview (e.g., GitHub Pages or `ng deploy` adapter)

**What Copilot Should Generate**
> *Prompt:*
> “Write unit tests for **taskflow**:
> 1. `TruncatePipe` — pure function tests.
> 2. `ProjectService` — using `HttpTestingController` to mock GET/POST.
> 3. `TaskFormComponent` — test that the form is invalid when title is empty, valid when filled, and the async validator is debounced.
> 4. A functional `authGuard` test that redirects unauthenticated users.
> Then configure production build with a 500kb initial bundle budget and add `environment.prod.ts` with the API URL.”

**Hands-On Tasks**
1. `ng test` — run existing tests, see them pass.
2. Write the four test suites above.
3. Add an environment file and use it in services.
4. `ng build` → inspect `dist/` size, gzipped chunk sizes.
5. Set budgets in `angular.json`. Deliberately bust the budget by importing a heavy lib — see CLI fail.
6. (Optional) Deploy to GitHub Pages: `ng add angular-cli-ghpages` then `ng deploy --base-href=/taskflow/`.

**Exploration Tasks**
- Open a generated `*.spec.ts`. Why does `TestBed` exist? What does `fixture.detectChanges()` do?
- Replace `HttpClientTestingModule` with the new `provideHttpClient` + `provideHttpClientTesting()`. Confirm tests still pass.
- Open the prod build’s `main-*.js` in the terminal: `ls -lh dist/taskflow/browser`. Where did your code end up? Where did vendor go?
- Compare DEV vs PROD bundle: which optimizations turned on (tree-shaking, terser, AOT)?

**Modification Challenges**
- Add a flaky test (uses `setTimeout`) — fix it with `fakeAsync` + `tick()`.
- Add a component harness test using `@angular/cdk/testing` for the form’s submit button.
- Increase `OnPush` coverage to all components and re-run tests.

**Checkpoint Outcome**
- Green test suite, production build under budget, app deployable.
- You’ve touched **every major Angular surface**.

---

## 4. Daily Copilot Prompt Pattern

Reuse this template every day. Fill the bracketed parts.

### A. Scaffold pattern
> “In the existing **taskflow** Angular app (latest version, standalone APIs, signals, new control flow), create **\<thing\>** at `src/app/\<path\>` with these constraints: **\<constraints\>**. Use `inject()`, prefer signals over RxJS where natural, and apply `ChangeDetectionStrategy.OnPush`. Wire it into **\<existing place\>**.”

### B. Extend pattern
> “Extend **\<existing component/service\>** in **taskflow** to support **\<new capability\>**. Do not break existing tests. Keep the public API minimal. Update the relevant route/imports.”

### C. Refactor pattern
> “Refactor **\<file or feature\>** in **taskflow** to use **\<modern Angular feature: signals / new control flow / functional guard / `inject()` / `toSignal` / `@defer\>**. Preserve behavior. Show a diff-style summary at the end.”

### D. Test pattern
> “Write unit tests for **\<file\>** using `TestBed` (standalone), `HttpTestingController` where applicable, and `fakeAsync` for timers. Cover happy path, error path, and one edge case.”

### E. Explore pattern (use this on yourself)
> “Open **\<file\>** and explain in 5 bullet points: what it does, which Angular APIs it uses, how data flows, what would break if I removed **\<X\>**, and one idiomatic improvement.”

---

## 5. Final Outcome (by end of Day 7)

**TaskFlow** — a deployable Angular app featuring:

- ✅ Standalone, signal-driven components with OnPush
- ✅ Routing with lazy-loaded `/admin`, guarded routes, param binding
- ✅ HTTP layer against `json-server` with auth + error interceptors
- ✅ RxJS-powered debounced search
- ✅ Reactive forms with sync, async, and cross-field validators
- ✅ Custom pipes + attribute and structural directives
- ✅ Centralized state via a signal-based service
- ✅ `@defer` blocks and a measured perf pass via DevTools Profiler
- ✅ Unit tests for pipe, service, component, guard
- ✅ Production build under budget, deployed (optional)

By Day 7 you will not just *know* Angular vocabulary — you will have **built, broken, and rebuilt** every concept in a single coherent codebase. That is the only kind of knowledge that sticks.

---

### Ground rules to keep yourself honest

1. **Don’t copy-paste blindly.** After Copilot generates, read every line and answer: *why is this here?*
2. **Break it on purpose.** Each day, deliberately remove one decorator, one import, one operator — see the error, then revert.
3. **Commit per day.** `git commit -m "day-N: <what>"`. Your diff is your study guide.
4. **No new libraries** until Day 6. Force yourself to use Angular primitives first.
5. **If a concept feels magical, stop and read the source** in `node_modules/@angular/...`. It’s readable. Really.

Happy building.
