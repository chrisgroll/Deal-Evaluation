# CLAUDE.md - AI Assistant Guide for Deal-Evaluation

## Project Overview

This is a **Financial Deal Evaluation Dashboard** - a React-based single-page application for analyzing enterprise deal economics. The application enables users to model and visualize financial metrics including NPV, IRR, payback period, and gross margins through configurable deal parameters.

## Quick Commands

```bash
npm run dev       # Start development server with HMR (Vite)
npm run build     # Type-check + production build (tsc -b && vite build)
npm run lint      # Run ESLint on all files
npm run preview   # Preview production build locally
```

## Tech Stack

| Category | Technology | Version |
|----------|------------|---------|
| Framework | React | 19.1.1 |
| Language | TypeScript | 5.8.3 |
| Build Tool | Vite | 7.1.2 |
| Styling | Tailwind CSS | 4.1.12 |
| Charts | Recharts | 3.1.2 |
| Icons | Lucide React | 0.542.0 |

## Project Structure

```
deal-evaluation/
├── src/
│   ├── components/ui/         # Reusable UI primitives
│   │   ├── badge.tsx          # Badge component
│   │   ├── button.tsx         # Button component
│   │   ├── card.tsx           # Card with Header/Title/Content
│   │   ├── input.tsx          # Input field
│   │   ├── label.tsx          # Label component
│   │   └── tabs.tsx           # Tabs with Context API
│   ├── assets/                # Static assets (SVGs)
│   ├── App.tsx                # Main application (357 lines)
│   ├── main.tsx               # React entry point
│   └── index.css              # Tailwind directives
├── public/                    # Static files served as-is
├── index.html                 # HTML entry point
├── vite.config.ts             # Vite configuration
├── tsconfig.app.json          # TypeScript config (app code)
├── tsconfig.node.json         # TypeScript config (build tools)
├── tailwind.config.js         # Tailwind configuration
├── eslint.config.js           # ESLint flat config
└── package.json
```

## Architecture

### Application Structure

The application follows a simple single-file architecture in `src/App.tsx`:

1. **Type Definitions**: `Inputs` (form state) and `Row` (schedule row) types
2. **Utility Functions**: `currency()` and `pct()` formatters
3. **Financial Algorithms**: `irr()`, `npv()`, `buildSchedule()`, `keyMetrics()`
4. **UI Components**: `NumberInput` helper component
5. **Main App**: State management, computed values, and JSX layout

### Data Flow

```
User Input (15 parameters)
    ↓
buildSchedule(inputs) → Row[] (36+ months of P&L data)
    ↓
keyMetrics(rows, discountRate) → { npv, irr, payback, cumulativeFCF, grossMarginPct }
    ↓
UI Renders: Metrics cards, Line chart, P&L table
```

### Key Financial Calculations

- **IRR**: Newton-Raphson numerical method with monthly compounding → annualized
- **NPV**: Discounted cash flow with monthly rate (annual/12)
- **Payback Period**: First month where cumulative FCF >= 0
- **Gross Margin %**: (Total Revenue - Total COGS) / Total Revenue

## Code Conventions

### TypeScript

- **Strict mode enabled** - All strict checks enforced
- **No unused variables** - `noUnusedLocals` and `noUnusedParameters` enabled
- **JSX mode**: `react-jsx` (no React import needed for JSX)
- **Target**: ES2022

### React Patterns

```tsx
// Functional components only
export function ComponentName({ prop1, prop2 }: Props) { ... }

// Hooks for state and memoization
const [state, setState] = useState<Type>(initial);
const computed = useMemo(() => expensiveOp(state), [state]);

// State updates with spread operator
onChange={(v) => setInp((s) => ({ ...s, field: v }))}
```

### UI Component Pattern

UI primitives in `src/components/ui/` follow this pattern:

```tsx
// Simple className merging utility
function cn(...cls: (string | undefined | false)[]) {
  return cls.filter(Boolean).join(" ");
}

// Component with className composition
export function Card({ className, ...rest }: React.HTMLAttributes<HTMLDivElement>) {
  return (
    <div
      {...rest}
      className={cn(
        "rounded-2xl border border-gray-200 bg-white shadow-sm",
        "dark:border-gray-800 dark:bg-gray-900",
        className
      )}
    />
  );
}
```

