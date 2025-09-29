# PropChain - Blockchain Real Estate Platform

A decentralized real estate platform built with React, TypeScript, and Web3 technologies. This project demonstrates MetaMask wallet integration and blockchain connectivity for property transactions.

## Features

- **MetaMask Wallet Integration** - Connect and manage your Ethereum wallet
- **Real-time Wallet Status** - Display connected wallet address and connection state
- **Responsive Modal UI** - Beautiful, animated modal for wallet connection
- **Property Listings** - Browse blockchain-verified real estate properties
- **Favorites System** - Save and manage your favorite properties
- **Dashboard** - View your connected wallet status and portfolio
- **React Context State Management** - Global wallet state management
- **TypeScript** - Full type safety throughout the application

## Tech Stack

- **React 18** - UI library
- **TypeScript** - Type-safe JavaScript
- **React Router v6** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **Web3** - Ethereum blockchain integration via `window.ethereum`
- **Vite** - Fast build tool and dev server

## Prerequisites

- Node.js 16+ and npm
- MetaMask browser extension installed
- Modern web browser (Chrome, Firefox, Brave, or Edge)

## Installation

1. Clone the repository:

```bash
git clone https://github.com/yourusername/propchain-web3-integration.git
cd propchain-web3-integration
```

2. Install dependencies:

```bash
npm install
```

3. Start the development server:

```bash
npm run dev
```

4. Open your browser and navigate to:

```
http://localhost:5173
```

## Project Structure

```
src/
├── components/
│   ├── Layout/
│   │   └── Navbar.tsx          # Navigation with wallet button
│   ├── WalletModal.tsx          # Wallet connection modal
│   └── WalletModal.css          # Modal styling
├── contexts/
│   └── WalletContext.tsx        # Global wallet state management
├── pages/
│   ├── HomePage.tsx             # Landing page
│   ├── ListingsPage.tsx         # Property listings
│   ├── PropertyDetailPage.tsx   # Individual property details
│   ├── FavoritesPage.tsx        # Saved properties
│   └── DashboardPage.tsx        # User dashboard
├── types/
│   └── ethereum.d.ts            # TypeScript definitions for window.ethereum
└── App.tsx                      # Main app component with routing
```

## Wallet Integration Implementation

### Core Features

1. **WalletContext** - Centralized state management for wallet connection
2. **MetaMask Detection** - Checks if MetaMask is installed
3. **Account Management** - Handles wallet connection and disconnection
4. **Event Listeners** - Responds to account changes and network switches
5. **Error Handling** - User-friendly error messages for connection issues

### Key Components

**WalletContext (`src/contexts/WalletContext.tsx`)**

```typescript
// Provides global wallet state
const { account, isConnected, connectWallet } = useWallet();
```

**WalletModal (`src/components/WalletModal.tsx`)**

- Modal interface for wallet connection
- MetaMask installation detection
- Success/error state handling
- Animated UI with CSS transitions

**Navbar (`src/components/Layout/Navbar.tsx`)**

- Displays connection status
- Shows abbreviated wallet address when connected
- Opens wallet modal on click

## Usage

### Connecting a Wallet

1. Click the "Connect Wallet" button in the navigation bar
2. Select MetaMask from the modal
3. Approve the connection request in MetaMask
4. Your wallet address will appear in the navigation bar

### Disconnecting

MetaMask handles disconnection through the extension. The app automatically updates when you switch accounts or disconnect.

## Testing the Implementation

### Manual Testing Checklist

- [ ] Click "Connect Wallet" button
- [ ] MetaMask popup appears
- [ ] Approve connection in MetaMask
- [ ] Wallet address displays in navbar (shortened format)
- [ ] Modal shows success state with full address
- [ ] Navigate to Dashboard - shows connected status
- [ ] Switch accounts in MetaMask - app updates automatically
- [ ] Test without MetaMask installed - shows install prompt
- [ ] Reject connection request - error message displays
- [ ] Click "Continue to Dashboard" - navigates correctly

## Code Quality Features

- **TypeScript** - Full type safety with proper interfaces
- **Error Handling** - Comprehensive try-catch blocks and user feedback
- **Clean Architecture** - Separation of concerns with Context API
- **Reusable Components** - Modular and maintainable code structure
- **No External Web3 Libraries** - Uses native `window.ethereum` API as requested
- **Responsive Design** - Mobile-friendly interface

## Browser Compatibility

- Chrome/Brave (with MetaMask)
- Firefox (with MetaMask)
- Edge (with MetaMask)
- Safari (limited - MetaMask mobile)

## Known Limitations

- Requires MetaMask browser extension
- No smart contract integration (frontend only)
- Mock property data (not connected to actual blockchain)
- Single wallet provider support (MetaMask only)

## Future Enhancements

- Multiple wallet provider support (WalletConnect, Coinbase Wallet)
- Smart contract integration for property transactions
- ENS (Ethereum Name Service) resolution
- Transaction history tracking
- Network switching support (testnet/mainnet)
- NFT property ownership verification

## Building for Production

```bash
npm run build
```

The build output will be in the `dist/` directory.

## Environment Variables

No environment variables required for basic functionality. The app uses the browser's injected `window.ethereum` object.

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

Your Name - [GitHub Profile](https://github.com/yourusername)

## Acknowledgments

- MetaMask team for excellent Web3 documentation
- Anthropic for technical guidance
- PropChain design inspiration from modern real estate platforms

---

**Note**: This is a demonstration project for Web3 wallet integration. Not intended for production use without additional security measures and smart contract auditing.
