# NexaERP

NexaERP is a React-based ERP concept and interactive frontend prototype. It combines a product-style landing page with a simulated ERP workspace for exploring common business operations, including inventory, transactions, forecasting, and access auditing.

The project is intended to demonstrate an ERP interface and user experience. It should be treated as a prototype rather than a production-ready enterprise system.

## Features

### Landing page
- Product overview and introduction.
- Sections describing the platform's purpose, services, team, and project workflow.
- Navigation into the ERP workspace.

### ERP workspace
The workspace is divided into the following views:

- **Overview** — a summary dashboard for the sample business data.
- **Inventory** — an interface for viewing and working with inventory records.
- **Transactions** — a view for exploring transaction activity.
- **Forecast** — a seven-day forecast demonstration using a seasonal-naive approach.
- **Access & Audit** — an interface for reviewing access-related and audit information.

The application also includes animated interface elements, responsive layouts, and hash-based navigation between workspace views.

## Technology stack

- **React 19** — UI components and application state.
- **TypeScript** — typed application code.
- **Vite 8** — development server and production build.
- **Tailwind CSS 4** — styling.
- **Motion** — interface animations.
- **Lucide React** — icons.
- **Google GenAI SDK** — included as a project dependency.

Additional dependencies include Express and dotenv.

## Getting started

### Prerequisites

- Node.js
- npm

### Installation

Clone the repository and enter the project directory:

```bash
git clone https://github.com/PROPRINCE1/NexaERP.git
cd NexaERP
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Vite is configured to serve the application on port **3000**. Open the local address printed in the terminal, typically:

```text
http://localhost:3000
```

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server on port 3000. |
| `npm run build` | Builds the application for production. |
| `npm run preview` | Serves the production build locally for preview. |
| `npm run lint` | Runs the TypeScript compiler with `--noEmit` to check types. |
| `npm run clean` | Removes the `dist` directory and `server.js` (uses a Unix-style `rm -rf` command). |

To create and preview a production build:

```bash
npm run build
npm run preview
```

## Navigation

The application supports hash-based workspace routes:

- `#home` — landing page
- `#workspace/overview`
- `#workspace/inventory`
- `#workspace/transactions`
- `#workspace/forecast`
- `#workspace/access`

You can open a workspace view directly by using its hash route.

## Project structure

The main application entry point is `src/App.tsx`. The interface is organized into reusable components, including landing-page sections and ERP workspace components.

A simplified overview:

```text
NexaERP/
├── src/
│   ├── components/
│   │   └── erp/
│   │       └── ErpWorkspace
│   └── App.tsx
├── package.json
└── README.md
```

The repository may contain additional configuration, assets, and component files not shown in this abbreviated tree.

## Prototype notes

- The workspace is a frontend demonstration built around sample data and simulated interactions.
- Browser local storage is used for applicable client-side persistence.
- A production database, deployed API, and multi-user authentication system are not configured as part of this prototype.
- The forecast view demonstrates a seasonal-naive forecasting approach; it should not be interpreted as a validated production forecasting service.
- Although the Google GenAI SDK is listed as a dependency, its presence alone does not imply that a working AI feature or configured model integration is available.

## Project status

NexaERP is an evolving prototype intended to demonstrate the layout and interaction patterns of an ERP workspace. Further development would be required before using it to manage real business operations or sensitive data.