### Context Pattern (Tabs)

```tsx
type TabsCtx = { value: string; onChange: (v: string) => void };
const Ctx = createContext<TabsCtx | null>(null);

export function Tabs({ value, onValueChange, children }) {
  return <Ctx.Provider value={{ value, onChange: onValueChange }}>{children}</Ctx.Provider>;
}

export function TabsTrigger({ value, children }) {
  const ctx = useContext(Ctx)!;
  // ...
}
```

### Styling

- **Tailwind CSS only** - No CSS modules or styled-components
- **Utility-first** - Compose styles with Tailwind classes
- **Dark mode ready** - Components include `dark:` variants
- **Responsive design** - Mobile-first with `lg:` breakpoints

```tsx
// Grid layout example
<div className="grid grid-cols-1 gap-6 lg:grid-cols-3">
```

## Important Files

| File | Purpose |
|------|---------|
| `src/App.tsx` | All application logic - calculations, state, UI |
| `src/components/ui/*.tsx` | Reusable UI primitives |
| `src/index.css` | Tailwind imports |
| `tsconfig.app.json` | TypeScript settings for app code |
| `eslint.config.js` | ESLint flat config with React plugins |

## Input Parameters (Inputs type)

| Parameter | Description | Default |
|-----------|-------------|---------|
| `term` | Contract term in months | 36 |
| `units` | Number of units deployed | 100 |
| `arpu` | Average revenue per unit per month | $20 |
| `upfrontPerUnit` | Upfront payment per unit | $100 |
| `capexTPMS` | TPMS hardware capex per unit | $80 |
| `capexOther` | Other hardware capex per unit | $70 |
| `capexInstall` | Installation capex per unit | $30 |
| `amortTPMS` | TPMS amortization period (months) | 24 |
| `amortOther` | Other HW amortization period | 24 |
| `airtime` | Airtime/data cost per unit/month | $0.35 |
| `thirdParty` | 3rd party license per unit/month | $0.20 |
| `mcfLicense` | MCF license per unit/month | $0.25 |
| `people` | People cost per unit/month | $0.15 |
| `warranty` | Warranty cost per unit/month | $0.05 |
| `discountRate` | Annual discount rate for NPV | 10% |

## Development Notes

### No Testing Framework

This project currently has no automated tests. When adding tests, consider:
- Vitest (recommended for Vite projects)
- React Testing Library for component tests
- Unit tests for financial calculation functions (`irr`, `npv`, `buildSchedule`)

### Adding New Features

1. **New UI Components**: Add to `src/components/ui/` following existing patterns
2. **New Calculations**: Add pure functions above the `App` component in `App.tsx`
3. **New Input Parameters**: Update `Inputs` type and add to `inp` state default

### Common Tasks

**Add a new input field:**
```tsx
// 1. Add to Inputs type
type Inputs = {
  // existing fields...
  newField: number;
};

// 2. Add default value in useState
const [inp, setInp] = useState<Inputs>({
  // existing defaults...
  newField: 0,
});

// 3. Add NumberInput in the form
<NumberInput
  label="New Field"
  suffix="unit"
  value={inp.newField}
  onChange={(v) => setInp((s) => ({ ...s, newField: v }))}
/>
```

**Add a new metric:**
```tsx
// In keyMetrics function, compute and return new metric
function keyMetrics(rows: Row[], discountRate: number) {
  // existing calculations...
  const newMetric = /* calculation */;
  return {
    // existing returns...
    newMetric,
  };
}
```

## Build & Deploy

```bash
# Development
npm run dev

# Production build (outputs to dist/)
npm run build

# Preview production build
npm run preview
```

The build process:
1. `tsc -b` - TypeScript type-checking (no emit)
2. `vite build` - Bundle with Rollup, tree-shaking, minification

## Dependencies

**Runtime:**
- `react`, `react-dom` - UI framework
- `recharts` - Chart components
- `lucide-react` - Icon set

**Dev:**
- `vite`, `@vitejs/plugin-react` - Build tooling
- `typescript` - Type checking
- `tailwindcss`, `postcss`, `autoprefixer` - Styling
- `eslint`, `typescript-eslint` - Code quality
