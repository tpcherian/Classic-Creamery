# Classic Creamery

A Rails and React application for managing an ice-cream business: stores, employees, assignments, shifts, time tracking, and employee payroll.

## Features

- **Store management:** browse locations, current employees, assignments, and daily shifts.
- **Employee management:** view employee profiles, assignment history, and scheduled shifts.
- **Scheduling:** add shifts, cancel pending shifts, and associate jobs with shifts.
- **Employee dashboard:** see personal information and upcoming shifts, with a time clock for the current shift.
- **Payroll:** calculate an employee's pay for a selected date range.
- **Role-based access:** separate permissions for administrators, managers, and employees.

React components load and update data through the Rails JSON API. Rails also provides the server-rendered pages, authentication, business logic, and database models.

## Technology

| Layer | Tools |
| --- | --- |
| Backend | Ruby 3.4.7, Rails 8.1.1 |
| Interactive views | React 19, React Rails, Shakapacker/Webpack |
| Database | SQLite |
| Styling | Bootstrap 5, Sass |
| Authorization | CanCanCan |
| Tests | Minitest, Shoulda, Cucumber, Capybara |

## Run locally

Install Ruby **3.4.7**, Bundler, Node.js with npm, Yarn Classic, and SQLite. Ruby gems with native extensions also require your platform's build tools.

```bash
git clone https://github.com/tpcherian/Classic-Creamery.git
cd Classic-Creamery
bundle install
npm ci
bin/rails db:prepare
bin/dev
```

Open **http://localhost:3000**. `bin/dev` starts Rails, the Sass watcher, and the JavaScript development server together. The script installs Foreman if it is missing.

If you only need a preview without asset watchers, build the assets and start Rails:

```bash
bin/rails dartsass:build
bin/shakapacker
bin/rails server
```

### Optional demo data

The following task **replaces the local development and test databases** with fictional stores, employees, assignments, and shifts. Use it only with disposable local data:

```bash
bin/rails db:populate
```

Then open `/login` and use the demo administrator account:

| Username | Password |
| --- | --- |
| `alex` | `secret` |

After signing in, explore **Stores**, **Employees**, **Shifts**, and **Employee Payroll**. The employee time clock appears when the signed-in employee has a shift scheduled for the current day.

## Repository guide

| Path | Contents |
| --- | --- |
| `app/javascript/components/` | React dashboards, employee and store views, scheduling, and time clock |
| `app/controllers/api/v1/` | JSON endpoints used by the React components |
| `app/models/` | Business rules and database relationships |
| `app/services/` | Payroll, date-range, and time-clock logic |
| `test/`, `features/` | Unit, controller, and acceptance tests |
| `docs/` | API notes, data samples, diagrams, and course reference material |

## Tests

```bash
bundle exec rails test
bundle exec cucumber
```

The repository includes unit and controller tests alongside Cucumber acceptance scenarios.

## Project background and credits

This is an academic project from Carnegie Mellon's **67-272 Application Design and Development** course. This copy was imported from [the course's ClassicCreameryReact repository](https://github.com/67272-App-Design-Dev/ClassicCreameryReact), starting with the April 24, 2026 commit titled **"Possible solution to Classic Creamery P4"** by Larry Heimann (Prof. H). The original authorship and commit history are preserved.

The [original assignment instructions](docs/course-assignment.md), [API notes](docs/api_notes.md), and [React requirements](docs/P4-React.md) remain available as background.

The repository is a local academic demonstration. It does not include a hosted production deployment.
