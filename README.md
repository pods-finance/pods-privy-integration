# Pods + Privy Integration

A React app that combines [Privy](https://privy.io) embedded wallets with the [Pods](https://pods.finance) strategy layer to give users a Web2-style experience for accessing DeFi yield strategies. Users can deposit into yield strategies (lending, staking, protocol yields) without interacting directly with smart contracts or managing complex transaction flows.

**Tech stack:** React 19 · TypeScript · Vite · Tailwind CSS · Privy · Pods SDK

---

## Requirements

- **Node.js** (v18+)
- **Yarn** (or npm/pnpm)
- Accounts for [Privy](https://dashboard.privy.io) and [Pods](https://www.pods.finance/dashboard) to obtain API keys

---

## Environment Variables

Create a `.env` file in the project root with the following variables. All must be prefixed with `VITE_` to be available in the client.

| Variable | Description | Where to get it |
|----------|-------------|-----------------|
| `VITE_APP_PRIVY_APP_ID` | Privy application identifier | [Privy Dashboard](https://dashboard.privy.io/) |
| `VITE_APP_PODS_API_URL` | Base API URL for Pods | [Pods Dashboard](https://www.pods.finance/dashboard) — e.g. `https://api.pods.finance` |
| `VITE_APP_PODS_API_KEY` | API key for Pods | [Pods Dashboard](https://www.pods.finance/dashboard) |

Example `.env`:

```env
VITE_APP_PRIVY_APP_ID='your-privy-app-id'
VITE_APP_PODS_API_URL='https://api.pods.finance'
VITE_APP_PODS_API_KEY='your-pods-api-key'
```

---

## How to Run

### 1. Install dependencies

```bash
yarn
```

### 2. Configure environment

Create `.env` and set the variables above. Without them, the app will not run correctly.

### 3. Start the development server

```bash
yarn dev
```

The app will be available at `http://localhost:5173` (or the port shown in the terminal).

### Other scripts

| Command | Description |
|---------|-------------|
| `yarn build` | Production build |
| `yarn preview` | Preview the production build locally |
| `yarn lint` | Run ESLint |

---

## Resources

- [Pods documentation](https://docs.pods.finance/)
- [Privy Wallets documentation](https://docs.privy.io/wallets)
